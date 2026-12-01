# Lab 10 – Advanced Terraform: Remote State, S3 Backend, State Locking and Workspaces

## 1. Overview

This lab explores advanced Terraform state management using Amazon S3 as a remote backend.

The objective is to understand how Terraform stores infrastructure state, migrates local state to remote storage, protects state with S3 versioning and encryption, manages concurrent operations through native S3 locking, and separates environments using Terraform workspaces.

**Cloud platform:** AWS  
**Region:** us-east-1  
**Terraform version:** 1.17.2  
**Remote backend:** Amazon S3  
**Locking mechanism:** Native S3 lockfile (`use_lockfile = true`)

## 2. Learning Objectives

By completing this lab, you will learn to:

- Understand Terraform state and its importance.
- Create a secure S3 bucket for remote state.
- Enable S3 versioning and server-side encryption.
- Block public access to the state bucket.
- Configure an S3 backend.
- Migrate local state to remote state.
- Understand Terraform state locking.
- Create and manage Terraform workspaces.
- Separate development and QA state.
- Download and inspect state backups.
- Retrieve historical state versions.
- Protect Terraform state and sensitive files from Git commits.

## 3. Architecture

### Terraform remote state architecture

    Developer / Terraform CLI
             |
             | terraform init / plan / apply
             |
             v
       Terraform Backend
             |
             v
        Amazon S3 Bucket
             |
             +-- lab10/terraform.tfstate
             |
             +-- env:/dev/lab10/terraform.tfstate
             |
             +-- env:/qa/lab10/terraform.tfstate
             |
             +-- S3 Version History
             |
             +-- Native Lockfile
                 terraform.tfstate.tflock

### Key components

| Component | Purpose |
|---|---|
| Terraform CLI | Executes infrastructure operations |
| S3 backend | Stores Terraform state remotely |
| S3 versioning | Preserves historical state versions |
| AES256 encryption | Protects stored state data |
| S3 public access block | Prevents public bucket access |
| S3 lockfile | Coordinates concurrent Terraform operations |
| Workspaces | Maintain separate state instances |

## 4. Step 1 – Prepare the Terraform Configuration

Create the working directory:

```bash
mkdir -p labs/10-terraform-advanced
cd labs/10-terraform-advanced
```

Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

resource "random_string" "lab_id" {
  length  = 8
  special = false
  upper   = false
}

resource "random_string" "environment_id" {
  length  = 6
  special = false
  upper   = false

  keepers = {
    workspace = terraform.workspace
  }
}

output "workspace_name" {
  value = terraform.workspace
}

output "environment_id" {
  value = random_string.environment_id.result
}

output "lab_description" {
  value = "Advanced Terraform workspace and remote state lab"
}
```

Initialize Terraform:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Generate a plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Confirm the state file:

```bash
ls -lh terraform.tfstate
terraform state list
terraform output
```

At this stage, Terraform uses local state.

## 5. Step 2 – Create the S3 Backend Bucket

Set the AWS region:

```bash
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION=us-east-1
```

Define a globally unique bucket name:

```bash
export BUCKET_NAME="YOUR_UNIQUE_BUCKET_NAME"
```

Create the bucket:

```bash
aws s3api create-bucket \
  --bucket "$BUCKET_NAME" \
  --region us-east-1
```

### Enable bucket versioning

```bash
aws s3api put-bucket-versioning \
  --bucket "$BUCKET_NAME" \
  --versioning-configuration Status=Enabled
```

Verify:

```bash
aws s3api get-bucket-versioning \
  --bucket "$BUCKET_NAME"
```

### Enable server-side encryption

```bash
aws s3api put-bucket-encryption \
  --bucket "$BUCKET_NAME" \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

Verify:

```bash
aws s3api get-bucket-encryption \
  --bucket "$BUCKET_NAME"
```

### Block public access

```bash
aws s3api put-public-access-block \
  --bucket "$BUCKET_NAME" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Verify:

```bash
aws s3api get-public-access-block \
  --bucket "$BUCKET_NAME"
```

**Security checks:**

- Versioning enabled.
- AES256 encryption enabled.
- All four public access block settings enabled.

## 6. Step 3 – Configure the S3 Backend

Create `backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket       = "YOUR_UNIQUE_BUCKET_NAME"
    key          = "lab10/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

For a reusable repository, the committed configuration can use a partial backend block:

```hcl
terraform {
  backend "s3" {}
}
```

Supply the actual bucket during initialization:

```bash
terraform init \
  -backend-config="bucket=YOUR_UNIQUE_BUCKET_NAME" \
  -backend-config="key=lab10/terraform.tfstate" \
  -backend-config="region=us-east-1" \
  -backend-config="encrypt=true" \
  -backend-config="use_lockfile=true"
```

**Important:** If you already initialized a different backend, Terraform may ask to migrate state. Do not reinitialize casually. Review the backend change and choose the appropriate migration procedure.

