# AWS Cloud-Native Web Application

A production-style cloud-native web application built on AWS using Infrastructure as Code (Terraform), Packer machine images, CI/CD pipelines, and event-driven serverless architecture.

---

## Overview

This project demonstrates the design and implementation of a scalable, secure, and observable cloud-native application using AWS services.

The application supports:
- User authentication with HTTP Basic auth and bcrypt-hashed passwords
- Email verification using serverless workflows
- File uploads to S3
- Logs, metrics, and CPU-based scaling alarms using CloudWatch

---

## Architecture

> Architecture diagram showing the full AWS infrastructure

```mermaid
flowchart TD
    Client -->|HTTPS| ALB[Application Load Balancer]
    subgraph VPC
        ALB --> ASG[EC2 Auto Scaling Group<br/>Node.js app]
        ASG --> RDS[(RDS PostgreSQL<br/>private subnets)]
    end
    ASG --> S3[(S3 images)]
    ASG --> SNS[SNS topic]
    SNS --> Lambda[Email verification Lambda]
    Lambda --> SES[SES email]
    Lambda --> DDB[(DynamoDB sent-email tracking)]
    ASG --> CW[CloudWatch logs and metrics]
    CW -->|CPU alarms| ASG
    GHA[GitHub Actions + Packer] -->|AMI and instance refresh| ASG
```

The application follows a multi-tier architecture deployed within a VPC:

- **Client → Application Load Balancer → EC2 Auto Scaling Group**
- Backend services interact with:
  - RDS PostgreSQL (persistent storage)
  - S3 (file storage)
  - SNS + Lambda + SES (email verification)
- Observability via CloudWatch logs, StatsD metrics, and CPU alarms that drive auto scaling
- CI/CD via GitHub Actions + Packer; infrastructure managed with Terraform

---

## Tech Stack

### AWS Services
| Service | Purpose |
|---|---|
| EC2 (Auto Scaling Group) | Scalable compute |
| Application Load Balancer | Traffic distribution |
| RDS (PostgreSQL) | Relational database |
| S3 | Object/file storage |
| SNS | Event messaging |
| Lambda | Serverless processing |
| SES | Email delivery |
| CloudWatch | Logs, metrics & scaling alarms |
| DynamoDB | Sent-email tracking |
| IAM | Roles & permissions |
| VPC | Networking & isolation |

### DevOps & Tools
- **Terraform** — Infrastructure as Code
- **GitHub Actions** — CI/CD pipelines
- **Packer** — Machine image (AMI) builds
- **systemd** — Application process management

### Backend
- **Node.js** + **Express.js**
- **Sequelize** + **PostgreSQL**
- **HTTP Basic authentication** (bcrypt)

---

## Application Flow

### Request Flow
```
Client → ALB (HTTPS 443; HTTP 80 redirects) → EC2 Auto Scaling Group (:8080)
                              ↓
              RDS PostgreSQL / S3 Bucket
```

### Email Verification Flow
```
User signs up
    → App publishes event to SNS
    → Lambda consumes the event
    → Lambda sends email via SES
    → User clicks link → App validates token → updates RDS
```

---

## Monitoring & Alerts

The CloudWatch agent on each instance collects:
- Application and error logs
- StatsD metrics for API calls, database queries, and S3 operations

CloudWatch alarms on average EC2 CPU utilization trigger the Auto Scaling policies.

---

## CI/CD Flow

```
Pull request
    → GitHub Actions runs integration tests against PostgreSQL

Merge to main
    → Integration tests run again
    → Packer builds an AMI with the application installed
    → A new launch template version points to the AMI
    → Auto Scaling instance refresh rolls out new instances
```

---

## Infrastructure (Terraform)

Infrastructure is fully managed using Terraform:
- VPC with public and private subnets
- Security groups
- EC2 Auto Scaling Group + Launch Template
- RDS PostgreSQL instance
- S3 bucket with IAM policies
- IAM roles (EC2, Lambda)
- CloudWatch alarms
- SNS topics and subscriptions
- Lambda function + SES integration

---

## Security

- No hardcoded AWS credentials (IAM roles used)
- Sensitive files excluded via `.gitignore`
- Database credentials supplied through environment variables
- S3 access controlled via IAM policies
- RDS runs in private subnets

---

## Getting Started

### Prerequisites
- AWS Account
- Terraform installed (`>= 1.0`)
- Packer installed (to build the AMI)
- GitHub account (for CI/CD)

### Deployment Steps

```bash
# Clone repository
git clone https://github.com/webapp-cloud-native/tf-aws-infra

# Navigate to the repository
cd tf-aws-infra

# Initialize Terraform
terraform init

# Create dev.tfvars first (see the tf-aws-infra README), then preview changes
terraform plan -var-file="dev.tfvars"

# Apply infrastructure
terraform apply -var-file="dev.tfvars"
```

---

## Repositories

| Repo | Description |
|---|---|
| [webapp](https://github.com/webapp-cloud-native/webapp) | Node.js backend application |
| [serverless](https://github.com/webapp-cloud-native/serverless) | Lambda email verification function |
| [tf-aws-infra](https://github.com/webapp-cloud-native/tf-aws-infra) | Terraform infrastructure code |

---

## Features

- Scalable backend using EC2 Auto Scaling
- Immutable AMI deployments (Packer + instance refresh)
- HTTP Basic authentication with bcrypt-hashed passwords
- Event-driven email verification (SNS + Lambda + SES)
- File storage using S3
- Logs, metrics, and scaling alarms via CloudWatch
- Automated CI/CD pipeline
- Infrastructure as Code (Terraform)
