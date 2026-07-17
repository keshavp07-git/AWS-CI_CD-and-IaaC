# AWS CI/CD and IaaC

Infrastructure-as-Code project for provisioning and managing AWS resources using **Terraform**. This repository defines the underlying infrastructure (compute instances, backend state, variables, and outputs) that supports the CI/CD pipeline.

## Project Structure

```
AWS-CI_CD-and-IaaC/
├── AMI_ID/                              # AMI lookup / ID configuration for EC2 instances
├── BACKEND_HIDDING_SECRET_INFO/         # Remote backend config (e.g. S3 state) with secrets kept out of source control
├── GETTING_PRINTING_INFO_IN_TERMINAL/   # Output definitions for surfacing resource info after apply
├── INSTANCE_CREATE-AND-MANAGE/          # Core Terraform config for creating and managing EC2 instances
├── TERA_WEB/                            # Terraform configuration for the web-facing component
├── VARIABLES/                           # Input variable definitions (variables.tf / .tfvars)
├── .idea/                               # IDE configuration (IntelliJ)
└── .git/                                # Git metadata
```

## Overview

This project uses Terraform to define AWS infrastructure as code, enabling repeatable, version-controlled provisioning instead of manual setup through the console.

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) installed locally
- An AWS account with configured credentials (`aws configure` or environment variables)
- Appropriate IAM permissions for the resources being provisioned

## Usage

1. Clone the repository:
   ```
   git clone https://github.com/keshavp07-git/AWS-CI_CD-and-IaaC.git
   cd AWS-CI_CD-and-IaaC
   ```

2. Initialize Terraform (sets up the backend defined in `BACKEND_HIDDING_SECRET_INFO`):
   ```
   terraform init
   ```

3. Review the execution plan:
   ```
   terraform plan
   ```

4. Apply the configuration:
   ```
   terraform apply
   ```

5. Resource details (e.g. public IP, instance ID) will be printed via the outputs configured in `GETTING_PRINTING_INFO_IN_TERMINAL`.

## Notes

- Secrets and backend credentials are kept out of version control — see `BACKEND_HIDDING_SECRET_INFO` for how remote state is configured.
- Variable values can be customized in the `VARIABLES` directory to adjust instance type, region, AMI, etc.
- To tear down all provisioned resources:
  ```
  terraform destroy
  ```

## Tools & Services Used

- **IaC Tool:** Terraform
- **Cloud Provider:** AWS
- **Compute:** Amazon EC2
- **State Management:** Remote backend (e.g. Amazon S3)
