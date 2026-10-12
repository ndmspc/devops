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
2. On a real cluster (`cern`) the **`--tags init` pass** prints the LANDB
   instruction (point the alias at `istio_gateway_lb_ip`, open ports 80/443) and
   **asks the operator until DNS resolves**: press `Ctrl-C` then `C` to re-check
   now, `Ctrl-C` then `A` to abort (the `pause` module ignores `ENTER` while a
   timeout is set), or it auto-continues after `istio_gateway_confirm_minutes`
   (30). DNS is polled silently up to `istio_gateway_dns_max_rounds` (3) rounds,
   and it is checked once **before** anything is asked — when DNS already resolves
   (a re-run, or an alias fixed earlier) there is no prompt at all and the pass
   goes straight to the certificate. `--tags install` does not ask again: init is
   what proves the cluster is ready (gateway + DNS + a Ready staging certificate).
   The LANDB set/firewall change takes ~40 min to propagate at CERN (measured), so
   the ACME challenge can keep timing out after the ports look configured — the
   3 x 30 min rounds cover that window, and the check that counts is from outside
   CERN (the LB answers locally long before the world can reach it).
3. Once DNS is confirmed, `with_https=true` (auto for `cern`) adds the `:443`
   TLS listener and the cert-manager annotation to the gateway and waits for
   the certificate to become ready. The `:80` listener then becomes
   **redirect-only**: it accepts routes from `istio-system` only and carries a
   hostname-less `knative-gateway-http-redirect` HTTPRoute (301 to `https`), so
   every plain-HTTP request is redirected to https. Because the app HTTPRoutes
   live in their own namespace they now attach to `:443` only; the cert-manager
   http-01 challenge route is created in `istio-system` (the Certificate's
   namespace) and its longer path still wins on `:80`, so issuance keeps
   working.

   Note: `:443` is scoped to `istio_gateway_hostname`, so only that host is
   served over https. A component on a different host that was served over
   plain http — keycloak, on its own `keycloak_hostname` — would be redirected
   to an https host it does not serve, so `with_keycloak=true` together with
   `with_https=true` is not supported.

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

### Gateway certificate (the init pass's job)

The gateway certificate is owned by the **init pass**: `istio_gateway_cert_manage`
(`playbooks/local.yml`) is true for `init` and `apply` (and for `-e prod=true`),
and false for a plain `--tags install`.

- `--tags init` requests the certificate from `letsencrypt-staging`, waits until
  it is Ready, and (on a real cluster) is the pass that asks for the LANDB
  alias/ports until DNS resolves. It ends on a Ready staging certificate — DNS
  and the inbound http-01 path proven without the production rate limits.
- `-e prod=true` switches it to `letsencrypt` (production) and waits for that —
  on init, or on a later `--tags apply`.
- `--tags install` never touches the certificate: it only (re)applies the gateway
  with the issuer already on the cluster.

A bare `--tags init` always selects `letsencrypt-staging`, so re-running it on a
deployment that is already on production moves the certificate back to staging —
use `--tags install` (or `--tags apply`) for day-2 runs.

A certificate-managing pass also clears a stalled certificate: after a failed
issuance (e.g. DNS or the challenge ports were not open yet) cert-manager keeps
backing off (~1h, growing), so the role deletes that Certificate and re-requests
it — a re-run then makes a fresh ACME request instead of waiting the backoff out.

`-e istio_gateway_cert_issuer=<name>` forces an issuer on any run (the
Certificate is recreated because its issuer no longer matches):

```bash
# switch an already-running deployment to production
ansible-playbook playbooks/local.yml --tags apply \
    -e with_cluster=cern -e with_knative=true -e with_ndmspc=true \
    -e ndmspc_domain=ndmspc-dev.cern.ch \
    -e certmanager_email=no-reply@cern.ch \
    -e prod=true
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
| `knative_revision_response_start_timeout_seconds` | `0` | Max time to wait for the first response bytes; `0` = never time out. For a WebSocket this caps the whole stream, so Knative's `300` default disconnects a room every five minutes |
| `knative_max_revision_timeout_seconds` | `3600` | Ceiling a workload's own `timeoutSeconds` must fit under — raised so a room's WebSocket can be kept open for an hour (`ndmspc_room_timeout_seconds`) |
| `knative_stable_window` | `60s` | Window the autoscaler averages over before it decides to scale a service in (config-autoscaler) |
| `knative_scale_to_zero_grace_period` | `30s` | How long the last pod is kept after the autoscaler decides to scale in (config-autoscaler) |
| `knative_scale_to_zero_pod_retention_period` | `0s` | Minimum time the last pod stays after that decision; the larger of the two wins (config-autoscaler) |
| `knative_local_registry_port` | `registry_port` or `5001` | Port of the node-local container registry |
| `knative_local_registry_skip_tag_resolving` | auto (`true` for kind/minikube, or `with_registry`) | Whether to skip image-tag resolution for the local registry |
| `knative_skip_tag_resolving_registries` | `localhost:<port>` on local clusters, empty otherwise | Value of `config-deployment` `registries-skipping-tag-resolving` (empty disables the patch) |
| `knative_eventing_enabled` | `false` | Install Knative Eventing |
| `knative_channel` | `in-memory` | Eventing channel: `in-memory` or `kafka` |

## Tags

- `install` / `init` — install (download + remove + install); `init` is the pass
  for the platform + ingress (this role, istio, cert-manager) and owns the gateway
  certificate, ending on a Ready `letsencrypt-staging` one (`-e prod=true` for
  `letsencrypt`); it does not deploy the workloads (`install` does)
- `apply` — re-apply the gateway TLS/issuer only (`gateway_tls.yml`): re-renders
  the knative-gateway with the current `istio_gateway_https` and the issuer
  already on the cluster, switches it with `-e prod=true`, and waits for the
  Certificate — no downloads, no reinstall, no DNS ask-loop. It also re-applies
  the local-registry tag-resolution patch (`registry.yml`), the revision-timeout
  settings (`config_defaults.yml`: `max-revision-timeout-seconds` is the ceiling
  a room's `timeoutSeconds` must fit under, so an apply that raises the room
  timeout has to raise it too) and the scale-to-zero settings (`autoscaler.yml`).
- `clean` — remove (incl. the knative gateway resources when `knative_ingress:
  istio`, before any istio uninstall)
- `verify` — check components

Downloaded manifests are stored under `ndmspc_env_dir`/`{{ with_cluster }}`.
