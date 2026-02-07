# AWS Secure Web Architecture CloudFormation Template

CloudFormation template for deploying a secure and highly available web architecture on AWS.

## Architecture

- VPC with public and private subnets across 2 Availability Zones
- Application Load Balancer in public subnets
- EC2 instance in private subnet (no public IP)
- NAT Gateway for outbound internet access
- Properly configured Security Groups
- IAM Role with SSM for EC2 management

## Deployment

```bash
aws cloudformation create-stack \
  --stack-name web-architecture \
  --template-body file://web-architecture.yaml \
  --capabilities CAPABILITY_IAM
```

## Outputs

- ALB DNS Name: Address to access the website
- Website URL: Full URL of the website