## 7. Step 4 – Migrate Local State to S3

For this lab, the local state was migrated using:

```bash
terraform init -migrate-state
```

Terraform prompts for confirmation.

Review the prompt and confirm the migration when the source and destination are correct.

Verify the remote state object:

```bash
aws s3 ls "s3://$BUCKET_NAME/lab10/"
```

Check the Terraform state:

```bash
terraform state list
terraform output
```

The existing resource should remain in the state after migration. Migration should not recreate the resource.

**Important:** Do not delete the original local state or backups until remote state has been verified.

## 8. Step 5 – Understand Terraform State Locking

Terraform locking prevents multiple operations from modifying the same state simultaneously.

The backend uses:

```hcl
use_lockfile = true
```

Terraform creates a temporary lock object alongside the state object.

Example:

```text
lab10/terraform.tfstate
lab10/terraform.tfstate.tflock
```

The lock object is normally removed after the operation completes.

### Commands

Run a plan:

```bash
terraform plan
```

Use a lock timeout:

```bash
terraform plan -lock-timeout=60s
```

Disable locking only for carefully controlled recovery operations:

```bash
terraform plan -lock=false
```

**Warning:** Avoid disabling state locking in normal operations. It can allow concurrent modifications and state corruption.

### Lab observation

The native S3 lockfile configuration was enabled and Terraform operations used the backend.

A concurrent lock-conflict scenario was not conclusively demonstrated during this lab. Therefore, do not treat that specific concurrency test as verified.

## 9. Step 6 – Terraform Workspaces

Terraform workspaces allow multiple state instances to use the same configuration.

List workspaces:

```bash
terraform workspace list
```

Create the development workspace:

```bash
terraform workspace new dev
```

Check the active workspace:

```bash
terraform workspace show
```

Apply:

```bash
terraform apply
```

Create QA:

```bash
terraform workspace new qa
```

Apply:

```bash
terraform apply
```

Switch between environments:

```bash
terraform workspace select dev
terraform workspace select qa
terraform workspace select default
```

### Workspace state separation

| Workspace | S3 state key |
|---|---|
| default | `lab10/terraform.tfstate` |
| dev | `env:/dev/lab10/terraform.tfstate` |
| qa | `env:/qa/lab10/terraform.tfstate` |

List remote state objects:

```bash
aws s3 ls "s3://$BUCKET_NAME/" --recursive
```

### Lab results

| Workspace | Environment ID | Lab ID |
|---|---|---|
| default | Not created in the original default state | c3qwtqdt |
| dev | eofxrn | jzgssfqm |
| qa | 4y52r5 | ivxqjnbv |

The values are generated examples from this sandbox session. Your results will differ.

**Important:** Workspaces separate Terraform state instances, but they do not provide complete security or access isolation. For production environments with different permissions or ownership, consider separate backend configurations and accounts.

## 10. Step 7 – State Backup

Create a backup directory:

```bash
mkdir -p state-backups
```

Download the default state:

```bash
aws s3 cp \
  "s3://$BUCKET_NAME/lab10/terraform.tfstate" \
  state-backups/default.tfstate
```

Download the dev state:

```bash
aws s3 cp \
  "s3://$BUCKET_NAME/env:/dev/lab10/terraform.tfstate" \
  state-backups/dev.tfstate
```

Download the QA state:

```bash
aws s3 cp \
  "s3://$BUCKET_NAME/env:/qa/lab10/terraform.tfstate" \
  state-backups/qa.tfstate
```

Inspect the backups:

```bash
ls -lh state-backups/
```

Inspect state resources:

```bash
terraform show state-backups/qa.tfstate
```

For JSON inspection:

```bash
terraform show -json state-backups/qa.tfstate
```

Never commit these state backups to GitHub.

## 11. Step 8 – Retrieve Historical S3 State Versions

S3 versioning makes it possible to retrieve an earlier version of the state object.

List versions:

```bash
aws s3api list-object-versions \
  --bucket "$BUCKET_NAME" \
  --prefix "env:/qa/lab10/terraform.tfstate"
```

Copy the required VersionId from the output.

Download the historical version:

```bash
aws s3api get-object \
  --bucket "$BUCKET_NAME" \
  --key "env:/qa/lab10/terraform.tfstate" \
  --version-id "YOUR_VERSION_ID" \
  /tmp/qa-previous.tfstate
```

Inspect it:

```bash
terraform show /tmp/qa-previous.tfstate
```

### Lab observation

An earlier QA state version was downloaded and inspected successfully.

It contained the earlier outputs and did not contain the later `lab_description` output.

The current remote state was not overwritten.

**Recovery safety:** Historical state retrieval is not the same as restoring live state. Before restoring any state, stop concurrent Terraform activity, verify the correct workspace and backend, preserve the current state, and follow a reviewed recovery procedure.

## 12. Step 9 – Git Security and .gitignore

