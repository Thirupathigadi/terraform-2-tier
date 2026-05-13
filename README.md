# Terraform AWS 2-Tier Architecture with GitHub Actions CI/CD

## Project Overview

This project demonstrates how to deploy a complete AWS 2-Tier Architecture using Terraform and automate the deployment process using GitHub Actions CI/CD.

The project helps students understand:

- Infrastructure as Code (IaC)
- AWS Cloud Infrastructure
- Terraform Basics
- CI/CD Automation
- GitHub Actions
- Remote State Management
- DevOps Workflow

---

# Architecture

## Tier 1 – Web/Application Layer

This layer contains:

- EC2 Instance
- Public Subnet
- Security Groups
- Internet Gateway
- Route Tables

Purpose:
- Hosts the application
- Accessible from the internet

---

## Tier 2 – Database Layer

This layer contains:

- RDS Database
- Private Subnet
- Database Security Group

Purpose:
- Stores application data securely
- Not directly accessible from the internet

---

# Technologies Used

| Tool/Service | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| AWS | Cloud Provider |
| GitHub Actions | CI/CD Automation |
| S3 Bucket | Terraform Remote Backend |
| DynamoDB | Terraform State Locking |
| EC2 | Application Hosting |
| RDS | Database Service |

---

# Project Structure

```bash
terraform/
│
├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
├── backend.tf
├── terraform.tfvars
│
├── modules/
│   ├── vpc/
│   ├── ec2/
│   ├── rds/
│
└── .github/
    └── workflows/
        └── deploy.yml
What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool.

Instead of manually creating AWS resources using the AWS Console, Terraform allows us to define infrastructure using code.

Example:

resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}

Benefits:

Automation
Reusability
Version Control
Faster Deployments
What is CI/CD?

CI/CD means:

Continuous Integration
Continuous Deployment

In this project:

Code Push → GitHub Actions → Terraform → AWS Deployment

Whenever code is pushed to GitHub, the workflow automatically deploys infrastructure to AWS.

Terraform Backend Configuration

Terraform state is stored remotely in AWS S3.

Example:

terraform {
  backend "s3" {
    bucket         = "terraform-bucket"
    key            = "aws-2tier/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-lock"
  }
}

Benefits:

Team Collaboration
State Persistence
State Locking
Secure Storage
GitHub Actions Workflow

GitHub Actions automates Terraform deployment.

Workflow Steps:

Checkout Code
Configure AWS Credentials
Setup Terraform
Terraform Init
Terraform Plan
Terraform Apply
GitHub Secrets Required

Add the following secrets in GitHub:

Repository → Settings → Secrets and Variables → Actions

Secret Name	Description
AWS_ACCESS_KEY_ID	AWS Access Key
AWS_SECRET_ACCESS_KEY	AWS Secret Key
AWS_REGION	AWS Region
Example GitHub Actions Workflow
name: Terraform Deploy

on:
  push:
    branches:
      - main

jobs:
  terraform:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Terraform Init
        run: terraform init

      - name: Terraform Plan
        run: terraform plan

      - name: Terraform Apply
        run: terraform apply -auto-approve
Commands Used
Initialize Terraform
terraform init
Validate Configuration
terraform validate
Preview Infrastructure Changes
terraform plan
Create Infrastructure
terraform apply
Destroy Infrastructure
terraform destroy
Learning Outcomes

After completing this project, students will understand:

AWS Infrastructure Basics
Terraform Workflow
Infrastructure Automation
GitHub Actions CI/CD
Remote Backend Configuration
Cloud Deployment Automation
DevOps Best Practices
Advantages of This Project
Real-world DevOps implementation
Industry-level automation
Reusable Infrastructure
Automated Cloud Provisioning
CI/CD Integration
Hands-on AWS Experience
Future Enhancements

Students can improve this project by adding:

Load Balancer
Auto Scaling
Route53
HTTPS/SSL
Docker
Kubernetes
Monitoring with CloudWatch
Jenkins Pipeline
Multi-Environment Deployment
Conclusion

This project demonstrates how modern DevOps teams automate cloud infrastructure deployment using Terraform and GitHub Actions.

It provides practical knowledge of:

Infrastructure as Code
Cloud Automation
CI/CD Pipelines
AWS Services
DevOps Workflows
