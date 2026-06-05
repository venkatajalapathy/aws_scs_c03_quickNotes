# 🔑 AWS Secrets Manager — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Secrets Manager = store, rotate, and retrieve secrets (DB creds, API keys, tokens) with automatic rotation built-in.

---

## 🎯 #1 Concept: Automatic Rotation

```
Secret created → Lambda rotation function → Updates secret + service automatically
                                              (e.g., rotates RDS password)
```

> Exam clue: "automatically rotate database credentials" → Secrets Manager

---

## 🆚 Secrets Manager vs Parameter Store (most tested)

| Feature | Secrets Manager | Parameter Store (SecureString) |
|---------|----------------|-------------------------------|
| Auto rotation | ✅ Built-in Lambda rotation | ❌ Manual only |
| Cost | ~$0.40/secret/month | Free tier available |
| Cross-account sharing | ✅ Resource-based policy | ❌ Not natively |
| Multi-region replication | ✅ Native | ❌ No |
| KMS encryption | ✅ Required | ✅ Optional (SecureString) |
| Best for | DB creds, API keys needing rotation | Config values, non-rotating secrets |

> Exam trap: "rotate credentials automatically" → **Secrets Manager** (NOT Parameter Store)

---

## 🔄 Rotation Deep Dive

| Fact | Detail |
|------|--------|
| Mechanism | Lambda function (AWS-provided or custom) |
| Supported natively | RDS, Redshift, DocumentDB, Aurora |
| Custom rotation | Any secret via custom Lambda |
| Rotation steps | createSecret → setSecret → testSecret → finishSecret |
| Immediate rotation | ✅ `RotateSecretImmediately` API |

---

## 🔐 Access Control

| Method | Use Case |
|--------|----------|
| IAM policies | Who can `GetSecretValue`, `CreateSecret` |
| Resource-based policy | Cross-account access to secrets |
| KMS key policy | Controls decryption permission |
| VPC Endpoint | Private access without internet |
| Condition keys | `secretsmanager:ResourceTag`, `aws:RequestedRegion` |

> Triple gate: IAM policy + Secret resource policy + KMS key policy must ALL allow

---

## 🌐 Multi-Region Replication

- Replicate secrets to multiple regions automatically
- Use case: DR, multi-region apps
- Replica is **read-only** — promote to standalone if needed

---

## 📋 Monitoring & Auditing

| Service | What |
|---------|------|
| CloudTrail | All API calls (GetSecretValue, RotateSecret) |
| CloudWatch | Rotation success/failure metrics |
| Config rules | `secretsmanager-rotation-enabled-check` |
| EventBridge | Trigger on rotation events |

---

## 🧠 Exam Quick Triggers

| Scenario | Answer |
|----------|--------|
| "Auto-rotate RDS credentials" | Secrets Manager |
| "Share secret cross-account" | Secrets Manager resource-based policy |
| "Secret access without internet" | VPC Endpoint for Secrets Manager |
| "Store config values cheaply" | Parameter Store (not Secrets Manager) |
| "Multi-region secret for DR" | Secrets Manager replication |
| "Audit who accessed a secret" | CloudTrail `GetSecretValue` events |
| "Force encryption of all secrets" | Secrets Manager always encrypts with KMS |
