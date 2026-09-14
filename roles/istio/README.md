# istio

Installs [Istio](https://istio.io/) (istiod + istio-ingressgateway) using
`istioctl install` with the `minimal` profile and the ingress gateway enabled.
Istio is the Gateway API provider behind Knative's net-gateway-api ingress
(replacing ingress implementations that cannot serve Knative DomainMapping
HTTPRoutes — e.g. Cilium's Gateway API does not support ExternalName Service
backends → `503 no healthy upstream`).

## Scope

This role owns the Istio control/data plane only:

- provision the Gateway API CRDs (skip when the cluster already provides them),
  so istiod auto-creates the `istio` GatewayClass,
- `istioctl install` (istiod + ingressgateway),
- expose the ingressgateway: fixed nodePort on kind/minikube, wait for the
  LoadBalancer external IP on `with_cluster=cern` (stored as the
  `istio_gateway_lb_ip` fact for the knative role).

The Knative-facing gateway resources (`knative-gateway` /
`knative-local-gateway`) and the external access flow (HTTP-only apply →
LANDB/DNS confirmation → HTTPS + certificate) live in the **knative role**,
which must run after this role when `knative_ingress: istio`.

## Requirements

- A running cluster reachable via `kubeconfig` (`~/.kube/config`).

## Role variables

The external-access variables used by the knative role and referenced below
(`istio_install_namespace`, `istio_gateway_hostname`, `istio_external_url`,
`with_https`, ...) are defined in `playbooks/local.yml`.

| Variable | Default | Description |
| --- | --- | --- |
| `istio_version` | `1.28.2` | Istio version (matches upstream knative net-gateway-api test env) |
| `istio_profile` | `minimal` | Istio install profile |
| `istio_extra_args` | (see defaults) | Extra `istioctl install` args (enables ingressgateway, lowers istiod resource requests for small clusters) |
| `istio_gateway_api_crds_version` | `v1.23.0` | Gateway API CRD manifest version (from knative net-gateway-api release) |
| `istio_ingress_gateway_nodeport` | `31080` | Fixed nodePort for the ingressgateway `http2` port on kind/minikube (host 8009 → node 31080) |
| `istio_gateway_lb_wait_retries` / `delay` | `60` / `10` | Wait loop for the LoadBalancer external IP on real clusters |
| `istio_istioctl_url` | (see defaults) | istioctl download URL (pinned to `istio_version`) |

## Tags

- `install` / `init` — install istioctl + Gateway API CRDs + istio
- `apply` — no istio steps; the lightweight gateway TLS/issuer re-apply lives
  in the knative role (`gateway_tls.yml`)
- `clean` — uninstall Istio (`istioctl uninstall --purge`); remove the knative
  gateway resources with the knative role's `clean` first
- `verify` — check istiod is running

## Usage

In `playbooks/local.yml` the role is gated by `with_istio`, which is `true`
automatically when Knative is installed with the istio (gateway-api) ingress
(extra vars win):

```bash
ansible-playbook playbooks/local.yml --tags install \
    -e with_cluster=cern -e with_knative=true -e with_ndmspc=true \
    -e ndmspc_domain=ndmspc-dev.cern.ch -e certmanager_email=no-reply@cern.ch
```

### Local kind/minikube access

With no cloud LoadBalancer, the ingressgateway `LoadBalancer` Service stays
`<pending>`. The role pins its `http2` nodePort to `31080`, matching the kind
host mapping `8009 -> 31080` from `kind_config.yaml.j2`, so the service is
reachable on the host at `http://<domain>:8009/` (see `istio_external_url`).

### cern / real cluster access

The role waits for the ingressgateway LoadBalancer IP, prints it, and stores it
in the `istio_gateway_lb_ip` fact. The knative role then runs the LANDB alias
instruction, the DNS confirmation ask-loop, and enables HTTPS on the
knative-gateway (with the cert-manager Certificate readiness wait). See the
knative role README.
