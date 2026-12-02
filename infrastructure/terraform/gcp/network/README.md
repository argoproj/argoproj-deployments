# Network module

This module creates a VPC and DNS zone that can be used by GKE clusters.

## Requirements

- OpenTofu (>= 1.6)
- GCloud CLI (>= 464.0.0)
- Permissions: `admins` or `account_admins` in the [user-access module](../user-access/README.md)

## Usage

### Deploy changes

Follow [Getting started](../README.md#getting-started) to get access, install the tools and learn the change workflow. Then run:

```
make login

make plan

make apply
```
