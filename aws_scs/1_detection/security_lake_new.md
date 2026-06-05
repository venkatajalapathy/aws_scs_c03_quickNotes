# 🏞️ Amazon Security Lake — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Security Lake = centralized security data lake that auto-collects, normalizes (OCSF), and stores logs from AWS + 3rd party sources in YOUR S3.

---

## 🎯 #1 Concept: OCSF Normalization

```
CloudTrail + VPC Flow Logs + Route53 + Security Hub + 3rd party
                        ↓
            Normalized to OCSF schema (Open Cybersecurity Schema Framework)
                        ↓
            Stored as Apache Parquet in YOUR S3 bucket
```

> Exam clue: "normalize security logs from multiple sources into single format" → Security Lake (OCSF)

---

## 🏗️ Supported Sources (Native)

| Source | Data Type |
|--------|-----------|
| CloudTrail (mgmt + data events) | API activity |
| VPC Flow Logs | Network traffic |
| Route 53 Resolver | DNS queries |
| Security Hub | Findings |
| S3 data events | Object-level access |
| Lambda data events | Invocations |
| EKS audit logs | Kubernetes API activity |

> Also supports **3rd party** sources (Splunk, CrowdStrike, Palo Alto, etc.)

---

## 🔐 Security & Access

| Feature | Detail |
|---------|--------|
| Storage | YOUR account S3 bucket (you own the data) |
| Encryption | SSE-S3 or **Customer managed KMS key** |
| Access control | **Lake Formation** permissions + subscriber model |
| Cross-account | ✅ Org-wide collection via delegated admin |
| Cross-region | ✅ Rollup regions into single region |

---

## 👥 Subscriber Model

| Subscriber Type | How They Access |
|----------------|-----------------|
| **Data access** | Direct S3/Athena query (for SIEM tools) |
| **Query access** | Use Security Lake's query interface |
| **Notification** | SQS notifications when new data arrives |

> Exam clue: "give SOC team access to centralized logs" → Security Lake subscriber

---

## 🆚 Security Lake vs Other Services

| Comparison | Key Difference |
|------------|---------------|
| vs CloudTrail Lake | CloudTrail Lake = only CloudTrail events, SQL query. Security Lake = ALL security sources, OCSF normalized |
| vs Security Hub | Security Hub = findings/alerts. Security Lake = raw log storage & analytics |
| vs S3 + manual setup | Security Lake = automated collection, normalization, lifecycle, partitioning |

---

## 📋 Key Architecture Points

- **Delegated administrator** in Organizations (not management account)
- Automatic **partitioning** by region, account, time
- **Lifecycle management** built-in (transition to Glacier, expiration)
- Query with **Athena**, **OpenSearch**, or subscriber SIEM

---

## 🧠 Exam Quick Triggers

| Scenario | Answer |
|----------|--------|
| "Centralize security logs across all accounts" | Security Lake |
| "Normalize logs to single schema" | Security Lake (OCSF) |
| "Query VPC Flow + CloudTrail + DNS together" | Security Lake + Athena |
| "3rd party SIEM needs AWS log access" | Security Lake data access subscriber |
| "Comply with log retention requirements" | Security Lake lifecycle policies |
| "Who owns the security log data?" | You (stored in your S3) |
