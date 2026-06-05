# ⚡ Automated Remediation & Security Automation — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Automated remediation = detect → trigger → fix automatically using EventBridge + Lambda/SSM + Step Functions.

---

## 🎯 #1 Concept: Event-Driven Security Automation

```
GuardDuty Finding → EventBridge Rule → Lambda/SSM Automation → Remediate
Security Hub Finding → EventBridge Rule → Step Functions → Multi-step workflow
Config NON_COMPLIANT → Auto-remediation → SSM Automation document
```

> Exam clue: "automatically respond to security finding" → EventBridge + Lambda/SSM

---

## 🏗️ Common Automation Patterns (exam favorites)

| Trigger | Automation | Action |
|---------|-----------|--------|
| GuardDuty: UnauthorizedAccess | Lambda | Revoke IAM credentials, isolate instance |
| GuardDuty: CryptoCurrency mining | SSM Automation | Isolate EC2 (swap SG) |
| Config: S3 bucket public | Auto-remediation | `AWS-DisableS3BucketPublicReadWrite` |
| Config: SG open 0.0.0.0/0 | Auto-remediation | `AWS-DisablePublicAccessForSecurityGroup` |
| Security Hub: Critical finding | Step Functions | Create Jira ticket + isolate + notify |
| IAM: Access key unused 90 days | Lambda | Deactivate key |
| CloudTrail: Root login | EventBridge | SNS notification to security team |

---

## 🔧 Key Services for Automation

| Service | Role in Automation |
|---------|-------------------|
| **EventBridge** | Event router — matches patterns, triggers targets |
| **Lambda** | Custom remediation logic |
| **SSM Automation** | Pre-built runbooks (AWS or custom) |
| **Step Functions** | Orchestrate multi-step workflows (approval, wait, branch) |
| **SNS** | Notifications |
| **Security Hub** | Custom actions → EventBridge → automate |

---

## 📋 Config Auto-Remediation

```
Config Rule → NON_COMPLIANT → Auto-Remediation Action → SSM Document
```

| Setting | Detail |
|---------|--------|
| Automatic | Triggers immediately on non-compliance |
| Manual | Requires human approval |
| Retries | Configurable retry attempts |
| SSM Documents | `AWS-DisableS3BucketPublicReadWrite`, `AWS-RevokeUnusedIAMUserCredentials`, etc. |

---

## 🚨 Security Hub Custom Actions

1. Create **Custom Action** in Security Hub (generates ARN)
2. EventBridge rule matches custom action ARN
3. Analyst clicks "Action" → triggers automated workflow

> Exam clue: "analyst triggers remediation from Security Hub console" → Custom Action + EventBridge

---

## 🔐 Permissions for Automation

| Requirement | Detail |
|-------------|--------|
| Lambda execution role | Must have permissions for remediation actions |
| SSM Automation role | `AmazonSSMAutomationRole` + specific service permissions |
| Config remediation role | Role that Config assumes to execute SSM doc |
| Least privilege | Only grant actions needed for specific remediation |

---

## 🧠 Exam Quick Triggers

| Scenario | Answer |
|----------|--------|
| "Auto-block public S3 bucket" | Config rule + auto-remediation SSM doc |
| "Isolate compromised EC2 automatically" | GuardDuty → EventBridge → Lambda (swap SG) |
| "Multi-step remediation with approval" | Step Functions |
| "Analyst-triggered automation" | Security Hub custom action |
| "Rotate exposed credentials automatically" | EventBridge + Lambda |
| "Pre-built remediation runbooks" | SSM Automation documents |
