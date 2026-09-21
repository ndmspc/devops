# devops

Ansible roles and playbooks that stand up ndmspc environments: a local `kind` or
`minikube` cluster (or a real one), Knative Serving on the istio/gateway-api
ingress, cert-manager, and the [ndmspc](https://gitlab.com/ndmspc/ndmspc) server —
optionally as its **room router** (one Knative Service per room).

Everything runs through one playbook, `playbooks/local.yml`, driven by `with_*`
flags:

```bash
ansible-playbook playbooks/local.yml --tags install \
    -e with_cluster=kind -e with_knative=true -e with_ndmspc=true
```

## Prerequisites

```bash
pip install ansible kubernetes                              # ansible + the k8s python client
ansible-galaxy collection install kubernetes.core           # used by the roles
```

The roles fetch the tooling they need themselves (`istioctl`, `kn`, the
Knative/istio manifests, ...) into `~/.ndmspc/env`; `kubectl` and a container
runtime (`podman` or `docker` — see `container_tool`) must be on the `PATH`, and
`-e with_prerequisites=true` installs the CLI tools listed by `prerequisites`
(kubectl, kind, minikube, kn, flux, vault, ...).

## Roles

| Role | What it does |
| --- | --- |
| `prerequisites` | Installs the CLI tools named by the `prerequisites` list |
| `kind_cluster` / `minikube_cluster` | Creates the local cluster, with an optional local container registry (`with_registry`) |
| `cluster` | Cluster-side setup shared by the local profiles (registry, verification) |
| `istio` | istioctl + istiod + the ingress gateway, exposed on a fixed nodePort (kind/minikube) or a LoadBalancer (real clusters) |
| `knative` | Knative Serving (+ optional Eventing), the net-gateway-api gateways, the https/certificate flow, and the image-tag-resolution skip for a local registry |
| `certmanager` | cert-manager and the ACME ClusterIssuers (needed once `with_https`) |
| `ndmspc` | The ndmspc server on Knative — optionally as the **room router** |
| `keycloak`, `vault`, `velero`, `fluxcd`, `tekton`, `olm` | Optional extras, each behind its own `with_*` flag |
| `slurm` | Slurm on Kubernetes via the [Slinky operator](https://slinky.schedmd.com/slurm-operator/) — operator + CRDs + a Slurm cluster, optionally login/accounting/metrics (`with_slurm`) |
| `config` | Writes the per-run configuration snapshot (see below) |

Most roles have their own README (`roles/<name>/README.md`) documenting their
variables, tags and usage — e.g. [`roles/ndmspc/README.md`](roles/ndmspc/README.md),
[`roles/knative/README.md`](roles/knative/README.md),
[`roles/istio/README.md`](roles/istio/README.md).

## Cluster profiles

`with_cluster` selects the profile and everything else is derived from it:

| `with_cluster` | ingress | https | external URL |
| --- | --- | --- | --- |
| `kind` / `minikube` | kourier by default; **istio** whenever `with_ndmspc=true` | no | `http://<domain>:8009` (host port → ingress nodePort) |
| `cern` (real cluster) | istio/gateway-api | yes | `https://<ndmspc_domain>` on the LoadBalancer |

`with_ndmspc=true` forces the istio ingress because the room router writes
Gateway API `HTTPRoute`s. Pass `-e container_tool=podman` when that is your
runtime.

## Configuration file

At the start of every run the play writes a snapshot of exactly the variables you
overrode via `-e` to `configs/history/config-<date>-<time>.yaml` under the directory
where `ansible-playbook` was executed (e.g.
`configs/history/config-2026-09-09-143512.yaml`, gitignored); the directory is
created when missing. You can point it elsewhere with
`-e config_file=/path/to/config.yaml`.

Use the snapshot on later runs so installs and applies share the same
configuration (the end-of-run message prints the file's absolute path):

```
ansible-playbook playbooks/local.yml --tags install -e @configs/history/config-2026-09-09-143512.yaml
```

After the install, edit that file (e.g. bump `ndmspc_version` or switch
`istio_gateway_cert_issuer` to `letsencrypt`) and converge the running cluster
with `--tags apply` — no reinstall:

```
ansible-playbook playbooks/local.yml --tags apply -e @configs/history/config-2026-09-09-143512.yaml
```

The exported keys are controlled by `config_export_keys` /
`config_export_defaults` in `roles/config/defaults/main.yml` (e.g.
`container_tool`, `ndmspc_image`, `istio_gateway_cert_issuer`; extend the list
there to export more).

## Install a local cluster (kind + podman)

```bash
# kind cluster + Knative + the ndmspc server (this selects the istio ingress)
ansible-playbook playbooks/local.yml --tags install \
    -e with_cluster=kind -e container_tool=podman \
    -e with_knative=true -e with_ndmspc=true
# -> ndmspc is available at http://ndmspc.127.0.0.1.sslip.io:8009
```

`with_ndmspc` is optional; without it the cluster comes up with Knative (and
kourier) only. Keycloak can be added with `-e with_keycloak=true`, and the
ndmspc server can also be deployed in room mode with
`-e ndmspc_room_router_enabled=true` (see below).

To deploy an image built from a local ndmspc checkout, push it to the kind
registry and point the deployment at it — see the kind walkthrough in
[`roles/ndmspc/README.md`](roles/ndmspc/README.md).

## Deploy to a real cluster (CERN)

Point `~/.kube/config` at the cluster, then run with the `cern` profile:
istio/gateway-api ingress, https on the LoadBalancer, no local nodePort/host-port
mapping. You MUST provide the public hostname via `ndmspc_domain`.

```
ansible-playbook playbooks/local.yml --tags install -e with_cluster=cern -e with_knative=true \
    -e with_ndmspc=true -e ndmspc_domain=ndmspc-dev.cern.ch \
    -e certmanager_email=you@example.com
```

The istio install waits for the LoadBalancer IP, prints it together with the
LANDB action (alias + open ports 80/443 for let's encrypt), then waits until DNS
for `ndmspc_domain` resolves to that IP before continuing.

Requirements: the `certmanager` role (auto-enabled for `with_cluster=cern`)
ensures the ACME ClusterIssuers — `letsencrypt-staging` is the safe default;
switch `istio_gateway_cert_issuer=letsencrypt` once validated. CERN already runs
cert-manager, so there the role only creates the ClusterIssuers; on a cluster
without it, the role installs cert-manager itself. The Let's Encrypt account
contact is passed via `certmanager_email` above. The LANDB alias/DNS for
`ndmspc_domain` must point at the istio ingress gateway's LoadBalancer IP, with
ports 80/443 open for the http-01 challenge.

## Rooms (one instance per room)

With `-e ndmspc_room_router_enabled=true` the ndmspc deployment becomes a **room
router**: it creates one Knative Service per room on demand and writes an
`HTTPRoute` per room, so users carrying `?room=<id>` (HTTP or WebSocket) are sent
straight to that room's own instance.

```bash
BASE=http://ndmspc.127.0.0.1.sslip.io:8009     # the external URL from the install

curl -s -X POST   -H 'Content-Type: application/json' -d '{"room":"abcd123"}' "$BASE/api/room/open"    # add
curl -s "$BASE/api/room/list"                                                                          # list
curl -s -X GET    -H 'Content-Type: application/json' -d '{"room":"abcd123"}' "$BASE/api/room/status"  # state
curl -s -X DELETE -H 'Content-Type: application/json' -d '{"room":"abcd123"}' "$BASE/api/room/close"   # delete
```

Rooms idle for `ndmspc_room_idle_ttl` (default `1h`) are deleted automatically;
rooms are created with `min-scale 0`, so an idle room keeps its Service but runs
no pods. See [`roles/ndmspc/README.md`](roles/ndmspc/README.md) for the full API,
the router variables and the kind walkthrough.

## Re-apply configuration only (`--tags apply`)

After the initial install, converge the running cluster to a new configuration
(revision/WebSocket timeouts, `ndmspc_domain`, autoscaling, `ndmspc_image`, room
mode, gateway issuer/https) without re-downloading, removing or re-running heavy
installs (`istioctl`, knative CRDs, eventing, ...) — see the configuration file
section above, or pass the changed variables directly:

```
ansible-playbook playbooks/local.yml --tags apply -e with_cluster=cern -e with_knative=true \
    -e with_ndmspc=true -e ndmspc_domain=ndmspc-dev.cern.ch \
    -e ndmspc_image=registry.gitlab.com/ndmspc/ndmspc/base:next
```

What `apply` runs:
- `ndmspc` — re-render + apply the ndmspc Knative Service manifest in place
  (rolls a new revision for image/domain/autoscaling/room-mode changes) and
  waits Ready. In room mode (`ndmspc_room_router_enabled`) it also applies the
  router RBAC and the room skeleton.
- `knative` — re-apply the gateway TLS/issuer (`gateway_tls.yml`): re-renders
  the knative-gateway with the current https/issuer, recreates the gateway
  Certificate when `istio_gateway_cert_issuer` changed, and waits for it. It also
  (re-applies) the local-registry tag-resolution skip.
- `istio` / `certmanager` — nothing under `apply`.

Tags across the roles: `install`/`init` (deploy, remove + install), `apply`
(lightweight in-place convergence), `clean` (remove what the role created),
`verify` (check the deployed resources exist).

## Verify a deployment

```
ansible-playbook playbooks/verify.yml -e @configs/kind.yaml
```

Runs against a cluster that is already deployed (it does not need this directory to
have installed it) and only reads state, apart from one short batch job and one
throwaway room, both removed at the end:

1. the Slurm pods are Ready, and it prints the images they run
2. a compute node is up and runs a job (`srun`), and whether it carries ndmspc + ROOT
3. a batch job completes and its log can be read from the node it ran on
4. a room opens, answers `/api/slurm/*` through the router, submits a job, reports it
   COMPLETED and checks the job is recorded as the Slurm account the rooms submit as

It stops at the first failed check with the fix to try - a node left `down`, a job
held because slurmctld cannot resolve the submitting user, or a room job recorded as
another user (the rooms submit over REST with the SlurmUser's token; see the `ndmspc`
role). The room checks are skipped with a warning when the entry URL is not reachable
from where you run it; point it at one with `-e ndmspc_domain=<hostname>
-e ndmspc_external_port=<port>`. Each run opens its own room, so it never collides with
a room you have open.

## Initialize the keycloak for local development

```
ansible-playbook playbooks/keycloak-dev-init.yml
```
