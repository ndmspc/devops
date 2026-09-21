# slurm

Installs a Slurm cluster on Kubernetes via the [Slinky Slurm
operator](https://slinky.schedmd.com/slurm-operator/) (the [upstream installation
guide](https://slinky.schedmd.com/slurm-operator/v1.2.0/installation.html)). The
role vendors the Slinky chart sources into the per-cluster directory
(`~/.ndmspc/env/<cluster>/slurm-charts/helm`, `slurm_charts_dir`) and installs
them with the `helm` CLI; set `slurm_charts_dir=""` to pull the OCI charts
(`oci://ghcr.io/slinkyproject/charts`) instead:

1. **cert-manager** — the operator webhook signs its certificates with
   cert-manager. When it is not installed yet, the role runs the `certmanager`
   role's install with the **ACME ClusterIssuers disabled**, so no
   `certmanager_email` is required; a cluster-provided cert-manager (e.g. the
   CERN platform one) is detected and never touched. The `certmanager` role
   enables Gateway API support only when the `gateway.networking.k8s.io` CRDs
   are present (cert-manager exits at startup without them), so on a plain
   kind/minikube cluster — where nothing installs those CRDs — cert-manager
   starts cleanly and signs the webhook certificates.
2. **`slurm-operator-crds`** — the cluster-scoped CRDs, installed as their own
   release (as upstream recommends).
3. **`slurm-operator`** — the operator and webhook, in `slinky` (override
   `slurm_operator_namespace`). Optional namespace-scoped watching via
   `slurm_operator_watch_namespaces`.
4. **`slurm`** — the Slurm cluster in `slurm` (a `slinky` nodeset and the `all`
   partition by default), from a rendered values file. Optional components:
   **login** (`loginsets`), **accounting** (`mariadb-operator` + a MariaDB CR)
   and **metrics** (controller metrics + a Prometheus `ServiceMonitor`).

The Slurm chart values are rendered by the role into
`~/.ndmspc/env/<cluster>/slurm-values.yaml`; `slurm_extra_values` is merged in
last (recursively), so any upstream value can be overridden without changing the
role (custom nodesets/GPUs, `extraConfMap`, a custom accounting database, ...).

## Requirements

- A running cluster reachable via `kubeconfig` (`~/.kube/config`).
- `helm` on `PATH` (included in the `prerequisites` list; install the tooling
  with `-e with_prerequisites=true`).
- The controller PVC uses the cluster default StorageClass. kind/minikube ship a
  `standard` one; on a cluster without a default set
  `slurm_controller_storage_class` (or disable persistence with
  `slurm_controller_persistence_enabled=false`).
- For `slurm_accounting_enabled`: nothing extra — the role installs the
  `mariadb-operator` and a MariaDB database.
- For `slurm_metrics_enabled`: the Prometheus operator CRDs (the chart creates a
  `ServiceMonitor`). Install kube-prometheus-stack with
  `slurm_metrics_install_prometheus=true`, or point at an existing one.
- For `slurm_login_enabled`: an identity source — an `sssd.conf`
  (`slurm_login_sssd_conf`) and/or a public key
  (`slurm_login_root_ssh_authorized_keys`, default `~/.ssh/id_ed25519.pub`).

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `slurm_chart_repo` | `oci://registry.gitlab.com/ndmspc/devops/charts` | OCI chart repository, used when the charts are not vendored: the devops registry publishes the Slinky charts (upstream: `oci://ghcr.io/slinkyproject/charts`) |
| `slurm_chart_version` | `""` | Chart version for all three releases; empty = latest, e.g. `-e slurm_chart_version=1.2.0` |
| `slurm_registry_login` | `false` | Run `helm registry login` before pulling the OCI charts |
| `slurm_registry_host` | `ghcr.io` | Registry to log in to |
| `slurm_registry_username` / `slurm_registry_password` | `GHCR_USERNAME` / `GHCR_TOKEN` env | Credentials used by the login (nothing is committed) |
| `slurm_helm_retries` / `slurm_helm_delay` | `3` / `15` | Retry/backoff for the helm install/pull calls |
| `slurm_charts_dir` | `{{ ndmspc_cluster_dir }}/slurm-charts` | Where the Slinky chart sources are vendored; the role extracts `<dir>/helm/{slurm-operator-crds,slurm-operator,slurm}` and installs from disk. `""` installs from `slurm_chart_repo` (OCI) instead |
| `slurm_charts_ref` | `v1.2.2` | Git ref of `SlinkyProject/slurm-operator` to vendor (release tag; `main` can be a pre-release whose images are not published) |
| `slurm_charts_archive_url` | GitHub archive of `slurm_charts_ref` | Override for an internal mirror of the chart sources |
| `slurm_image_registry` | `registry.gitlab.com/ndmspc/devops` | Prefix for the Slurm component images (slurmctld, slurmd, slurmdbd, slurmrestd, login): the devops registry mirrors the upstream ones. Override for ghcr.io, an internal mirror or a ported build |
| `slurm_operator_image_registry` | `registry.gitlab.com/ndmspc/devops` | Prefix for the operator/webhook images (kept separate: those are Go binaries, not part of a Slurm component port) |
| `slurm_alpine_image` | `registry.gitlab.com/ndmspc/devops/alpine` | Sidecar image used by the logfile/initconf containers (the devops registry mirrors `alpine:latest`; upstream is `docker.io/library/alpine`) |
| `slurm_slurmd_image` | the ndmspc-built worker at `ndmspc_version` when that is set, else `{{ slurm_image_registry }}/slurmd` | Worker (compute node) image reference, optionally tagged: `repository[:tag]`. Pinning an ndmspc release therefore puts ndmspc + ROOT on the compute nodes at that tag, in step with the room image; without it the mirrored upstream worker is used |
| `slurm_slurmd_image_repository` / `slurm_slurmd_image_tag` | derived from `slurm_slurmd_image` | Split of the above (only a `:` after the last `/` counts, so `localhost:5001/slurmd` keeps its port); an empty tag keeps the chart's tag |
| `slurm_component_image_tag` | `""` | Tag applied to every Slurm component image (slurmctld/reconfigure/restapi/accounting/login, and the worker unless it has its own tag); empty = each chart's tag |
| `slurm_operator_namespace` | `slinky` | Namespace for the operator + webhook |
| `slurm_operator_release` / `slurm_operator_crds_release` | `slurm-operator` / `slurm-operator-crds` | Helm release names |
| `slurm_operator_watch_namespaces` | `""` | Comma-separated namespaces the operator/webhook reconcile; empty = all |
| `slurm_operator_extra_args` | `""` | Extra `helm` arguments for the operator release |
| `slurm_operator_extra_values` | `{}` | Merged into the operator chart values (escape hatch, e.g. pin an image `tag`) |
| `slurm_ensure_certmanager` | `true` | Install cert-manager when missing (issuers disabled) |
| `slurm_namespace` | `slurm` | Namespace for the Slurm cluster |
| `slurm_release` | `slurm` | Helm release name of the Slurm chart |
| `slurm_nodesets` | `{slinky: {}}` | Slurm nodesets (chart `nodesets` value) |
| `slurm_partitions_all_enabled` | `true` | Create the `all` partition |
| `slurm_extra_args` | `""` | Extra `helm` arguments for the Slurm release |
| `slurm_extra_values` | `{}` | Merged last into the chart values (escape hatch) |
| `slurm_wait_retries` / `slurm_wait_delay` | `60` / `10` | Readiness polling for the MariaDB CR |
| `slurm_controller_persistence_enabled` | `true` | slurmctld state save persistence |
| `slurm_controller_storage_class` | `""` | StorageClass for the controller PVC; empty = cluster default |
| `slurm_accounting_enabled` | `false` | Install `mariadb-operator` + a MariaDB DB and enable accounting |
| `slurm_mariadb_operator_namespace` | `mariadb` | Namespace for the mariadb-operator |
| `slurm_mariadb_operator_version` | `""` | mariadb-operator chart version; empty = latest |
| `slurm_mariadb_name` | `mariadb` | MariaDB CR name |
| `slurm_mariadb_username` / `slurm_mariadb_database` | `slurm` / `slurm_acct_db` | Accounting DB credentials/database |
| `slurm_mariadb_storage_size` / `slurm_mariadb_storage_class` | `16Gi` / `""` | MariaDB storage |
| `slurm_metrics_enabled` | `false` | Enable controller metrics + `ServiceMonitor` |
| `slurm_metrics_service_monitor_enabled` | `{{ slurm_metrics_enabled }}` | Create the Prometheus `ServiceMonitor` |
| `slurm_metrics_install_prometheus` | `false` | Install `kube-prometheus-stack` (Prometheus operator) |
| `slurm_prometheus_namespace` / `slurm_prometheus_version` | `prometheus` / `""` | Prometheus release namespace/version |
| `slurm_login_enabled` | `false` | Enable a login pods (`loginsets`) |
| `slurm_login_name` | `slinky` | Loginset name (pod/service `slurm-login-<name>`) |
| `slurm_login_sssd_conf` | `""` | Path to an `sssd.conf` (content goes into the chart values) |
| `slurm_login_root_ssh_authorized_keys` | `~/.ssh/id_ed25519.pub` | Public key authorized for `root` in the login pods |
| `slurm_verify_run_test` | `false` | Run `srun hostname` in `verify` |

## Tags

- `install` / `init` — cert-manager (when missing), operator + CRDs, optional
  accounting/prometheus, then the Slurm cluster, waiting for the rollouts
- `apply` — re-run the `helm upgrade --install` path (operator/cluster, optional
  accounting/prometheus) to converge a changed values set without a reinstall
- `verify` — check the operator deployments and the controller readiness, list
  pods/CRDs, print `sinfo` (and `srun hostname` when `slurm_verify_run_test`)
- `clean` — uninstall the `slurm`/`slurm-operator`/CRDs releases and, when this
  role installed them, the MariaDB/Prometheus releases; cert-manager is never
  touched

## Usage

In `playbooks/local.yml` the role is gated by `with_slurm`. It is independent of
knative/ndmspc and installs its own cert-manager, so it runs on a plain cluster:

```bash
ansible-playbook playbooks/local.yml --tags install \
    -e with_cluster=kind -e container_tool=podman -e with_slurm=true
```

A minimal cluster (one `slinky` nodeset, the `all` partition) comes up; test it
from the controller:

```bash
kubectl -n slurm exec slurm-controller-0 -- sinfo
kubectl -n slurm exec slurm-controller-0 -- srun hostname
```

### Login (ssh into a login pod)

```bash
ansible-playbook playbooks/local.yml --tags install \
    -e with_cluster=kind -e with_slurm=true \
    -e slurm_login_enabled=true
```

kind/minikube get a LoadBalancer (metallb, installed by the `kind_cluster`
role), so the login Service is reachable directly:

```bash
SLURM_LOGIN_IP="$(kubectl -n slurm get service slurm-login-slinky -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
SLURM_LOGIN_PORT="$(kubectl -n slurm get service slurm-login-slinky -o jsonpath='{.status.loadBalancer.ingress[0].ports[0].port}')"
ssh -p "${SLURM_LOGIN_PORT:-22}" root@"${SLURM_LOGIN_IP}"
```

Then `sinfo`, `srun hostname`, `sbatch --wrap="sleep 60"`, `squeue`. Pass an
`sssd.conf` instead of the root key with `-e slurm_login_sssd_conf=$HOME/sssd.conf`.

### Accounting

```bash
ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind \
    -e with_slurm=true -e slurm_accounting_enabled=true
```

Installs the `mariadb-operator` and a MariaDB CR in `slurm` (matching the chart's
default `accounting.storageConfig`), then enables accounting. `sacct` works from
the controller/login pod. A database that is configured differently requires
overriding `slurm_extra_values.accounting`.

### Metrics

```bash
ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind \
    -e with_slurm=true -e slurm_metrics_enabled=true \
    -e slurm_metrics_install_prometheus=true
```

Drops `slurm_metrics_install_prometheus` when the cluster already provides the
Prometheus operator (its CRDs must exist — the role fails early otherwise) and
the `ServiceMonitor` is scraped by the existing Prometheus.

### Re-apply a changed configuration

`install` and `apply` share the same idempotent `helm upgrade --install` path, so
after editing the values (e.g. new nodesets, persistence, metrics):

```bash
ansible-playbook playbooks/local.yml --tags apply -e with_cluster=kind -e with_slurm=true \
    -e slurm_extra_values='{"controller":{"extraConfMap":{"GresTypes":"gpu"}}}'
```

### Worker image (compute nodes)

`slurm_slurmd_image` sets the `slurmd` image of the NodeSet pods — the Slurm compute nodes.
It is a full reference, `repository[:tag]` (the tag is split off after the last `/`, so a
`localhost:5001` registry keeps its port). Without a tag the chart's tag is used
(v1.2.2 → `26.05-ubuntu26.04`):

```bash
ansible-playbook playbooks/local.yml --tags apply -e with_cluster=kind -e with_slurm=true \
    -e slurm_slurmd_image=registry.example.com/hpc/slurmd:26.05-custom
```

A single nodeset keeps the chart escape hatch — via `slurm_nodesets`, or the equivalent
`slurm_extra_values.nodesets.<name>.slurmd.image`:

```bash
-e slurm_nodesets='{"slinky":{},"gpu":{"slurmd":{"image":{"repository":"registry.example.com/hpc/slurmd-gpu","tag":"gpu-2026"}}}}'
```

The other components (controller/reconfigure/restapi/accounting/login) are addressed in bulk
with `slurm_image_registry` + `slurm_component_image_tag`, or per component through
`slurm_extra_values` (`controller.slurmctld.image`, `restapi.slurmrestd.image`,
`accounting.slurmdbd.image`, `loginsetDefaults.login.image`), plus `imagePullSecrets` for a
private registry. Check what is running with:

```bash
kubectl -n slurm get pods -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[0].image' | grep -i worker
```

### Own chart registry (OCI)

The role vendors the Slinky charts (from the project's GitHub tarball) and installs
them from disk, so no chart registry is needed at install time. To own the
distribution - and to have a home for your own charts - publish them once into the
devops project's OCI chart registry, which clusters then pull **anonymously**:

```bash
GITLAB_USERNAME=<user> GITLAB_TOKEN=<token> \
ansible-playbook playbooks/slurm-charts-publish.yml \
    -e slurm_charts_oci_repo=oci://registry.gitlab.com/ndmspc/devops/charts
```

The devops project's CI does the same thing from its own pipeline (`slurm-charts`,
manual, with `SLURM_CHARTS_REF` as the Slinky release to publish).

That packages the vendored `slurm-operator-crds`, `slurm-operator` and `slurm` charts
and pushes them as `<repo>/<chart>:<version>`. Anyone can then read them without
credentials (a public project's packages/registry are world-readable):

```bash
helm show chart oci://registry.gitlab.com/ndmspc/devops/charts/slurm --version 1.2.2
```

Republish after changing `slurm_charts_ref` (or after patching a chart locally) to
roll a new chart version out. A cluster can be pointed at it by pulling the charts
into the vendored directory first:

```bash
helm pull oci://registry.gitlab.com/ndmspc/devops/charts/slurm --version 1.2.2 \
  --untar --untardir "$HOME/.ndmspc/env/<cluster>/slurm-charts/helm"
```

The devops CI's `slurm-mirror-images` job mirrors the upstream Slinky images into
`registry.gitlab.com/ndmspc/devops` - including the default (upstream) worker as
`slurmd:<Slurm tag>`, for a cluster that does not need ndmspc on its compute nodes.
The image this stack runs there is the ndmspc-built `slurmd` (ndmspc + ROOT), which
the ndmspc CI publishes on every tag as
`registry.gitlab.com/ndmspc/ndmspc/slurmd:<tag>`.

### Upstream control plane with ndmspc jobs

Only the worker image is built by ndmspc (the compute node needs ndmspc + ROOT); the
control plane and the operator come from the upstream Slinky images, mirrored into a
registry the cluster can reach. Those images carry no ndmspc identities: a job whose
user only exists in the ndmspc images (a room submits as uid 1000, `user`) makes
slurmctld fail to create job credentials and hold the job:

```
error: slurm_cred_create: fetch_identity() failed
SystemComment=slurm_cred_create failure, holding job.
```

The chart's `SlurmUser`/`SlurmdUser` are the **daemon** accounts; the uid that has to
be resolvable is the one **submitting** the job, and it comes from the control plane
image's own NSS - no chart value maps or creates it (`AuthInfo=use_client_ids` is
already set and still does the lookup; `CredType=cred/none` does not skip it).

The ndmspc role takes the way out that needs no identity source: its **rooms submit over
REST as the `slurm` account** (the role mints a JWT for SlurmUser on the controller and
mounts it into the rooms — see "Slurm jobs" in the `ndmspc` role). Slurm then resolves the
submission from its own NSS, where `slurm` (uid 401) exists, and slurmd runs the jobs as
401; the room itself stays on the ndmspc image's `user` (uid 1000) and needs no
`/etc/slurm`. The alternative is a real identity source (SSSD/LDAP, which is what the
chart's loginsets expect), which is what per-user jobs and per-user accounting need.

### Custom (ported) component images

The Slurm component images can be replaced wholesale — e.g. to run the cluster on the ndmspc
base image (AlmaLinux 10 + ndmspc + ROOT) instead of the upstream Ubuntu-based ones. Build
them from `ci/Dockerfile.slurm` in the [ndmspc](https://gitlab.com/ndmspc/ndmspc) repo (Slurm
RPMs from the ndmspc COPR, which the base image already enables ahead of EPEL; one target per
component, reusing Slinky's supervisord/entrypoint plumbing so the chart/operator contract is
unchanged):

```bash
REG=registry.gitlab.com/ndmspc/ndmspc TAG=26.05
for t in slurmctld slurmd slurmdbd slurmrestd login; do
    podman build --format docker -f ci/Dockerfile.slurm --target "$t" -t "$REG/$t:$TAG" .
    podman push "$REG/$t:$TAG"
done
```

The images carry `slurm` (core + client), `munge`, `slurm-nss_slurm`, `slurm-pam_slurm` and
`slurm-slurmd`/`-slurmctld`/`-slurmdbd`/`-slurmrestd`/`-sackd`, so `slurmd`, `srun`, `sbatch`,
`sinfo` work next to ndmspc/ROOT. Two things to know about the packaging:

- The COPR must carry the **26.05** series — the build asserts it (`--build-arg
  SLURM_SERIES`, default `26.05`) and fails with `slurm 24.05 installed, but 26.05 is
  required` otherwise. Anything below the chart's `minimum-slurm-version: 25.11` is
  unsupported against the Slinky operator.
- There is **no `slurm-pmi` subpackage** any more (upstream dropped it in 21.08 in favour of
  pmix), so nothing by that name can be installed. The runtime `libpmi.so.0`/`libpmi2.so.0`
  come from `slurm-libs` (pulled in by `slurm`) and the dev files — the `libpmi.so` links and
  `pmi*.h` — from `slurm-devel`, which the images do not need. PMI support itself arrives
  through `pmix` (a `Requires:` of `slurm`, 4.2.8 in these images), so PMI-1/2 and PMIx jobs
  both work.

In the ndmspc CI the `slurm-images` job builds and pushes all five on tag pipelines
(`allow_failure: true`, so a failed publish does not fail the tag) as
`$CI_REGISTRY_IMAGE/<component>:<git tag>`, plus `:<short sha>`.

Then point the role at them — the operator/webhook stay upstream through the separate
`slurm_operator_image_registry`:

```bash
ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind -e with_slurm=true \
    -e slurm_image_registry=$REG -e slurm_component_image_tag=$TAG
```

The repositories must be named exactly `slurmctld`, `slurmd`, `slurmdbd`, `slurmrestd`,
`login` under the prefix. Keep all ported components on the same Slurm series, and match it to
the controller series the Slinky operator expects.

**Only the worker is supported so far.** Porting the *control plane* (`slurmctld`,
`slurmrestd`, `login`) has not worked: with the distro build installed, the operator's REST
calls to the controller fail with `Bad Gateway / Unable to contact slurm controller
(connect failure)`, and `sinfo` inside the restapi pod reports `Protocol authentication
error` — the chart gives the restapi pod a reduced `/etc/slurm` (no `jwt.key` while
`AuthAltParameters=jwt_key=…` points at it) and runs it as `nobody`, which Slinky's
purpose-built images (built with `--with jwt/slurmrestd/…`) handle but a plain
`slurm-*` RPM build does not. Deploy the worker only and leave the control plane upstream:

```bash
ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind -e with_slurm=true \
    -e slurm_slurmd_image=$REG/slurmd:$TAG
```

That is the case ndmspc actually needs: `srun` jobs then land on a compute node that has
`ndmspc` and ROOT installed. Verified on kind — `srun hostname` → `slinky-0`, and in the job
`rpm -q ndmspc root` → `ndmspc-1.4.0 … root-6.40.04 …`, `root -b -q -e "1+1"` → `(int) 2`.


### GPUs / IMEX (via `slurm_extra_values`)

GPU nodesets are not first-class; the deep merge covers the upstream examples:

```bash
-e slurm_extra_values='{"nodesets":{"gpu-gb200":{"slurmd":{"resources":{"limits":{"nvidia.com/gpu":4}}},"extraConfMap":{"Gres":["gpu:GB200:4"]}}},"configFiles":{"gres.conf":"AutoDetect=nvidia\n"}}'
```

## Air-gapped / internal mirror

The Slinky images are published on `ghcr.io` only (the chart sources are vendored from the
repository, see below), and the charts have **no global image-registry value** — every
component sets its own `image.repository`. The role therefore overrides the repositories
per component when `slurm_image_registry` (and
`slurm_alpine_image` for the sidecars) differs from the upstream defaults. Only the
repository is overridden by default, so each chart's own image tag is preserved; set
`slurm_component_image_tag` to pin one tag across the components.

Mirror the images with `playbooks/slurm-mirror.yml`, run on a host that can reach ghcr.io
(no login needed — the images are public). It copies the seven Slinky images plus
`alpine:latest` into your registry and prints the exact flags to deploy against it:

```bash
ansible-playbook playbooks/slurm-mirror.yml \
    -e slurm_mirror_registry=registry.example.com/slinky -e container_tool=podman
```

On `kind`/`minikube` the destination defaults to the cluster's own local registry
(`slurm_mirror_registry` → `localhost:<registry_port>`, which those profiles run and whose
nodes are already configured to pull from it), so no registry flag is needed there:

```bash
ansible-playbook playbooks/slurm-mirror.yml -e with_cluster=kind -e container_tool=podman
# then deploy with -e slurm_image_registry=localhost:5001
#                  -e slurm_alpine_image=localhost:5001/alpine
```

The operator/webhook tag is read from the vendored operator chart
(`slurm_operator_image_tag` overrides it); the Slurm components use
`slurm_component_image_tag` when set, else `slurm_image_tag` (`26.05-ubuntu26.04`) — the
worker's own tag (`slurm_slurmd_image`) wins when present. `slurm_mirror_pull_args` takes
extra `pull` flags (e.g. `--platform linux/amd64` when the cluster nodes differ from the
mirror host). The same set by hand:

```bash
SRC=ghcr.io/slinkyproject
DST=registry.example.com/slinky
for img in slurm-operator slurm-operator-webhook slurmctld slurmrestd slurmdbd login slurmd; do
    skopeo copy --all "docker://$SRC/$img:$TAG" "docker://$DST/$img:$TAG"
done
skopeo copy --all docker://docker.io/library/alpine:latest \
    docker://registry.example.com/slinky/alpine:latest
```

If a run has no ghcr credentials and the images still come from `ghcr.io`, the role prints a
reminder pointing at this playbook.

Charts: by default the role vendors the chart sources from the
`SlinkyProject/slurm-operator` archive into `{{ ndmspc_cluster_dir }}/slurm-charts`
and installs them from disk, so no chart registry is needed. Point
`slurm_charts_archive_url` at an internal mirror of that archive, or set
`slurm_charts_dir=""` and mirror the OCI charts into `slurm_chart_repo`. Then:

```bash
ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind -e with_slurm=true \
    -e slurm_image_registry=registry.example.com/slinky \
    -e slurm_alpine_image=registry.example.com/slinky/alpine \
    -e slurm_charts_archive_url=https://mirror.example.com/slinky/slurm-operator-v1.2.2.tar.gz
```

`slurm_charts_ref` selects the vendored revision and defaults to a release tag (`v1.2.2`).
Keep it on a release: the operator image tag is the chart version, and `main` can be a
pre-release (e.g. `1.3.0-rc1`) whose images were never pushed, which shows up as
`ImagePullBackOff`. Bump the ref (and remove `{{ ndmspc_cluster_dir }}/slurm-charts`) to
upgrade.

On kind/minikube the nodes must also be able to pull from the mirror (and trust it if it
is not HTTPS); that registry access is outside this role — for a local kind registry see
the `kind_cluster` role, otherwise configure the node's containerd registry settings.

## Troubleshooting

### `secret "slurm-operator-webhook-ca" not found`

The webhook pod stays in `ContainerCreating` with a `FailedMount` warning:

```
MountVolume.SetUp failed for volume "certificates" : secret "slurm-operator-webhook-ca" not found
```

The operator chart asks cert-manager to sign its webhook certificates
(`Certificate` → `Secret` `slurm-operator-webhook-ca`). The secret is missing
because cert-manager is not signing anything — almost always because its
controller is crash-looping:

```
kubectl -n cert-manager get pods
kubectl -n cert-manager logs deploy/cert-manager --tail=20
```

A controller log line `the Gateway API CRDs do not seem to be present, but
ExperimentalGatewayAPISupport is set to true` means cert-manager was installed
without the `gateway.networking.k8s.io` CRDs, which the `certmanager` role now
probes for before enabling that support. A cluster that already ran the older
install has the bad `--config` baked into the deployment; recover it in place
(no need to recreate the cluster) and re-run:

```bash
kubectl -n cert-manager patch deployment cert-manager --type=json -p='[
  {"op":"remove","path":"/spec/template/spec/containers/0/args/5"},
  {"op":"remove","path":"/spec/template/spec/containers/0/volumeMounts"},
  {"op":"remove","path":"/spec/template/spec/volumes"}
]'
kubectl -n cert-manager rollout status deployment/cert-manager --timeout=300s
```

cert-manager then signs the pending `Certificate` objects and the webhook pod
starts.

### `ghcr.io ... 403: denied: denied`

The charts are public (`ghcr.io/slinkyproject/charts/{slurm-operator-crds,slurm-operator,slurm}`),
but some networks deny the anonymous registry token request:

```
Error: GET "https://ghcr.io/v2/slinkyproject/charts/slurm-operator-crds/tags/list":
response status code 403: denied: denied
```

Try, in order:

1. **Authenticate to ghcr.io** — export a GitHub PAT with `read:packages` and enable the
   login step:

   ```bash
   export GHCR_USERNAME=<github-user> GHCR_TOKEN=<PAT>
   ansible-playbook playbooks/local.yml --tags install \
       -e with_cluster=kind -e with_slurm=true -e slurm_registry_login=true
   ```

   The token is passed via `--password-stdin` and the task is `no_log`, so it never appears
   in the command line or Ansible output.

2. **Egress is filtered** — if `curl -sS -o /dev/null -w '%{http_code}\n' https://ghcr.io/v2/`
   does not return `401`, ghcr.io is blocked (a `github.com` TLS timeout is a common
   companion symptom). Helm honors the standard proxy variables, so export
   `HTTPS_PROXY` / `HTTP_PROXY` / `NO_PROXY` before `ansible-playbook` (or add them to the
   `environment:` of the play).

3. **Pin a chart version** — `-e slurm_chart_version=1.2.2` skips helm's tag-list lookup
   (still needs registry access, but is more reproducible than `latest`).

### `found in Chart.yaml, but missing in charts/ directory: slurm-operator-crds`

Installing the vendored `slurm-operator` chart on its own fails with:

```
Error: an error occurred while checking for chart dependencies. You may need to run
'helm dependency build' to fetch missing dependencies: found in Chart.yaml, but missing
in charts/ directory: slurm-operator-crds
```

The operator chart declares `slurm-operator-crds` as a dependency
(`file://../slurm-operator-crds`, condition `crds.enabled`), and helm refuses to install a
chart whose declared dependencies are absent from `charts/`. The role drops the sibling
chart into `<slurm_charts_root>/slurm-operator/charts/` while vendoring (offline —
`helm dependency build` would go to the remote chart repositories), so this should not
happen on a normal run. Re-vendor by removing
`{{ ndmspc_cluster_dir }}/slurm-charts` and re-running, or copy it by hand:

```bash
cp -r <slurm_charts_root>/slurm-operator-crds <slurm_charts_root>/slurm-operator/charts/
```

`crds.enabled` stays `false`, so the dependency is disabled and the CRDs keep being managed
by the separate `slurm-operator-crds` release (setting it to `true` would clash with that
release).

### `Back-off pulling image "ghcr.io/slinkyproject/slurm-operator:<x.y.z-rcN>"`

The operator chart tags its images with the **chart version**, and the vendored ref decides
that version. A pre-release ref (`main` at the time of writing) yields a chart such as
`1.3.0-rc1` whose images were never published — ghcr only has released tags, so the pod
backs off. Two fixes:

1. **Use a release ref** (the default) — vendor a released tag so chart version and image
   tag line up:

   ```bash
   rm -rf ~/.ndmspc/env/kind/slurm-charts
   ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind -e with_slurm=true \
       -e slurm_charts_ref=v1.2.2
   ```

2. **Pin the image tag** to a published one while keeping the vendored chart:

   ```bash
   -e slurm_operator_extra_values='{"operator":{"image":{"tag":"1.2.2"}},"webhook":{"image":{"tag":"1.2.2"}}}'
   ```

Check what ghcr actually has before choosing:

```bash
TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:slinkyproject/slurm-operator:pull&service=ghcr.io" | sed -n 's/.*"token":"\([^"]*\)".*/\1/p')
curl -s -H "Authorization: Bearer $TOKEN" https://ghcr.io/v2/slinkyproject/slurm-operator/tags/list
```

A generic `ImagePullBackOff`/`ErrImagePull` affecting *every* Slurm image at once is instead
the network case — mirror the images (see above).
