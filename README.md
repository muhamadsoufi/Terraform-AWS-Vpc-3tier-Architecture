# 🌐 AWS 3-Tier VPC Architecture with Terraform

This Terraform project provisions a **3-Tier Network Architecture** on AWS using the official [`terraform-aws-modules/vpc`](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest) module.  
It follows a reusable and modular design pattern — separating provider setup, variable declarations, local values, and outputs for clarity and maintainability.

---

## 🏗️ Architecture Overview

The project creates a **highly available 3-tier VPC layout** consisting of:
1. **Public Tier** – Subnets for internet-facing resources such as load balancers or bastion hosts.  
2. **Private (Application) Tier** – Subnets for EC2 instances, containers, or internal services that do not require direct internet access.  
3. **Database Tier** – Isolated subnets used for data storage (e.g., RDS or Aurora), without internet connectivity.

Each tier is distributed across multiple Availability Zones for redundancy and fault tolerance.

---

## 🔍 Key Components

| File | Purpose |
|------|----------|
| **c1-versions.tf** | Defines required Terraform and AWS provider versions. |
| **c2-generic-variables.tf** | Contains global variables like AWS region, environment, and business division. |
| **c3-local-values.tf** | Defines local values for internal logic, resource naming, and tagging consistency. |
| **c4-01-vpc-variables.tf** | Declares all input variables specific to VPC configuration (CIDRs, subnets, NAT settings, etc.). |
| **c4-02-vpc-module.tf** | Calls the official VPC module to create networking resources based on the provided inputs. |
| **c4-03-vpc-outputs.tf** | Exposes key output values such as VPC ID, subnet IDs, NAT IPs, and AZs. |

---

## 🧩 Features

✅ Automated creation of:
- Custom VPC with DNS support  
- Public, Private, and Database subnets across multiple AZs  
- NAT Gateway for private subnets  
- Database subnet group and route tables  
- Common tagging using locals  

✅ Fully parameterized and reusable  
✅ Modular structure for readability and scalability  

---

## ⚙️ Input Variables (Main)

| Variable | Description | Default |
|-----------|--------------|----------|
| `aws_region` | AWS region where resources are deployed | `us-east-1` |
| `environment` | Environment name (e.g., dev, stage, prod) | `dev` |
| `business_division` | Organizational division or project name | `SAP` |
| `vpc_cidr_block` | CIDR block for the main VPC | `10.0.0.0/16` |
| `vpc_enable_nat_gateway` | Enable NAT Gateway for private subnets | `true` |
| `vpc_single_nat_gateway` | Use a single NAT Gateway to save cost | `true` |

---

## 🚀 How to Use

1. **Initialize the project**
   ```bash
   terraform init

2.Validate configuration
  terraform validate

3.Preview changes
  terraform plan

4.Apply infrastructure
  terraform apply

5.View outputs
  terraform output

🧱 Resource Naming Convention

Resources are automatically named using the pattern:

<bussiness_division>-<environment>-<resource_name>


For example:

SAP-dev-myvpc


🏁 Outputs
Output	Description
vpc_id	ID of the created VPC
public_subnets	List of public subnet IDs
private_subnets	List of private subnet IDs
nat_public_ips	Elastic IPs for NAT Gateways
azs	List of Availability Zones used



🧠 Conceptual 3-Tier Diagram (Logical)
                         ┌─────────────────────────────┐
                         │         Internet            │
                         └──────────────┬──────────────┘
                                        │
                           ┌────────────┴────────────┐
                           │     Public Subnets      │
                           │ (Load Balancers, NATs)  │
                           └────────────┬────────────┘
                                        │
                           ┌────────────┴────────────┐
                           │   Private Subnets       │
                           │ (App Servers, Services) │
                           └────────────┬────────────┘
                                        │
                           ┌────────────┴────────────┐
                           │   Database Subnets      │
                           │ (RDS, Aurora, etc.)     │
                           └─────────────────────────┘



📚 Notes
AWS credentials must exist under your local profile (~/.aws/credentials), using the profile name specified in the provider block (default by default).
You can override default variables using a terraform.tfvars file or -var flags.
Module Used: terraform-aws-modules/vpc/aws
Terraform Version: ≥ 1.6
AWS Provider Version: ≥ 5.0
