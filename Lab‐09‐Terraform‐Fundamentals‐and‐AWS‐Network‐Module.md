
# Lab 09 – Terraform Fundamentals and AWS Network Infrastructure

## 1. Lab Overview

This lab introduces Infrastructure as Code (IaC) using Terraform and AWS.

The objective is to understand how to provision, manage, validate and refactor AWS networking infrastructure using reusable Terraform configurations.

### Learning Objectives

- Understand Terraform architecture and workflow
- Install and configure Terraform
- Configure the AWS provider
- Create an AWS VPC
- Deploy public and private subnets
- Configure Internet Gateway and route tables
- Configure AWS Security Groups
- Deploy an EC2 instance
- Understand Terraform variables, outputs and locals
- Understand Terraform state and drift detection
- Build reusable Terraform modules
- Migrate existing Terraform resources into modules using moved blocks
- Validate infrastructure changes before applying them

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Cloud Platform | AWS |
| Execution Environment | AWS CloudShell |
| Terraform Version | 1.17.2 |
| AWS Provider | hashicorp/aws 6.74.0 |
| AWS Region | us-east-1 |
| Operating Environment | Linux |
| Instance Type | t2.micro |
| AMI | Amazon Linux 2 |

## 3. Terraform Installation

Terraform was installed in AWS CloudShell using the official HashiCorp release archive.

### Verify Terraform

```bash
terraform version
```

Expected output:

```text
Terraform v1.17.2
```

### Terraform Installation Concepts

- Download the official Terraform binary.
- Verify the SHA256 checksum.
- Extract the binary.
- Install it in the user's executable path.
- Verify the installed version.

## 4. Terraform Project Structure

The project uses separate Terraform files to organize infrastructure resources.

```text
09-terraform-fundamentals/
│
├── providers.tf
├── variables.tf
├── terraform.tfvars
├── locals.tf
├── main.tf
├── subnets.tf
├── internet-gateway.tf
├── route-tables.tf
├── route-associations.tf
├── private-route-table.tf
├── security-groups.tf
├── ec2.tf
├── outputs.tf
├── moved.tf
│
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        ├── subnets.tf
        ├── internet-gateway.tf
        ├── route-tables.tf
        └── route-associations.tf
```

The final root configuration keeps the EC2 instance and Security Group at the root level. The VPC and associated networking resources are managed through the network module.

## 5. Configure AWS Provider

The AWS provider allows Terraform to communicate with AWS APIs.

Example configuration:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = "Network-Cloud-DevOps-Labs"
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }
}
```

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

This command confirms the AWS identity and account associated with the CloudShell session.

## 6. Configure Terraform Variables

Variables allow reusable configuration without hardcoding values in every resource.

Example:

```hcl
variable "vpc_cidr" {
  description = "CIDR range for the network lab VPC"
  type        = string
  default     = "10.10.0.0/16"
}

variable "public_subnet_cidr" {
  description = "CIDR range for the public subnet"
  type        = string
  default     = "10.10.1.0/24"
}

variable "private_subnet_cidr" {
  description = "CIDR range for the private subnet"
  type        = string
  default     = "10.10.2.0/24"
}

variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "KodeKloud-Sandbox"
}
```

### terraform.tfvars

```hcl
vpc_cidr            = "10.10.0.0/16"
public_subnet_cidr  = "10.10.1.0/24"
private_subnet_cidr = "10.10.2.0/24"

