# ndmspc

Deploys the [ndmspc](https://gitlab.com/ndmspc/ndmspc) server on Knative Serving: a
Knative `Service` plus a `ClusterDomainClaim` and `DomainMapping` for the public
domain.

With `ndmspc_room_router_enabled` it deploys the **room router** instead: an
always-on entry Service that creates one Knative Service per room on demand and
writes one `HTTPRoute` per room, so the gateway routes `?room=<id>` straight to
that room — every room gets its own instance (see *Room router*). It needs the
istio/gateway-api ingress; the playbook forces `knative_ingress=istio` when
`with_ndmspc=true`.

## Requirements

- Knative Serving installed (see the `knative` role).
- `kubectl` + a reachable cluster.
- The room router additionally needs the istio/gateway-api ingress (it writes
  `HTTPRoute`s). The playbook default forces this: with `with_ndmspc=true`,
  `knative_ingress` becomes `istio` (like the `cern` profile), so `with_istio`
  installs Istio automatically.

## Room router (one Service per room)

`ndmspc_room_router_enabled: true` makes the entry Service a router. It is the
`DomainMapping` target; it creates one Knative Service per room and, for each
room, an `HTTPRoute` matching `?<ndmspc_room_param>=<id>` that points straight at
that room's revision Service. Steady-state traffic goes gateway → room and never
touches the router.

Objects the role creates (in `default`):

- `ndmspc-room-router` — the entry Service (+ the `DomainMapping` ref).
- `ServiceAccount`/`Role`/`RoleBinding` `ndmspc-room-router` — lets the router pod
  create/refresh `serving.knative.dev` `services` and
  `gateway.networking.k8s.io` `httproutes`, read `configmaps`, and read
  `revisions` (for the per-room replica count in `room/list`).
- `ndmspc-room-skeleton` ConfigMap — the room skeleton (`room-skeleton.json`)
  the router clones, so the role owns the room shape (image, env, autoscaling,
  securityContext).

The router container receives `NDMSPC_ROOMS=true` (rooms are opt-in in the
server: it makes `ndmspc-server` load `macros/builtin/httpRoom.C`),
`NDMSPC_ROOM_NAMESPACE`, `NDMSPC_ROOM_PREFIX`, `NDMSPC_ROOM_PARAM`,
`NDMSPC_ROOM_SKELETON`, `NDMSPC_ROOM_IDLE_TTL` and `NDMSPC_ROOM_URL_BASE`.

### `httpRoom.C` contract (app side)

Implemented in the ndmspc repo as `macros/builtin/httpRoom.C`. It registers
`/api/room/open`, `/api/room/status`, `/api/room/list` and `/api/room/close`.
The **room id goes in the request body** (`{"room": "<id>"}`) — `/api/room/open`
must not carry the room *query parameter*, or once the room's HTTPRoute exists
the gateway would route that call to the room instead of the router.

`/api/room/open` (GET/POST):

1. `slug = sanitize(id)` → `name = <prefix><slug>` (DNS-1123, ≤63; stable hash
   for odd input).
2. Read `room-skeleton.json` from the skeleton ConfigMap (JSON, so the server
   needs no YAML parser) and build the room Knative Service around
   `serviceSpec` (name, `ndmspc.io/room` label, `NDMSPC_ROOM` env). Create it,
   or merge-patch its `spec` when it already exists.
3. Wait for `status.latestReadyRevisionName` (`NDMSPC_ROOM_READY_TIMEOUT`,
   default 45s).
4. Build the room HTTPRoute — `?<param>=<id>` (Exact) → the ready revision with
   the `Knative-Serving-Namespace`/`-Revision` headers — and create/merge-patch
   it. The pinned revision is refreshed on every `open`.
5. Return `{"result":"success","payload":{room,name,revision,url,ttl}}`. The
   client then navigates/connects to `url` (`<NDMSPC_ROOM_URL_BASE>/?<param>=<id>`);
   later requests that carry `?<param>=<id>` are routed by the gateway straight
   to the room, so HTTP and WebSocket co-locate.

A 3xx redirect is **not** used: the ROOT `THttpServer` cannot set a redirect
status, hence the JSON URL hand-off. Rooms idle longer than
`NDMSPC_ROOM_IDLE_TTL` are deleted (route, then Service) by a sweep run on each
router request.

Rooms carry the `ndmspc.io/room` label; `clean` deletes them by label (they are
not part of any manifest).

### Using the room API

All room actions live under `/api/room/*` on the deployment's external URL
(`ndmspc_external_url`). The room id goes in the JSON **body**, never in the
query string — once a room's HTTPRoute exists, a `?room=` request is routed to
that room instead of the router.

```bash
BASE=http://ndmspc.127.0.0.1.sslip.io:8009        # = ndmspc_external_url

# Add a room (or re-use an existing one): creates its KService + HTTPRoute,
# waits for it to become ready, and returns the URL to use for it.
curl -s -X POST -H 'Content-Type: application/json' \
     -d '{"room":"abcd123"}' "$BASE/api/room/open"
# {"payload":{"name":"ndmspc-room-abcd123","param":"room",
#             "revision":"ndmspc-room-abcd123-00001","room":"abcd123","ttl":3600,
#             "url":"http://ndmspc.127.0.0.1.sslip.io:8009/?room=abcd123"},
#  "result":"success"}

# List the rooms the router is tracking, with their live state.
# `replicas`/`active` come from the room's revision: 0/false is the normal
# resting state (every room runs with min-scale 0), not a missing room. Rooms
# whose Service was deleted out of band are dropped from the list.
curl -s "$BASE/api/room/list"
# {"payload":{"rooms":[{"active":false,"lastSeen":1789472932,
#                       "name":"ndmspc-room-abcd123","ready":true,"replicas":0,
#                       "revision":"ndmspc-room-abcd123-00001","room":"abcd123"}],
#             "ttl":3600},"result":"success"}

# State of a single room
curl -s -X GET -H 'Content-Type: application/json' \
     -d '{"room":"abcd123"}' "$BASE/api/room/status"
# {"payload":{"exists":true,"ready":true,"tracked":true,
#             "name":"ndmspc-room-abcd123","revision":"...","param":"room",
#             "room":"abcd123"},"result":"success"}

# Delete a room (its HTTPRoute and Knative Service)
curl -s -X DELETE -H 'Content-Type: application/json' \
     -d '{"room":"abcd123"}' "$BASE/api/room/close"
# {"payload":{"name":"ndmspc-room-abcd123","room":"abcd123"},"result":"success"}
```

After `room/open`, send clients to the returned `url`; anything carrying
`?room=<id>` is routed by the gateway straight to that room (HTTP and WebSocket
alike), so a room's users share one instance. Rooms untouched for
`ndmspc_room_idle_ttl` (default `1h`) are deleted automatically — including
rooms left over from before a router restart (it adopts them by label).

The same four actions are exposed as MCP tools — `room_open`, `room_list`,
`room_status`, `room_close` — when the server is driven through `ndmspc-mcp` or
`POST /api/mcp`.

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `ndmspc_image` | `registry.gitlab.com/ndmspc/ndmspc/base:v1.4.0-rc5` | Container image (its built-in entrypoint runs the server) |
| `ndmspc_log_level` | `DEBUG` | `NDMSPC_LOG_LEVEL` env |
| `ndmspc_vite_api_servers` | `Prod|<external_url>/api,Devel|http://localhost:8080/api` | `VITE_NDMSPC_API_SERVERS` env; `Prod` tracks `ndmspc_external_url` with the `/api` path |
| `ndmspc_domain` | `ndmspc.127.0.0.1.sslip.io` (kind/minikube), **required** on real clusters | Public domain (DomainMapping). On a real cluster (cern) you MUST pass it: `-e ndmspc_domain=...` |
| `ndmspc_external_url` | computed | External URL printed after deploy/verify — adds the kind host port for kind/minikube, `https://` domain for cern |
| `ndmspc_external_port` | `8009` | Host port appended to the URL on kind/minikube (host 8009 → node 31080) |
| `ndmspc_min_scale` | `1` | Service autoscaling min-scale — `1` = always running (serves the webpage / is the room entry point) |
| `ndmspc_max_scale` | `10` | Service autoscaling max-scale |
| `ndmspc_target` | `1` | Autoscaler concurrency target per pod |
| `ndmspc_container_concurrency` | `100` | `containerConcurrency` — hard in-flight ceiling per entry pod |
| `ndmspc_web_container_concurrency` | `100` | Value used for `ndmspc_container_concurrency` |
| `ndmspc_room_max_connections` | `100` | Concurrency ceiling written into the room skeleton (`containerConcurrency` + autoscaler `target`): one room is one pod, so it must hold all of the room's members |
| `ndmspc_room_router_enabled` | `false` | Room router mode: the entry Service is the router; it creates per-room Services + HTTPRoutes |
| `ndmspc_room_router_name` | `ndmspc-room-router` | Router (entry) Service name; becomes the `DomainMapping` target |
| `ndmspc_room_router_args` | unset (image CMD) | Optional command/args override for the router container. Rooms are enabled by `NDMSPC_ROOMS=true` (set by the role), not by a macro list here; if you do override, set BOTH or the container dies (`exec start failed` — the image entrypoint is tini) |
| `ndmspc_room_router_service_account` | `ndmspc-room-router` | ServiceAccount/Role/RoleBinding the router pod runs as |
| `ndmspc_room_router_min_scale` / `_max_scale` | `1` / `1` | Router Service autoscaling (single always-on entry) |
| `ndmspc_room_skeleton_name` | `ndmspc-room-skeleton` | ConfigMap holding the room skeleton (`room-skeleton.json`: the room Service spec, route parentRef and hostname) |
| `ndmspc_room_prefix` | `ndmspc-room-` | Room resource name prefix |
| `ndmspc_room_param` | `room` | Query parameter that identifies a room |
| `ndmspc_room_idle_ttl` | `1h` | Idle time before the router deletes a room |
| `ndmspc_disable_http2` | auto (`true` for kourier) | Add `kourier.knative.dev/disable-http2: "true"` (WebSocket compat). Kourier defaults to h2c which breaks `ws://`; set `false` to disable HTTP/1.1 forcing |
| `ndmspc_command` / `ndmspc_args` | unset | Override container command/args (set BOTH; the image entrypoint expects them together) |

## Usage

```yaml
with_ndmspc: true
# kind/minikube: ndmspc_domain defaults to ndmspc.127.0.0.1.sslip.io
# real cluster (cern): required, e.g. -e ndmspc_domain=ndmspc-dev.cern.ch
```

Room router (one Service per room, istio ingress):

```yaml
ndmspc_room_router_enabled: true
# ndmspc_room_param: room     # clients use ?room=<id>
# ndmspc_room_idle_ttl: 1h    # idle rooms are deleted
```

### Kind example (end to end)

```bash
# 1. cluster + Knative + the ndmspc Service. with_ndmspc=true forces the istio
#    (gateway-api) ingress the room router needs; on kind the ingress is reached
#    through the host port ndmspc_external_port (8009 -> node 31080).
ansible-playbook playbooks/local.yml --tags install \
    -e with_cluster=kind -e with_knative=true -e with_ndmspc=true
# -> ndmspc is available at http://ndmspc.127.0.0.1.sslip.io:8009

# 2. deploy an image built from the ndmspc checkout
NDMSPC=/path/to/ndmspc
podman build -f $NDMSPC/ci/Dockerfile.base -t localhost:5001/ndmspc/base:dev $NDMSPC
podman push --tls-verify=false localhost:5001/ndmspc/base:dev
ansible-playbook playbooks/local.yml --tags apply \
    -e with_cluster=kind -e with_knative=true -e with_ndmspc=true \
    -e ndmspc_image=localhost:5001/ndmspc/base:dev

# 3. one instance per room: the router creates the per-room Services/HTTPRoutes
ansible-playbook playbooks/local.yml --tags apply \
    -e with_cluster=kind -e with_knative=true -e with_ndmspc=true \
    -e ndmspc_room_router_enabled=true

# 4. use it (full API under "Using the room API" above)
BASE=http://ndmspc.127.0.0.1.sslip.io:8009
curl -s -X POST -H 'Content-Type: application/json' \
     -d '{"room":"abcd123"}' "$BASE/api/room/open"
curl -s "$BASE/api/room/list"
```

Notes for kind:

- The image is served from the kind local registry on `localhost:5001`. The
  `knative` role skips image-tag resolution for it
  (`knative_skip_tag_resolving_registries`), which is enabled automatically on
  kind/minikube — without it Knative's controller fails with
  `failed to resolve image to digest ... connection refused`.
- Room mode requires the istio ingress; override `knative_ingress` away from
  istio and the role fails early with an actionable message.
- Rooms are Kubernetes-only: enabling them outside a cluster makes the server
  exit at startup with a clear error instead of serving broken `/api/room/*`
  endpoints.
- `--tags apply` converges an existing deployment (image, autoscaling, room mode)
  without reinstalling. Enabling room mode only re-points the `DomainMapping` at
  the router instead of the ngnt Service.

### Changing the image with `--tags apply`

To update the deployed image (or domain/autoscaling/room mode) in place — no
reinstall, no service remove/recreate, Knative rolls a new revision:

```bash
ansible-playbook playbooks/local.yml --tags apply \
    -e with_cluster=cern -e with_knative=true -e with_ndmspc=true \
    -e ndmspc_domain=ndmspc-dev.cern.ch \
    -e ndmspc_image=registry.gitlab.com/ndmspc/ndmspc/base:next
```

The `apply` tag also re-applies the knative gateway TLS/issuer configuration
(no-op unless `istio_gateway_cert_issuer` changed).

## Tags

- `install` / `init` — deploy (remove + install)
- `apply` — lightweight in-place manifest re-apply (`apply_manifest.yml`):
  render + apply + wait Ready, picking up changes like image, domain,
  autoscaling and room mode (the router RBAC + skeleton in router mode)
- `clean` — remove (Service, the router RBAC + skeleton, and any router-created
  room Services/HTTPRoutes)
- `verify` — check the deployed Knative Service (and the router resources) exist
