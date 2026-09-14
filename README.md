# devops

## Preriquisites

```
pip install ansible ansible-lint kubernetes
```

## Configuration file

At the start of every run the play writes a snapshot of exactly the variables
you overrode via `-e` to `config-<date>-<time>.yaml` in the directory where
`ansible-playbook` was executed (e.g. `config-2026-09-09-143512.yaml`,
gitignored). You can point it elsewhere with
`-e config_file=/path/to/config.yaml`.

Use the snapshot on later runs so install and applies share the same
configuration:

```
ansible-playbook playbooks/local.yml --tags install -e @config-$(date +%F-%H%M%S).yaml
```

After the install, edit that file (e.g. bump `ndmspc_image` or switch
`istio_gateway_cert_issuer` to `letsencrypt`) and converge the running
cluster with `--tags apply` — no reinstall:

```
ansible-playbook playbooks/local.yml --tags apply -e @config-$(date +%F-%H%M%S).yaml
```

The exported keys are controlled by `config_export_keys` /
`config_export_defaults` in `roles/config/defaults/main.yml` (e.g.
`container_tool`, `ndmspc_image`, `istio_gateway_cert_issuer`; extend the list
there to export more).

## Install a local cluster with Kind and Podman

```
ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind -e container_tool=podman -e with_keycloak=true \
    -e with_knative=true -e knative_eventing_enabled=false -e knative_ingress="kourier"
```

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
LANDB action (alias + open ports 80/443 for let's encrypt), then waits until
DNS for `ndmspc_domain` resolves to that IP before continuing.

Requirements: the `certmanager` role (auto-enabled for `with_cluster=cern`)
ensures the ACME ClusterIssuers — `letsencrypt-staging` is the safe default;
switch `istio_gateway_cert_issuer=letsencrypt` once validated. CERN already
runs cert-manager, so there the role only creates the ClusterIssuers; on a
cluster without it, the role installs cert-manager itself. The Let's Encrypt
account contact is passed via `certmanager_email` above. The LANDB alias/DNS
for `ndmspc_domain` must point at the istio ingress gateway's LoadBalancer IP,
with ports 80/443 open for the http-01 challenge.

## Re-apply configuration only (`--tags apply`)

After the initial install, converge the running cluster to a new configuration
(revision/WebSocket timeouts, `ndmspc_domain`, autoscaling, `ndmspc_image`,
gateway issuer/https) without re-downloading, removing or re-running heavy
installs (`istioctl`, knative CRDs, eventing, ...) — see the configuration
file section above, or pass the changed variables directly:

```
ansible-playbook playbooks/local.yml --tags apply -e with_cluster=cern -e with_knative=true \
    -e with_ndmspc=true -e ndmspc_domain=ndmspc-dev.cern.ch \
    -e ndmspc_image=registry.gitlab.com/ndmspc/ndmspc/base:next
```

What `apply` runs:
- `ndmspc` — re-render + apply the ndmspc Knative Service manifest(s) in place
  (rolls a new revision for image/domain/autoscaling changes) and waits Ready.
  On the istio ingress this covers both Services (main + per-user `ws`) and the
  `/ws` HTTPRoute.
- `knative` — re-apply the gateway TLS/issuer (`gateway_tls.yml`): re-renders
  the knative-gateway with the current https/issuer, recreates the gateway
  Certificate when `istio_gateway_cert_issuer` changed, and waits for it.
- `istio` / `certmanager` — nothing under `apply`.

## Initialize the keycloak for local development

```
ansible-playbook playbooks/keycloak-dev-init.yml
```