Terraform state contains infrastructure metadata and may contain sensitive values.

Add these exclusions to `.gitignore`:

```gitignore
# Terraform working directory
**/.terraform/*

# Terraform state
*.tfstate
*.tfstate.*
*.tfstate.backup

# Terraform variables
*.tfvars
*.tfvars.json

# Terraform plans
*.tfplan
*.plan

# Terraform state locks
*.tflock

# Local state backups
state-backups/

# Cloud credentials
.aws/
*.pem
*.key
.env
.env.*
```

Check ignored files:

```bash
git check-ignore -v \
  labs/10-terraform-advanced/terraform.tfstate \
  labs/10-terraform-advanced/state-backups/qa.tfstate
```

The provider lock file should be committed:

```text
.terraform.lock.hcl
```

It records provider selections and checksums for reproducible initialization.

Do not commit:

- Terraform state files.
- State backups.
- Cloud credentials.
- Sensitive `.tfvars` files.
- Saved plan files containing sensitive data.

## 13. Troubleshooting

| Issue | Possible cause | Recommended check |
|---|---|---|
| Backend initialization fails | Incorrect bucket or region | Check backend configuration and AWS region |
| AccessDenied | Insufficient IAM permissions | Review S3 bucket and object permissions |
| State migration prompt | Backend configuration changed | Review source and destination before confirming |
| State lock error | Another Terraform operation holds the lock | Check active operations and wait |
| Workspace shows unexpected resources | Wrong workspace selected | Run `terraform workspace show` |
| State object not found | Incorrect workspace key | List S3 objects recursively |
| Historical state download fails | Incorrect VersionId or object key | List object versions again |
| Terraform plan proposes unexpected changes | Wrong state or configuration | Verify workspace, backend, and state |

## 14. Important Terraform Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize Terraform |
| `terraform init -migrate-state` | Migrate existing state |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform state list` | List tracked resources |
| `terraform state show RESOURCE` | Inspect a resource |
| `terraform output` | Display outputs |
| `terraform workspace list` | List workspaces |
| `terraform workspace show` | Show active workspace |
| `terraform workspace new NAME` | Create workspace |
| `terraform workspace select NAME` | Switch workspace |
| `terraform force-unlock LOCK_ID` | Remove a stale lock after careful verification |

## 15. Cleanup and Cost Management

Before closing the sandbox:

1. Confirm the active workspace.
2. Review resources in every workspace.
3. Destroy any managed resources that were created.
4. Verify the state and resource status.
5. Preserve any required state backups.
6. Remove temporary resources only after verifying they are no longer needed.

Example:

```bash
terraform workspace select qa
terraform destroy
```

Repeat for `dev` and, if applicable, `default`.

**Important:** The Lab 10 S3 bucket was created specifically for the sandbox. Do not reuse it in a new sandbox. If you decide to delete the bucket, first verify that all required state backups and historical versions have been preserved and that no Terraform environment still depends on it. Deleting a versioned bucket requires handling its object versions and delete markers.

## 16. Lab Completion Checklist

- [x] Terraform initialized and validated.
- [x] Local state created.
- [x] S3 backend bucket created.
- [x] S3 versioning enabled.
- [x] AES256 encryption enabled.
- [x] Public access blocked.
- [x] Local state migrated to S3.
- [x] Native S3 lockfile configured.
- [x] Dev and QA workspaces created.
- [x] Workspace-specific state verified.
- [x] State backups downloaded and inspected.
- [x] Historical QA state version retrieved.
- [x] Git exclusions configured.
- [x] Lab documentation added.
- [x] Lab source committed and pushed to GitHub.

## 17. GitHub Repository

**Repository:**  
https://github.com/maheshi-netlab/network-cloud-devops-labs

**Lab 10 source:**  
https://github.com/maheshi-netlab/network-cloud-devops-labs/tree/main/labs/10-terraform-advanced

**Commit:** `8f23768` – Lab 10: Add advanced Terraform remote state and workspaces

## 18. Key Takeaways

Lab 10 demonstrates how to move beyond local Terraform state and adopt remote state management.

Key engineering lessons:

1. Remote state centralizes infrastructure state storage.
2. S3 versioning provides historical state recovery options.
3. Encryption and public access blocking are important state-storage safeguards.
4. Native S3 lockfiles help coordinate Terraform operations.
5. Workspaces provide separate state instances for environments.
6. State backups must be protected and excluded from source control.
7. Historical state retrieval should be tested without overwriting live state.
8. Backend configuration and workspace selection must be verified before infrastructure changes.

**Next Lab:** Lab 11 – Advanced AWS Networking with Reusable Terraform Modules.

Planned focus: VPC modules, public and private subnets, route tables, Internet Gateway, Security Groups, optional NAT Gateway, and dev/QA environment separation.

---

*Learning by building, validating, troubleshooting, documenting, and continuously improving practical engineering skills.*