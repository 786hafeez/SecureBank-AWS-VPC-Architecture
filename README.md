# SecureBank – Secure Multi-Tier AWS VPC Architecture

## Project Overview

This project demonstrates the design and implementation of a secure, multi-tier network architecture on Amazon Web Services (AWS).

The objective is to build an isolated and secure cloud network for a banking application using Amazon VPC, public and private subnets, Internet Gateway, NAT Gateway, EC2 instances, Network ACLs, Security Groups, VPC Flow Logs, and VPC Peering.

The architecture follows AWS networking best practices, with a focus on network isolation, controlled access, secure communication, and monitoring.

## Project Objectives

- Design a custom AWS VPC.
- Create public and private subnets across multiple Availability Zones.
- Configure Internet Gateway and route tables.
- Configure NAT Gateway for private subnet internet access.
- Deploy Ubuntu EC2 instances.
- Configure a Bastion Host for secure SSH access.
- Implement Security Groups and Network ACLs.
- Enable VPC Flow Logs for network monitoring.
- Establish VPC Peering between Production and Reporting VPCs.
- Test network connectivity and security controls.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Create an isolated network |
| Subnets | Separate public and private resources |
| Internet Gateway | Provide internet access to public subnets |
| NAT Gateway | Allow private instances to access the internet |
| Elastic IP | Provide a static public IP for NAT Gateway |
| Amazon EC2 | Host application and reporting servers |
| Security Groups | Control instance-level traffic |
| Network ACLs | Control subnet-level traffic |
| VPC Flow Logs | Monitor network traffic |
| VPC Peering | Connect Production and Reporting VPCs |
| Amazon CloudWatch | Store and monitor VPC Flow Logs |
| IAM | Manage permissions for Flow Logs |

## Network Architecture

### Production VPC

- VPC Name: SecureBank-Production
- CIDR Block: `10.10.0.0/16`

| Subnet | CIDR Block | Purpose |
|---|---|---|
| Public Subnet A | `10.10.1.0/24` | Bastion Host and NAT Gateway |
| Public Subnet B | `10.10.2.0/24` | Public subnet in second AZ |
| Private App Subnet A | `10.10.11.0/24` | Application workloads |
| Private App Subnet B | `10.10.12.0/24` | Application workloads |

### Reporting VPC

- VPC Name: SecureBank-Reporting
- CIDR Block: `10.20.0.0/16`
- Reporting Subnet: `10.20.1.0/24`

## Architecture Diagram

Add your AWS architecture diagram here.

`Architecture/architecture-diagram.png`

## Implementation Details

### 1. VPC and Subnet Configuration
Created Production and Reporting VPCs with separate CIDR ranges and configured public and private subnets.

### 2. Internet Gateway and Routing
Attached an Internet Gateway to the Production VPC and configured public route tables for internet connectivity.

### 3. NAT Gateway
Configured a NAT Gateway in a public subnet to provide outbound internet access to private EC2 instances.

### 4. EC2 and Bastion Host
Deployed Ubuntu EC2 instances and configured a Bastion Host to provide controlled SSH access to private instances.

### 5. Security Groups and Network ACLs
Configured security rules to restrict unnecessary inbound and outbound traffic and control communication between network tiers.

### 6. VPC Flow Logs
Configured VPC Flow Logs to capture network traffic information and send logs to Amazon CloudWatch.

### 7. VPC Peering
Configured connectivity between Production and Reporting VPCs using VPC Peering and appropriate route table entries.

## Security Implementation

- Restricted SSH access to authorized IP addresses.
- Allowed private EC2 SSH access only through the Bastion Host.
- Used private subnets for application workloads.
- Configured inbound and outbound NACL rules.
- Applied least-privilege network access where applicable.
- Enabled network traffic monitoring using VPC Flow Logs.

## Testing and Validation

The following tests are included in the project:

- Public EC2 connectivity.
- SSH access through the Bastion Host.
- Private EC2 connectivity.
- Internet access from private instances through NAT Gateway.
- Network ACL traffic filtering.
- Security Group access control.
- VPC Peering connectivity.
- VPC Flow Logs monitoring.

## Operating System

Ubuntu 24.04 LTS

## Cost Management

AWS resources such as NAT Gateways, Elastic IP addresses, and EC2 instances can incur charges.

After completing the required testing, temporary resources can be deleted to avoid unnecessary ongoing costs.

## Project Status

Hands-on AWS networking project. Implementation and testing evidence are documented through screenshots.

## Repository Structure

```text
SecureBank-AWS-VPC-Architecture/
│
├── README.md
│
├── Architecture/
│   └── architecture-diagram.png
│
├── Documentation/
│   ├── 01-VPC-and-Subnet-Configuration.md
│   ├── 02-Internet-Gateway-and-Routing.md
│   ├── 03-NAT-Gateway.md
│   ├── 04-EC2-and-Bastion-Host.md
│   ├── 05-Security-Groups-and-NACLs.md
│   ├── 06-VPC-Flow-Logs.md
│   ├── 07-VPC-Peering.md
│   └── 08-Troubleshooting.md
│
└── Screenshots/
    ├── 01-vpc.png
    ├── 02-subnets.png
    ├── 03-route-tables.png
    ├── 04-nat-gateway.png
    ├── 05-ec2-instances.png
    ├── 06-bastion-connection.png
    ├── 07-security-groups.png
    ├── 08-network-acls.png
    ├── 09-vpc-flow-logs.png
    └── 10-vpc-peering.png
```

## Disclaimer

This project is created for educational and portfolio purposes. It is not a real banking production environment. No real customer data or banking information is used.

## Author

Cloud Computing / AWS Networking Project

**Technologies:** AWS | VPC | EC2 | Ubuntu | IAM | CloudWatch | Networking
