# 📋 CloudTrail — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> CloudTrail = **forensic history of WHO did WHAT via AWS API calls**

---

## 🎯 Event Types (must know defaults)

| Type | What | Default? | Key Exam Trigger |
|------|------|----------|-----------------|
| **Management events** | Control plane (CreateUser, AttachPolicy) | ✅ Yes | — |
| **Data events** | Object-level (GetObject, Invoke) | ❌ No | "Need S3 object access visibility" |
| **Insights events** | Unusual API spikes | ❌ No | "Detect abnormal API patterns" |
| **Network activity** | VPC-related auditing | ❌ No | Newer concept |

---

## 🏗️ Trail Types

| Type | Scope | Exam Default |
|------|-------|-------------|
| Single-region | One region | Rarely correct |
| **Multi-region** | All regions | ✅ Best practice |
| **Organization trail** | All accounts in Org | "Audit all accounts" |

> Org trail requires: management account or delegated admin

---

## 📦 Where Logs Go

| Destination | Use Case |
|------------|----------|
| **S3** (primary) | Long-term immutable storage |
| CloudWatch Logs | Real-time metric filters |
| **EventBridge** | Real-time automation/alerting |

---

## 🔐 Security Patterns

| Need | Solution |
|------|----------|
| Prove logs not tampered | **Log file integrity validation** (hash-based) |
| Encrypt logs at rest | **SSE-KMS** (CloudTrail needs KMS key policy access) |
| Protect log bucket | Bucket policy + MFA delete + restricted access |
| Query logs with SQL | **CloudTrail Lake** |

> ⚠️ CloudTrail does NOT protect logs by itself — S3 bucket security does.

---

## 🆚 CloudTrail vs CloudWatch vs Config

| | CloudTrail | CloudWatch | Config |
|--|-----------|-----------|--------|
| Focus | Who did what (API) | System behavior (metrics) | What changed (state) |
| Default | Mgmt events on | Not full audit | Must enable recording |

---

## 📝 High-Yield Scenarios

| Scenario | Answer |
|----------|--------|
| Detect unauthorized S3 access | Enable **S3 data events** |
| Audit all org accounts | **Organization trail** |
| Prove logs untampered | **Integrity validation** |
| Long-term compliance storage | S3 + KMS + restricted bucket policy |
| Real-time alert on API calls | CloudTrail → **EventBridge** |
| Unusual API spike | **CloudTrail Insights** |

---

## ⚠️ Exam Traps

| Trap | Truth |
|------|-------|
| "S3 object access logged by default" | ❌ Data events must be enabled |
| "Logs go to CloudWatch by default" | ❌ Default is S3 |
| "Event history shows everything" | ❌ Only 90 days, management events only |
| "CloudTrail prevents actions" | ❌ Only logs, never enforces |

---

## 🧠 Memory Formula

```
Management events = default ON
Data events = S3/Lambda object-level (must enable)
Logs → S3 (primary)
Org trail = multi-account
Insights = anomaly detection
Integrity validation = tamper proof
KMS + bucket policy = actual security
```

---

## 💡 Golden Sentence

> CloudTrail records all AWS API activity for forensic auditing; security comes from S3 bucket policies, KMS encryption, and integrity validation — not CloudTrail itself.
