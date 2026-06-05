# ⚙️ AWS Config — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Config = **continuous resource configuration recording + compliance evaluation**

---

## 🆚 The Critical Distinction (most tested)

| Service | Answers |
|---------|---------|
| **CloudTrail** | WHO changed it (API calls) |
| **Config** | WHAT changed + is it compliant? (state) |
| **GuardDuty** | Is it malicious? (threats) |
| **Security Hub** | Central dashboard (aggregation) |

### Example
- CloudTrail: "Bob modified Security Group"
- Config: "SG now allows 0.0.0.0/0 on port 22 — NON_COMPLIANT"

---

## 🏗️ Core Architecture

```
Resource change → Config records state → Rule evaluates → COMPLIANT/NON_COMPLIANT
                                                              ↓
                                          SSM Automation / Lambda remediation
                                                              ↓
                                              Security Hub (optional)
```

---

## 📋 Key Components

| Component | Purpose |
|-----------|---------|
| **Configuration Item (CI)** | Snapshot of resource: settings, relationships, history |
| **Config Rules** | Evaluate compliance (managed or custom Lambda) |
| **Conformance Packs** | Bundled rules for frameworks (CIS, PCI, NIST) |
| **Config Aggregator** | Multi-account/multi-region compliance view |
| **Remediation** | SSM Automation or Lambda (not automatic alone!) |

---

## 🎯 Config Rules

**Trigger types:**
- Configuration change (resource changes)
- Periodic (scheduled)

**Common managed rules to know:**
- `s3-bucket-public-read-prohibited`
- `root-account-mfa-enabled`
- `encrypted-volumes`
- `restricted-ssh`

**Evaluations:** COMPLIANT | NON_COMPLIANT | NOT_APPLICABLE

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Detect if S3 buckets become public | **Config Rule** |
| Historical SG configuration | **AWS Config** |
| Continuous compliance auditing | **Config Rules** |
| Auto-remediate noncompliant resources | Config + **SSM Automation** |
| Organization-wide compliance dashboard | **Config Aggregator** |
| Who changed security group? | **CloudTrail** (not Config) |

---

## ⚠️ Exam Traps

| Trap | Truth |
|------|-------|
| "Config logs API calls" | ❌ CloudTrail does |
| "Config prevents noncompliant changes" | ❌ Only detects them |
| "Config is real-time IDS" | ❌ GuardDuty is closer |
| "Config auto-remediates by itself" | ❌ Needs SSM/Lambda |
| "Config works without recording enabled" | ❌ Must record resource types |

---

## 🔑 Exam Keywords → Think Config

Configuration drift • compliance rule • historical configuration • resource timeline • CIS compliance • detect public bucket • conformance pack

---

## 💡 Golden Sentence

> AWS Config continuously records resource configurations, evaluates compliance via rules, and enables governance and automated remediation across accounts — but only detects, never prevents.
