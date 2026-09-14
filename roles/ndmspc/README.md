# ndmspc

Deploys the [ndmspc](https://gitlab.com/ndmspc/ndmspc) server on Knative Serving,
parameterized from the reference manifests in the ndmspc repo
(`ci/k8s/knative-ndmspc-dev-ngnt.yaml` / `-cern.yaml`): a Knative `Service`
plus a `ClusterDomainClaim` and `DomainMapping` for the public domain.

On the istio/gateway-api ingress (`knative_ingress=istio`, i.e. the cern
profile or kind/minikube with `-e knative_ingress=istio`) the deployment is
split into two always-managed Services served from one public hostname:

- the main Service (`ndmspc-ngnt-web`, `min-scale 1`) serves the webpage
  and all non-`/ws` traffic,
- a `ndmspc-ws-service` with `containerConcurrency 1` serves only the `/ws`
  WebSocket path, so every user's socket gets its own pod (users never share a
  server instance).

Routing note: Knative's net-gateway-api cannot split one hostname by path
across two Services — the DomainMapping owns the host and funnels it through
`knative-local-gateway` to the main Service. The `/ws` split therefore needs a
repo-owned `HTTPRoute` (`ndmspc-ws-route`) on the shared `knative-gateway` that
pins the ws Service's current **revision** Service and sets the
`Knative-Serving-Namespace` / `Knative-Serving-Revision` headers, so requests
reach the activator (scale-from-zero + one pod per user). Because the revision
name only exists once the ws Service is Ready, the route is rendered and
applied **after** the main manifest on every `install`/`apply` run, from
`templates/ndmspc-ws-route.yaml.j2` (an image rollout therefore refreshes the
pinned revision automatically on the next apply).

On kourier the split is disabled (`ndmspc_ws_enabled=false` — kourier cannot
split one hostname across two Services): the single main Service serves page +
sockets together with `containerConcurrency 1` (still one pod per user) and
`ndmspc_min_scale` defaults to `1`, so it is always running.

## Requirements

- Knative Serving installed (see the `knative` role).
- `kubectl` + a reachable cluster.

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `ndmspc_image` | `registry.gitlab.com/ndmspc/ndmspc/base:v1.4.0-rc5` | Container image (its built-in entrypoint runs the server) |
| `ndmspc_log_level` | `DEBUG` | `NDMSPC_LOG_LEVEL` env |
| `ndmspc_vite_api_servers` | `Prod|<external_url>/api,Devel|http://localhost:8080/api` | `VITE_NDMSPC_API_SERVERS` env on the main (web) Service; `Prod` tracks `ndmspc_external_url` with the `/api` path |
| `ndmspc_domain` | `ndmspc.127.0.0.1.sslip.io` (kind/minikube), **required** on real clusters | Public domain (DomainMapping). On a real cluster (cern) you MUST pass it: `-e ndmspc_domain=...` |
| `ndmspc_external_url` | computed | External URL printed after deploy/verify — adds the kind host port for kind/minikube, `https://` domain for cern |
| `ndmspc_external_port` | `8009` | Host port appended to the URL on kind/minikube (host 8009 → node 31080) |
| `ndmspc_min_scale` | `1` | Main Service autoscaling min-scale — `1` = always running (never scale to zero; the main Service serves the webpage) |
| `ndmspc_max_scale` | `10` | Main Service autoscaling max-scale |
| `ndmspc_container_concurrency` | `100` when split, `1` on kourier | Main Service `containerConcurrency` (computed from `ndmspc_web_container_concurrency` / the kourier no-split default) |
| `ndmspc_web_container_concurrency` | `100` | Main Service concurrency when split (many parallel page/asset requests on the one always-on pod); only used when `ndmspc_ws_enabled` |
| `ndmspc_ws_enabled` | auto (`true` for istio) | Deploy the second `/ws` Service + HTTPRoute; only possible on the istio/gateway-api ingress (`false` on kourier) |
| `ndmspc_ws_name` | `ndmspc-ws-service` | Name of the per-user WebSocket Knative Service |
| `ndmspc_ws_route_name` | `ndmspc-ws-route` | Name of the `/ws` HTTPRoute on `knative-gateway` (pins the current ws revision; refreshed on each install/apply) |
| `ndmspc_ws_path` | `/ws` | Path prefix routed to the ws Service (the browser socket is at `/ws/root.websocket`) |
| `ndmspc_ws_container_concurrency` | `1` | ws Service concurrency — `1` = one user's WebSocket per pod (isolation) |
| `ndmspc_ws_min_scale` / `ndmspc_ws_max_scale` / `ndmspc_ws_target` | `0` / `10` / `1` | ws Service autoscaling (pods come up per user connection) |
| `ndmspc_disable_http2` | auto (`true` for kourier) | Add `kourier.knative.dev/disable-http2: "true"` (WebSocket compat). Kourier defaults to h2c which breaks `ws://`; set `false` to disable HTTP/1.1 forcing |
| `ndmspc_command` / `ndmspc_args` | unset | Override container command/args (set BOTH; the image entrypoint expects them together) |

## Usage

```yaml
with_ndmspc: true
# kind/minikube: ndmspc_domain defaults to ndmspc.127.0.0.1.sslip.io
# real cluster (cern): required, e.g. -e ndmspc_domain=ndmspc-dev.cern.ch
```

### Changing the image with `--tags apply`

To update the deployed image (or domain/autoscaling) in place — no reinstall,
no service remove/recreate, Knative rolls a new revision:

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
  autoscaling (both Services + the `/ws` HTTPRoute when split)
- `clean` — remove
- `verify` — check the deployed Knative Services (and `/ws` HTTPRoute) exist
