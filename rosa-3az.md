# Complete ROSA Cluster Setup Guide - 3 Availability Zones

This guide provides detailed step-by-step instructions for deploying a Red Hat OpenShift Service on AWS (ROSA) cluster across 3 availability zones.

## Table of Contents

1. [Environment Setup](#environment-setup)
2. [AWS Account Preparation](#aws-account-preparation)
3. [Network Infrastructure Setup](#network-infrastructure-setup)
4. [IAM Configuration](#iam-configuration)
5. [ROSA Cluster Deployment](#rosa-cluster-deployment)
6. [Cluster Verification](#cluster-verification)
7. [Access Configuration](#access-configuration)
8. [Post-Deployment Tasks](#post-deployment-tasks)

## Environment Setup

### Step 1: Install Required Tools

#### Install AWS CLI

**macOS:**
```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
rm AWSCLIV2.pkg
```

**Linux:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip
```

**Verify Installation:**
```bash
aws --version
```

#### Install ROSA CLI

**macOS:**
```bash
wget https://mirror.openshift.com/pub/openshift-v4/clients/rosa/latest/rosa-darwin.tar.gz
tar -xzf rosa-darwin.tar.gz
sudo mv rosa /usr/local/bin/
rm rosa-darwin.tar.gz
```

**Linux:**
```bash
wget https://mirror.openshift.com/pub/openshift-v4/clients/rosa/latest/rosa-linux.tar.gz
tar -xzf rosa-linux.tar.gz
sudo mv rosa /usr/local/bin/
rm rosa-linux.tar.gz
```

**Verify Installation:**
```bash
rosa version
```

#### Install OpenShift CLI

**macOS:**
```bash
wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/latest/openshift-client-mac.tar.gz
tar -xzf openshift-client-mac.tar.gz
sudo mv oc kubectl /usr/local/bin/
rm openshift-client-mac.tar.gz
```

**Linux:**
```bash
wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/latest/openshift-client-linux.tar.gz
tar -xzf openshift-client-linux.tar.gz
sudo mv oc kubectl /usr/local/bin/
rm openshift-client-linux.tar.gz README.md
```

**Verify Installation:**
```bash
oc version --client
```

### Step 2: Configure AWS Credentials

```bash
aws configure
```

Enter the following when prompted:
- AWS Access Key ID
- AWS Secret Access Key
- Default region name: us-east-1
- Default output format: json

**Verify Configuration:**
```bash
aws sts get-caller-identity
```

Expected output:
```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/username"
}
```

### Step 3: Set Environment Variables

```bash
export AWS_REGION=us-east-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export CLUSTER_NAME=rosa-3az-cluster
export VPC_CIDR=10.0.0.0/16

echo "AWS Region: $AWS_REGION"
echo "AWS Account ID: $AWS_ACCOUNT_ID"
echo "Cluster Name: $CLUSTER_NAME"
```

## AWS Account Preparation

### Step 1: Login to Red Hat

Get your offline token from: https://console.redhat.com/openshift/token

```bash
rosa login --token=YOUR_OFFLINE_TOKEN_HERE
```

**Verify Login:**
```bash
rosa whoami
```

### Step 2: Initialize ROSA

```bash
rosa init
```

This command will:
- Verify your AWS credentials
- Check AWS permissions
- Enable ROSA service in your AWS account

### Step 3: Verify AWS Quotas

```bash
rosa verify quota
```

Required quotas for 3 AZ deployment:
- Running On-Demand Standard instances: 300 vCPUs minimum
- VPCs per Region: 5
- Internet gateways per Region: 5
- NAT gateways per AZ: 5
- Elastic IPs: 5
- Application Load Balancers: 50
- Network Load Balancers: 50

**Check specific quotas:**
```bash
aws service-quotas get-service-quota \
  --service-code ec2 \
  --quota-code L-1216C47A \
  --region $AWS_REGION
```

**Request quota increase if needed:**
```bash
aws service-quotas request-service-quota-increase \
  --service-code ec2 \
  --quota-code L-1216C47A \
  --desired-value 300 \
  --region $AWS_REGION
```

### Step 4: Verify Permissions

```bash
rosa verify permissions
```

## Network Infrastructure Setup

### Step 1: Create VPC

```bash
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block $VPC_CIDR \
  --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=$CLUSTER_NAME-vpc}]" \
  --query 'Vpc.VpcId' \
  --output text)

echo "VPC ID: $VPC_ID"
```

**Enable DNS:**
```bash
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support
```

### Step 2: Get Availability Zones

```bash
AZ1=$(aws ec2 describe-availability-zones \
  --region $AWS_REGION \
  --query 'AvailabilityZones[0].ZoneName' \
  --output text)

AZ2=$(aws ec2 describe-availability-zones \
  --region $AWS_REGION \
  --query 'AvailabilityZones[1].ZoneName' \
  --output text)

AZ3=$(aws ec2 describe-availability-zones \
  --region $AWS_REGION \
  --query 'AvailabilityZones[2].ZoneName' \
  --output text)

echo "Availability Zone 1: $AZ1"
echo "Availability Zone 2: $AZ2"
echo "Availability Zone 3: $AZ3"
```

### Step 3: Create Internet Gateway

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications "ResourceType=internet-gateway,Tags=[{Key=Name,Value=$CLUSTER_NAME-igw}]" \
  --query 'InternetGateway.InternetGatewayId' \
  --output text)

echo "Internet Gateway ID: $IGW_ID"
```

**Attach to VPC:**
```bash
aws ec2 attach-internet-gateway \
  --vpc-id $VPC_ID \
  --internet-gateway-id $IGW_ID
```

### Step 4: Create Public Subnets (3 AZs)

**Public Subnet in AZ1:**
```bash
PUBLIC_SUBNET_1=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 \
  --availability-zone $AZ1 \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$CLUSTER_NAME-public-$AZ1}]" \
  --query 'Subnet.SubnetId' \
  --output text)

aws ec2 modify-subnet-attribute \
  --subnet-id $PUBLIC_SUBNET_1 \
  --map-public-ip-on-launch

echo "Public Subnet 1: $PUBLIC_SUBNET_1 ($AZ1)"
```

**Public Subnet in AZ2:**
```bash
PUBLIC_SUBNET_2=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.2.0/24 \
  --availability-zone $AZ2 \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$CLUSTER_NAME-public-$AZ2}]" \
  --query 'Subnet.SubnetId' \
  --output text)

aws ec2 modify-subnet-attribute \
  --subnet-id $PUBLIC_SUBNET_2 \
  --map-public-ip-on-launch

echo "Public Subnet 2: $PUBLIC_SUBNET_2 ($AZ2)"
```

**Public Subnet in AZ3:**
```bash
PUBLIC_SUBNET_3=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.3.0/24 \
  --availability-zone $AZ3 \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$CLUSTER_NAME-public-$AZ3}]" \
  --query 'Subnet.SubnetId' \
  --output text)

aws ec2 modify-subnet-attribute \
  --subnet-id $PUBLIC_SUBNET_3 \
  --map-public-ip-on-launch

echo "Public Subnet 3: $PUBLIC_SUBNET_3 ($AZ3)"
```

### Step 5: Create Private Subnets (3 AZs)

**Private Subnet in AZ1:**
```bash
PRIVATE_SUBNET_1=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.10.0/24 \
  --availability-zone $AZ1 \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$CLUSTER_NAME-private-$AZ1}]" \
  --query 'Subnet.SubnetId' \
  --output text)

echo "Private Subnet 1: $PRIVATE_SUBNET_1 ($AZ1)"
```

**Private Subnet in AZ2:**
```bash
PRIVATE_SUBNET_2=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.20.0/24 \
  --availability-zone $AZ2 \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$CLUSTER_NAME-private-$AZ2}]" \
  --query 'Subnet.SubnetId' \
  --output text)

echo "Private Subnet 2: $PRIVATE_SUBNET_2 ($AZ2)"
```

**Private Subnet in AZ3:**
```bash
PRIVATE_SUBNET_3=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.30.0/24 \
  --availability-zone $AZ3 \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$CLUSTER_NAME-private-$AZ3}]" \
  --query 'Subnet.SubnetId' \
  --output text)

echo "Private Subnet 3: $PRIVATE_SUBNET_3 ($AZ3)"
```

### Step 6: Allocate Elastic IPs (3 for NAT Gateways)

**Elastic IP for AZ1:**
```bash
EIP_1=$(aws ec2 allocate-address \
  --domain vpc \
  --tag-specifications "ResourceType=elastic-ip,Tags=[{Key=Name,Value=$CLUSTER_NAME-eip-$AZ1}]" \
  --query 'AllocationId' \
  --output text)

echo "Elastic IP 1: $EIP_1"
```

**Elastic IP for AZ2:**
```bash
EIP_2=$(aws ec2 allocate-address \
  --domain vpc \
  --tag-specifications "ResourceType=elastic-ip,Tags=[{Key=Name,Value=$CLUSTER_NAME-eip-$AZ2}]" \
  --query 'AllocationId' \
  --output text)

echo "Elastic IP 2: $EIP_2"
```

**Elastic IP for AZ3:**
```bash
EIP_3=$(aws ec2 allocate-address \
  --domain vpc \
  --tag-specifications "ResourceType=elastic-ip,Tags=[{Key=Name,Value=$CLUSTER_NAME-eip-$AZ3}]" \
  --query 'AllocationId' \
  --output text)

echo "Elastic IP 3: $EIP_3"
```

### Step 7: Create NAT Gateways (3 AZs)

**NAT Gateway in AZ1:**
```bash
NAT_GW_1=$(aws ec2 create-nat-gateway \
  --subnet-id $PUBLIC_SUBNET_1 \
  --allocation-id $EIP_1 \
  --tag-specifications "ResourceType=natgateway,Tags=[{Key=Name,Value=$CLUSTER_NAME-nat-$AZ1}]" \
  --query 'NatGateway.NatGatewayId' \
  --output text)

echo "NAT Gateway 1: $NAT_GW_1"
```

**NAT Gateway in AZ2:**
```bash
NAT_GW_2=$(aws ec2 create-nat-gateway \
  --subnet-id $PUBLIC_SUBNET_2 \
  --allocation-id $EIP_2 \
  --tag-specifications "ResourceType=natgateway,Tags=[{Key=Name,Value=$CLUSTER_NAME-nat-$AZ2}]" \
  --query 'NatGateway.NatGatewayId' \
  --output text)

echo "NAT Gateway 2: $NAT_GW_2"
```

**NAT Gateway in AZ3:**
```bash
NAT_GW_3=$(aws ec2 create-nat-gateway \
  --subnet-id $PUBLIC_SUBNET_3 \
  --allocation-id $EIP_3 \
  --tag-specifications "ResourceType=natgateway,Tags=[{Key=Name,Value=$CLUSTER_NAME-nat-$AZ3}]" \
  --query 'NatGateway.NatGatewayId' \
  --output text)

echo "NAT Gateway 3: $NAT_GW_3"
```

**Wait for NAT Gateways to be available:**
```bash
echo "Waiting for NAT Gateways to be available (this takes 2-3 minutes)..."
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_GW_1 $NAT_GW_2 $NAT_GW_3
echo "All NAT Gateways are now available"
```

### Step 8: Create and Configure Route Tables

**Create Public Route Table:**
```bash
PUBLIC_RT=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=$CLUSTER_NAME-public-rt}]" \
  --query 'RouteTable.RouteTableId' \
  --output text)

echo "Public Route Table: $PUBLIC_RT"
```

**Add route to Internet Gateway:**
```bash
aws ec2 create-route \
  --route-table-id $PUBLIC_RT \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id $IGW_ID
```

**Associate public subnets with public route table:**
```bash
aws ec2 associate-route-table --subnet-id $PUBLIC_SUBNET_1 --route-table-id $PUBLIC_RT
aws ec2 associate-route-table --subnet-id $PUBLIC_SUBNET_2 --route-table-id $PUBLIC_RT
aws ec2 associate-route-table --subnet-id $PUBLIC_SUBNET_3 --route-table-id $PUBLIC_RT
```

**Create Private Route Table for AZ1:**
```bash
PRIVATE_RT_1=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=$CLUSTER_NAME-private-rt-$AZ1}]" \
  --query 'RouteTable.RouteTableId' \
  --output text)

aws ec2 create-route \
  --route-table-id $PRIVATE_RT_1 \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id $NAT_GW_1

aws ec2 associate-route-table --subnet-id $PRIVATE_SUBNET_1 --route-table-id $PRIVATE_RT_1

echo "Private Route Table 1: $PRIVATE_RT_1"
```

**Create Private Route Table for AZ2:**
```bash
PRIVATE_RT_2=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=$CLUSTER_NAME-private-rt-$AZ2}]" \
  --query 'RouteTable.RouteTableId' \
  --output text)

aws ec2 create-route \
  --route-table-id $PRIVATE_RT_2 \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id $NAT_GW_2

aws ec2 associate-route-table --subnet-id $PRIVATE_SUBNET_2 --route-table-id $PRIVATE_RT_2

echo "Private Route Table 2: $PRIVATE_RT_2"
```

**Create Private Route Table for AZ3:**
```bash
PRIVATE_RT_3=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=$CLUSTER_NAME-private-rt-$AZ3}]" \
  --query 'RouteTable.RouteTableId' \
  --output text)

aws ec2 create-route \
  --route-table-id $PRIVATE_RT_3 \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id $NAT_GW_3

aws ec2 associate-route-table --subnet-id $PRIVATE_SUBNET_3 --route-table-id $PRIVATE_RT_3

echo "Private Route Table 3: $PRIVATE_RT_3"
```

### Step 9: Save Network Configuration

```bash
cat > network-config.env <<EOF
# Network Configuration for $CLUSTER_NAME
export VPC_ID=$VPC_ID
export IGW_ID=$IGW_ID

# Availability Zones
export AZ1=$AZ1
export AZ2=$AZ2
export AZ3=$AZ3

# Public Subnets
export PUBLIC_SUBNET_1=$PUBLIC_SUBNET_1
export PUBLIC_SUBNET_2=$PUBLIC_SUBNET_2
export PUBLIC_SUBNET_3=$PUBLIC_SUBNET_3

# Private Subnets
export PRIVATE_SUBNET_1=$PRIVATE_SUBNET_1
export PRIVATE_SUBNET_2=$PRIVATE_SUBNET_2
export PRIVATE_SUBNET_3=$PRIVATE_SUBNET_3

# NAT Gateways
export NAT_GW_1=$NAT_GW_1
export NAT_GW_2=$NAT_GW_2
export NAT_GW_3=$NAT_GW_3

# Elastic IPs
export EIP_1=$EIP_1
export EIP_2=$EIP_2
export EIP_3=$EIP_3

# Route Tables
export PUBLIC_RT=$PUBLIC_RT
export PRIVATE_RT_1=$PRIVATE_RT_1
export PRIVATE_RT_2=$PRIVATE_RT_2
export PRIVATE_RT_3=$PRIVATE_RT_3
EOF

echo "Network configuration saved to network-config.env"
cat network-config.env
```

## IAM Configuration

### Step 1: Create Account-Wide IAM Roles

```bash
rosa create account-roles --mode auto --yes
```

This creates the following roles:
- ManagedOpenShift-Installer-Role
- ManagedOpenShift-ControlPlane-Role
- ManagedOpenShift-Worker-Role
- ManagedOpenShift-Support-Role

**Verify roles:**
```bash
rosa list account-roles
```

### Step 2: Verify IAM Roles

```bash
aws iam list-roles | grep ManagedOpenShift
```

Expected output should show all 4 roles created.

## ROSA Cluster Deployment

### Step 1: Create ROSA Cluster with 3 AZs

```bash
rosa create cluster \
  --cluster-name $CLUSTER_NAME \
  --region $AWS_REGION \
  --version 4.14 \
  --compute-machine-type m5.xlarge \
  --compute-nodes 3 \
  --machine-cidr 10.0.0.0/16 \
  --service-cidr 172.30.0.0/16 \
  --pod-cidr 10.128.0.0/14 \
  --host-prefix 23 \
  --subnet-ids $PRIVATE_SUBNET_1,$PRIVATE_SUBNET_2,$PRIVATE_SUBNET_3 \
  --multi-az \
  --sts \
  --mode auto \
  --yes
```

Parameters explained:
- cluster-name: Name of your ROSA cluster
- region: AWS region for deployment
- version: OpenShift version (4.14 or later)
- compute-machine-type: EC2 instance type for worker nodes
- compute-nodes: Total number of worker nodes (3 minimum for 3 AZ, 1 per AZ)
- machine-cidr: VPC CIDR block
- service-cidr: Internal service network CIDR
- pod-cidr: Pod network CIDR
- host-prefix: Subnet prefix for each node
- subnet-ids: Private subnet IDs (comma-separated, one per AZ)
- multi-az: Enable multi-AZ deployment
- sts: Use AWS STS for authentication
- mode auto: Automatically create required resources
- yes: Auto-approve prompts

### Step 2: Monitor Cluster Creation

The cluster creation process takes approximately 30-40 minutes.

**Watch installation progress:**
```bash
rosa logs install --cluster $CLUSTER_NAME --watch
```

**Check cluster status:**
```bash
rosa describe cluster --cluster $CLUSTER_NAME
```

**List all clusters:**
```bash
rosa list clusters
```

### Step 3: Create Operator Roles

After cluster creation starts, create operator roles:

```bash
rosa create operator-roles --cluster $CLUSTER_NAME --mode auto --yes
```

### Step 4: Create OIDC Provider

```bash
rosa create oidc-provider --cluster $CLUSTER_NAME --mode auto --yes
```

### Step 5: Wait for Cluster Ready

```bash
while true; do
  STATE=$(rosa describe cluster --cluster $CLUSTER_NAME --output json | grep -o '"state":"[^"]*"' | cut -d'"' -f4)
  echo "Cluster state: $STATE"
  if [ "$STATE" = "ready" ]; then
    echo "Cluster is ready"
    break
  fi
  sleep 60
done
```

## Cluster Verification

### Step 1: Get Cluster Information

```bash
rosa describe cluster --cluster $CLUSTER_NAME
```

Save important information:
- Cluster ID
- API URL
- Console URL
- OpenShift version
- State (should be "ready")

**Get cluster details in JSON:**
```bash
rosa describe cluster --cluster $CLUSTER_NAME --output json > cluster-info.json
```

**Extract URLs:**
```bash
API_URL=$(rosa describe cluster --cluster $CLUSTER_NAME --output json | grep -o '"api":{"url":"[^"]*"' | cut -d'"' -f6)
CONSOLE_URL=$(rosa describe cluster --cluster $CLUSTER_NAME --output json | grep -o '"console":{"url":"[^"]*"' | cut -d'"' -f6)

echo "API URL: $API_URL"
echo "Console URL: $CONSOLE_URL"
```

### Step 2: Verify Cluster Operators

```bash
rosa list operators --cluster $CLUSTER_NAME
```

All operators should show as "Available".

### Step 3: Verify Machine Pools

```bash
rosa list machinepools --cluster $CLUSTER_NAME
```

You should see the default machine pool with nodes distributed across 3 AZs.

### Step 4: Verify Ingress

```bash
rosa list ingresses --cluster $CLUSTER_NAME
```

### Step 5: Verify Network Configuration

**Check VPC:**
```bash
aws ec2 describe-vpcs --vpc-ids $VPC_ID
```

**Check subnets:**
```bash
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID"
```

**Check NAT Gateways:**
```bash
aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values=$VPC_ID"
```

**Verify all 3 NAT Gateways are available:**
```bash
aws ec2 describe-nat-gateways \
  --filter "Name=vpc-id,Values=$VPC_ID" \
  --query 'NatGateways[*].[NatGatewayId,State,SubnetId]' \
  --output table
```

## Access Configuration

### Step 1: Create Cluster Admin User

```bash
rosa create admin --cluster $CLUSTER_NAME
```

This command will output:
- Username: cluster-admin
- Password: (randomly generated)
- Login command

Save the credentials securely.

Example output:
```
W: It is recommended to add an identity provider to login to this cluster. See 'rosa create idp --help' for more information.
I: Admin account has been added to cluster 'rosa-3az-cluster'.
I: Please securely store this generated password. If you lose this password you can delete and recreate the cluster admin user.
I: To login, run the following command:

   oc login https://api.rosa-3az-cluster.abcd.p1.openshiftapps.com:6443 \
     --username cluster-admin \
     --password AbCdEf12-GhIj34-KlMn56-OpQr78
```

### Step 2: Login to Cluster

```bash
oc login $API_URL --username cluster-admin --password YOUR_PASSWORD
```

**Verify login:**
```bash
oc whoami
```

Expected output: `cluster-admin`

### Step 3: Verify Nodes

```bash
oc get nodes
```

Expected output should show nodes across 3 availability zones:
```
NAME                                         STATUS   ROLES    AGE   VERSION
ip-10-0-10-100.us-east-1.compute.internal   Ready    worker   10m   v1.27.6+b49f9d1
ip-10-0-20-100.us-east-1.compute.internal   Ready    worker   10m   v1.27.6+b49f9d1
ip-10-0-30-100.us-east-1.compute.internal   Ready    worker   10m   v1.27.6+b49f9d1
```

**Check node details:**
```bash
oc get nodes -o wide
```

**Verify nodes are in different AZs:**
```bash
oc get nodes -o custom-columns=NAME:.metadata.name,ZONE:.metadata.labels.topology\.kubernetes\.io/zone
```

Expected output:
```
NAME                                         ZONE
ip-10-0-10-100.us-east-1.compute.internal   us-east-1a
ip-10-0-20-100.us-east-1.compute.internal   us-east-1b
ip-10-0-30-100.us-east-1.compute.internal   us-east-1c
```

### Step 4: Check Cluster Operators

```bash
oc get clusteroperators
```

All operators should show:
- AVAILABLE: True
- PROGRESSING: False
- DEGRADED: False

### Step 5: Access Web Console

Open your browser and navigate to the Console URL:
```bash
echo $CONSOLE_URL
```

Login with:
- Username: cluster-admin
- Password: (from Step 1)

## Post-Deployment Tasks

### Step 1: Configure Identity Provider

Instead of using the admin user, configure an identity provider for regular access.

**GitHub Identity Provider:**
```bash
rosa create idp \
  --cluster $CLUSTER_NAME \
  --type github \
  --name github-idp \
  --client-id YOUR_GITHUB_CLIENT_ID \
  --client-secret YOUR_GITHUB_CLIENT_SECRET \
  --organizations YOUR_GITHUB_ORG
```

**Google Identity Provider:**
```bash
rosa create idp \
  --cluster $CLUSTER_NAME \
  --type google \
  --name google-idp \
  --client-id YOUR_GOOGLE_CLIENT_ID \
  --client-secret YOUR_GOOGLE_CLIENT_SECRET \
  --hosted-domain YOUR_DOMAIN
```

**List identity providers:**
```bash
rosa list idps --cluster $CLUSTER_NAME
```

### Step 2: Grant User Permissions

After users login via identity provider, grant them appropriate permissions:

**Grant cluster-admin to a user:**
```bash
oc adm policy add-cluster-role-to-user cluster-admin USERNAME
```

**Grant admin access to a project:**
```bash
oc adm policy add-role-to-user admin USERNAME -n PROJECT_NAME
```

### Step 3: Create Additional Machine Pools

To add more worker nodes or different instance types:

**Create a new machine pool:**
```bash
rosa create machinepool \
  --cluster $CLUSTER_NAME \
  --name additional-pool \
  --replicas 3 \
  --instance-type m5.2xlarge
```

**Enable autoscaling:**
```bash
rosa create machinepool \
  --cluster $CLUSTER_NAME \
  --name autoscale-pool \
  --enable-autoscaling \
  --min-replicas 3 \
  --max-replicas 9 \
  --instance-type m5.xlarge
```

**List machine pools:**
```bash
rosa list machinepools --cluster $CLUSTER_NAME
```

### Step 4: Configure Monitoring

**Check monitoring stack:**
```bash
oc get pods -n openshift-monitoring
```

**Enable user workload monitoring:**
```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
EOF
```

**Verify user workload monitoring:**
```bash
oc get pods -n openshift-user-workload-monitoring
```

### Step 5: Configure Logging

**Create logging namespace:**
```bash
oc create namespace openshift-logging
```

**Install Cluster Logging Operator:**
```bash
cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: cluster-logging
  namespace: openshift-logging
spec:
  targetNamespaces:
  - openshift-logging
EOF
```

**Subscribe to Cluster Logging:**
```bash
cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: cluster-logging
  namespace: openshift-logging
spec:
  channel: stable
  name: cluster-logging
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF
```

### Step 6: Deploy Sample Application

**Create a new project:**
```bash
oc new-project sample-app
```

**Deploy application:**
```bash
oc new-app https://github.com/sclorg/nodejs-ex
```

**Expose the service:**
```bash
oc expose svc/nodejs-ex
```

**Get the route:**
```bash
oc get route nodejs-ex
```

**Test the application:**
```bash
ROUTE=$(oc get route nodejs-ex -o jsonpath='{.spec.host}')
curl http://$ROUTE
```

### Step 7: Configure Storage

**List available storage classes:**
```bash
oc get storageclass
```

**Create a PVC:**
```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
  namespace: sample-app
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: gp3-csi
EOF
```

**Verify PVC:**
```bash
oc get pvc -n sample-app
```

### Step 8: Configure Network Policies

**Create a network policy:**
```bash
cat <<EOF | oc apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-same-namespace
  namespace: sample-app
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector: {}
EOF
```

**List network policies:**
```bash
oc get networkpolicies -n sample-app
```

### Step 9: Setup Backup

**Install OADP Operator:**
```bash
oc create namespace openshift-adp
```

**Create S3 bucket for backups:**
```bash
BACKUP_BUCKET="${CLUSTER_NAME}-backups"
aws s3 mb s3://$BACKUP_BUCKET --region $AWS_REGION
```

**Create credentials secret:**
```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: cloud-credentials
  namespace: openshift-adp
type: Opaque
stringData:
  cloud: |
    [default]
    aws_access_key_id=$(aws configure get aws_access_key_id)
    aws_secret_access_key=$(aws configure get aws_secret_access_key)
EOF
```

### Step 10: Configure Autoscaling

**Enable cluster autoscaler:**
```bash
cat <<EOF | oc apply -f -
apiVersion: autoscaling.openshift.io/v1
kind: ClusterAutoscaler
metadata:
  name: default
spec:
  podPriorityThreshold: -10
  resourceLimits:
    maxNodesTotal: 24
    cores:
      min: 8
      max: 128
    memory:
      min: 4
      max: 256
  scaleDown:
    enabled: true
    delayAfterAdd: 10m
    delayAfterDelete: 10s
    delayAfterFailure: 3m
    unneededTime: 10m
EOF
```

## Verification Checklist

Complete this checklist to ensure your cluster is properly configured:

- Cluster state is "ready"
- All 3 availability zones are active
- All cluster operators are available
- Nodes are distributed across 3 AZs
- NAT Gateways are running in all 3 AZs
- Can login via oc CLI
- Can access web console
- Identity provider configured
- Sample application deployed successfully
- Monitoring is operational
- Storage classes available
- Network connectivity verified

## Cluster Information Summary

Save this information for future reference:

```bash
cat > cluster-summary.txt <<EOF
Cluster Name: $CLUSTER_NAME
Cluster ID: $(rosa describe cluster --cluster $CLUSTER_NAME --output json | grep -o '"id":"[^"]*"' | cut -d'"' -f4)
Region: $AWS_REGION
API URL: $API_URL
Console URL: $CONSOLE_URL
OpenShift Version: $(rosa describe cluster --cluster $CLUSTER_NAME --output json | grep -o '"version":"[^"]*"' | cut -d'"' -f4)

Network Configuration:
VPC ID: $VPC_ID
VPC CIDR: $VPC_CIDR

Availability Zones:
- $AZ1
- $AZ2
- $AZ3

Private Subnets:
- $PRIVATE_SUBNET_1 ($AZ1)
- $PRIVATE_SUBNET_2 ($AZ2)
- $PRIVATE_SUBNET_3 ($AZ3)

Public Subnets:
- $PUBLIC_SUBNET_1 ($AZ1)
- $PUBLIC_SUBNET_2 ($AZ2)
- $PUBLIC_SUBNET_3 ($AZ3)

NAT Gateways:
- $NAT_GW_1 ($AZ1)
- $NAT_GW_2 ($AZ2)
- $NAT_GW_3 ($AZ3)

Created: $(date)
EOF

cat cluster-summary.txt
```

## Cost Estimation

Estimated monthly costs for 3 AZ ROSA cluster:

ROSA Subscription:
- Base subscription: 2000 - 3000 per month

AWS Infrastructure:
- EC2 Instances (3 x m5.xlarge): approximately 450 per month
- EBS Volumes (3 x 300GB): approximately 90 per month
- NAT Gateways (3): approximately 135 per month
- Load Balancers: approximately 50 per month
- Data Transfer: Variable

Total Estimated Cost: 2725 - 3725 per month

Note: Actual costs vary based on usage, instance types, and data transfer.

## Maintenance Tasks

### Regular Maintenance

**Check cluster health:**
```bash
rosa describe cluster --cluster $CLUSTER_NAME
oc get clusteroperators
oc get nodes
```

**Update cluster:**
```bash
rosa list upgrades --cluster $CLUSTER_NAME
rosa upgrade cluster --cluster $CLUSTER_NAME --version VERSION
```

**Scale machine pool:**
```bash
rosa edit machinepool --cluster $CLUSTER_NAME --replicas 6 default
```

**View cluster logs:**
```bash
rosa logs install --cluster $CLUSTER_NAME
```

### Backup Procedures

**Create backup:**
```bash
oc create backup full-backup --include-namespaces '*' -n openshift-adp
```

**List backups:**
```bash
oc get backups -n openshift-adp
```

**Restore from backup:**
```bash
oc create restore my-restore --from-backup full-backup -n openshift-adp
```

## Troubleshooting

### Common Issues

**Issue: Cluster creation stuck**
```bash
rosa logs install --cluster $CLUSTER_NAME --watch
```

**Issue: Nodes not ready**
```bash
oc describe node NODE_NAME
oc get events --all-namespaces --sort-by='.lastTimestamp'
```

**Issue: Pod cannot pull image**
```bash
oc describe pod POD_NAME -n NAMESPACE
oc get events -n NAMESPACE
```

**Issue: Network connectivity problems**
```bash
aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values=$VPC_ID"
aws ec2 describe-route-tables --filter "Name=vpc-id,Values=$VPC_ID"
```

### Get Support

Red Hat Support:
- Create case: https://access.redhat.com/support/cases/
- Collect must-gather: oc adm must-gather

AWS Support:
- AWS Support Console: https://console.aws.amazon.com/support/

## Cleanup

To delete the cluster and all resources:

**Delete cluster:**
```bash
rosa delete cluster --cluster $CLUSTER_NAME --yes
```

**Wait for deletion:**
```bash
rosa logs uninstall --cluster $CLUSTER_NAME --watch
```

**Delete operator roles:**
```bash
rosa delete operator-roles --cluster $CLUSTER_NAME --mode auto --yes
```

**Delete OIDC provider:**
```bash
rosa delete oidc-provider --cluster $CLUSTER_NAME --mode auto --yes
```

**Delete network resources:**
```bash
# Delete NAT Gateways
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_GW_1
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_GW_2
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_GW_3

# Wait 2 minutes
sleep 120

# Release Elastic IPs
aws ec2 release-address --allocation-id $EIP_1
aws ec2 release-address --allocation-id $EIP_2
aws ec2 release-address --allocation-id $EIP_3

# Delete subnets
aws ec2 delete-subnet --subnet-id $PUBLIC_SUBNET_1
aws ec2 delete-subnet --subnet-id $PUBLIC_SUBNET_2
aws ec2 delete-subnet --subnet-id $PUBLIC_SUBNET_3
aws ec2 delete-subnet --subnet-id $PRIVATE_SUBNET_1
aws ec2 delete-subnet --subnet-id $PRIVATE_SUBNET_2
aws ec2 delete-subnet --subnet-id $PRIVATE_SUBNET_3

# Delete route tables
aws ec2 delete-route-table --route-table-id $PRIVATE_RT_1
aws ec2 delete-route-table --route-table-id $PRIVATE_RT_2
aws ec2 delete-route-table --route-table-id $PRIVATE_RT_3
aws ec2 delete-route-table --route-table-id $PUBLIC_RT

# Detach and delete Internet Gateway
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# Delete VPC
aws ec2 delete-vpc --vpc-id $VPC_ID
```

## Additional Resources

- ROSA Documentation: https://docs.openshift.com/rosa/
- OpenShift Documentation: https://docs.openshift.com/
- AWS Documentation: https://docs.aws.amazon.com/
- Red Hat Customer Portal: https://access.redhat.com/

## Conclusion

You have successfully deployed a production-ready ROSA cluster across 3 availability zones. The cluster provides high availability and fault tolerance with resources distributed across multiple AZs.

Key achievements:
- Multi-AZ deployment for high availability
- Secure network configuration with private subnets
- NAT Gateways in each AZ for redundancy
- Proper IAM roles and permissions
- Monitoring and logging configured
- Identity provider integration
- Sample application deployed

Next steps:
- Deploy your production applications
- Configure CI/CD pipelines
- Implement backup strategies
- Set up monitoring and alerting
- Document your architecture
- Train your team on OpenShift operations
