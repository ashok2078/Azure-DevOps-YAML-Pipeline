# Azure DevOps YAML Pipeline with Terraform

## Project Overview

This project demonstrates how to automate Azure Infrastructure deployment using Terraform and Azure DevOps YAML Pipelines.

The project follows Infrastructure as Code (IaC) principles and shows how Terraform configurations can be validated and deployed through a CI/CD pipeline.


## Technologies Used

- Microsoft Azure
- Terraform
- Azure DevOps YAML Pipeline
- Git & GitHub
- Linux
- Azure CLI


## Project Structure


Azure-DevOps-YAML-Pipeline
 azure-pipelines.yml
 provider.tf
 variables.tf
 terraform.tfvars
 main.tf
 outputs.tf
 README.md
 NOTES.md

*********************************************************

## Terraform Workflow

bash
terraform fmt
terraform init
terraform validate
terraform plan
terraform apply


*********************************************************

## Azure Resources

This project provisions:

- Resource Group
- Virtual Network (VNet)
- Subnet
- Network Security Group (NSG)
- NSG Rule (HTTP)
- Public IP
- Network Interface
- Linux Virtual Machine

***********************************************************

## Azure DevOps YAML Pipeline

Pipeline stages:

- Checkout Source Code
- Terraform Version
- Terraform Init
- Terraform Validate
- Terraform Plan

***********************************************************

## Skills Demonstrated

- Infrastructure as Code (IaC)
- Azure Networking
- Terraform
- Azure DevOps YAML
- CI/CD Concepts
- Git Version Control
**************************************************************

## Author

Ashok Kumar Kori
