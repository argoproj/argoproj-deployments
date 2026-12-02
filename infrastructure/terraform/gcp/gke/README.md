# GKE Cluster module

Create GKE clusters

## Requirements

- OpenTofu (>= 1.6)
- GCloud CLI (>= 464.0.0)
- Permissions: `admins` or `account_admins` in the [user-access module](../user-access/README.md)
- An existing VPC, created by the [network module](../network/README.md)

## Known Issues

- The cluster cannot be updated it's `private_cluster_config` after creation due to https://github.com/terraform-google-modules/terraform-google-kubernetes-engine/issues/1876

## Usage

To create a new cluster, add a file under the `vars/` folder and use the cluster name as the file name.
The cluster can be deployed by specifying the `CLUSTER` variable to the Make commands.

### Deploy changes

Follow [Getting started](../README.md#getting-started) to get access, install the tools and learn the change workflow. Then run:

```
make login

CLUSTER=argo-demo-apps make plan
CLUSTER=argo-demo-apps make apply
```

## Connecting to the cluster

Connecting requires `kubectl`, the `gke-gcloud-auth-plugin` and `k8s_admins`, `k8s_viewers`, `admins` or `account_admins` access.
Run the following command to update your kubeconfig:

```
gcloud container clusters get-credentials argo-demo-apps --region us-central1 --project argo-demo-apps
```
