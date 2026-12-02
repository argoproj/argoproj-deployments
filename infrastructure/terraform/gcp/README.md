# OpenTofu deployment

This section contains multiple OpenTofu modules used to provision the `argo-demo-apps` Google Cloud Platform project.

| Module | What it manages | Who can apply it |
|---|---|---|
| [user-access](./user-access/README.md) | IAM permissions of the project | `account_admins` |
| [remote-state](./remote-state/README.md) | Bucket storing the OpenTofu state | `account_admins` |
| [network](./network/README.md) | VPC and DNS zones | `account_admins`, `admins` |
| [gke](./gke/README.md) | GKE clusters | `account_admins`, `admins` |

## Getting started

### 1. Install the tools

- [OpenTofu](https://opentofu.org/docs/intro/install/) (>= 1.6). The Makefiles run `tofu`, not `terraform`.
- [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) (>= 464.0.0)
- `kubectl` and the GKE auth plugin, only to connect to the clusters: `gcloud components install gke-gcloud-auth-plugin`
  (if gcloud was installed with a package manager, install the plugin with the same package manager)
- `make`

### 2. Request access

Access is granted with a Google account, by an existing account admin, through the [user-access module](./user-access/README.md#add-a-new-user).
Ask one of the account admins listed in [default.tfvars.redacted](./user-access/vars/default.tfvars.redacted) and provide:

- The **primary email** of your Google account. If you give an alternate email of the account, GCP grants the access
  to the primary email and OpenTofu fails with `Provider produced inconsistent result after apply`.
- The access you need:
  - `account_admins`: apply all modules, including IAM and the remote state.
  - `admins`: apply the network and GKE modules.
  - `k8s_admins` / `k8s_viewers`: connect to the GKE clusters only.

**WARNING:** `account_admins` and `admins` give a lot of permissions in the project that are not restricted to the GKE clusters.

### 3. Log in

Every module has a `make login` target. Log in with the Google account that was granted access:

```
make login
```

It runs both logins used by the modules:

- `gcloud auth login`: used by the `gcloud` CLI (user-access tfvars, cluster credentials).
- `gcloud auth application-default login`: Application Default Credentials, used by OpenTofu.

Optionally, set the default project of the `gcloud` CLI: `gcloud config set project argo-demo-apps`.
The warning `Cannot find a quota project to add to ADC` can be ignored, the provider configuration sets the project.

### 4. Make a change

1. Branch from an up-to-date `master` and make your change.
2. In the module directory, run `make plan` and review the plan. Make sure it only contains the expected changes: a plan
   from an outdated branch reverts changes applied by others.
3. Open a PR, including the relevant plan output (redact personal emails).
4. Once the PR is approved, run `make apply` and merge the PR right away, so that `master` always matches what is deployed.

Each module README describes its own commands and specifics.

## New project deployment

**Only required to provision a new GCP project.**

The modules can be applied independently. In a new project, they must be deployed in the following order:

1. User Access (requires update after the Remote State deployment)
2. Remote State
3. Network
4. GKE

Once a cluster has been provisioned, Argo CD is used to deploy applications into it.

### [User access](./user-access/README.md)

The user access module manages users permissions to the GCP project.

### [Remote state](./remote-state/README.md)

The remote state module creates a remote state storage that can be used as a state backend.

### [Network](./network/README.md)

The network module creates the necessary VPC and DNS Zones that will be used by the GKE clusters.

### [GKE](./gke/README.md)

The GKE module provisions one or more GKE clusters.

## Argo CD deployment

After the GKE cluster is deployed, you can deploy Argo CD on it and use Applications resources to provision other
components. Some components that are dependencies for Argo CD to work properly, such as Certificate Manager, will
need to be deployed manually first.

```
kubectl apply -k cluster-config -n kube-system
kubectl apply -k cert-manager -n cert-manager
kubectl apply -k argocd -n argocd
// If the apply for argocd fails, run it again. It might fail the first time due to missing CRDs

// Before applying the Applications, you might need to update the repoURL and targetRevision
// if you are working on custom branch
kubectl apply -k argoproj -n argocd
```
