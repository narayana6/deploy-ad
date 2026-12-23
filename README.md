# 🚀 Terraform on AWS – Enterprise Infrastructure Automation

**Designing, provisioning and managing scalable AWS infrastructure using Terraform and Infrastructure as Code (IaC).**

![Terraform](https://img.shields.io/badge/Terraform-Infrastructure_as_Code-7B42BC?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
![VPC](https://img.shields.io/badge/AWS-VPC-FF9900?logo=amazonaws)
![EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws)
![EKS](https://img.shields.io/badge/Amazon-EKS-FF9900?logo=amazoneks)
![RDS](https://img.shields.io/badge/Amazon-RDS-527FFF?logo=amazonaws)
![S3](https://img.shields.io/badge/Amazon-S3-569A31?logo=amazons3)
![GitHub](https://img.shields.io/badge/GitHub-Source_Control-181717?logo=github)

---

## 📌 1. Project Overview

This project demonstrates end-to-end AWS infrastructure provisioning and management using Terraform.

Terraform is used to automate infrastructure creation, modification and destruction through reusable, version-controlled configuration files.

The project follows a modular infrastructure design, where AWS components are organized into separate Terraform working directories.

### Project objectives

- Automate AWS infrastructure provisioning.
- Implement Infrastructure as Code.
- Create reusable Terraform configurations.
- Build secure AWS networking.
- Provision EC2, RDS and EKS infrastructure.
- Configure Application Load Balancer and ACM.
- Manage container repositories using ECR.
- Implement remote Terraform state.
- Configure state locking and recovery.
- Integrate Terraform with Jenkins and GitHub Actions.
- Implement infrastructure validation and security checks.
- Understand infrastructure lifecycle and dependency management.

## 🏗️ 2. AWS Infrastructure Architecture

```mermaid
flowchart TD
    DEV[Developer] --> GIT[GitHub]
    GIT --> TF[Terraform]
    TF --> VPC[VPC]
    VPC --> PUB[Public Subnets]
    VPC --> PRI[Private Subnets]
    PUB --> NAT[NAT Gateway]
    PUB --> BAS[Bastion EC2]
    PRI --> EKS[EKS Cluster]
    PRI --> DB[RDS Database]
    EKS --> ALB[Application Load Balancer]
    ACM[ACM Certificate] --> ALB
    ECR[Amazon ECR] --> EKS
    TF --> S3[S3 Remote State]
    S3 --> LOCK[State Locking]
    CI[Jenkins / GitHub Actions] --> TF
```

### Infrastructure components

| Component | AWS service | Purpose |
|---|---|---|
| Network | VPC | Isolated cloud network |
| Subnets | Public and private | Network segmentation |
| Internet access | Internet Gateway | Public connectivity |
| Outbound access | NAT Gateway | Private subnet internet access |
| Compute | EC2 | Virtual machines |
| Administration | Bastion Host | Controlled SSH access |
| Database | RDS | Managed relational database |
| Kubernetes | EKS | Container orchestration |
| Load balancing | ALB | Application traffic routing |
| Certificates | ACM | TLS/SSL certificates |
| Container registry | ECR | Docker image storage |
| Remote state | S3 | Terraform state storage |
| State locking | S3 lockfile or legacy DynamoDB | Concurrent operation protection |

## 🛠️ 3. Technology Stack

| Technology | Usage |
|---|---|
| Terraform | Infrastructure as Code |
| AWS | Cloud platform |
| AWS CLI | AWS administration |
| Git | Version control |
| GitHub | Source code repository |
| Jenkins | CI/CD automation |
| GitHub Actions | CI/CD automation |
| Linux | Administration |
| HCL | Terraform configuration language |
| Amazon S3 | Remote state |
| IAM | Access management |
| Helm | Kubernetes package management |
| Kubernetes | Container orchestration |

## 📂 4. Repository Structure

The infrastructure is organized into separate numbered Terraform directories.

```text
terraform-aws-project/
│
├── README.md
│
├── 00-vpc/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── provider.tf
│   ├── versions.tf
│   └── backend.tf
│
├── 10-sg/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.tf
│
├── 20-bastion/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.tf
│
├── 30-db/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.tf
│
├── 40-eks/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.tf
│
├── 50-acm/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.tf
│
├── 60-ingress-alb/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.tf
│
└── 70-ecr/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── backend.tf
```

Each directory is treated as an independent Terraform root module with its own state and lifecycle.

The exact file structure can vary depending on your implementation.

## 🌐 5. AWS VPC and Networking

The VPC module provisions the foundational networking infrastructure.

### Components

- VPC
- Public subnets
- Private subnets
- Internet Gateway
- NAT Gateway
- Route tables
- Route table associations
- Elastic IP
- Network configuration

### Network architecture

```mermaid
flowchart TD
    INTERNET[Internet] --> IGW[Internet Gateway]
    INTERNET --> NAT[NAT Gateway]
    IGW --> PUB[Public Subnet]
    NAT --> PUB
    PUB --> BASTION[Bastion Host]
    PUB --> ALB[Application Load Balancer]
    PUB --> PRIVATE[Private Subnets]
    PRIVATE --> EKS[EKS Worker Nodes]
    PRIVATE --> RDS[RDS Database]
```

### Example VPC configuration

```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name        = "${var.environment}-vpc"
    Environment = var.environment
  }
}
```

### Important networking concepts

| Concept | Explanation |
|---|---|
| CIDR | Defines IP address range |
| Public subnet | Has a route to an Internet Gateway |
| Private subnet | Does not directly route to an Internet Gateway |
| NAT Gateway | Allows outbound internet access |
| Route table | Controls network routing |
| Security Group | Stateful instance/resource firewall |
| NACL | Stateless subnet-level network filter |

## 🔐 6. Security Groups

The Security Group module manages network access for AWS resources.

Example:

```hcl
resource "aws_security_group" "example" {
  name        = "expense-sg"
  description = "Expense application security group"
  vpc_id      = var.vpc_id

  ingress {
    description = "HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

Production security groups should use restricted source ranges and security-group references instead of unnecessary open access.

## 🖥️ 7. EC2 Bastion Host

A Bastion Host provides controlled administrative access to resources in private subnets.

Typical architecture:

```text
Administrator
      |
      v
Bastion Host
(Public Subnet)
      |
      v
Private Network
      |
      +------ EC2
      |
      +------ RDS
      |
      +------ EKS Administration
```

Security considerations:

- Restrict SSH access to approved IP addresses.
- Prefer AWS Systems Manager Session Manager where possible.
- Use IAM roles instead of static AWS credentials.
- Avoid public IP addresses on private resources.

## 🗄️ 8. Amazon RDS Database

The database module provisions managed relational database infrastructure.

Possible resources:

- DB subnet group
- RDS instance
- Database security group
- Parameter group
- Encryption configuration
- Backup configuration

Example:

```hcl
resource "aws_db_instance" "expense" {
  identifier           = "expense-db"
  engine               = "mysql"
  instance_class       = var.db_instance_class
  allocated_storage    = 20
  storage_encrypted    = true
  db_subnet_group_name = aws_db_subnet_group.main.name

  skip_final_snapshot = false
}
```

This is an illustrative configuration. Configure credentials, engine version, networking, backups, deletion protection and final snapshot settings according to the actual environment.

## ☸️ 9. Amazon EKS

The EKS module provisions Kubernetes infrastructure.

### EKS components

- EKS cluster
- Cluster IAM role
- Node group IAM role
- Managed node groups
- Subnet configuration
- Cluster security groups
- IAM access entries
- EKS add-ons

### EKS architecture

```mermaid
flowchart TD
    USER[Administrator] --> EKS[EKS Control Plane]
    EKS --> NG[Managed Node Group]
    NG --> N1[Worker Node 1]
    NG --> N2[Worker Node 2]
    N1 --> POD1[Application Pods]
    N2 --> POD2[Application Pods]
    EKS --> ADDONS[EKS Add-ons]
    ADDONS --> CNI[AWS VPC CNI]
    ADDONS --> CSI[EBS CSI]
    ADDONS --> PROXY[kube-proxy]
```

### Verify EKS

```bash
aws eks list-clusters --region us-east-1
```

Configure kubectl:

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name expense
```

Verify:

```bash
kubectl get nodes
kubectl get pods -A
```

## 🔒 10. AWS Certificate Manager

ACM provisions and manages TLS/SSL certificates.

Typical configuration:

- Request a certificate.
- Configure domain validation.
- Create DNS validation records.
- Wait for certificate issuance.
- Attach the certificate to an ALB HTTPS listener.

Verify certificates:

```bash
aws acm list-certificates --region us-east-1
```

## ⚖️ 11. Application Load Balancer and Ingress

The ingress and ALB configuration integrates Kubernetes services with AWS load balancing.

Typical traffic flow:

```text
Internet
   |
   v
Application Load Balancer
   |
   v
AWS Load Balancer Controller
   |
   v
Kubernetes Ingress
   |
   v
Kubernetes Service
   |
   v
Application Pods
```

Important components:

- AWS Load Balancer Controller
- Kubernetes Ingress
- Target Groups
- TargetGroupBinding
- HTTPS Listener
- ACM Certificate
- Security Groups

Verify:

```bash
kubectl get ingress -A
kubectl get svc -A
kubectl get pods -n kube-system
```

## 🐳 12. Amazon ECR

Amazon ECR stores container images used by Kubernetes workloads.

Create an ECR repository:

```hcl
resource "aws_ecr_repository" "expense_backend" {
  name                 = "expense-backend"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}
```

Verify repositories:

```bash
aws ecr describe-repositories --region us-east-1
```

List image tags:

```bash
aws ecr describe-images \
  --repository-name expense-backend \
  --region us-east-1
```

## ⚙️ 13. Terraform Fundamentals

### Terraform workflow

```text
Terraform Configuration
         |
         v
    terraform init
         |
         v
   terraform fmt
         |
         v
  terraform validate
         |
         v
    terraform plan
         |
         v
   terraform apply
         |
         v
   AWS Resources
```

### Important commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize working directory |
| `terraform fmt` | Format configuration |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform output` | Display outputs |
| `terraform show` | Inspect state/plan |
| `terraform providers` | Display providers |
| `terraform graph` | Generate dependency graph |
| `terraform destroy` | Destroy managed resources |

### Terraform initialization

```bash
terraform init
```

### Format and validate

```bash
terraform fmt -recursive
terraform validate
```

### Preview changes

```bash
terraform plan -out=tfplan
```

### Apply saved plan

```bash
terraform apply tfplan
```

Review the plan before applying it, especially in production.

## 🧩 14. Terraform Language and HCL

Terraform uses HashiCorp Configuration Language (HCL).

Important building blocks:

- Providers
- Resources
- Data sources
- Variables
- Outputs
- Locals
- Modules
- Expressions
- Functions
- Dynamic blocks
- Conditional expressions
- For expressions

### Variables

```hcl
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}
```

### Locals

```hcl
locals {
  project_name = "expense"
  common_tags = {
    Project     = local.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

### Data sources

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}
```

### Outputs

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}
```

### Conditional expression

```hcl
instance_type = var.environment == "prod" ? "t3.medium" : "t3.small"
```

### for_each

```hcl
resource "aws_ecr_repository" "repositories" {
  for_each = toset(var.repository_names)

  name = each.value
}
```

## 📦 15. Terraform Modules

Modules help organize reusable infrastructure code.

Example:

```hcl
module "vpc" {
  source = "../modules/vpc"

  environment = var.environment
  vpc_cidr    = var.vpc_cidr
}
```

### Module benefits

- Code reusability
- Standardization
- Easier maintenance
- Reduced duplication
- Consistent resource naming
- Easier testing

A module should document its input variables, outputs, dependencies and usage.

## 🔗 16. Terraform Resource Dependencies

Terraform automatically creates a dependency graph from references.

Example:

```hcl
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = var.public_subnet_cidr
}
```

The subnet depends on the VPC.

For dependencies that cannot be inferred through references, use `depends_on` carefully.

### Dependencies across separate directories

Your numbered folders are independent Terraform root modules. Terraform does not automatically create a dependency graph across them.

Pass required values through:

- Terraform outputs and remote state data sources.
- SSM Parameter Store.
- Explicit configuration inputs.
- A higher-level orchestration pipeline.

Do not assume alphabetical folder order guarantees safe creation or destruction order.

## 💾 17. Terraform Remote State – Amazon S3

Terraform state maintains the mapping between configuration and actual infrastructure.

For team environments, use a remote backend.

### Architecture

```text
Developer / Jenkins
        |
        v
Terraform CLI
        |
        v
Amazon S3 Backend
        |
        +---- State File
        |
        +---- State Versioning
        |
        +---- Native Lock File
```

### Example S3 backend

For Terraform 1.11 or later:

```hcl
terraform {
  backend "s3" {
    bucket       = "YOUR-TERRAFORM-STATE-BUCKET"
    key          = "expense/dev/vpc/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Recommended configuration:

- Enable S3 bucket versioning.
- Enable encryption.
- Use restricted IAM permissions.
- Enable S3 native state locking.
- Separate state keys for different root modules.
- Separate environments.
- Monitor state access.

### Legacy DynamoDB locking

Some existing Terraform environments use DynamoDB state locking:

```hcl
terraform {
  backend "s3" {
    bucket         = "YOUR-STATE-BUCKET"
    key            = "expense/vpc/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "YOUR-LOCK-TABLE"
    encrypt        = true
  }
}
```

This is a legacy configuration. S3 native locking is now the recommended direction. Do not change an existing backend without planning and performing a proper state migration.

### Initialize backend

```bash
terraform init
```

### Inspect state

```bash
terraform state list
terraform state pull
terraform output
```

Never commit state files to GitHub. Terraform state may contain sensitive values.

## 🔐 18. IAM and Security Best Practices

Security should be part of infrastructure design.

### IAM

- Use IAM roles wherever possible.
- Apply least-privilege permissions.
- Avoid hardcoded AWS access keys.
- Use temporary credentials.
- Separate permissions for CI/CD and administrators.
- Restrict production infrastructure changes.

### Network security

- Restrict inbound access.
- Avoid public exposure of private workloads.
- Use private subnets for backend workloads.
- Restrict database access to required security groups.
- Use HTTPS and valid certificates.

### State security

- Encrypt remote state.
- Enable bucket versioning.
- Restrict state access.
- Protect sensitive values.
- Audit state access.

## 🧪 19. Terraform Testing and Code Quality

Use multiple validation layers before applying infrastructure.

### Formatting

```bash
terraform fmt -check -recursive
```

### Validation

```bash
terraform validate
```

### Linting

```bash
tflint --recursive
```

### Security scanning

```bash
checkov -d .
```

### Terraform tests

```bash
terraform test
```

Terraform tests can verify module behavior using mock providers or real infrastructure in a dedicated test environment.

Additional quality controls:

- Input validation
- Preconditions and postconditions
- Check blocks
- Provider version constraints
- Module version pinning
- Automated plan review

## 🔍 20. Infrastructure Drift Detection

Infrastructure drift occurs when someone modifies an AWS resource outside Terraform.

Example:

1. Terraform creates an EC2 instance.
2. An administrator changes its configuration manually in AWS.
3. Terraform configuration and actual infrastructure no longer match.
4. Terraform plan detects differences where the provider can observe them.

Detect drift:

```bash
terraform plan -refresh-only
```

Review the result before deciding whether to update configuration or restore the intended state.

## 🔄 21. Terraform Import and State Management

### Import an existing resource

Example:

```hcl
import {
  to = aws_vpc.main
  id = "vpc-xxxxxxxx"
}
```

Then:

```bash
terraform plan
```

Review and reconcile the resource configuration before applying.

### State commands

```bash
## Terraform State Management Commands

Terraform state is used to maintain the mapping between resources defined in Terraform configuration files and the actual infrastructure running in the cloud.

State management commands help us inspect, move, remove, and manage resources tracked by Terraform.

### 1. List Terraform-managed resources

```bash
terraform state list
```

**Purpose:** Lists all resources currently tracked in the Terraform state file.

**Example output:**

```text
aws_instance.bastion
aws_security_group.bastion
aws_vpc.main
aws_subnet.public
aws_internet_gateway.main
```

**Use cases:**
- Check which resources Terraform manages.
- Verify whether a resource exists in the current state.
- Find the exact resource address before using other state commands.

### 2. Show resource details

```bash
terraform state show <resource-address>
```

**Purpose:** Displays detailed information about a specific resource stored in Terraform state.

**Example:**

```bash
terraform state show aws_instance.bastion
```

**Use cases:**
- Check EC2 instance details.
- Verify resource IDs and attributes.
- Inspect subnet IDs, VPC IDs, security groups, and other properties.

### 3. Move a resource in Terraform state

```bash
terraform state mv <source> <destination>
```

**Purpose:** Changes the resource address inside Terraform state without destroying or recreating the actual infrastructure.

**Example:**

```bash
terraform state mv aws_instance.bastion module.bastion.aws_instance.this
```

**Use cases:**
- Refactor Terraform code into modules.
- Rename resources.
- Change resource addresses while preserving existing infrastructure.

**Important:** After moving a resource, update the Terraform configuration to match the new address. Run `terraform plan` to verify that Terraform does not propose unexpected infrastructure changes.

### 4. Remove a resource from Terraform state

```bash
terraform state rm <resource-address>
```

**Purpose:** Removes a resource from Terraform state without deleting the actual infrastructure.

**Example:**

```bash
terraform state rm aws_instance.bastion
```

**Use cases:**
- Stop Terraform from managing a particular resource.
- Transfer resource management to another Terraform configuration.
- Remove an incorrect state entry.

**Important:**
- This command does NOT delete the EC2 instance from AWS.
- The real infrastructure continues running.
- If the resource remains in your Terraform configuration, the next `terraform plan` may propose creating it again because it is no longer tracked.

### 5. Pull Terraform state

```bash
terraform state pull
```

**Purpose:** Downloads and displays the current state snapshot from the configured backend.

**Example:**

```bash
terraform state pull
```

To save a backup:

```bash
terraform state pull > terraform-state-backup.json
```

**Use cases:**
- Take a backup of remote Terraform state.
- Inspect the current state snapshot.
- Troubleshoot state-related issues.
- Review state information before performing sensitive operations.

**Important:** Terraform state may contain sensitive information such as passwords, tokens, and other secrets. Never commit state files or backups to a public Git repository.

---

### Additional Important Terraform State Commands

| Command | Purpose |
|---|---|
| `terraform state push <file>` | Pushes a local state snapshot to the configured backend. Use with extreme caution. |
| `terraform state replace-provider <from> <to>` | Replaces a provider reference in the state. |
| `terraform import <address> <id>` | Imports an existing infrastructure resource into Terraform state. |
| `terraform force-unlock <LOCK_ID>` | Removes a stale state lock when you have confirmed no Terraform operation is running. |
| `terraform plan -refresh-only` | Previews state updates based on the actual infrastructure. |

### Practical Example: State Management Workflow

```bash
# Step 1: Initialize Terraform
terraform init

# Step 2: List resources
terraform state list

# Step 3: Inspect an EC2 instance
terraform state show aws_instance.bastion

# Step 4: Backup remote state
terraform state pull > terraform-state-backup.json

# Step 5: Review infrastructure changes
terraform plan
```

### Important Best Practices

1. Always take a state backup before making manual state changes.
2. Never manually edit Terraform state JSON unless absolutely necessary.
3. Do not run state-changing commands while another Terraform operation is running.
4. Use remote state locking to prevent concurrent modifications.
5. Restrict access to state files because they may contain sensitive values.
6. Run `terraform plan` after state modifications to verify the result.
7. Keep state files and backups out of Git repositories.

### Interview Questions and Answers

**Q1. What is the difference between `terraform state rm` and `terraform destroy`?**

- `terraform state rm`: Removes the resource from Terraform state but keeps the real infrastructure.
- `terraform destroy`: Deletes infrastructure managed by the Terraform configuration.

**Q2. What is the purpose of `terraform state mv`?**

It moves a resource to a new address in Terraform state without recreating the actual infrastructure.

**Q3. How do you check which resources Terraform manages?**

```bash
terraform state list
```

**Q4. How do you inspect the details of an EC2 instance in Terraform state?**

```bash
terraform state show aws_instance.bastion
```

**Q5. How do you take a backup of remote Terraform state?**

```bash
terraform state pull > terraform-state-backup.json
```

**Q6. Does `terraform state rm` delete the actual AWS resource?**

No. It only removes the resource from Terraform state. The resource continues running in AWS.

**Q7. Why is Terraform state locking important?**

State locking prevents multiple users or Terraform processes from modifying the same state simultaneously, reducing the risk of state corruption.

---

**Remember:** Terraform state is critical to infrastructure management. Always protect it, back it up, and verify changes with `terraform plan`.
State commands can change resource tracking. Always back up and understand the impact before using them.

## 🌍 22. Terraform Environments

Typical environment separation:

```text
AWS Infrastructure
       |
       +------ Development
       |
       +------ QA
       |
       +------ Production
```

Each environment should have isolated configuration inputs and state storage.

Example state key layout:

```text
expense/dev/vpc/terraform.tfstate
expense/qa/vpc/terraform.tfstate
expense/prod/vpc/terraform.tfstate
```

Use separate backend access controls and, where possible, separate AWS accounts for stronger production isolation.

## 🚀 23. Terraform CI/CD with Jenkins

Terraform can be integrated with Jenkins for automated infrastructure provisioning.

### Jenkins pipeline workflow

```mermaid
flowchart TD
    A[Developer Push] --> B[GitHub]
    B --> C[Jenkins Pipeline]
    C --> D[Terraform Init]
    D --> E[Terraform Format]
    E --> F[Terraform Validate]
    F --> G[Terraform Plan]
    G --> H[Manual Approval]
    H --> I[Terraform Apply]
    I --> J[AWS Infrastructure]
```

### Recommended pipeline stages

1. Checkout source code.
2. Initialize Terraform.
3. Format and validate configuration.
4. Run linting and security checks.
5. Generate Terraform plan.
6. Publish plan for review.
7. Obtain approval.
8. Apply the reviewed plan.
9. Publish execution results.

Use Jenkins credentials or an IAM role with temporary credentials. Never store access keys in the Jenkinsfile.

## ⚡ 24. Terraform with GitHub Actions

GitHub Actions can also automate Terraform workflows.

Recommended workflow:

```text
GitHub Pull Request
        |
        v
Terraform Format
        |
        v
Terraform Validate
        |
        v
Security Scan
        |
        v
Terraform Plan
        |
        v
Review and Approval
        |
        v
Terraform Apply
```

Use GitHub OIDC to assume an AWS IAM role instead of storing long-lived AWS access keys.

Protect production branches and require review before infrastructure changes.

## 💰 25. AWS Cost Optimization

Infrastructure automation should include cost awareness.

Important considerations:

- Avoid unnecessary NAT Gateways.
- Select right-sized EC2 instances.
- Use appropriate RDS instance classes.
- Review EBS volumes and snapshots.
- Configure ECR lifecycle policies.
- Delete unused test resources.
- Review ALB and data-transfer costs.
- Use AWS Budgets and Cost Explorer.
- Schedule non-production resources where appropriate.

Always review the expected cost impact before deploying large infrastructure changes.

## ♻️ 26. Infrastructure Destroy and Cleanup

Terraform manages the infrastructure lifecycle.

Preview destroy:

```bash
terraform plan -destroy
```

Destroy resources:

```bash
terraform destroy
```

For multiple independent root modules, plan the cleanup according to dependencies.

Example:

```text
Ingress / ALB
       |
       v
EKS
       |
       v
Database / Bastion
       |
       v
Security Groups
       |
       v
VPC
```

The exact order depends on your actual references and AWS resource dependencies. ECR and ACM may have independent dependencies.

**Important:** Do not delete the S3 state backend before all dependent infrastructure has been safely destroyed and state backups have been preserved.

## 🧯 27. Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Terraform init failure | Backend/provider configuration | `terraform init` |
| State lock error | Concurrent operation or stale lock | Inspect backend lock |
| AccessDenied | IAM permissions | `aws sts get-caller-identity` |
| Resource already exists | Resource outside state | Inspect AWS and state |
| Dependency error | Incorrect dependency graph | Inspect references |
| ConditionalCheckFailedException | Legacy DynamoDB lock conflict | Inspect lock table |
| Provider version conflict | Version constraints | `terraform providers` |
| State drift | Manual infrastructure changes | `terraform plan` |
| EKS access denied | Missing EKS IAM access | Inspect EKS access entries |
| ALB provisioning failure | Controller, subnet or IAM issue | Inspect controller logs |

### Useful commands

```bash
terraform version
terraform providers
terraform state list
terraform plan
terraform validate
terraform output
aws sts get-caller-identity
aws ec2 describe-vpcs --region us-east-1
aws eks list-clusters --region us-east-1
```

## 📸 28. Project Screenshots

Add genuine screenshots from your environment.

Suggested repository structure:

```text
screenshots/
├── terraform-plan.png
├── terraform-apply.png
├── aws-vpc.png
├── aws-ec2.png
├── aws-rds.png
├── aws-eks.png
├── aws-alb.png
├── aws-ecr.png
└── terraform-remote-state.png
```

Embed screenshots:

```markdown
![Terraform Plan](screenshots/terraform-plan.png)

![AWS EKS](screenshots/aws-eks.png)
```

## 💼 29. Interview Questions and Answers

### Terraform fundamentals

**Q1. What is Terraform?**

Terraform is an Infrastructure as Code tool that provisions and manages infrastructure through declarative configuration.

**Q2. What is a Terraform provider?**

A provider is a plugin that enables Terraform to interact with an infrastructure platform such as AWS.

**Q3. What is Terraform state?**

State maintains the mapping between Terraform configuration and real infrastructure resources.

**Q4. What is the difference between init, plan and apply?**

- Init: Initializes the working directory.
- Plan: Previews proposed changes.
- Apply: Executes the changes.

**Q5. What is a module?**

A reusable collection of Terraform configuration files.

### State and backend

**Q6. Why use remote state?**

It allows teams to share state securely and supports collaboration and state recovery.

**Q7. What is state locking?**

It prevents conflicting concurrent state modifications.

**Q8. What happens if Terraform state is deleted?**

Terraform loses its resource mapping. Existing resources may remain in AWS, but Terraform may propose recreating them unless the state is recovered or resources are imported.

**Q9. How do you recover state?**

Use S3 versioning to recover an appropriate previous state version after checking the current state and infrastructure.

### Modules and dependencies

**Q10. What is the difference between count and for_each?**

Both create multiple resource instances. `count` uses numeric indexes; `for_each` uses stable keys.

**Q11. What is depends_on?**

It explicitly declares a dependency when Terraform cannot infer one from resource references.

**Q12. How do separate Terraform folders share outputs?**

Use remote state data sources, SSM Parameter Store or explicit configuration inputs.

### AWS and production

**Q13. How do you secure Terraform state?**

Use encryption, versioning, least-privilege IAM and controlled backend access.

**Q14. How do you detect infrastructure drift?**

Run Terraform plan or refresh-only plan and review the detected differences.

**Q15. How do you automate Terraform with Jenkins?**

Use pipeline stages for init, format, validation, security scanning, plan, approval and apply.

**Q16. What is the difference between Terraform destroy and deleting a directory?**

Destroy removes infrastructure managed by the selected state. Deleting a directory only removes local files.

## 🏆 30. Project Outcomes

This project demonstrates practical experience in:

- AWS infrastructure provisioning.
- Terraform modular architecture.
- VPC and network design.
- EC2 and Bastion administration.
- RDS provisioning.
- EKS infrastructure management.
- ACM and ALB integration.
- ECR repository management.
- S3 remote state management.
- Infrastructure security.
- Terraform testing and troubleshooting.
- Jenkins and GitHub Actions automation.
- Infrastructure lifecycle management.

## 📚 31. Official Documentation

| Resource | Documentation |
|---|---|
| Terraform | https://developer.hashicorp.com/terraform/docs |
| Terraform AWS Provider | https://registry.terraform.io/providers/hashicorp/aws/latest/docs |
| Terraform Modules | https://developer.hashicorp.com/terraform/language/modules |
| Terraform State | https://developer.hashicorp.com/terraform/language/state |
| S3 Backend | https://developer.hashicorp.com/terraform/language/backend/s3 |
| AWS VPC | https://docs.aws.amazon.com/vpc/ |
| AWS EC2 | https://docs.aws.amazon.com/ec2/ |
| AWS RDS | https://docs.aws.amazon.com/rds/ |
| AWS EKS | https://docs.aws.amazon.com/eks/ |
| AWS ECR | https://docs.aws.amazon.com/ecr/ |
| Jenkins | https://www.jenkins.io/doc/ |
| GitHub Actions | https://docs.github.com/en/actions |

---

## 👨‍💻 Project Summary

| Category | Implementation |
|---|---|
| Project | AWS Infrastructure Automation |
| IaC | Terraform |
| Cloud | AWS |
| Networking | VPC, Subnets, IGW, NAT |
| Compute | EC2 |
| Database | RDS |
| Kubernetes | EKS |
| Load Balancing | ALB |
| Certificates | ACM |
| Container Registry | ECR |
| State Backend | Amazon S3 |
| CI/CD | Jenkins / GitHub Actions |
| Source Control | GitHub |
| Methodology | Modular Infrastructure as Code |

**Project focus:** Secure, reusable, scalable and automated AWS infrastructure provisioning.
