# 🧪 Amazon SageMaker — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> SageMaker = fully managed ML platform to build, train, and deploy models — security focus on network isolation, encryption, and IAM roles.

---

## 🎯 #1 Concept: Network Isolation

```
VPC Mode: SageMaker resources run inside YOUR VPC (private subnets)
Internet-free: Enable network isolation = no outbound internet
```

> Exam clue: "ML training without internet access / air-gapped" → SageMaker with `EnableNetworkIsolation = true`

---

## 🏗️ Key Components (Security Relevant)

| Component | Security Consideration |
|-----------|----------------------|
| Notebook Instances | IAM role, VPC, encryption, root access control |
| Training Jobs | VPC, network isolation, encrypted volumes |
| Endpoints (Inference) | VPC, IAM, encryption in transit |
| Model Registry | Resource policies for cross-account |
| SageMaker Studio | IAM Identity Center, domain-level access |

---

## 🔐 Encryption

| Layer | Mechanism |
|-------|-----------|
| Notebook EBS volumes | KMS (customer managed) |
| Training storage | KMS encrypted volumes |
| S3 training data | SSE-S3 / SSE-KMS |
| Inter-container traffic | Encrypted (opt-in for distributed training) |
| Inference endpoint | TLS in transit, KMS at rest |

> Exam trap: **Inter-container encryption** for distributed training must be explicitly enabled — adds latency but required for compliance.

---

## 🌐 Network Security

| Feature | Detail |
|---------|--------|
| VPC deployment | Notebook, training, inference all support VPC |
| Network isolation | Containers can't make outbound calls |
| VPC Endpoints | PrivateLink for SageMaker API & Runtime |
| Security Groups | Control traffic to/from SageMaker resources |
| No public internet | ✅ Possible with VPC + NAT/Endpoints |

```
Architecture:
Private Subnet → SageMaker (VPC mode) → VPC Endpoint → S3 (Gateway Endpoint)
                                       → VPC Endpoint → KMS, CloudWatch, ECR
```

> Exam clue: "training job needs S3 access but no internet" → VPC mode + S3 Gateway Endpoint + VPC Endpoints for other services

---

## 🚨 IAM & Access Control

| Concept | Detail |
|---------|--------|
| Execution Role | Attached to notebook/training/endpoint — defines what AWS resources it can access |
| Notebook root access | Can be disabled (`RootAccess: Disabled`) |
| Condition keys | `sagemaker:VpcSecurityGroupIds`, `sagemaker:VpcSubnets` — enforce VPC usage |
| Tag-based access | Control who can access which resources via tags |

> Exam clue: "force all SageMaker jobs to run in VPC" → IAM policy with `Deny` if `sagemaker:VpcSubnets` is missing

---

## 📋 Logging & Monitoring

| Service | What it captures |
|---------|-----------------|
| CloudTrail | All SageMaker API calls |
| CloudWatch Logs | Training job logs, endpoint logs |
| CloudWatch Metrics | Invocations, latency, CPU/GPU utilization |
| VPC Flow Logs | Network traffic analysis |

---

## 🛡️ Data Protection

| Fact | Detail |
|------|--------|
| Training data | Never leaves your account/region |
| Model artifacts | Stored in your S3, encrypted |
| No cross-customer sharing | ✅ Isolated per account |
| HIPAA / PCI eligible | ✅ |

---

## 🔄 SageMaker Studio (Domain Security)

- Integrated with **IAM Identity Center** (SSO)
- User profiles with individual execution roles
- **EFS** storage per user — encrypted with KMS
- VPC-only mode available (no public internet)

---

## 🧠 Exam Quick Triggers

| Scenario | Answer |
|----------|--------|
| "ML without internet access" | Network Isolation (`EnableNetworkIsolation`) |
| "Force VPC for all ML workloads" | IAM Deny policy on missing VPC condition keys |
| "Encrypt data between training containers" | Inter-container traffic encryption |
| "Secure notebook with no root" | `RootAccess: Disabled` |
| "Private access to SageMaker API" | VPC Endpoint (PrivateLink) |
| "Training job needs S3 but no internet" | VPC mode + S3 Gateway Endpoint |
| "Audit who created/deleted endpoints" | CloudTrail |
| "Cross-account model sharing" | Model Registry resource policy |
