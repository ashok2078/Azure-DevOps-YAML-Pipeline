# Azure DevOps YAML Pipeline Notes

## Terraform Commands

### Format

bash
terraform fmt


Formats Terraform files.

*******************************************************

### Initialize

bash
terraform init


Downloads required providers.

*******************************************************

### Validate

bash
terraform validate

Checks Terraform configuration syntax.

---

### Plan

bash
terraform plan


Shows resources that Terraform will create.

******************************************************

### Apply

bash
terraform apply


Creates Azure resources.

*****************************************************

## Azure DevOps YAML Keywords

### trigger

Starts pipeline automatically after code push.

### pool

Defines build agent.

### steps

Contains pipeline tasks.

### checkout

Downloads source code.

### script

Executes shell commands.

### displayName

Shows friendly name in pipeline.

************************************

## CI/CD Flow

Git Push



Pipeline Trigger



Terraform Init



Terraform Validate



Terraform Plan



Terraform Apply