aws_region  = "us-east-1"
environment = "KodeKloud-Sandbox"
```

## 7. Create AWS VPC

The VPC provides an isolated networking environment in AWS.

```hcl
resource "aws_vpc" "network_lab" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(
    local.common_tags,
    {
      Name = "${local.name_prefix}-vpc"
    }
  )
}
```

### Configuration

- VPC CIDR: 10.10.0.0/16
- DNS support: Enabled
- DNS hostnames: Enabled

## 8. Create Public and Private Subnets

### Public Subnet

```hcl
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.network_lab.id
  cidr_block              = var.public_subnet_cidr
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true

  tags = {
    Name        = "terraform-network-lab-public-subnet"
    Type        = "Public"
    Environment = var.environment
  }
}
```

### Private Subnet

```hcl
resource "aws_subnet" "private" {
  vpc_id                  = aws_vpc.network_lab.id
  cidr_block              = var.private_subnet_cidr
  availability_zone       = "us-east-1b"
  map_public_ip_on_launch = false

  tags = {
    Name        = "terraform-network-lab-private-subnet"
    Type        = "Private"
    Environment = var.environment
  }
}
```

### Subnet Design

| Subnet | CIDR | Availability Zone | Public IP |
|---|---|---|---|
| Public | 10.10.1.0/24 | us-east-1a | Enabled |
| Private | 10.10.2.0/24 | us-east-1b | Disabled |

## 9. Internet Gateway

The Internet Gateway provides an internet connectivity target for resources in the VPC.

```hcl
resource "aws_internet_gateway" "network_lab_igw" {
  vpc_id = aws_vpc.network_lab.id

  tags = {
    Name = "terraform-network-lab-igw"
  }
}
```

## 10. Public Route Table

The public route table contains a default route to the Internet Gateway.

```hcl
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.network_lab.id

  tags = {
    Name = "terraform-network-lab-public-rt"
    Type = "Public"
  }
}

resource "aws_route" "public_internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.network_lab_igw.id
}
```

## 11. Private Route Table

The private route table contains the VPC-local route only.

```hcl
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.network_lab.id

  tags = {
    Name = "terraform-network-lab-private-rt"
    Type = "Private"
  }
}
```

No NAT Gateway or internet default route was configured in this lab.

## 12. Route Table Associations

Associate the public subnet with the public route table:

```hcl
resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

Associate the private subnet with the private route table:

```hcl
resource "aws_route_table_association" "private" {
  subnet_id      = aws_subnet.private.id
  route_table_id = aws_route_table.private.id
}
```

### Network Traffic Flow

Public subnet:

```text
EC2 Instance
     |
     v
Public Subnet
     |
     v
Public Route Table
     |
     | 0.0.0.0/0
     v
Internet Gateway
     |
     v
Internet
```

Private subnet:

```text
Private Workload
       |
       v
Private Subnet
       |
       v
Private Route Table
       |
       v
VPC Local Route
```

## 13. Configure AWS Security Group

The Security Group controls inbound and outbound traffic for the EC2 instance.

```hcl
resource "aws_security_group" "network_lab" {
  name        = "${local.name_prefix}-sg"
  description = "Terraform managed network lab security group"
  vpc_id      = aws_vpc.network_lab.id

  ingress {
    description = "Allow HTTPS from VPC"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
  }

  ingress {
    description = "Allow SSH from public subnet"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.public_subnet_cidr]
  }

  egress {
    description = "Allow outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### Security Policy

| Direction | Protocol | Port | Source / Destination |
|---|---|---|---|
| Inbound | TCP | 443 | 10.10.0.0/16 |
| Inbound | TCP | 22 | 10.10.1.0/24 |
| Outbound | All | All | 0.0.0.0/0 |

SSH is not exposed directly to the internet.

## 14. Deploy EC2 Instance

```hcl
resource "aws_instance" "network_lab" {
  ami                    = "ami-0c02fb55956c7d316"
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.network_lab.id]

  associate_public_ip_address = true

  tags = {
    Name = "terraform-network-lab-ec2"
    Role = "Network-Lab-Server"
  }
}
```

The instance was deployed in the public subnet.

## 15. Terraform Outputs

Outputs expose useful infrastructure information after deployment.

Example:

```hcl
output "vpc_id" {
  description = "ID of the network lab VPC"
  value       = aws_vpc.network_lab.id
}

output "public_subnet_id" {
  description = "ID of the public subnet"
  value       = aws_subnet.public.id
}

output "private_subnet_id" {
  description = "ID of the private subnet"
  value       = aws_subnet.private.id
}

output "ec2_instance_id" {
  description = "ID of the network lab EC2 instance"
  value       = aws_instance.network_lab.id
}

