# 🔧 Systems Manager (SSM) & Automation — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> SSM = manage, patch, access, and automate EC2/on-prem securely — without SSH/RDP or open ports

---

## 🏗️ Key SSM Capabilities

| Capability | Purpose | Exam Relevance |
|-----------|---------|---------------|
| **Session Manager** | Shell access without SSH/bastion | 🔴 Very high |
| **Patch Manager** | Automated OS patching | 🔴 Very high |
| **Run Command** | Execute commands remotely | 🟡 High |
| **Automation** | Runbooks for remediation | 🔴 Very high |
| **Parameter Store** | Secure config/secrets storage | 🔴 Very high |
| **Inventory** | Collect instance metadata | 🟡 Medium |
| **State Manager** | Enforce desired state | 🟡 Medium |

---

## 🔐 Session Manager (replaces bastion hosts)

### Key Security Points
- ✅ No open inbound ports (no port 22/3389)
- ✅ No SSH keys to manage
- ✅ No bastion host needed
- ✅ Full audit trail (CloudTrail + S3/CloudWatch session logs)
- ✅ IAM-controlled access
- ✅ Works through **VPC Interface Endpoint** (no internet needed)

### Requirements:
- SSM Agent on instance
- IAM instance profile with `AmazonSSMManagedInstanceCore`
- Network path to SSM endpoints (internet or VPC endpoint)

> Exam: "Secure shell access without opening ports" → **Session Manager**
> Exam: "Audit all admin commands on EC2" → **Session Manager logging**

---

## 🩹 Patch Manager

### What It Does
- Automates OS and application patching
- Uses **patch baselines** (which patches to apply)
- **Maintenance windows** (when to patch)
- Compliance reporting (patched vs unpatched)

### Key Architecture:
```
Patch Baseline → Maintenance Window → Run Command → Patch instances → Compliance Report
```

> Exam: "Ensure all EC2 instances are patched" → **Patch Manager**
> Exam: "Compliance reporting on patch status" → **Patch Manager**

---

## ⚙️ SSM Automation (remediation engine)

### What It Is
- Runbook-based automation (Automation Documents)
- Triggered by: Config rules, EventBridge, Security Hub, manual
- Pre-built AWS runbooks + custom runbooks

### Common Security Automations:
| Trigger | Automation |
|---------|-----------|
| Config: public S3 bucket | → Remove public access |
| Config: unencrypted EBS | → Encrypt volume |
| GuardDuty: compromised EC2 | → Isolate instance |
| Security Hub: finding | → Remediate per runbook |

### Architecture:
```
Config NON_COMPLIANT → SSM Automation Document → Fix resource → Report compliance
```

> Exam: "Auto-remediate noncompliant resources" → **Config + SSM Automation**

---

## 🔑 Parameter Store vs Secrets Manager

| | Parameter Store | Secrets Manager |
|--|----------------|-----------------|
| Cost | Free tier (Standard) | $0.40/secret/month |
| Rotation | ❌ No built-in | ✅ Auto-rotation (Lambda) |
| Max size | 8KB (Advanced: 8KB) | 64KB |
| KMS encryption | ✅ SecureString | ✅ Always encrypted |
| Cross-account | Limited | ✅ Resource policy |
| Best for | Config values, non-rotating secrets | DB passwords, API keys needing rotation |

### Parameter Store Tiers:
| Tier | Limit | Cost |
|------|-------|------|
| Standard | 10,000 params, 4KB | Free |
| Advanced | 100,000 params, 8KB | Paid |

> Exam: "Store DB password with automatic rotation" → **Secrets Manager**
> Exam: "Store config values cheaply" → **Parameter Store**
> Exam: "Encrypted configuration" → **Parameter Store SecureString**

---

## 📋 Run Command

- Execute commands on fleet of instances
- No SSH needed
- Rate control (concurrency + error threshold)
- Output to S3/CloudWatch

> Exam: "Run script across 100 instances securely" → **Run Command**

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Replace bastion host | **Session Manager** |
| Audit admin commands on EC2 | **Session Manager logging** (S3/CW) |
| Auto-patch EC2 fleet | **Patch Manager** |
| Auto-remediate Config findings | **SSM Automation** |
| Store rotating DB password | **Secrets Manager** |
| Store encrypted config value | **Parameter Store SecureString** |
| Run command on many instances | **Run Command** |
| EC2 in private subnet needs SSM | **VPC Interface Endpoint** for SSM |
| Enforce instance configuration | **State Manager** |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "Session Manager needs open port 22" | ❌ No inbound ports needed |
| "SSM needs internet access" | ❌ Can use VPC endpoints |
| "Parameter Store auto-rotates secrets" | ❌ Secrets Manager does |
| "SSM Automation = Run Command" | ❌ Automation = multi-step runbooks; Run Command = single command |
| "Patch Manager applies all patches" | ❌ Only patches matching baseline rules |
| "SSM Agent is always pre-installed" | ❌ Some AMIs need manual install |

---

## 🧠 Decision Framework

| Need | Answer |
|------|--------|
| Secure remote access | Session Manager |
| OS patching | Patch Manager |
| Multi-step remediation | SSM Automation |
| Single command execution | Run Command |
| Rotating secrets | Secrets Manager |
| Cheap encrypted config | Parameter Store SecureString |
| Desired state enforcement | State Manager |

---

## 💡 Golden Sentence

> SSM provides secure, auditable instance management without open ports (Session Manager), automated patching (Patch Manager), and runbook-based remediation (Automation) — all controlled by IAM with full CloudTrail audit.
