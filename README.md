# Media Server Home Lab with Flux CD

[![test](https://github.com/kanya-approve/oracle-talos-flux-example/actions/workflows/test.yaml/badge.svg)](https://github.com/kanya-approve/oracle-talos-flux-example/actions)
[![e2e](https://github.com/kanya-approve/oracle-talos-flux-example/actions/workflows/e2e.yaml/badge.svg)](https://github.com/kanya-approve/oracle-talos-flux-example/actions)
[![license](https://img.shields.io/github/license/kanya-approve/oracle-talos-flux-example.svg)](https://github.com/kanya-approve/oracle-talos-flux-example/blob/main/LICENSE)

For this media server/home lab setup we manage two clusters: staging and talos-cluster.
The goal is to leverage Flux and Kustomize to manage both clusters while minimizing duplicated declarations.

We configure Flux to install, test and upgrade multiple applications from TrueCharts using
`HelmRepository` and `HelmRelease` custom resources.
Flux monitors the Helm repository and automatically
upgrades Helm releases to their latest chart version based on semver ranges.

## Prerequisites

You will need a Kubernetes cluster version 1.33 or newer.
For a quick local test, you can use [Kubernetes kind](https://kind.sigs.k8s.io/docs/user/quick-start/).
Any other Kubernetes setup will work as well though.

In order to follow the guide you'll need a GitHub account and a
[personal access token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line)
that can create repositories (check all permissions under `repo`).

Install the Flux CLI on macOS or Linux using Homebrew:

```sh
brew install fluxcd/tap/flux
```

Or install the CLI by downloading precompiled binaries using a Bash script:

```sh
curl -s https://fluxcd.io/install.sh | sudo bash
```

## Repository structure

The Git repository contains the following top directories:

- **apps** dir contains Helm releases with a custom configuration per cluster
- **infrastructure** dir contains common infrastructure components such as OpenEBS (storage), cert-manager (certificates), capacitor (Flux UI), and the TrueCharts repository
- **clusters** dir contains the Flux configuration per cluster

```
├── apps
│   ├── base
│   ├── talos-cluster
│   └── staging
├── infrastructure
│   ├── configs
│   ├── controllers
│   └── tenants
└── clusters
    ├── talos-cluster
    └── staging
```

### Applications

The apps configuration is structured into:

- **apps/base/** dir contains the definitions for all applications
- **apps/talos-cluster/** dir contains the talos-cluster Helm release values
- **apps/staging/** dir contains the staging values

```
./apps/
├── base
│   └── podinfo
│       ├── kustomization.yaml
│       ├── release.yaml
│       └── repository.yaml
├── talos-cluster
│   ├── kustomization.yaml
│   └── podinfo-values.yaml
└── staging
    ├── kustomization.yaml
    └── podinfo-values.yaml
```

Additional media server applications (Plex, Radarr, Sonarr, etc.) are defined in `apps/base/`. The podinfo application is shown as an example.
To deploy one, add its directory to `resources` in your cluster's `apps/<cluster>/kustomization.yaml`.

Before you deploy these, change or create the following:

- **All TrueCharts apps** keep their data in `emptyDir` volumes unless the chart sets otherwise. Patch `persistence` to use a PVC, or the data is lost when the pod is replaced.
- **paperless-ngx**: change the example admin login.
- **home-assistant**, **immich** and **paperless-ngx**: deploy `cloudnative-pg` too, since their charts create a PostgreSQL cluster.

In **apps/base/podinfo/** dir we have a Flux `HelmRelease` with common values for both clusters:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: podinfo
  namespace: apps
spec:
  releaseName: podinfo
  chart:
    spec:
      chart: podinfo
      sourceRef:
        kind: HelmRepository
        name: podinfo
  interval: 50m
  values:
    ingress:
      enabled: false
      className: nginx
```

In **apps/staging/** dir we have a Kustomize patch with the staging specific values:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: podinfo
spec:
  chart:
    spec:
      version: ">=1.0.0-alpha"
  test:
    enable: false
  values:
    ingress:
      hosts:
        - host: podinfo.staging
```

Note that with ` version: ">=1.0.0-alpha"` we configure Flux to automatically upgrade
the `HelmRelease` to the latest chart version including alpha, beta and pre-releases.

In **apps/talos-cluster/** dir we have a Kustomize patch with the talos-cluster specific values:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: podinfo
  namespace: apps
spec:
  chart:
    spec:
      version: ">=1.0.0"
  values:
    ingress:
      hosts:
        - host: podinfo.talos-cluster
```

Note that with ` version: ">=1.0.0"` we configure Flux to automatically upgrade
the `HelmRelease` to the latest stable chart version (alpha, beta and pre-releases will be ignored).

### Infrastructure

The infrastructure is structured into:

- **infrastructure/controllers/** dir contains Helm release definitions for infrastructure controllers
- **infrastructure/configs/** dir contains configuration resources such as the TrueCharts Helm repository
- **infrastructure/tenants/** dir contains tenant configurations for organizing applications, monitoring, networking, and storage

```
./infrastructure/
├── configs
│   ├── truecharts.yaml
│   └── kustomization.yaml
├── controllers
│   ├── capacitor.yaml
│   ├── cert-manager.yaml
│   ├── node-feature-discovery.yaml
│   ├── openebs.yaml
│   ├── prometheus-operator-crds.yaml
│   └── kustomization.yaml
└── tenants
    ├── apps.yaml
    ├── monitoring.yaml
    ├── networking.yaml
    ├── storage.yaml
    └── kustomization.yaml
```

Key infrastructure components include:

- **OpenEBS**: Local hostpath volumes, used as the default StorageClass (Mayastor, LVM and ZFS are disabled)
- **cert-manager**: TLS certificates
- **Node Feature Discovery**: Labels nodes with their hardware features
- **Prometheus Operator CRDs**: Only the Custom Resource Definitions, so charts can create ServiceMonitors
- **capacitor**: Web UI for Flux
- **TrueCharts**: Helm repository (OCI registry) for media server applications

The infrastructure components are managed via Flux `HelmRelease` resources similar to applications.

### Secrets

This repository doesn't install a secrets manager. Never commit a plain Secret. Pick one of these:

- **Manual**: create Secrets with `kubectl`. This is the simplest option, but you must recreate them if you rebuild the cluster.
- **[SOPS](https://fluxcd.io/flux/guides/mozilla-sops/)**: commit encrypted Secrets. Flux decrypts them itself, so there is nothing extra to install. You only keep one key safe.
- **[External Secrets Operator](https://external-secrets.io/)**: sync Secrets from a service such as 1Password, Vault or OCI Vault. Add it to `infrastructure/controllers/`.

For example, to create a Secret manually:

```sh
kubectl -n apps create secret generic my-app --from-literal=PASSWORD='<password>'
```

## Bootstrap staging and talos-cluster

The clusters dir contains the Flux configuration:

```
./clusters/
├── talos-cluster
│   ├── apps.yaml
│   └── infrastructure.yaml
└── staging
    ├── apps.yaml
    └── infrastructure.yaml
```

In **clusters/staging/** dir we have the Flux Kustomization definitions, for example:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps
  namespace: flux-system
spec:
  interval: 10m
  dependsOn:
    - name: infra-configs
  sourceRef:
    kind: GitRepository
    name: flux-system
  path: apps/staging
  prune: true
  wait: true
```

Note that with `path: apps/staging` we configure Flux to sync the staging Kustomize overlay and 
with `dependsOn` we tell Flux to create the infrastructure items before deploying the apps.

Fork this repository on your personal GitHub account and export your GitHub access token, username and repo name:

```sh
export GITHUB_TOKEN=<your-token>
export GITHUB_USER=<your-username>
export GITHUB_REPO=<repository-name>
```

Verify that your staging cluster satisfies the prerequisites with:

```sh
flux check --pre
```

Set the kubectl context to your staging cluster and bootstrap Flux:

```sh
flux bootstrap github \
    --context=staging \
    --owner=${GITHUB_USER} \
    --repository=${GITHUB_REPO} \
    --branch=main \
    --personal \
    --network-policy=false \
    --path=clusters/staging
```

The bootstrap command commits the manifests for the Flux components in `clusters/staging/flux-system` dir
and creates a deploy key with read-only access on GitHub, so it can pull changes inside the cluster.

Watch for the Helm releases being installed on staging:

```console
$ watch flux get helmreleases --all-namespaces

NAMESPACE       NAME                       REVISION   SUSPENDED   READY   MESSAGE
storage         openebs                    v4.0.0     False       True    Release reconciliation succeeded
monitoring      prometheus-operator-crds   v0.0.0     False       True    Release reconciliation succeeded
podinfo         podinfo                    6.3.0      False       True    Release reconciliation succeeded
```

Check that all Helm releases are ready before proceeding.

Bootstrap Flux on talos-cluster by setting the context and path to your talos cluster:

```sh
flux bootstrap github \
    --context=talos-cluster \
    --owner=${GITHUB_USER} \
    --repository=${GITHUB_REPO} \
    --branch=main \
    --personal \
    --network-policy=false \
    --path=clusters/talos-cluster
```

Watch the talos-cluster reconciliation:

```console
$ flux get kustomizations --watch

NAME             	REVISION     	SUSPENDED	READY	MESSAGE                         
apps             	main/696182e	False    	True 	Applied revision: main/696182e	
flux-system      	main/696182e	False    	True 	Applied revision: main/696182e	
infra-configs    	main/696182e	False    	True 	Applied revision: main/696182e	
infra-controllers	main/696182e	False    	True 	Applied revision: main/696182e	
```

## Add clusters

If you want to add a cluster to your fleet, first clone your repo locally:

```sh
git clone https://github.com/${GITHUB_USER}/${GITHUB_REPO}.git
cd ${GITHUB_REPO}
```

Create a dir inside `clusters` with your cluster name:

```sh
mkdir -p clusters/dev
```

Copy the sync manifests from staging:

```sh
cp clusters/staging/infrastructure.yaml clusters/dev
cp clusters/staging/apps.yaml clusters/dev
```

You could create a dev overlay inside `apps`, make sure
to change the `spec.path` inside `clusters/dev/apps.yaml` to `path: apps/dev`. 

Push the changes to the main branch:

```sh
git add -A && git commit -m "add dev cluster" && git push
```

Set the kubectl context and path to your dev cluster and bootstrap Flux:

```sh
flux bootstrap github \
    --context=dev \
    --owner=${GITHUB_USER} \
    --repository=${GITHUB_REPO} \
    --branch=main \
    --personal \
    --network-policy=false \
    --path=clusters/dev
```

## Identical environments

If you want to spin up an identical environment, you can bootstrap a cluster
e.g. `talos-cluster-clone` and reuse the `talos-cluster` definitions.

Bootstrap the `talos-cluster-clone` cluster:

```sh
flux bootstrap github \
    --context=talos-cluster-clone \
    --owner=${GITHUB_USER} \
    --repository=${GITHUB_REPO} \
    --branch=main \
    --personal \
    --network-policy=false \
    --path=clusters/talos-cluster-clone
```

Pull the changes locally:

```sh
git pull origin main
```

Create a `kustomization.yaml` inside the `clusters/talos-cluster-clone` dir:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - flux-system
  - ../talos-cluster/infrastructure.yaml
  - ../talos-cluster/apps.yaml
```

Note that besides the `flux-system` kustomize overlay, we also include
the `infrastructure` and `apps` manifests from the talos-cluster dir.

Push the changes to the main branch:

```sh
git add -A && git commit -m "add talos-cluster clone" && git push
```

Tell Flux to deploy the talos-cluster workloads on the `talos-cluster-clone` cluster:

```sh
flux reconcile kustomization flux-system \
    --context=talos-cluster-clone \
    --with-source 
```

## Testing

Any change to the Kubernetes manifests or to the repository structure should be validated in CI before
a pull requests is merged into the main branch and synced on the cluster.

This repository contains the following GitHub CI workflows:

* the [test](./.github/workflows/test.yaml) workflow validates the Kubernetes manifests and Kustomize overlays with [kubeconform](https://github.com/yannh/kubeconform)
* the [e2e](./.github/workflows/e2e.yaml) workflow starts a Kubernetes cluster in CI and tests the staging setup by running Flux in Kubernetes Kind
