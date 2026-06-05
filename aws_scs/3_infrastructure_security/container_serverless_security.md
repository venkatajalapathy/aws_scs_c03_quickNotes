# 🐳 Container & Serverless Security — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Container/serverless security = least-privilege roles + image scanning + network isolation + secrets management

---

## 🔑 EKS Security (Kubernetes on AWS)

### IRSA — IAM Roles for Service Accounts (most tested)

```
Pod → K8s Service Account → IAM Role (via OIDC) → Temporary AWS credentials
```

**Why IRSA?**
- Pod-level least privilege (not node-level)
- Uses OIDC federation + `AssumeRoleWithWebIdentity`
- No long-lived credentials in pods

> Exam: "Fine-grained AWS access per pod" → **IRSA**
> Exam: "Pod needs S3 access without node-wide permissions" → **IRSA**

### EKS Security Layers

| Layer | Control |
|-------|---------|
| **Cluster auth** | aws-auth ConfigMap (maps IAM → K8s RBAC) |
| **Network** | Security groups for pods, network policies |
| **Secrets** | Kubernetes secrets + Secrets Manager CSI driver |
| **Image** | ECR image scanning |
| **Runtime** | GuardDuty EKS protection |
| **Audit** | EKS audit logs → GuardDuty |

---

## 📦 ECS Security

### Task Roles vs Execution Roles

| Role | Purpose |
|------|---------|
| **Task Role** | What the **container** can access (S3, DynamoDB, etc.) |
| **Execution Role** | What **ECS agent** needs (pull image, write logs) |

> Exam: "Container needs DynamoDB access" → **Task Role**
> Exam: "ECS can't pull from ECR" → **Execution Role** missing

### Fargate Security Benefits
- No EC2 management (no patching)
- Each task gets own ENI (network isolation)
- No SSH access to underlying host

---

## 🖼️ ECR (Container Registry) Security

| Feature | Purpose |
|---------|---------|
| **Image scanning** | Detect vulnerabilities (CVEs) in images |
| **Immutable tags** | Prevent image tag overwriting |
| **Encryption** | SSE-KMS for images at rest |
| **Repository policies** | Cross-account image sharing |
| **Lifecycle policies** | Auto-clean old images |

### Scanning Types:
| Type | When |
|------|------|
| Basic (Clair) | On push or manual |
| **Enhanced (Inspector)** | Continuous + OS + language vulnerabilities |

> Exam: "Continuous vulnerability scanning for containers" → **ECR Enhanced scanning (Inspector)**

---

## ⚡ Lambda Security

### Key Security Model

| Aspect | Detail |
|--------|--------|
| **Execution role** | IAM role that Lambda assumes (least privilege!) |
| **Resource policy** | Who can INVOKE the function |
| **VPC access** | Lambda in VPC for private resource access |
| **Env variables** | Encrypt with KMS |
| **Code signing** | Verify code integrity |
| **Reserved concurrency** | Prevent DoS via throttling |

### Execution Role vs Resource Policy:
| | Execution Role | Resource Policy |
|--|---------------|----------------|
| Controls | What Lambda can ACCESS | Who can INVOKE Lambda |
| Analogy | Permissions policy | Trust-like policy |

> Exam: "Lambda can't write to DynamoDB" → **Execution role** missing permissions
> Exam: "S3 can't trigger Lambda" → **Resource policy** missing

### Lambda in VPC:
- Needs ENI in VPC subnet
- Needs NAT Gateway for internet access
- Needs VPC Endpoint for AWS services

> Exam: "Lambda in VPC can't reach S3" → **Add S3 Gateway Endpoint** (or NAT GW)

---

## 🔒 Secrets in Containers/Serverless

| Method | Use Case |
|--------|----------|
| **Secrets Manager** | Rotate-able secrets (DB passwords, API keys) |
| **SSM Parameter Store (SecureString)** | Config values, less rotation need |
| **EKS Secrets Store CSI Driver** | Mount secrets into pods from Secrets Manager/SSM |
| **Lambda env vars + KMS** | Encrypted environment variables |

> ❌ Never hardcode secrets in images, code, or environment without encryption

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Per-pod AWS access in EKS | **IRSA** |
| Container can't access DynamoDB (ECS) | Check **Task Role** |
| ECS can't pull image from ECR | Check **Execution Role** |
| Continuous container vuln scanning | **ECR Enhanced scanning (Inspector)** |
| Lambda can't reach S3 from VPC | **S3 Gateway Endpoint** |
| Who can invoke Lambda? | **Resource policy** |
| What Lambda can access? | **Execution role** |
| Prevent image tag overwrite | **ECR immutable tags** |
| Detect K8s threats | **GuardDuty EKS protection** |
| Secrets for EKS pods | **Secrets Store CSI Driver** |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "EC2 instance role = pod-level access in EKS" | ❌ That's node-wide; use IRSA for pod-level |
| "Task role = execution role" | ❌ Task role = container access; execution role = ECS agent |
| "Lambda in VPC has internet by default" | ❌ Needs NAT GW or endpoints |
| "ECR basic scanning is continuous" | ❌ Only on-push; Enhanced (Inspector) is continuous |
| "Fargate has SSH access" | ❌ No underlying host access |

---

## 🧠 Decision Framework

| Need | Answer |
|------|--------|
| Pod-level AWS access | IRSA |
| Container pulls/logs (ECS) | Execution Role |
| Container business logic access | Task Role |
| Image vulnerabilities | ECR scanning (Enhanced) |
| Lambda permissions | Execution Role |
| Lambda invocation control | Resource Policy |
| K8s threat detection | GuardDuty EKS |

---

## 💡 Golden Sentence

> Container/serverless security: IRSA for pod-level IAM, task vs execution roles for ECS, ECR scanning for vulnerabilities, Lambda execution roles for least privilege, and never expose secrets in plaintext.
