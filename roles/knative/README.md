# knative

Installs [Knative Serving](https://knative.dev/docs/serving/) (and optionally
Eventing) on a cluster.

## Ingress options

The role supports two ingress providers, selected via `knative_ingress`:

- `kourier` (default) — installs Kourier and sets
  `ingress-class: kourier.ingress.networking.knative.dev`.
- `istio` — installs the net-gateway-api controller plus the `knative-gateway`
  / `knative-local-gateway` resources, sets
  `ingress-class: gateway-api.ingress.networking.knative.dev` and points
  `config-gateway` at the Istio gateways.

### knative_ingress: istio

Why: Knative DomainMapping HTTPRoutes reference an `ExternalName` Service as the
backend. Some Gateway API providers (e.g. Cilium) cannot serve ExternalName
backends (`503 no healthy upstream`). Istio resolves ExternalName backends and
provides a ClusterIP `knative-local-gateway`, which is what the net-gateway-api
design expects.

Prerequisites for the `istio` path:
1. Run the `istio` role first — it provisions the Gateway API CRDs, installs
   istiod + istio-ingressgateway, and exposes the ingressgateway (nodePort on
   kind/minikube; on `cern` it waits for the LoadBalancer and stores its IP in
   the `istio_gateway_lb_ip` fact).
2. Run the `certmanager` role when `with_https=true` — its `letsencrypt`
   ClusterIssuers route the ACME `http01` challenge through this role's
   `knative-gateway`.

External access through the gateway (this role owns the flow):

1. The `knative-gateway` / `knative-local-gateway` resources are applied
   **HTTP-only first**, so cert-manager never requests a certificate before
   DNS exists.
2. On a real cluster (`cern`) the role prints the LANDB instruction (point the
   alias at `istio_gateway_lb_ip`, open ports 80/443) and **asks the operator
   until DNS resolves**: press `Ctrl-C` then `C` to re-check now, `Ctrl-C`
   then `A` to abort (the `pause` module ignores `ENTER` while a timeout is
   set), or it auto-continues after `istio_gateway_confirm_minutes` (15). DNS
   is polled silently up to `istio_gateway_dns_max_rounds` (3) rounds.
3. Once DNS is confirmed, `with_https=true` (auto for `cern`) adds the `:443`
   TLS listener and the cert-manager annotation to the gateway and waits for
   the certificate to become ready.

The external-access variables (`istio_gateway_hostname`, `istio_gateway_https`,
`istio_external_url`, the certificate trio, and the DNS/confirm knobs) are
defined at play level in `playbooks/local.yml` because both this role and the
istio role use them. `istio_install_namespace` (`istio-system`) holds the
gateway resources.

Example (from `playbooks/local.yml`):
```yaml
with_istio: true
with_knative: true
knative_ingress: istio
with_https: true   # e.g. with_cluster=cern
ndmspc_domain: ndmspc-dev.cern.ch
```

### Switching the issuer or TLS mode (`--tags apply`)

The gateway TLS/issuer configuration is applied by the shared
`gateway_tls.yml` (also included at the end of the install path). To switch
from `letsencrypt-staging` to production `letsencrypt` — or to toggle https —
run only that step with `--tags apply` (no downloads, no reinstall, no DNS
ask-loop). The Certificate is recreated automatically when its issuer no
longer matches `istio_gateway_cert_issuer`:

```bash
ansible-playbook playbooks/local.yml --tags apply \
    -e with_cluster=cern -e with_knative=true -e with_ndmspc=true \
    -e ndmspc_domain=ndmspc-dev.cern.ch \
    -e certmanager_email=no-reply@cern.ch \
    -e istio_gateway_cert_issuer=letsencrypt
```

Verify afterwards: `kubectl get certificate ndmspc-certificate -n istio-system
-o jsonpath='{.spec.issuerRef.name}'` should print `letsencrypt`.

### WebSocket support

WebSockets (`ws://`) work because the `knative-local-gateway` Service port is
named `http`, **not** `http2`. Istio derives the upstream protocol from the
Service port name:

