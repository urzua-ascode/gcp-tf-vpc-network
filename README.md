# GCP Terraform Lab: VPC Networking

This project covers the creation of a custom Virtual Private Cloud (VPC) in Google Cloud.

## Resources Created

1.  **VPC Network**: A custom mode VPC network.
2.  **Subnet**: A public subnet in the specified region.
3.  **Firewall Rules**: Rules to allow internal traffic and SSH access.

## Usage

1.  **Authenticate**:
    ```bash
    gcloud auth application-default login
    ```

2.  **Initialize**:
    ```bash
    terraform init
    ```

3.  **Plan**:
    ```bash
    terraform plan -var="project_id=YOUR_PROJECT_ID"
    ```

4.  **Apply**:
    ```bash
    terraform apply -var="project_id=YOUR_PROJECT_ID"
    ```


## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         GCP Project                                 │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │            VPC Network: "my-custom-vpc"                     │   │
│  │      (Custom Mode - auto_create_subnetworks = false)        │   │
│  │                                                             │   │
│  │  ┌──────────────────────────────────────────────────────┐  │   │
│  │  │    Subnet: "my-custom-vpc-subnet"                    │  │   │
│  │  │    Region: us-central1                               │  │   │
│  │  │    CIDR: 10.0.1.0/24                                 │  │   │
│  │  │                                                       │  │   │
│  │  │    ┌──────────────┐                                  │  │   │
│  │  │    │  Instances   │                                  │  │   │
│  │  │    │ (VMs, GKE)   │                                  │  │   │
│  │  │    └──────────────┘                                  │  │   │
│  │  │                                                       │  │   │
│  │  └──────────────────────────────────────────────────────┘  │   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    Firewall Rules                             │  │
│  │                                                               │  │
│  │  1. allow-internal                                           │  │
│  │     Source: 10.0.0.0/8                                       │  │
│  │     Protocols: ICMP, TCP (0-65535), UDP (0-65535)           │  │
│  │                                                               │  │
│  │  2. allow-ssh                                                │  │
│  │     Source: 0.0.0.0/0 (All)                                 │  │
│  │     Protocol: TCP                                            │  │
│  │     Port: 22                                                 │  │
│  │                                                               │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Infrastructure Components

| Component | Type | Configuration |
|-----------|------|---------------|
| **VPC Network** | google_compute_network | Custom mode, auto_create_subnetworks = false |
| **Subnet** | google_compute_subnetwork | 10.0.1.0/24 in us-central1 |
| **Firewall (Internal)** | google_compute_firewall | Allow ICMP, TCP, UDP from 10.0.0.0/8 |
| **Firewall (SSH)** | google_compute_firewall | Allow TCP:22 from 0.0.0.0/0 |

## Outputs

The Terraform configuration provides the following outputs:

- **network_id**: The ID of the VPC network created
- **subnet_id**: The ID of the subnet created

## Network Configuration Details

### VPC Network
- **Mode**: Custom (no automatic subnets)
- **Auto-create Subnetworks**: Disabled
- **Benefits**: Full control over subnetting and IP address allocation

### Subnet
- **CIDR Block**: 10.0.1.0/24 (256 IP addresses, 254 usable)
- **Region**: us-central1
- **Network**: Connected to the custom VPC

### Firewall Rules

#### 1. Internal Traffic Rule (allow-internal)
- **Source Range**: 10.0.0.0/8 (entire 10.x.x.x range)
- **Allowed Protocols**: 
  - ICMP (ping)
  - TCP (all ports 0-65535)
  - UDP (all ports 0-65535)
- **Purpose**: Enable internal communication between resources

#### 2. SSH Access Rule (allow-ssh)
- **Source Range**: 0.0.0.0/0 (all sources)
- **Protocol**: TCP
- **Port**: 22
- **Purpose**: Remote SSH access to instances
- **Warning**: In production, restrict source IPs to specific networks

## Variables

The following variables can be customized:

```hcl
variable "project_id" {
  description = "The GCP project ID"
  type        = string
}

variable "region" {
  description = "The GCP region"
  type        = string
  default     = "us-central1"
}

variable "network_name" {
  description = "The name of the VPC network"
  type        = string
  default     = "my-custom-vpc"
}
```

## Notes

- This configuration uses Terraform v5.0 and the Google provider v5.0+
- SSH access from 0.0.0.0/0 is permissive; restrict this in production environments
- The subnet uses a /24 CIDR block; adjust as needed for your requirements
