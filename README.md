# Bhavesh Sadhu

# Prerequisites and Requirements

This document outlines all prerequisites and requirements for deploying Red Hat OpenShift Service on AWS (ROSA).

## Table of Contents

1. [Account Requirements](#account-requirements)
2. [Software Requirements](#software-requirements)
3. [AWS Requirements](#aws-requirements)
4. [Network Requirements](#network-requirements)
5. [Service Quotas](#service-quotas)
6. [Installation Steps](#installation-steps)

## Account Requirements

### Red Hat Account
- Active Red Hat account
- ROSA entitlement/subscription
- Access to Red Hat Hybrid Cloud Console: https://console.redhat.com

### AWS Account
- Active AWS account with billing enabled
- Administrative access or appropriate IAM permissions
- AWS Organizations (optional, for multi-account setup)

## Software Requirements

### Required Tools

| Tool | Minimum Version | Purpose |
|------|----------------|---------|
| AWS CLI | 2.x | AWS resource management |
| ROSA CLI | Latest | ROSA cluster management |
| OpenShift CLI (oc) | 4.x | OpenShift operations |
| Terraform | 1.0+ | Infrastructure as Code (for automated setup) |
| jq | 1.6+ | JSON processing |
| Git | 2.x | Version control |

### Installation Commands

#### macOS (using Homebrew)
```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install AWS CLI
brew install awscli

# Install ROSA CLI
brew install rosa-cli

# Install OpenShift CLI
brew install openshift-cli

# Install Terraform
brew install terraform

# Install jq
brew install jq
```

#### Linux (Ubuntu/Debian)
```bash
# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Install ROSA CLI
wget https://mirror.openshift.com/pub/openshift-v4/clients/rosa/latest/rosa-linux.tar.gz
tar -xvf rosa-linux.tar.gz
sudo mv rosa /usr/local/bin/
rosa version

# Install OpenShift CLI
wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/latest/openshift-client-linux.tar.gz
tar -xvf openshift-client-linux.tar.gz
sudo mv oc kubectl /usr/local/bin/

# Install Terraform
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

# Install jq
sudo apt-get install jq
```

#### Windows (using Chocolatey)
```powershell
# Install Chocolatey if not already installed
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Install tools
choco install awscli
choco install rosa-cli
choco install openshift-cli
choco install terraform
choco install jq
```

## AWS Requirements

### IAM Permissions

The AWS user/role must have permissions to create and manage:
- VPC and networking resources (Subnets, Route Tables, Internet Gateways, NAT Gateways)
- EC2 instances and Auto Scaling Groups
- Elastic Load Balancers (ELB/ALB/NLB)
- IAM roles and policies
- S3 buckets
- Route53 hosted zones (for custom domains)
- CloudWatch logs and metrics
- KMS keys (for encryption)

### Minimum IAM Policy
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:*",
        "elasticloadbalancing:*",
        "iam:*",
        "route53:*",
        "s3:*",
        "cloudwatch:*",
        "autoscaling:*",
        "kms:*"
      ],
      "Resource": "*"
    }
  ]
}
```

### AWS Regions

ROSA is available in the following AWS regions:
- us-east-1 (N. Virginia)
- us-east-2 (Ohio)
- us-west-1 (N. California)
- us-west-2 (Oregon)
- ca-central-1 (Canada)
- eu-central-1 (Frankfurt)
- eu-west-1 (Ireland)
- eu-west-2 (London)
- eu-west-3 (Paris)
- ap-southeast-1 (Singapore)
- ap-southeast-2 (Sydney)
- ap-northeast-1 (Tokyo)
- ap-south-1 (Mumbai)

## Network Requirements

### VPC Requirements
- CIDR block: Minimum /16 (e.g., 10.0.0.0/16)
- At least 2 Availability Zones
- Public and Private subnets in each AZ
- Internet Gateway for public subnets
- NAT Gateway for private subnets
- VPC DNS resolution enabled
- VPC DNS hostnames enabled

### Subnet Requirements

**Public Subnets:**
- Minimum /24 per AZ
- Route to Internet Gateway
- Auto-assign public IP enabled

**Private Subnets:**
- Minimum /24 per AZ
- Route to NAT Gateway
- Used for worker nodes

### Network CIDR Recommendations

| Component | CIDR | Purpose |
|-----------|------|---------|
| VPC | 10.0.0.0/16 | Main VPC |
| Public Subnet AZ1 | 10.0.1.0/24 | Public resources AZ1 |
| Public Subnet AZ2 | 10.0.2.0/24 | Public resources AZ2 |
| Private Subnet AZ1 | 10.0.10.0/24 | Worker nodes AZ1 |
| Private Subnet AZ2 | 10.0.20.0/24 | Worker nodes AZ2 |
| Pod Network | 10.128.0.0/14 | OpenShift pod network |
| Service Network | 172.30.0.0/16 | OpenShift service network |

### Firewall Requirements

**Inbound:**
- Port 443 (HTTPS) - API and console access
- Port 6443 (HTTPS) - Kubernetes API
- Port 80 (HTTP) - Application routes (optional)

**Outbound:**
- Port 443 (HTTPS) - Red Hat registries, AWS APIs
- Port 80 (HTTP) - Package repositories
- Port 22 (SSH) - For debugging (optional)

## Service Quotas

### Required AWS Service Quotas

Verify and request increases for the following quotas:

| Service | Quota | Minimum Required |
|---------|-------|------------------|
| EC2 | Running On-Demand Standard instances | 100 vCPUs |
| EC2 | Elastic IP addresses | 5 |
| VPC | VPCs per Region | 5 |
| VPC | Internet gateways per Region | 5 |
| VPC | NAT gateways per AZ | 5 |
| ELB | Application Load Balancers | 50 |
| ELB | Network Load Balancers | 50 |
| Route53 | Hosted zones | 500 |
| S3 | Buckets | 100 |

### Check Current Quotas
```bash
# Check EC2 vCPU quota
aws service-quotas get-service-quota \
  --service-code ec2 \
  --quota-code L-1216C47A \
  --region us-east-1

# Check VPC quota
aws service-quotas get-service-quota \
  --service-code vpc \
  --quota-code L-F678F1CE \
  --region us-east-1
```

### Request Quota Increases
```bash
# Request EC2 vCPU increase
aws service-quotas request-service-quota-increase \
  --service-code ec2 \
  --quota-code L-1216C47A \
  --desired-value 200 \
  --region us-east-1
```

## Installation Steps

### 1. Configure AWS CLI
```bash
# Configure AWS credentials
aws configure

# Verify configuration
aws sts get-caller-identity
```

### 2. Initialize ROSA CLI
```bash
# Login to ROSA
rosa login

# Verify ROSA CLI
rosa version

# Verify AWS account
rosa verify quota
rosa verify permissions
```

### 3. Enable ROSA in AWS Account
```bash
# Initialize ROSA in your AWS account
rosa init

# Verify initialization
rosa whoami
```

### 4. Create Required IAM Roles
```bash
# Create account-wide IAM roles
rosa create account-roles --mode auto --yes

# Verify roles
rosa list account-roles
```

### 5. Verify Prerequisites
```bash
# Run verification script
./scripts/verify-quotas.sh

# Check all prerequisites
rosa verify quota
rosa verify permissions
rosa verify network
```

## Verification Checklist

Before proceeding with cluster creation, verify:

- [ ] AWS CLI configured and authenticated
- [ ] ROSA CLI installed and logged in
- [ ] OpenShift CLI (oc) installed
- [ ] Terraform installed (for automated setup)
- [ ] AWS account has sufficient service quotas
- [ ] IAM permissions are correctly configured
- [ ] ROSA account roles created
- [ ] Network requirements met (VPC, subnets, gateways)
- [ ] Red Hat account has ROSA entitlement
- [ ] All required tools are latest versions

## 🔗 Additional Resources

- [ROSA Documentation](https://docs.openshift.com/rosa/)
- [AWS Service Quotas](https://console.aws.amazon.com/servicequotas/)
- [Red Hat Hybrid Cloud Console](https://console.redhat.com)
- [ROSA Prerequisites Official Guide](https://docs.openshift.com/rosa/rosa_planning/rosa-sts-aws-prereqs.html)

## Troubleshooting

If you encounter issues during prerequisite setup:

1. **AWS CLI not authenticated:**
   ```bash
   aws configure
   aws sts get-caller-identity
   ```

2. **ROSA CLI login fails:**
   ```bash
   rosa login --token=<your-token>
   ```

3. **Insufficient permissions:**
   - Review IAM policies
   - Ensure user has AdministratorAccess or equivalent

4. **Quota limits:**
   - Request increases through AWS Service Quotas console
   - Allow 24-48 hours for approval