- `http2` → the gateway envoy speaks **h2c** to `knative-local-gateway:8081`.
  h2c cannot perform the HTTP/1.1 `Upgrade` handshake WebSockets need, so
  `ws://` requests fail with `503 upstream connect error ... connection
  termination` (`NS_ERROR_NET_EMPTY_RESPONSE` in the browser).
- `http` → HTTP/1.1 upstream, and WebSocket upgrades pass through end to end.

Symptom: plain HTTP works but `ws://` fails with an empty response. Verify the
port name:

```bash
kubectl get svc knative-local-gateway -n istio-system \
  -o jsonpath='{.spec.ports[0].name}'
# should print: http  (not http2)
```

## Local container registry (kind/minikube)

Knative resolves an image tag to a digest from the controller (in the
`knative-serving` namespace). A registry that only exists as `localhost` on the
node — the kind/minikube local registry — is not reachable from there, so a
revision referencing e.g. `localhost:5001/ndmspc/base:tag` fails with:

```
Unable to fetch image "localhost:5001/...": failed to resolve image to digest:
Get "http://localhost:5001/v2/": dial tcp [::1]:5001: connect: connection refused
```

The role therefore patches `configmap/config-deployment` with
`registries-skipping-tag-resolving: localhost:<knative_local_registry_port>`
(`tasks/registry.yml`, shared by the install and `--tags apply` paths), so the
tag is left unresolved and the kubelet pulls it through containerd's repository
config. It is enabled automatically on kind/minikube (or with `with_registry`),
and disabled when `knative_skip_tag_resolving_registries` is empty.

Note this only fixes tag resolution; the node still has to be able to pull the
image (kind wires `localhost:<port>` to the registry container itself).

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `knative_ingress` | `kourier` | `kourier` or `istio` |
| `knative_serving_version` | `v1.23.0` | Knative Serving release |
| `knative_net_gateway_api_version` | `{{ knative_serving_version }}` | net-gateway-api release (tracks serving) |
| `knative_gateways_path` | `~/.ndmspc/env/<cluster>/knative-gateways.yaml` | Rendered Gateway manifest (istio ingress), applied HTTP-only then re-applied with HTTPS |
| `knative_revision_timeout_seconds` | `300` | Default per-request/stream timeout (config-defaults) — raise for long-lived WebSockets |
| `knative_revision_idle_timeout_seconds` | `0` | Idle timeout for open connections; `0` = never idle-timeout (keeps WebSockets open) |
| `knative_revision_response_start_timeout_seconds` | `300` | Max time to wait for the first response bytes |
| `knative_max_revision_timeout_seconds` | `600` | Ceiling for `revision-timeout-seconds` |
| `knative_local_registry_port` | `registry_port` or `5001` | Port of the node-local container registry |
| `knative_local_registry_skip_tag_resolving` | auto (`true` for kind/minikube, or `with_registry`) | Whether to skip image-tag resolution for the local registry |
| `knative_skip_tag_resolving_registries` | `localhost:<port>` on local clusters, empty otherwise | Value of `config-deployment` `registries-skipping-tag-resolving` (empty disables the patch) |
| `knative_eventing_enabled` | `false` | Install Knative Eventing |
| `knative_channel` | `in-memory` | Eventing channel: `in-memory` or `kafka` |

## Tags

- `install` / `init` — install (download + remove + install)
- `apply` — re-apply the gateway TLS/issuer only (`gateway_tls.yml`): re-renders
  the knative-gateway with the current `istio_gateway_https` /
  `istio_gateway_cert_issuer`, recreates the Certificate when the issuer
  changed, and waits for it — no downloads, no reinstall, no DNS ask-loop. It
  also re-applies the local-registry tag-resolution patch (`registry.yml`).
- `clean` — remove (incl. the knative gateway resources when `knative_ingress:
  istio`, before any istio uninstall)
- `verify` — check components

Downloaded manifests are stored under `ndmspc_env_dir`/`{{ with_cluster }}`.
