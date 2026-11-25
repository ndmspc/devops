# ndmspc

Deploys the [ndmspc](https://gitlab.com/ndmspc/ndmspc) server on Knative Serving: a
Knative `Service` plus a `ClusterDomainClaim` and `DomainMapping` for the public
domain.

With `ndmspc_room_router_enabled` it deploys the **room router** instead: an
always-on entry Service that creates one Knative Service per room on demand and
writes one `HTTPRoute` per room, so the gateway routes `?room=<id>` straight to
that room — every room gets its own instance (see *Room router*). It needs the
istio/gateway-api ingress; the playbook requires `with_ingress=istio` (the
default) when `with_ndmspc=true` and fails early otherwise.

## Requirements

- Knative Serving installed (see the `knative` role).
- `kubectl` + a reachable cluster.
- The room router additionally needs the istio/gateway-api ingress (it writes
  `HTTPRoute`s). The default `with_ingress=istio` provides it: with
  `with_ndmspc=true` `with_istio` installs Istio automatically, and the playbook
  fails early if `with_ingress=nginx` is used instead.

## Room router (one Service per room)

`ndmspc_room_router_enabled: true` makes the entry Service a router. It is the
`DomainMapping` target; it creates one Knative Service per room and, for each
room, an `HTTPRoute` matching `?<ndmspc_room_param>=<id>` that points straight at
that room's revision Service. Steady-state traffic goes gateway → room and never
touches the router.

The router serves **rooms only**: it loads no macro, so the room actions are all it
answers — the standalone tools view has nothing to talk to on the entry (a room
serves its own tools). The server's base actions (`health`, `state`) are built in,
not loaded from a macro, so a deployment no longer needs `toolBase.C` in its `-m`
list (`toolNgnt.C` and `toolBrowser.C` are what the rooms load; `ndmspc_tools` adds
more — see the variables table).

Objects the role creates (in `default`):

- `ndmspc-router` — the entry Service (+ the `DomainMapping` ref).
- `ServiceAccount`/`Role`/`RoleBinding` `ndmspc-router` — lets the router pod
  create/refresh `serving.knative.dev` `services` and
  `gateway.networking.k8s.io` `httproutes`, read `configmaps`, read
  `revisions` (for the per-room replica count in `room/list`), and read `pods`
  (a room whose pod the scheduler cannot place is reported as `pending`, waiting
  for resources, with `code=no_capacity` and the scheduler's own message, instead
  of a timeout that names no cause).
- `ClusterRole`/`ClusterRoleBinding` `ndmspc-router` — read-only, cluster-wide:
  `nodes` (`get`, `list`) and `pods` (`list`). `room/capacity` reports what the
  cluster has (the nodes' allocatable) against what everything already reserves
  (the requests of every pod), which is the arithmetic the scheduler does and the
  number that decides whether another room can start. Without it the router says
  `complete=false` rather than a figure it cannot stand behind; the rooms panel
  then names the missing grant. Nothing else leaves the namespace, and no verb
  it grants is a write.
- `ndmspc-room-skeleton` ConfigMap — the room skeleton (`room-skeleton.json`)
  the router clones, so the role owns the room shape (image, env, autoscaling,
  securityContext).

The router deliberately lives **outside the room prefix**: rooms are
`<ndmspc_room_prefix><id>`, so a router named `ndmspc-room-<something>` would be a
name a room can ask for (the room id `router` computes exactly `ndmspc-room-router`),
and the router would then find its own Service, rewrite it into that room and
eventually delete it. Keep `ndmspc_room_router_name` and
`ndmspc_room_router_service_account` from starting with `ndmspc_room_prefix`.

The router container receives `NDMSPC_ROOMS=true` (rooms are opt-in in the
server: it makes `ndmspc-server` register the room router, `Ndmspc::NRoomRouter`,
and register no macro at all - the image CMD's `-m` list is ignored),
`NDMSPC_ROOM_NAMESPACE`, `NDMSPC_ROOM_PREFIX`, `NDMSPC_ROOM_PARAM`,
`NDMSPC_ROOM_SKELETON`, `NDMSPC_ROOM_IDLE_TTL`, `NDMSPC_ROOM_WATCH_INTERVAL` and
`NDMSPC_ROOM_URL_BASE`.

Each room is given `NDMSPC_ROOM`, `NDMSPC_ROOM_STATE_URL`, `NDMSPC_ROOM_ACCESS`, and the two values
above that name the deployment from a client — `NDMSPC_ROOM_URL_BASE` and `NDMSPC_ROOM_PARAM` — so a
macro it writes can name a stored file as `<base>/api/file?<param>=<id>&token=<ro>&name=<file>` and
be run from a laptop (see the ndmspc server's `NHttpServer::FileUrl`).

A rooms view does not have to poll: it opens the router's websocket
(`/ws/root.websocket?rooms=1`) and says what it is showing with `ndmspc/room/watch`
(`topics`: `rooms`, and `room/<id>` for one room's session); the router then pushes those topics to it
whenever they change (`NDMSPC_ROOM_WATCH_INTERVAL`; `0` serves no pushes, and is the default - a
deployment opts in). Each watcher is answered as the caller it registered as, so it sees its own
rooms; the HTTP actions are unchanged.

### Room router contract (app side)

Implemented in the ndmspc repo as `Ndmspc::NRoomRouter` (`http/room/NRoomRouter.cxx`). It registers
`/api/room/open`, `/api/room/status`, `/api/room/list`, `/api/room/upgrade` and `/api/room/close`.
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
   default 45s). If the scheduler refuses the pod (`PodScheduled=False,
   Unschedulable`), the wait ends as **`pending`**: the Service is kept, no route is
   pinned, and the next `room/list`/`room/status` finishes the room once the pod is
   placed. A verdict seen only once is still honoured at the timeout, so a slow start
   is never a deletion.
4. Build the room HTTPRoute — `?<param>=<id>` (Exact) → the ready revision with
   the `Knative-Serving-Namespace`/`-Revision` headers — and create/merge-patch
   it. The pinned revision is refreshed on every `open` (and once the cluster places
   a pending room's pod).
5. Return `{"result":"success","payload":{room,name,revision,url,access,ttl}}`. The
   `url` carries the room's **read-write** access token (`?<param>=<id>&token=<rw>`), and
   `access` reports both tokens (`{"rw":...,"ro":...}`); the client then navigates/connects to
   `url` (`<NDMSPC_ROOM_URL_BASE>/?<param>=<id>&token=<rw>`);
   later requests that carry `?<param>=<id>` are routed by the gateway straight
   to the room, so HTTP and WebSocket co-locate. A room the cluster could not place
   answers `state=pending`, `code=no_capacity` and the scheduler's message; an idle
   room that could not be started answers `state=ready` with `wakeable=false`,
   `code=no_capacity` and `wakeError` (see below).

A 3xx redirect is **not** used: the ROOT `THttpServer` cannot set a redirect
status, hence the JSON URL hand-off. Rooms nothing has wanted for
`NDMSPC_ROOM_IDLE_TTL` are deleted (route, then Service) by a sweep run on
`room/list`, `room/status` and `room/open`.

A room counts as wanted when it was asked about **or** when its pod is running:
traffic into a room goes gateway → room and never reaches the router, so a pod
that is still up — anything using the room keeps it up, a WebSocket included — is
the router's only evidence that somebody is in it. Such a room is never swept, and
every read that finds it running moves its idle clock forward (so its countdown
never runs out while it is in use); the clock only starts once the pod has gone.

Rooms carry the `ndmspc.io/room` label; `clean` deletes them by label (they are
not part of any manifest).

### Room image and upgrades

A room is created on the skeleton image and **keeps it**: the tag is pinned per room (the Service
annotation `ndmspc.io/room-image`, reported as `image`/`imageTag` by `room/list` and `room/status`),
so re-opening a room never moves it and a new `ndmspc_version` does not roll existing rooms — it only
changes what the *next* new room is created on. `room/list` reports `imageTags` (exactly the tags
`ndmspc_room_image_tags` names, plus the deployment's current tag — the router adds nothing from its
own Knative revisions) and `currentTag`, which the room view offers in its **Update** dialog.

`/api/room/upgrade` (POST) rolls **one** room onto a chosen tag — a newer one to upgrade, an older one
to revert:

```json
{"room": "abcd123", "tag": "v1.4.0", "force": false, "wait": false}
```

The roll runs in the background (`wait` defaults to true, as `room/open`); a room somebody is in is
refused with `code: in_use` unless `force: true` is passed. Set `ndmspc_room_auto_update: true` to
restore the older behaviour where the router converges every idle room onto the skeleton image on
start (`NDMSPC_ROOM_AUTO_UPDATE`); off (the default) a room moves only when upgraded explicitly.

Besides a tag, `room/upgrade` accepts a full `image` the room has run — a rollback. `room/status`
reports the images a room has actually run as `versions` (its Knative revisions, newest first, each with
`image`/`imageTag`/`created`); the rooms view's Update dialog lists those beside the deployment tags, so
a room can be rolled back to a version whose tag the deployment no longer offers. Revisions age out
under Knative's `config-gc`.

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
# {"payload":{"access":{"ro":"<hex>","rw":"<hex>"},"name":"ndmspc-room-abcd123","param":"room",
#             "revision":"ndmspc-room-abcd123-00001","room":"abcd123","ttl":3600,
#             "url":"http://ndmspc.127.0.0.1.sslip.io:8009/?room=abcd123&token=<rw>"},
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

# Export every room and its session as one document (no side effects: an idle
# room is not woken).
curl -s "$BASE/api/room/backup" > rooms.json
# Ensure every room in that document and replay its session. Additive: rooms not
# named in it are untouched, and a room that already has a file open is left alone.
curl -s -X POST -H 'Content-Type: application/json' \
     --data-binary @rooms.json "$BASE/api/room/restore"
# {"payload":{"failed":[],"restored":[{"name":"ndmspc-room-abcd123","room":"abcd123",
#             "revision":"ndmspc-room-abcd123-00001","session":"restored"}]},
#  "result":"success"}
```

After `room/open`, send clients to the returned `url`; anything carrying
`?room=<id>` is routed by the gateway straight to that room (HTTP and WebSocket
alike), so a room's users share one instance. Rooms nothing has wanted for
`ndmspc_room_idle_ttl` (default `24h`) are deleted automatically — including
rooms left over from before a router restart (it adopts them by label). A room
somebody is in is not idle, so it is kept for as long as it is used: see
[the sweep](#room-router-one-service-per-room).

A room the cluster has **no room for** is a state, not a failure: `room/open`
answers `state=pending` with `code=no_capacity` and the scheduler's own message
(`... 1 Insufficient cpu ...`), and `room/list`/`room/status` keep reporting it
that way. The room's Service is kept — it is what the cluster still has to place a
pod for — so the room comes up by itself once there is room for it, and the next
`room/list` or `room/status` pins its route and reports it ready. Nothing has to
be opened again, and nobody has to be told twice: the room is simply waiting.

That wait is bounded, and it is backpressure rather than an unbounded queue:

- `ndmspc_room_ready_timeout` (`NDMSPC_ROOM_READY_TIMEOUT`) is how long a blocking
  `room/open` waits. A scheduler verdict seen once inside that window still leaves the room
  `pending` — it is never deleted on that timeout.
- `ndmspc_room_max_preparing` (`NDMSPC_ROOM_MAX_PREPARING`) counts rooms being created
  **and** rooms waiting for resources, so a full cluster cannot accumulate room
  Services without bound. A create beyond it is refused with `code=no_capacity`.
- `ndmspc_room_pending_ttl` (`NDMSPC_ROOM_PENDING_TTL`, default 30m) turns a wait nobody
  could satisfy into `failed`, with the reason. The Service is kept, so opening the room
  again retries it; the idle TTL later removes it if nobody does. `0` waits for ever.

An **idle** room (Ready, no pod) is probed for somewhere to start:
`ndmspc_room_wake_probe` (`NDMSPC_ROOM_WAKE_PROBE`, on by default) makes
`room/list`/`room/status`/`room/open` report `wakeable=false` with `wakeError`
when the cluster could not start it — the scheduler's message for a pod an
attempted wake left Pending, or "no node has room for a '<profile>' room right
now". That is an advisory: the room stays `ready` (a view reads it as `idle`),
and `state=pending`/`code=no_capacity` appear only once a start is requested and
its pod is refused. A view uses the advisory to warn, keeps Enter available, and
its timeout dialog explains a socket that never opens. It reuses the capacity
arithmetic (cached for `ndmspc_room_capacity_ttl`), so `room/capacity` is what
needs the ClusterRole.

A creation that genuinely *fails* (a bad image, a container that keeps dying, a
timeout with no scheduler verdict at all) is the other thing: it leaves nothing
behind — the router deletes the half-created Service and HTTPRoute, so the next
`room/open` creates the room from scratch, and the reason is reported until then.

A WebSocket client connects to the room's own pod through the same query
parameter (`http`→`ws`, `https`→`wss`):

```bash
# rooms are served by their own pod, so the router refuses a socket that names no room:
# open the room first (room/open), then connect
ws://ndmspc.127.0.0.1.sslip.io:8009/ws/root.websocket?room=abcd123   # = ndmspc_external_url
```

On a deployment without the room router the endpoint is the same path without
the room parameter: `ws://ndmspc.127.0.0.1.sslip.io:8009/ws/root.websocket`.

The same actions are exposed as MCP tools — `room_open`, `room_list`, `room_status`,
`room_close`, `room_backup`, `room_restore` — when the server is driven through
`ndmspc-mcp` or `POST /api/mcp`.

### Room backup and restore

`room/backup` exports the router's state — every room it tracks, and each room's session
(which file was open, its navigator and its drill-down) — as one JSON document;
`room/restore` takes such a document, ensures every room in it from the **current**
skeleton and replays its session.

The role wraps both ends, so a deployment can keep its room set in version control:

```bash
# What the deployment is running now. Writes ndmspc_room_backup_path
# (~/.ndmspc/env/<cluster>/ndmspc-rooms.json) and prints how many rooms it wrote.
ansible-playbook playbooks/local.yml --tags backup -e with_ndmspc=true

# Commit that file as roles/ndmspc/files/ndmspc-rooms.json and it becomes this
# deployment's restore point. To bring the rooms back (creating any that are gone):
ansible-playbook playbooks/local.yml --tags restore -e with_ndmspc=true \
    -e ndmspc_rooms_restore_enabled=true
```

- **Additive and convergent**: rooms not named in the document are untouched, nothing is
  deleted, and a room that already has a file open is left alone (reported as
  `"session": "live"`). Re-running a restore is safe.
- **Slow by nature**: every room is created and waits for its revision to be ready, so
  restoring many rooms takes minutes (`ndmspc_rooms_restore_timeout`).
- **No data**: the document carries the session, not ROOT files. A snapshot naming a file
  that is no longer in the room image fails that room and comes back in `failed[]`.
- **Per-room failures do not abort the restore**: the router reports them, the task prints
  the restored rooms, and it fails at the end if anything did not come back — re-running
  fixes the rest.
- A document exported from a differently configured router (a different
  `ndmspc_room_param` / `ndmspc_room_prefix`) is refused rather than acted on, so it cannot
  create wrongly named rooms here.
- A restore is never implicit: it needs `ndmspc_rooms_restore_enabled=true` (and `--tags
  backup` never restores). With the flag set it also runs as part of `--tags install` / `init`
  / `apply` and a full run, so a deployment can come up with its rooms — point
  `ndmspc_rooms_restore_file` at the document and install as usual:

  ```bash
  ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind -e with_ndmspc=true \
      -e ndmspc_room_router_enabled=true -e ndmspc_rooms_restore_enabled=true
  # or from a file anywhere:
  ansible-playbook playbooks/local.yml --tags install ... \
      -e ndmspc_rooms_restore_enabled=true -e ndmspc_rooms_restore_file=/path/to/rooms.json
  ```

  It only creates, so a re-install is safe; the one thing to watch is an image change — a
  room whose snapshot names a file the new image no longer ships fails that room and fails
  the run rather than half-restoring it.

  Both settings are exported to the run's configuration snapshot
  (`configs/history/config-<date>-<time>.yaml`), so
  `--tags apply -e @configs/history/config-….yaml` replays the rooms too.
  Without the flag the snapshot carries neither key and an install is unchanged.
- The tag names are shared with the `velero` role, whose restore tasks (which install
  velero first) also carry `restore`. That only affects a run with `-e with_velero=true`:
  there, `--tags restore` would do both. On a deployment without velero the tag touches
  rooms only.

## Usage statistics

The router (in room-router mode) records what happened to rooms and who was in them, and serves
the aggregates. Nothing is recorded unless the router is the entry Service
(`ndmspc_room_router_enabled=true`), and `ndmspc_room_stats_enabled=false` turns it off entirely.

- **Storage.** Append-only CSV, one file per day per family, under `ndmspc_room_stats_dir` (default
  `/var/lib/ndmspc/stats`):
  - `rooms-YYYY-MM-DD.csv` — `open`, `upgrade`, `close`, `expire`, `fail`, with the owner, profile,
    image tag and server version;
  - `users-YYYY-MM-DD.csv` — `connect`/`disconnect` in a room, `ui_seen` (a user used the rooms
    view), and the UI presence transitions (`ui_online`, `ui_hidden`, `ui_visible`, `ui_offline`),
    with the client and its version.

  The directory is a PVC (`ndmspc_room_stats_pvc`, `ndmspc_room_stats_size`, default 1Gi) mounted at
  the same path, so the history survives a router restart, an eviction and a rollout. A cluster with
  a default StorageClass needs nothing more. One without — CERN, for example — names the class:

  ```yaml
  ndmspc_room_stats_pvc_enabled: "true"
  ndmspc_room_stats_storage_class: "cinder-standard-delete"
  ndmspc_room_stats_size: "1Gi"
  ```

  Block storage at CERN is the Cinder CSI driver, `cinder.csi.openstack.org` (that is the
  *provisioner*), which ships the classes `cinder-<volume type>` (reclaim `Retain`) and
  `cinder-<volume type>-delete` (reclaim `Delete`); pick the volume type your OpenStack project has
  quota in — `kubectl get storageclass` lists them. The role checks the class before applying
  anything and fails with that list when the name is wrong, instead of leaving the claim `Pending`.
  With `volumeBindingMode: WaitForFirstConsumer` the claim stays `Pending` until the router pod is
  scheduled, which is expected. Prefer the `-delete` class: deleting the claim then releases the
  Cinder volume, while a `Retain` one leaves a `Released` PV to clean up by hand.

  The claim is `ReadWriteOnce` and the router runs one replica, so there is a single writer — never
  scale the router out. A block volume also attaches to one node at a time, so during a rollout the
  new revision can find it still attached to the node running the pod it replaces: Knative keeps that
  revision serving until the new one is Ready, and the new one cannot attach the volume — the two wait
  on each other. The readiness wait watches for exactly that state (the volume attached to a node the
  newest revision's pod is not on, read from the live attachment rather than from events, which
  outlive the pods they describe) and hands the volume over by deleting the revisions whose pods hold
  it, then polls again (see `tasks/wait_ready.yml`). It does so within Knative's
  `progress-deadline` (600s): once Knative has given up, the revision is `RevisionFailed` for good and
  freeing the volume cannot revive it, so the wait stops and reports that instead of taking the
  serving revision down for nothing. Handing the volume over costs a second or two of router
  downtime — one `ReadWriteOnce` volume cannot be served by two revisions on two nodes. The size can
  be raised in place later (`allowVolumeExpansion`), never lowered.

  The claim is rendered into its own manifest (`ndmspc-stats-pvc.yaml` in the cluster dir), so
  `--tags clean` leaves it — and the history — alone; drop it deliberately with
  `kubectl delete pvc ndmspc-router-stats -n default`. Files older than `ndmspc_room_stats_retention_days`
  (default 90) are pruned by whole days. A cluster with no durable storage at all sets
  `ndmspc_room_stats_pvc_enabled=false`: the router then mounts an `emptyDir`, so usage works only
  for that pod's lifetime. Knative disables PVCs and pod `securityContext` by default, so the role
  enables `kubernetes.podspec-persistent-volume-claim`,
  `kubernetes.podspec-persistent-volume-write` and `kubernetes.podspec-securitycontext` in its
  `config-features` ConfigMap when stats are on.
- **Endpoints.** `GET /api/ndmspc/stats/summary?range=24h|7d|30d|all` answers the aggregate numbers
  (distinct users for the day/week/month, rooms opened/active, average time spent, idle in a room
  and in the UI, version distributions and a per-hour/per-day series). `GET /api/ndmspc/stats/users`
  and `GET /api/ndmspc/stats/export?type=rooms|users` return per-user rows and the raw CSV;
  reading everyone's rows or the export is restricted to `ndmspc_room_admins`, while any caller may
  ask for its own row with `scope=me` (and an admin may name one person with `user=<name>`).
  `POST /api/ndmspc/stats/presence` is what the UI tab reports itself with.
- **Public totals.** `ndmspc_room_stats_public` (default `true`) lets the sign-in page read the
  **aggregate summary** without a token — the usage strip above the card. It carries counts,
  durations and versions, never a user name; set it to `false` to require authentication even for
  that. Reading everyone's per-user breakdown and the export always needs an admin.
- **One writer.** The router runs one replica (`ndmspc_room_router_min_scale`/`_max_scale` = 1) and
  appends under a single lock; scaling the router out would interleave writers on the same volume.
- **idle** means: in a room, time the room existed with nobody connected; in the UI, time a tab was
  hidden inside a session.

The stats pane is in the rooms view (the toolbar's **Usage** button), as the **Statistics** service
tab (list it in `VITE_NDMSPC_SERVICES`, e.g. `rooms,room,stats`), and as the strip on the sign-in
page.

## Slurm jobs (with_slurm)

The ndmspc image does **not** load the Slurm macro by default. Running the play with
`-e with_slurm=true` makes the ndmspc role add `toolSlurm.C` to the server's `-m` list —
for every **room** and for a non-router entry server. The role names the whole list itself
(`ndmspc_macros`: the standard tools, `toolSlurm.C` when enabled, then `ndmspc_tools`) as
`/bin/bash -c "ndmspc-server -m … --html …"`, so it does not depend on what the image's own
CMD names. With the room router enabled the entry Service is the router, which loads no
macro (a non-router entry server would need the same Slurm REST credentials as a room; use
rooms instead). An explicit `ndmspc_command`/`ndmspc_args` wins, and the role adds nothing.

The macro submits over **REST** to slurmrestd (`slurm-restapi`, port `6820`, in the `slurm`
namespace), identifying the request with the `X-SLURM-USER-NAME` / `X-SLURM-USER-TOKEN`
headers. The role mints a JWT for the SlurmUser account (`ndmspc_slurm_rest_user`, `slurm`)
on the controller and publishes it as the Secret `ndmspc-slurm-token`, which the room
skeleton mounts at `/var/run/slurm/token`; the image gets these variables:

| Env var | Value |
| --- | --- |
| `NDMSPC_SLURM_REST_URL` | `http://slurm-restapi.slurm:6820` |
| `NDMSPC_SLURM_REST_USER` | `slurm` (→ `X-SLURM-USER-NAME`) |
| `NDMSPC_SLURM_REST_TOKEN_FILE` | `/var/run/slurm/token` (→ `X-SLURM-USER-TOKEN`) |
| `NDMSPC_SLURM_REST_VERSION` | unset, only set with `ndmspc_slurm_rest_version` (the macro negotiates the data_parser version against slurmrestd otherwise) |

The submit action takes `partition`, `time`, `array` and `jobName` options; raw sbatch
flags (`extra`) have no REST equivalent and are rejected. `NDMSPC_SLURM_RUN` (the job
wrapper, default `/usr/bin/ndmspc-run`) still applies: the job runs that wrapper with the
submitted `command`.

`tasks/slurm_token.yml` mints the token on every `install`/`apply` run and fails early
when `slurm-restapi` or the controller pod is missing, rather than deploying rooms whose
Slurm calls all fail. The token is SlurmUser-equivalent — it is mounted as a file rather
than exported as a variable, and anything that can read it can submit as `slurm` (so
`default`, where the rooms run, is the trust boundary). `ndmspc_slurm_token_lifespan`
defaults to `0`, i.e. a token that never expires — `0` is passed to `scontrol token`
as the `infinite` keyword, which Slurm requires (it rejects `lifespan=0`); with a
bounded lifespan a room's token lapses, so re-run `--tags apply` before it does.

The submission **is** the SlurmUser account, so slurmctld resolves it from its own NSS (the
`slurm` account exists in every image) and slurmd runs the resulting job as **uid 401** —
whatever uid the room itself runs as. The room therefore stays on the image's `user` (uid
1000, **gid 401** so files a job writes as 401 stay readable) and needs no `/etc/slurm`, no
cluster key, no Slurm client and no sackd socket. The trade-offs: every job is accounted as
`slurm` (no per-room attribution), and the identity is not the room's.

Deploy the rooms on an image whose `toolSlurm.C` speaks REST **before** this shape reaches
the cluster (`ndmspc_version` / `ndmspc_image`): the base image no longer ships a Slurm
client, so a room on an older image would lose both the CLI path and `/etc/slurm`.

A job's log is written on the compute node it ran on, so a room has no view of it: an
earlier epilog-based log push (a `slurm/log` push endpoint plus a `slurm/output` read
action) was removed and will be redone later.

The **router** loads no Slurm macro, so it gets neither the token nor the REST variables.

```bash
# A room created with access tokens serves nothing without one, so every call into it carries
# the read-write token from room/open's `access.rw` (here in `$TOKEN`). `?token=` is the method
# this server always accepts; a script may send `X-NDMSPC-Room-Token: <rw>` instead.
TOKEN=<rw from room/open's payload.access.rw>

# Submit: runs ndmspc-run <command> unless you pass "script" instead.
curl -s -XPOST "$URL/api/slurm/submit?$PARAM&token=$TOKEN" -H 'Content-Type: application/json' \
  -d '{"command":"root -b -q myMacro.C","options":{"partition":"all","jobName":"fit"}}'
# {"command":"sbatch --parsable --partition=all --job-name=fit /usr/bin/ndmspc-run '...'",
#  "jobId":"42","output":"42\n","result":"success"}

curl -s "$URL/api/slurm/jobs?$PARAM&token=$TOKEN"    # squeue --json   -> jobList
# job detail/cancel take the id in the BODY (the query only carries the room):
curl -s -XPOST -H 'Content-Type: application/json' -d '{"id":"42"}' "$URL/api/slurm/job?$PARAM&token=$TOKEN"
curl -s -XDELETE -H 'Content-Type: application/json' -d '{"id":"42"}' "$URL/api/slurm/job?$PARAM&token=$TOKEN"
curl -s "$URL/api/slurm/nodes?$PARAM&token=$TOKEN"   # sinfo --json    -> nodes/partitions
```

`NDMSPC_SLURM_{SBATCH,SQUEUE,SCONTROL,SACCT,SCANCEL,SINFO}` override the binaries and
`NDMSPC_SLURM_RUN` (default `/usr/bin/ndmspc-run`) the submitted command;
`NDMSPC_SLURM_DEFAULT_PARTITION` (default `all`) is used when a request names no partition.

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `ndmspc_image` | `registry.gitlab.com/ndmspc/ndmspc/base:next` (or `:<ndmspc_version>` when that is set) | Container image (its built-in entrypoint runs the server). Setting `ndmspc_version` pins it and the Slurm worker image together (the CI publishes base and slurmd from the same tag) |
| `ndmspc_log_level` | `DEBUG` | `NDMSPC_LOG_LEVEL` env |
| `ndmspc_vite_env` | `{}` | `VITE_*` settings this deployment gives the page **at runtime**, as name → value (e.g. `VITE_NDMSPC_SERVICES: "rooms,room,tools"`). Rendered into the entry Service and every room; the server hands them to the page — see "Runtime settings for the page" |
| `ndmspc_browser_max_curves` | `10` | `NDMSPC_BROWSER_MAX_CURVES`: how many curves a `THnSparse` projection canvas keeps; the browser macro drops the oldest past it |
| `ndmspc_file_url` | `true` | `NDMSPC_FILE_URL`: whether a stored file may be named by URL — served on `GET /api/file` (token-gated, with HTTP ranges) and written that way into an exported macro and the dialog previews, so the macro runs from a laptop. `false` leaves every name a path and refuses the endpoint; the local `currentdir/` shortcut is removed either way |
| `ndmspc_room_timeout_seconds` | `3600` | `timeoutSeconds` on the entry Service and in the room skeleton: how long the platform may keep one request open. A room's WebSocket is one request, so Knative's 300s default disconnects a session every five minutes; the ceiling is `knative_max_revision_timeout_seconds` |
| `ndmspc_memory_warning` / `_critical` | `75` / `90` | `VITE_NDMSPC_MEMORY_WARNING` / `_CRITICAL`: the room's RSS against its pod limit (a percentage) at which the info panel's Memory line turns amber / red. Page settings, injected like `ndmspc_vite_env` |
| `ndmspc_oidc_issuer` | empty | OIDC issuer the **server** verifies bearer tokens against (`NDMSPC_OIDC_ISSUER`), on the entry and in every room. Empty disables authentication — see "Sign-in (OIDC)" |
| `ndmspc_oidc_audience` | `ndmspc` | Required `aud` claim (`NDMSPC_OIDC_AUDIENCE`). It must be the value the provider really puts in `aud`: CERN SSO stamps the Client ID of the client that obtained the token, a provider whose mapper you configure yourself uses the mapper's value |
| `ndmspc_oidc_ca_file` / `ndmspc_oidc_ca_path` | empty | CA bundle / hashed-CA directory when the issuer's certificate is not in the system trust store |
| `ndmspc_oidc_allow_insecure_http` | `false` | Allow an `http://` issuer — local development only |
| `ndmspc_allowed_users` | empty | The **owner** list (`NDMSPC_ALLOWED_USERS`), on the entry/router and in every room: a comma-separated list of user names, emails or subjects, each matched case-insensitively against whichever the authenticated caller is known by. Everyone on it has full access; empty (the default) makes everyone an owner |
| `ndmspc_access_denied_message` | `Request access via email (martin.vala@cern.ch)` | `NDMSPC_ACCESS_DENIED_MESSAGE`: what a user refused by the list is shown — used only in `deny` mode |
| `ndmspc_allowed_users_mode` | `guest` | `NDMSPC_ALLOWED_USERS_MODE`: what an authenticated user **not** on the list gets — `guest` (default) admits them **read-only**; `deny` refuses them outright |
| `ndmspc_domain` | `ndmspc.127.0.0.1.sslip.io` (kind/minikube), **required** on real clusters | Public domain (DomainMapping). On a real cluster (cern) you MUST pass it: `-e ndmspc_domain=...` |
| `ndmspc_external_url` | computed | External URL printed after deploy/verify — adds the kind host port for kind/minikube, `https://` domain for cern |
| `ndmspc_external_port` | `8009` | Host port appended to the URL on kind/minikube (host 8009 → node 31080) |
| `ndmspc_min_scale` | `1` | Service autoscaling min-scale — `1` = always running (serves the webpage / is the room entry point) |
| `ndmspc_max_scale` | `10` | Service autoscaling max-scale |
| `ndmspc_target` | `1` | Autoscaler concurrency target per pod |
| `ndmspc_container_concurrency` | `100` | `containerConcurrency` — hard in-flight ceiling per entry pod |
| `ndmspc_web_container_concurrency` | `100` | Value used for `ndmspc_container_concurrency` |
| `ndmspc_tools` | `[]` | Extra macros every server loads — the entry (when it serves macros) and every room — on top of the standard tools (`toolNgnt.C`, `toolBrowser.C`, and `toolSlurm.C` with `with_slurm`). Each entry is used verbatim, as the server's `-m` takes it, and a **bare name** (no directory) is resolved against the entry before it — the image's macro directory, since the standard tools come first: `-e ndmspc_tools='["toolSchema.C"]'` adds it from `/usr/share/ndmspc/macros/tools`, while `-e ndmspc_tools='["/opt/ndmspc/tools/toolX.C","https://example.org/toolY.C"]'` names paths elsewhere and a remote URL. Naming anything here takes effect on the next apply (the role names the whole list on the command line, rather than relying on the image's own CMD); `ndmspc_command`/`ndmspc_args` still replace the whole command and win |
| `ndmspc_room_max_connections` | `100` | Concurrency ceiling written into the room skeleton (`containerConcurrency` + autoscaler `target`): one room is one pod, so it must hold all of the room's members |
| `ndmspc_room_profiles` | `small` (250m·256Mi → 1·1Gi), `medium` (500m·512Mi → 2·2Gi), `large` (1·1Gi → 4·4Gi) | The **pod profiles** a room can be created with, written into the room skeleton as its `profiles` (`cpu_request`/`cpu_limit`/`memory_request`/`memory_limit` each). The router welds the chosen profile's resources onto the room's container, so requests are what the scheduler reserves per room: a room the cluster has no room for is reported as `pending` (waiting for resources) with `code=no_capacity` and its message, and `room/list` reports both, which is what the rooms table shows. Names are free; a deployment with no profiles gets rooms with no resources of their own |
| `ndmspc_room_profile_default` | `small` | Which profile a room gets when `room/open` names none. Must name one of `ndmspc_room_profiles` — a skeleton that offers profiles without a default is refused (the router says so) |
| `ndmspc_room_router_enabled` | `false` | Room router mode: the entry Service is the router; it creates per-room Services + HTTPRoutes |
| `ndmspc_room_router_name` | `ndmspc-router` | Router (entry) Service name; becomes the `DomainMapping` target. Must NOT start with `ndmspc_room_prefix` — a router inside the room namespace is a name a room can ask for |
| `ndmspc_room_router_args` | unset (image CMD) | Optional command/args override for the router container. Rooms are enabled by `NDMSPC_ROOMS=true` (set by the role), not by a macro list here; if you do override, set BOTH or the container dies (`exec -m failed` — the image entrypoint is its container init, which execs the first arg) |
| `ndmspc_room_router_service_account` | `ndmspc-router` | ServiceAccount/Role/RoleBinding the router pod runs as, and the ClusterRole/ClusterRoleBinding it reads the cluster's capacity with |
| `ndmspc_room_router_min_scale` / `_max_scale` | `1` / `1` | Router Service autoscaling (single always-on entry) |
| `ndmspc_room_skeleton_name` | `ndmspc-room-skeleton` | ConfigMap holding the room skeleton (`room-skeleton.json`: the room Service spec, route parentRef and hostname) |
| `ndmspc_room_prefix` | `ndmspc-room-` | Room resource name prefix |
| `ndmspc_room_param` | `room` | Query parameter that identifies a room |
| `ndmspc_room_idle_ttl` | `24h` | How long a room may go unused — nothing asks the router about it and its pod is not running — before the router deletes it (route, then Service). A room somebody is in is never swept. Counted from when the room's pod stops reporting (Knative's scaling to zero — see the `knative` role) and kept on the room's own Service, so a router that is rolled resumes each room's remaining time instead of handing every room a fresh TTL |
| `ndmspc_room_watch_interval` | `0s` | How often the router pushes the rooms list to a watcher (a view that watches it over the websocket). Off by default, so a deployment opts in: a tick reads the cluster once per distinct caller and each watcher holds a connection thread, so set it (e.g. `5s`) to serve pushes |
| `ndmspc_room_image_tags` | `[<ndmspc_version or next>]` | Image tags a room may be rolled onto (`room/upgrade`, the room view's Update dialog), rendered into the skeleton as `imageTags`. The list is exhaustive: the deployment's current tag is offered first and the router adds nothing from Knative revisions, so list older tags explicitly to make them revert targets. A room is created on the skeleton image and keeps it until upgraded — a new tag alone does not move existing rooms |
| `ndmspc_room_auto_update` | `false` | Roll every idle room onto the skeleton image when the router starts (`NDMSPC_ROOM_AUTO_UPDATE`). Off: rooms move only via `room/upgrade`. `true` restores the older converge-on-restart behaviour. A room in use is left alone either way |
| `ndmspc_room_router_ws` | `true` | Serve the WebSocket endpoint on the router. With `false` the router serves no websocket at all (`NDMSPC_WS=false`); room clients are unaffected, since a connection naming a room is routed to that room's own pod |
| `ndmspc_room_stats_enabled` | `true` | Record room and UI usage as CSV events on the router's stats volume and serve `/api/ndmspc/stats/*` — see "Usage statistics" |
| `ndmspc_room_stats_dir` | `/var/lib/ndmspc/stats` | `NDMSPC_STATS_DIR`: where the daily CSV files live (the PVC's mount path) |
| `ndmspc_room_stats_retention_days` | `90` | `NDMSPC_STATS_RETENTION`: how many days of CSV files are kept |
| `ndmspc_room_stats_public` | `true` | `NDMSPC_STATS_PUBLIC`: let the sign-in page read the aggregate summary without a token. Per-user detail and CSV export always need `ndmspc_room_admins` |
| `ndmspc_room_stats_pvc_enabled` | `true` | Put the history on a PVC instead of an `emptyDir`. Set `false` only on a cluster with no durable storage at all (usage then lasts as long as the router pod) |
| `ndmspc_room_stats_pvc` / `_size` / `_storage_class` | `ndmspc-router-stats` / `1Gi` / `""` | The PVC the history lives on, its size (expandable in place) and its StorageClass — only set when named, which a cluster without a default one (CERN: a `cinder-<volume type>-delete` class) needs. Checked before applying; the claim is left alone by `--tags clean` |
| `ndmspc_room_backup_path` | `~/.ndmspc/env/<cluster>/ndmspc-rooms.json` | Where `--tags backup` writes the exported rooms and their sessions |
| `ndmspc_rooms_restore_enabled` | `false` | Run a restore: `--tags restore`, and `install`/`apply` or a full run once set (a restore creates rooms, so it is never implicit) |
| `ndmspc_rooms_restore_file` | empty (the committed `files/ndmspc-rooms.json`) | Document a restore replays; commit the backup under that name, or point it at any exported file |
| `ndmspc_rooms_restore_timeout` | `600` | Seconds the restore request may take (≈45s per room) |
| `ndmspc_disable_http2` | auto (`true` for kourier) | Add `kourier.knative.dev/disable-http2: "true"` (WebSocket compat). Kourier defaults to h2c which breaks `ws://`; set `false` to disable HTTP/1.1 forcing |
| `ndmspc_command` / `ndmspc_args` | unset | Override container command/args (set BOTH; the image entrypoint expects them together) |
| `ndmspc_http_slurm` | `false` (tracks `with_slurm`) | Load the Slurm macro `toolSlurm.C` in the rooms; set by `-e with_slurm=true` (see "Slurm jobs") |
| `ndmspc_slurm_namespace` | `slurm` | Namespace the `slurm` role installed the Slinky chart into (source of the REST service and of the controller pod that mints the token) |
| `ndmspc_slurm_rest_service` / `ndmspc_slurm_rest_port` | `slurm-restapi` / `6820` | slurmrestd Service the rooms submit to; confirm with `kubectl -n <namespace> get svc` and override if the chart names it differently |
| `ndmspc_slurm_rest_url` | `http://<rest_service>.<namespace>:<port>` | `NDMSPC_SLURM_REST_URL` in the rooms |
| `ndmspc_slurm_rest_version` | empty | Data_parser version to pin (`v0.0.45`), exported as `NDMSPC_SLURM_REST_VERSION`; empty makes the macro negotiate it (slurmrestd has no "latest" alias) |
| `ndmspc_slurm_rest_user` | `slurm` | Account the rooms submit as (`SlurmUser`); the jobs run as its uid, 401 — `NDMSPC_SLURM_REST_USER` |
| `ndmspc_slurm_controller_pod` | `slurm-controller-0` | Pod where `scontrol token` mints the token |
| `ndmspc_slurm_token_secret` / `ndmspc_slurm_token_key` | `ndmspc-slurm-token` / `token` | Secret the role creates in this namespace; the room mounts it (SlurmUser-equivalent, so treat the namespace as the trust boundary) |
| `ndmspc_slurm_token_mount_path` / `ndmspc_slurm_token_file` | `/var/run/slurm` / `/var/run/slurm/token` | Where the room mounts the token — `NDMSPC_SLURM_REST_TOKEN_FILE` |
| `ndmspc_slurm_token_lifespan` | `0` | Seconds a minted token stays valid; `0` = never expires (sent to Slurm as `lifespan=infinite`). A bounded lifespan needs `--tags apply` before it lapses |
| `ndmspc_room_runas_uid` / `ndmspc_room_runas_gid` | `1000` / `401` | Room container identity — the image's `user`, plus the Slurm group so files a job writes as uid 401 stay readable |
| `ndmspc_macros_dir` / `ndmspc_html_dir` | `/usr/share/ndmspc/macros/tools` / `/usr/share/ndmspc/ndmspc-ui` | Paths used to rebuild the server command when the macro list is extended |

## Usage

```yaml
with_ndmspc: true
# kind/minikube: ndmspc_domain defaults to ndmspc.127.0.0.1.sslip.io
# real cluster (cern): required, e.g. -e ndmspc_domain=ndmspc-dev.cern.ch
```

Room router (one Service per room, istio ingress):

```yaml
ndmspc_room_router_enabled: true
# ndmspc_room_param: room          # clients use ?room=<id>
# ndmspc_room_idle_ttl: 24h        # unused rooms are deleted; a room in use never is
# ndmspc_room_router_ws: false     # no websocket on the entry service (HTTP-only clients)
```

### Runtime settings for the page

A page is built with its `VITE_*` values **inlined**, so an environment variable alone cannot
change them — which is why a deployment could not configure the app before. The ndmspc server
closes that gap: it collects the `VITE_*` variables its own process was started with and writes
them into the page it serves as `window.__NDMSPC_ENV__`, and the app prefers those over the ones
built in. `ndmspc_vite_env` is what puts them on the containers:

```yaml
ndmspc_vite_env:
  VITE_NDMSPC_SERVICES: "rooms,room,tools"       # which views the app offers
  VITE_NDMSPC_ROOM_URL: "{{ ndmspc_external_url }}"
  VITE_NDMSPC_ROOM_ADMINS: "you@example.com"
```

They are rendered into the entry Service **and** into every room (both serve the page), so a room
gets the same settings as the entry. Changing them needs only another apply — no page rebuild.

Two limits are rendered the same way but from their own variables, so a deployment sets them
directly: `VITE_NDMSPC_MEMORY_WARNING` / `_CRITICAL` (`ndmspc_memory_warning` / `ndmspc_memory_critical`)
colour the room info panel's Memory line. The browser's overlay cap is the server's own setting,
`NDMSPC_BROWSER_MAX_CURVES` (`ndmspc_browser_max_curves`), which the browser macro reads.

**Only public values belong here.** A `VITE_*` value is visible to anyone who can load the page
(the server sends it, and the build would have inlined it anyway), so never put a secret in one.
The server emits *only* `VITE_*` names: the rest of its environment (`NDMSPC_SLURM_*`,
`NDMSPC_ROOM_*`, …) never reaches the page. The page that carries them is served `no-store`, so a
cached copy cannot outlive a rollout.

This needs a server that injects them (an ndmspc image carrying the feature). With an older image
the variables are simply ignored and the build-time values stay in effect.

### Sign-in (OIDC): the page and the server

Two independent halves have to agree, or the page signs users in and the server rejects what they
send:

1. **The page's provider** — what the app signs in with. That is a `VITE_*` setting like any
   other, so it goes in `ndmspc_vite_env`:
   ```yaml
   ndmspc_vite_env:
     VITE_CERN_OIDC_ISSUER: "https://auth.cern.ch/auth/realms/cern"
     VITE_CERN_OIDC_CLIENT: "ndmspc-dev-direct-kind"
   ```
2. **The server's verification** — `ndmspc_oidc_issuer` (+ audience), rendered into the entry
   Service and into every room, so both check the same tokens. The audience is the **client id**
   from above: CERN SSO puts the Client ID of the client that obtained the token in `aud` and the
   server validates `aud` (never `azp`), so the two halves are set to the same value:
   ```yaml
   ndmspc_oidc_issuer: "https://auth.cern.ch/auth/realms/cern"
   ndmspc_oidc_audience: "ndmspc-dev-direct-kind"
   ```

**Who may enter.** Once a user is authenticated, an optional list decides their role. Set
`ndmspc_allowed_users` to a comma-separated list of user names, emails or subjects (each matched
case-insensitively against whichever the caller is known by) — everyone on it is an **owner**. Leave it
empty (the default) and everyone who authenticates is an owner. A user **not** on the list is a
**guest** by default: read-only everywhere — they may list rooms and view one through its read-only
link, but every write is refused with `code: read_only`. Set `ndmspc_allowed_users_mode: "deny"` to
refuse a non-listed user outright instead, showing `ndmspc_access_denied_message`. All three are
rendered into the entry and every room, so the two halves agree.

At the provider, the client has to be set up for this deployment:

- a **public** client (client authentication off) with Standard flow + PKCE;
- the deployment's **redirect URI and web origin** registered (`<ndmspc_external_url>/`);
- **no audience mapper** — CERN stamps the client id in `aud` itself, which is exactly what CERN
  recommends an API validate ("validate the audience of bearer tokens: it must match your Client
  ID"). A provider that lets you choose the value instead (the bundled Keycloak realm, via
  `keycloak_dev_init_token_audience`) needs a mapper, and then `ndmspc_oidc_audience` is that
  value rather than the client id;
- the **token endpoint must allow the browser origin** (CORS) for the code exchange; if it does
  not, point `VITE_CERN_OIDC_TOKEN_ENDPOINT` at a backend proxy that holds the secret.

The page itself stays anonymous — only `/api` and the websocket are gated — so the app loads,
signs in, and then sends the token. Two consequences worth knowing:

- **Scripts need a token too.** With OIDC on, `verify.yml` (and the curl examples) can no longer
  reach `/api/room/*` or the room Slurm API anonymously; they would need a bearer token from the
  same issuer. `verify.yml` takes one as `-e ndmspc_verify_bearer_token=<token>` (or
  `-e ndmspc_verify_bearer_token_file=<path>`); given neither it says so and skips the room
  checks instead of failing on the entry's refusal.
- The room's own access token still applies on top: the page link's `?token=` and the OIDC
  bearer are separate gates.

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

The `apply` tag also re-applies the knative gateway TLS/issuer configuration,
keeping the issuer already on the cluster (apply does not change it unless you
pass `-e istio_gateway_cert_issuer=<name>`).

Rooms are **not** moved by a new image by default: each room keeps the tag it was
created on (see "Room image and upgrades"), and moves when the room view's Update
action — or `room/upgrade` — rolls it. Set `-e ndmspc_room_auto_update=true` to
converge every idle room onto the new image on the router's restart instead.

## Tags

- `install` — deploy (remove + install); `init` does not deploy ndmspc (init is the
  platform + gateway + certificate pass — see the knative role)
- `apply` — lightweight in-place manifest re-apply (`apply_manifest.yml`):
  render + apply + wait Ready, picking up changes like image, domain,
  autoscaling and room mode (the router RBAC + skeleton in router mode)
- `clean` — remove (Service, the router RBAC + skeleton, and any router-created
  room Services/HTTPRoutes)
- `verify` — check the deployed Knative Service (and the router resources) exist
- `backup` — export the rooms and their sessions to `ndmspc_room_backup_path`
- `restore` — ensure and replay the rooms in `ndmspc_rooms_restore_file` (additive; alone it
  still needs `ndmspc_rooms_restore_enabled=true`, and it also runs with that flag on
  `install` / `apply` so a deployment can come up with its rooms)