output "ec2_public_ip" {
  description = "Public IP address of the EC2 instance"
  value       = aws_instance.network_lab.public_ip
}
```

Useful commands:

```bash
terraform output
terraform output vpc_id
terraform output ec2_public_ip
```

## 16. Terraform Locals and Common Tags

Locals help avoid repeating expressions and common configuration values.

```hcl
locals {
  name_prefix = "terraform-network-lab"

  environment_type = var.environment == "Production" ? "prod" : "non-prod"

  common_tags = {
    Project         = "Network-Cloud-DevOps-Labs"
    Environment     = var.environment
    EnvironmentType = local.environment_type
    ManagedBy       = "Terraform"
  }
}
```

### Concepts Practised

- Local values
- Conditional expressions
- The merge() function
- Reusable resource naming
- Consistent resource tagging

## 17. Terraform Workflow

The standard Terraform workflow used in the lab:

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

### Command Explanation

| Command | Purpose |
|---|---|
| terraform init | Initialize working directory and providers |
| terraform fmt | Format configuration files |
| terraform validate | Validate configuration syntax |
| terraform plan | Preview infrastructure changes |
| terraform apply | Apply approved changes |
| terraform output | Display output values |
| terraform state list | List tracked resources |
| terraform state show | Inspect a resource in state |

## 18. Terraform State Management

Terraform state tracks the relationship between configuration resources and actual infrastructure.

Inspect state:

```bash
terraform state list
```

Inspect a specific resource:

```bash
terraform state show aws_instance.network_lab
```

Create a protected state backup:

```bash
umask 077
terraform state pull > terraform-state-backup.json
```

Terraform state can contain sensitive information. Never commit state files or state backups to a public repository.

## 19. Terraform Drift Detection

Drift occurs when real infrastructure changes outside Terraform.

In this lab, an EC2 Name tag was changed using AWS CLI.

Terraform detected the difference during:

```bash
terraform plan
```

Terraform showed the difference between the actual AWS resource and the declared configuration.

The configuration was then reapplied:

```bash
terraform apply
```

A final plan confirmed that the infrastructure matched the Terraform configuration.

## 20. Reusable Terraform Modules

A Terraform module is a collection of Terraform configuration files that can be reused.

The network module was created under:

```text
modules/network/
├── main.tf
├── variables.tf
├── outputs.tf
├── subnets.tf
├── internet-gateway.tf
├── route-tables.tf
└── route-associations.tf
```

### Module Inputs

The module accepts:

- vpc_cidr
- public_subnet_cidr
- private_subnet_cidr
- environment
- name_prefix
- common_tags

### Module Outputs

The module exports:

- vpc_id
- vpc_cidr
- public_subnet_id
- private_subnet_id
- internet_gateway_id

### Root Module Call

```hcl
module "network" {
  source = "./modules/network"

  vpc_cidr            = var.vpc_cidr
  public_subnet_cidr  = var.public_subnet_cidr
  private_subnet_cidr = var.private_subnet_cidr
  environment         = var.environment

