# s1-agent ECS (EC2) Terraform snippet

The `hashicorp/aws` provider is pinned to an exact version in `versions.tf`, and its
hashes are locked in `.terraform.lock.hcl`. Initialise with the lockfile read-only so
Terraform never selects or downloads a different provider build:

```sh
terraform init -lockfile=readonly
# or: export TF_CLI_ARGS_init=-lockfile=readonly
```

Do not run `terraform init -upgrade`, and do not regenerate the lockfile from a fresh
`init`. If you need a different provider version, verify the new lockfile's hashes
before using it.
