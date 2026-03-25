# eks-part-2-leovileen 🚀

> EKS Cluster Setup for AWS Assessment Part 2

---

## 📋 Cluster Details

| Field | Value |
|---|---|
| **Cluster Name** | `leovileen-a2-assessment` |
| **Region** | `us-west-2` |
| **Kubernetes Version** | `1.32` |
| **Tool Used** | `eksctl` |

---

## 🌐 VPC & Networking

| Resource | Details |
|---|---|
| **VPC ID** | `vpc-086c5ef97bda7ce0f` |
| **Public Subnets** | `us-west-2a`, `us-west-2b` |
| **Private Subnets** | `us-west-2a`, `us-west-2b` |
| **NAT Gateway** | ✅ Enabled (manually created) |
| **Internet Gateway** | ✅ Attached to VPC |

### Network Architecture
Internet
↕
Internet Gateway
↕
Public Subnets (us-west-2a, us-west-2b)
↕
NAT Gateway
↕
Private Subnets (us-west-2a, us-west-2b)
↕
EKS Nodes


---

## ⚙️ Node Group

| Field | Value |
|---|---|
| **Name** | `leovileen-a2-nodegroup` |
| **Instance Type** | `t3.large` |
| **Desired Capacity** | `2` |
| **Min / Max** | `1 / 2` |
| **Networking** | Private (`privateNetworking: true`) |

---

## 🔌 Addons Installed

| Addon | Status |
|---|---|
| `vpc-cni` | ✅ Installed |
| `kube-proxy` | ✅ Installed |
| `coredns` | ✅ Installed |
| `metrics-server` | ✅ Installed |
| `aws-ebs-csi-driver` | ✅ Installed |

---

## 🚀 How to Deploy

```bash
# Login to AWS SSO
aws sso login --profile Leovileen

# Export profile
export AWS_PROFILE=Leovileen

# Dry run first
eksctl create cluster -f setup-cluster.yaml --dry-run

# Deploy cluster
eksctl create cluster -f setup-cluster.yaml