  name_prefix = local.name_prefix
  common_tags = local.common_tags
}
```

### Benefits of Modules

- Reusable infrastructure code
- Better organization
- Easier maintenance
- Consistent resource configurations
- Improved scalability
- Separation of infrastructure components

## 21. Migrating Existing Resources into a Module

An important practical exercise was migrating existing AWS networking resources into a reusable Terraform module without recreating the deployed infrastructure.

### Original Resource Address

```text
aws_vpc.network_lab
```

### New Resource Address

```text
module.network.aws_vpc.network_lab
```

Terraform sees these as different resource addresses.

To preserve the existing resources, Terraform moved blocks were used.

### Example moved Block

```hcl
moved {
  from = aws_vpc.network_lab
  to   = module.network.aws_vpc.network_lab
}
```

Nine moved blocks were created for:

1. VPC
2. Public subnet
3. Private subnet
4. Internet Gateway
5. Public route table
6. Public internet route
7. Public route table association
8. Private route table
9. Private route table association

### Migration Process

1. Back up the existing Terraform state.
2. Create the reusable network module.
3. Define module inputs and outputs.
4. Update root resource references.
5. Create moved blocks.
6. Remove old root-level network resource declarations.
7. Add the module call.
8. Run terraform init.
9. Run terraform validate.
10. Generate and inspect terraform plan.
11. Apply the approved migration plan.
12. Verify Terraform state and final plan.

### Migration Plan Result

```text
Plan: 0 to add, 0 to change, 0 to destroy.
```

Apply result:

```text
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
```

Final verification:

```text
No changes. Your infrastructure matches the configuration.
```

All nine networking resources retained their original AWS IDs.

## 22. Final AWS Infrastructure

The deployed infrastructure included:

| Resource | Configuration |
|---|---|
| VPC | 10.10.0.0/16 |
| Public subnet | 10.10.1.0/24 |
| Private subnet | 10.10.2.0/24 |
| Internet Gateway | Attached to VPC |
| Public route table | Default route to IGW |
| Private route table | Local route only |
| Security Group | HTTPS and restricted SSH |
| EC2 instance | t2.micro |

### AWS Resource IDs

| Resource | ID |
|---|---|
| VPC | vpc-0715252a405a46901 |
| Public subnet | subnet-03911b250150f489f |
| Private subnet | subnet-0bbe7f2f98b023666 |
| Internet Gateway | igw-05dfd13c87f40ff70 |
| Security Group | sg-0eac76d6d86219c24 |
| EC2 instance | i-0c6ae63694a548ae0 |

## 23. GitHub and Version Control

Lab 09 source code was committed to the learning repository.

Commit:

```text
2d518b4 Lab 09: Add Terraform fundamentals and reusable network module
```

Repository:

https://github.com/maheshi-netlab/network-cloud-devops-labs

Lab directory:

https://github.com/maheshi-netlab/network-cloud-devops-labs/tree/main/labs/09-terraform-fundamentals

A `.gitignore` file was created to exclude:

- Terraform state files
- Terraform variable files
- Terraform plans
- Local Terraform working directory
- State backups
- Local credentials and secrets

The provider lock file was retained in Git.

## 24. Terraform Security Best Practices

- Never expose AWS access keys or secret credentials.
- Never commit Terraform state files to public repositories.
- Keep state backups protected.
- Use `.gitignore` for state, plans and variable files.
- Avoid exposing SSH access to the internet.
- Restrict security group rules to required source networks.
- Review every Terraform plan before applying.
- Use version constraints for providers.
- Store production state remotely with appropriate access controls and locking.
- Use separate environments and state for production and non-production.

## 25. Cleanup and Cost Management

The AWS infrastructure created in this lab is still deployed.

Before finishing the exercise, review the resources:

```bash
terraform state list
terraform plan
```

To remove all resources managed by this lab, from the correct Terraform working directory:

```bash
terraform destroy
```

Review the destruction plan carefully before confirming.

Important:
- This destroys the EC2 instance, security group, VPC, subnets, Internet Gateway and route tables managed by this configuration.
- Confirm that no other workloads depend on these resources.
- Do not delete the Terraform state before the destroy operation.
- Verify AWS resources are removed after completion.

The Terraform state backup and source code should be retained securely.

## 26. Lab Completion Checklist

- [x] Install Terraform
- [x] Configure AWS provider
- [x] Create VPC
- [x] Create public and private subnets
- [x] Configure Internet Gateway
- [x] Configure public and private route tables
- [x] Configure route associations
- [x] Configure Security Group
- [x] Deploy EC2 instance
- [x] Practise variables and terraform.tfvars
- [x] Practise outputs
- [x] Practise locals and conditional expressions
- [x] Inspect Terraform state
- [x] Detect and correct infrastructure drift
- [x] Create reusable network module
- [x] Migrate nine resources using moved blocks
- [x] Verify zero infrastructure changes during migration
- [x] Commit source code to GitHub
- [ ] Complete AWS resource cleanup

## 27. Key Takeaways

This lab provided practical experience with Terraform and AWS infrastructure automation.

The most important achievement was migrating an existing AWS network infrastructure into a reusable Terraform module while preserving all deployed resource IDs.

These skills provide a foundation for advanced Terraform, remote state management, multi-environment deployments, cloud networking automation and Infrastructure as Code CI/CD pipelines.

---

**Lab 09 Status:** Terraform Fundamentals and AWS Network Module – Source Code Published.
