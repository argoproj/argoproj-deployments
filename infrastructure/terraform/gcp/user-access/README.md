# User Access module

Manages IAM permissions in the GCP project.

## Requirements

- OpenTofu (>= 1.6)
- GCloud CLI (>= 464.0.0)

## Usage

In this module, you can use the `account_admins` and `admins` variables to give the necessary permissions in the GCP project to deploy the different terraform modules for Argo.

For Kubernetes access only, you can use the `k8s_admins` and `k8s_viewers` variables. This will give Kubernetes access to all clusters in the Argo projects.
Currently, there is no RBAC configured within the GKE clusters.

The tfvars contain **personal emails**, so they are **not committed** to this repository. The source of truth is a copy
stored in the remote state bucket at `gs://7612a8-argoproj-bucket-tfstate/tf/user-access/vars/default.tfvars`. The bucket is
versioned and KMS-encrypted, and only project admins can read it, so its object history records who had access and when.
`vars/default.tfvars.redacted` lists the current admins by name for public reference.

The Makefile keeps the local file and the bucket copy in sync:

- `make pull-vars` downloads the current tfvars and records its generation (version).
- `make plan` fails if the bucket copy changed since you pulled, shows the access changes compared to the bucket copy, and plans with a snapshot of your local file.
- `make apply` applies the plan, then uploads that same snapshot. The upload only succeeds if nobody else updated the bucket copy in the meantime.

### Initialization

**These steps are only required the first time this module is initialized in a GCP project.**

To initialize the permission, the module needs to be deployed locally, then imported in the remote state.

1. First, run the `./user-access` module without specifying a `state_bucket`. Add your user as part of the `account_admins` list. This requires at least the permissions from the roles `roles/iam.roleAdmin` and `roles/resourcemanager.projectIamAdmin` to be already given to the current user in the project.
2. After the module is applied, you need to create the remote state. Follow the instructions in the [remote-state module](../remote-state/README.md).
3. When the remote state is created, update the variable `state_bucket`, and add the `backend` configuration to the `terraform.tf` file.
4. Finally, run `make plan`. It will ask you if you want to migrate your local state file to the remote state. Enter `yes`. Delete the local state files on success.

### Add a new user

1. Log in with a user that is currently an admin: `make login`
2. Download the current tfvars: `make pull-vars`
3. Add the email address of the new user to the corresponding list of permissions in `vars/default.tfvars` (e.g. `account_admins` for admin permissions, `k8s_admins` for Kubernetes admin permissions, etc.)
4. Add the user's name to `vars/default.tfvars.redacted` and open a PR with that change
5. Proceed to "Deploy changes"

### Deploy changes

To apply changes to the module, log in with a user that is currently an admin and run the following commands

```
make pull-vars  # skip if you already pulled and edited the file

make plan

make apply
```

### Bootstrap the remote tfvars

**Only required once, if the tfvars are not in the bucket yet.** Rebuild `vars/default.tfvars` from the current state
(`tofu state list`), then run `make init-vars` followed by `make plan` and `make apply`. The apply uploads the file as
the first version.
