# 🔍 GuardDuty + Detective — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

| Service | Role | Analogy |
|---------|------|---------|
| **GuardDuty** | Detect threats | 🚨 Alarm system |
| **Detective** | Investigate threats | 🕵️ Security camera replay |

---

## 🛡️ GuardDuty

### Data Sources (memorize these)

| Source | Detects |
|--------|---------|
| CloudTrail mgmt events | IAM abuse, API anomalies |
| VPC Flow Logs | Port scans, C2 traffic |
| Route 53 DNS logs | Malware beaconing |
| S3 data events | Data exfiltration |
| EKS audit logs | K8s threats |

### What It Does ✅ / Doesn't ❌

- ✅ Detects: crypto mining, credential compromise, port scanning, malware comms
- ❌ Does NOT block, prevent, or remediate
- ❌ Does NOT store logs (it *analyzes* them)
- ❌ Does NOT require agents (agentless for core telemetry)

### Automated Response Pattern
```
GuardDuty finding → EventBridge → Lambda/SSM → Remediate
```

---

## 🕵️ Detective

### What It Does

- Investigates GuardDuty findings
- Builds **behavior graphs** (entity relationships + timelines)
- Ingests: CloudTrail, VPC Flow Logs, GuardDuty findings, EKS logs

### Critical Limitations (exam traps!)

| Trap | Truth |
|------|-------|
| "Works retroactively forever" | ❌ Only data ingested *after* enablement |
| "Cross-region automatic" | ❌ Regional — must be enabled per region |
| "Detects threats" | ❌ Only investigates (GuardDuty detects) |
| "Prevents attacks" | ❌ Forensic/analytical only |

### "No Profile Available" = Data Not Yet Ingested

If Detective shows no entity profile for a GuardDuty finding:
> Activity occurred **before** Detective had ingested/populated behavior graph data.

---

## 🏗️ Architecture (memorize this flow)

```
CloudTrail + VPC Logs + DNS Logs + S3 Events
              ↓
         GuardDuty (DETECT)
              ↓
         Detective (INVESTIGATE) ← behavior graph
              ↓
      Security Hub (AGGREGATE) [optional]
```

---

## 🆚 Quick Comparison

| Service | Purpose | Blocks? | ML/Anomaly? |
|---------|---------|---------|-------------|
| GuardDuty | Detect threats | No | Yes |
| Detective | Investigate findings | No | Graph analysis |
| Security Hub | Aggregate findings | No | No |

---

## 🧠 Exam Decision Tree

- "Detect compromised instance?" → **GuardDuty**
- "Investigate finding timeline?" → **Detective**
- "Aggregate findings centrally?" → **Security Hub**
- "Pivot to investigation fails?" → Check: region mismatch, missing ingestion, no entity profile

---

## 💡 Golden Sentence

> GuardDuty detects suspicious activity from AWS telemetry; Detective uses behavior graphs to investigate findings through relationship analysis and historical visualization.
