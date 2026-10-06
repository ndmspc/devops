# certmanager

Ensures cert-manager is available and manages the ACME
[ClusterIssuers](https://cert-manager.io/docs/configuration/acme/) the
istio/ndmspc https flow references. If cert-manager is **not** installed yet it
applies the pinned upstream static release manifest (controller, cainjector and
webhook); on clusters that already provide it (probe in
`certmanager_namespace`, e.g. a platform-provided cert-manager in another
namespace) it detects the controller deployment and only applies the
ClusterIssuers. When it does install cert-manager it also enables Gateway API
support, but only after probing for the `gateway.networking.k8s.io` CRDs
(cert-manager refuses to start with that support enabled and the CRDs absent).
It does **not** request certificates itself — issuance happens
later via the external gateway (the knative role annotates the `knative-gateway`
with `cert-manager.io/cluster-issuer`, see `istio_gateway_cert_issuer`).

The ClusterIssuers' default `http01` solver is rendered as a `gatewayHTTPRoute`
attached to the istio `knative-gateway`
(`certmanager_http01_gateway_name`): the deployed domain's DNS points at the
istio ingressgateway LoadBalancer, so the ACME challenge must be served by that
gateway. `clean` only ever removes the issuers this role created.

## Requirements

- A running cluster reachable via `kubeconfig` (`~/.kube/config`).
- The `gateway.networking.k8s.io` CRDs for cert-manager's Gateway API support
  (enabled automatically when the CRDs are present; the istio role installs
  them and platforms like CERN provide them). cert-manager **exits at startup**
  without them, so in `local.yml` istio runs first and this role enables that
  support only after probing for the CRDs — a cluster without them still gets a
  working cert-manager, just without the gateway features.
- `certmanager_email` (Let's Encrypt account contact) when ACME ClusterIssuers
  are enabled — the role fails early if it is missing.
- For http-01 issuance to succeed, the `ndmspc_domain` must be reachable on
  port 80 (CERN: LANDB alias + the host added to the LANDB set with ports
  80/443 open).

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `certmanager_version` | `1.21.1` | cert-manager release (upstream static manifest); only used when the role installs cert-manager |
| `certmanager_namespace` | `cert-manager` | cert-manager namespace (probed for an existing controller; override when the platform provides one elsewhere) |
| `certmanager_manifest_path` | `~/.ndmspc/env/<cluster>/cert-manager.yaml` | Where the release manifest is downloaded |
| `certmanager_email` | `""` | Let's Encrypt account email (required, fail-early when empty) |
| `certmanager_issuers` | `letsencrypt-staging` + `letsencrypt` | ClusterIssuers created (name → ACME server); each entry may add a `solvers` list to override the default `http01` solver |
| `certmanager_http01_gateway_name` / `namespace` | `knative-gateway` / `istio-system` | The default `http01` solver renders as a `gatewayHTTPRoute` attaching the ACME challenge to this Gateway (set to `""` when overriding the solvers) |

`letsencrypt-staging` is rate-limit safe and is what a real cluster validates
with first: `--tags init` issues the gateway certificate from it (and ends on a
Ready staging certificate), `-e prod=true` switches it to `letsencrypt`
(production) on init or a later apply, and a plain install never touches the
certificate — see the knative role. Override the issuer list entirely with
`-e '{"certmanager_issuers": [...]}'` (e.g. DNS-01 solvers).

## Tags

- `install` / `init` — probe for cert-manager (install it when missing), then
  create the ClusterIssuers
- `clean` — delete the ClusterIssuers and, only if this role installed it,
  uninstall cert-manager (a cluster-provided one is never touched)
- `verify` — check the cert-manager deployments and list ClusterIssuers

## Usage

In `playbooks/local.yml` the role is gated by `with_certmanager`, which
defaults to `with_https` (auto `true` for `with_cluster=cern`, since the
external gateway then terminates TLS and requires cert-manager). It runs
**after istio** (which installs the Gateway API CRDs cert-manager's gateway
support needs) and **before knative** (which references the ClusterIssuers):

```bash
ansible-playbook playbooks/local.yml --tags install -e with_cluster=cern \
    -e with_knative=true -e with_ndmspc=true -e ndmspc_domain=ndmspc-dev.cern.ch \
    -e certmanager_email=no-reply@cern.ch
```

On a cluster without cert-manager the role installs the pinned release first;
on clusters that already provide it (probe in `certmanager_namespace`) it only
applies the ClusterIssuers. The same `letsencrypt-staging` / `letsencrypt`
issuers are used everywhere, and their `http01` challenges are routed through
the istio `knative-gateway`.

To use the production issuer: `-e prod=true` on init or apply (or force one with
`-e istio_gateway_cert_issuer=letsencrypt`).

