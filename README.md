# AWS Cloud Security – Secure Multi-Tier Architecture

## Project Overview

This project demonstrates the practical implementation of AWS cloud security controls through network segmentation, identity and access management, storage encryption, audit logging, monitoring, and secure instance management.

The objective is to build a more secure AWS environment by applying least-privilege access, network-level protection, encryption, and infrastructure visibility.

## Architecture Diagram

![AWS Cloud Security Architecture](Architecture/architecture-diagram.png)

*Logical architecture of the AWS environment.*

For a detailed explanation, see [Architecture Explanation](Architecture/architecture-explanation.md).

## AWS Services Used

| AWS Service | Implementation |
|---|---|
| Amazon VPC | Custom virtual network |
| Public and Private Subnets | Network segmentation |
| Internet Gateway | Internet connectivity |
| Route Tables | Network traffic routing |
| Security Groups | Instance-level traffic control |
| Network ACLs | Subnet-level traffic filtering |
| Amazon EC2 | Compute instance deployment |
| AWS IAM | Roles and permissions |
| Amazon S3 | Secure object storage |
| AWS KMS | Encryption key management |
| AWS CloudTrail | Management event logging |
| AWS Config | Resource configuration tracking |
| Amazon CloudWatch | Logs and alarms |
| AWS Systems Manager | Secure instance management |
| VPC Interface Endpoints | Private connectivity to AWS management services |

## Security Implementations

- Designed a custom VPC with public and private subnet tiers.
- Configured Security Groups and Network ACLs for network traffic control.
- Used IAM roles and policies to manage AWS resource permissions.
- Enabled S3 Block Public Access and bucket versioning.
- Configured server-side encryption using AWS KMS (SSE-KMS).
- Configured CloudTrail management event logging.
- Enabled AWS Config for resource configuration visibility.
- Used CloudWatch logs and alarms for monitoring.
- Configured SSM Session Manager for secure EC2 instance management.
- Configured VPC interface endpoints for SSM, SSMMessages, and EC2Messages.

## Repository Structure

```text
aws-secure-multi-tier-architecture/
│
├── README.md
├── Architecture/
│   ├── architecture-diagram.png
│   └── architecture-explanation.md
│
├── Screenshots/
│   ├── 01-VPC/
│   ├── 02-EC2/
│   ├── 03-IAM/
│   ├── 04-S3/
│   ├── 05-KMS/
│   ├── 06-CloudTrail/
│   ├── 07-VPC-Endpoints/
│   ├── 08-AWS-Config/
│   ├── 09-CloudWatch/
│   └── 11-SSM/
│
├── Policies/
├── Docs/
│   ├── implementation-steps.md
│   ├── security-configurations.md
│   ├── troubleshooting.md
│   └── testing-and-validation.md
│
└── cost-and-cleanup.md
```

## Project Documentation

| Document | Description |
|---|---|
| [Implementation Steps](Docs/implementation-steps.md) | AWS implementation workflow |
| [Security Configurations](Docs/security-configurations.md) | Security controls and configurations |
| [Troubleshooting](Docs/troubleshooting.md) | Configuration checks and troubleshooting guidance |
| [Testing and Validation](Docs/testing-and-validation.md) | Validation approach |
| [Cost and Cleanup](cost-and-cleanup.md) | AWS cost awareness and cleanup checklist |

## Learning Outcomes

Through this project, I gained practical experience in:

- AWS networking and subnet segmentation.
- IAM roles and permission management.
- S3 security and KMS encryption.
- AWS audit logging and configuration monitoring.
- CloudWatch monitoring and alarms.
- Secure EC2 management using AWS Systems Manager.

## Cost Awareness

AWS resources may incur charges depending on usage and configuration. Resource cleanup and billing monitoring are important parts of this project.

Refer to [Cost and Cleanup](cost-and-cleanup.md) before deploying or removing resources.

## Disclaimer

This project is developed for educational and portfolio demonstration purposes. Screenshots and documentation represent the configurations implemented during the project. Always review AWS security settings, resource dependencies, and pricing before deploying resources in a production environment.

---

**Author:** Sathriyan V  
**Domain:** AWS Cloud Security
