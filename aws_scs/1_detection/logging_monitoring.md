# 📊 Logging & Monitoring Architecture — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Security monitoring = CloudWatch (metrics/alarms) + CloudTrail (API audit) + centralized logging (cross-account) + EventBridge (automation)

---

## 🏗️ Core Services Map

| Service | Purpose | Key Output |
|---------|---------|-----------|
| **CloudWatch Logs** | Store & query logs | Log groups, metric filters |
| **CloudWatch Alarms** | Alert on thresholds | SNS notifications, auto-actions |
| **CloudWatch Insights** | Query log data (SQL-like) | Ad-hoc investigation |
| **EventBridge** | Event-driven automation | Route events → targets |
| **CloudTrail** | API audit trail | Who did what |
| **VPC Flow Logs** | Network metadata | Connection analysis |
| **Config** | Resource state changes | Compliance |

---

## 🔔 CloudWatch Metric Filters (high frequency)

### What They Do
- Parse log data → extract patterns → create custom metrics → trigger alarms

### Common Security Filters (know these):
| Filter | Detects |
|--------|---------|
| Root login | `{ $.userIdentity.type = "Root" }` |
| Unauthorized API calls | `{ $.errorCode = "AccessDenied" }` |
| Console login without MFA | `{ $.eventName = "ConsoleLogin" && $.additionalEventData.MFAUsed = "No" }` |
| Security group changes | `{ $.eventName = "AuthorizeSecurityGroupIngress" }` |
| IAM policy changes | `{ $.eventName = "PutUserPolicy" || ... }` |

### Architecture:
```
CloudTrail → CloudWatch Logs → Metric Filter → Alarm → SNS → Email/Lambda
```

> Exam: "Alert when root account is used" → **CloudWatch metric filter + alarm**

---

## ⚡ EventBridge (modern replacement for CloudWatch Events)

### Key Patterns:
```
Source Event → EventBridge Rule → Target (Lambda/SNS/SSM/Step Functions)
```

### Common Security Automations:
| Event Source | Trigger | Action |
|-------------|---------|--------|
| GuardDuty | High-severity finding | Lambda isolate EC2 |
| Config | NON_COMPLIANT | SSM remediation |
| CloudTrail | `StopLogging` | SNS alert + re-enable |
| Security Hub | New finding | Lambda/SOAR |
| IAM | `CreateAccessKey` for root | SNS alert |

> Exam: "Real-time automated response to security events" → **EventBridge + Lambda**

---

## 🏢 Centralized Logging Architecture (multi-account)

```
Member Account A ─┐
Member Account B ─┼→ CloudWatch Logs (cross-account subscription) → Central Security Account
Member Account C ─┘                                                        ↓
                                                                   S3 (long-term) + OpenSearch (analysis)
```

### Methods:
| Method | Use Case |
|--------|----------|
| **CloudWatch cross-account subscription** | Real-time log streaming |
| **CloudTrail Organization trail** | Centralized API audit to shared S3 |
| **Config Aggregator** | Centralized compliance |
| **Security Hub delegated admin** | Centralized findings |
| **S3 replication** | Log archive centralization |

### Security for Central Log Bucket:
- Bucket policy: deny delete, deny unencrypted
- SSE-KMS encryption
- Object Lock (Compliance mode) for immutability
- Separate account from production (so compromised account can't delete logs)

---

## 🔍 CloudWatch Logs Insights

- SQL-like query language for log analysis
- Ad-hoc investigation without external tools
- Works across log groups

> Exam: "Quickly search CloudWatch logs for patterns" → **Logs Insights**

---

## 📋 Log Sources Summary

| Source | What It Logs | Destination |
|--------|-------------|-------------|
| CloudTrail | API calls | S3, CloudWatch Logs |
| VPC Flow Logs | Network connections | S3, CloudWatch Logs |
| ALB Access Logs | HTTP requests | S3 |
| S3 Server Access Logs | Bucket requests | S3 |
| WAF Logs | Web requests | S3, Kinesis Firehose, CloudWatch |
| Route 53 DNS Logs | DNS queries | CloudWatch Logs |
| GuardDuty | Threat findings | Security Hub, EventBridge |

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Alert on root account usage | CloudTrail → CW Logs → **Metric Filter → Alarm** |
| Real-time auto-response to threats | **EventBridge + Lambda** |
| Centralized logging across org | **Organization trail** + central S3 + cross-account subscriptions |
| Immutable log storage | S3 + **Object Lock Compliance** + separate account |
| Query logs for investigation | **CloudWatch Logs Insights** or **CloudTrail Lake** |
| Detect CloudTrail being disabled | EventBridge rule on `StopLogging` |
| SIEM integration | Kinesis Firehose / S3 → SIEM |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "CloudWatch Logs = CloudTrail" | ❌ CW Logs is storage; CloudTrail is audit source |
| "EventBridge replaces CloudWatch Alarms" | ❌ Complementary — alarms for metrics, EB for events |
| "Metric filters work on S3-stored logs" | ❌ Only on CloudWatch Logs |
| "Central logging prevents tampering" | ❌ Need Object Lock + separate account + deny delete |
| "All logs go to CloudWatch by default" | ❌ Most need explicit configuration |

---

## 🧠 Decision Framework

| Need | Answer |
|------|--------|
| Alert on metric threshold | CloudWatch Alarm |
| Alert on log pattern | Metric Filter → Alarm |
| Automate response to event | EventBridge + Lambda |
| Long-term immutable storage | S3 + Object Lock |
| Query logs ad-hoc | Logs Insights / CloudTrail Lake |
| Cross-account log collection | Subscription filters / Org trail |

---

## 💡 Golden Sentence

> Security monitoring: CloudTrail feeds CloudWatch Logs for metric filters/alarms, EventBridge automates responses, and centralized logging in a separate account with Object Lock ensures immutability — defense in depth for observability.
