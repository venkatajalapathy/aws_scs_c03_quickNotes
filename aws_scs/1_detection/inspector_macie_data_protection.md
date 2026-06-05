# 🔬 Inspector + Macie + Data Protection — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

| Service | Purpose |
|---------|---------|
| **Inspector** | Vulnerability scanning (EC2, Lambda, ECR) |
| **Macie** | Sensitive data discovery in S3 (PII, credentials) |

---

## 🔍 Amazon Inspector (v2)

### What It Scans

| Target | What It Finds |
|--------|--------------|
| **EC2** | OS vulnerabilities, network exposure |
| **ECR images** | Container image CVEs |
| **Lambda** | Code dependency vulnerabilities |

### Key Facts
- ✅ **Continuous** scanning (not one-time)
- ✅ Agentless for ECR/Lambda; SSM agent for EC2
- ✅ Findings → Security Hub
- ✅ Severity scoring (CVSS)
- ❌ Does NOT fix vulnerabilities (only finds them)

### Architecture:
```
Inspector scans → Findings → Security Hub → EventBridge → Lambda (auto-patch/notify)
```

> Exam: "Continuous vulnerability assessment for EC2" → **Inspector**
> Exam: "Scan container images for CVEs" → **Inspector (ECR scanning)**

---

## 🕵️ Amazon Macie

### What It Does
- Uses **ML + pattern matching** to discover sensitive data in S3
- Finds: PII, credit cards, API keys, passwords, health data

### Key Facts
- ✅ S3-focused (scans objects)
- ✅ Automated + scheduled discovery jobs
- ✅ Findings → Security Hub
- ✅ Custom data identifiers (regex patterns)
- ❌ Does NOT encrypt or protect data (only discovers it)

### Common Findings:
| Finding | Example |
|---------|---------|
| Credentials | AWS keys in S3 objects |
| PII | SSN, passport numbers |
| Financial | Credit card numbers |
| Custom | Your regex patterns |

> Exam: "Discover PII in S3 buckets" → **Macie**
> Exam: "Find exposed credentials in S3" → **Macie**

---

## 🆚 Inspector vs Macie vs GuardDuty

| Service | What | Where |
|---------|------|-------|
| **Inspector** | Vulnerabilities (CVEs) | EC2, ECR, Lambda |
| **Macie** | Sensitive data | S3 |
| **GuardDuty** | Active threats | CloudTrail, VPC, DNS, S3, EKS |

> Key: Inspector = "is it vulnerable?", Macie = "is sensitive data exposed?", GuardDuty = "is something malicious happening?"

---

## 🔐 Data Protection Patterns

### Classification → Protection → Monitoring
```
Macie discovers sensitive data → Encrypt with KMS → Monitor with GuardDuty + CloudTrail data events
```

### Data Protection Controls

| Control | How |
|---------|-----|
| **Encryption at rest** | SSE-KMS / SSE-S3 |
| **Encryption in transit** | TLS / HTTPS enforcement |
| **Access control** | Bucket policy + BPA + IAM |
| **Data classification** | Macie discovery jobs |
| **Data retention** | S3 Lifecycle + Object Lock |
| **DLP** | Macie findings + EventBridge automation |
| **Tokenization** | Replace sensitive data with tokens (application-level) |

---

## 🏷️ Data Classification Strategy

```
1. Macie scans S3 → identifies sensitive data
2. Tag objects/buckets by sensitivity level
3. Apply tiered controls (encryption, access, monitoring)
4. Automate: Macie finding → EventBridge → Lambda (quarantine/encrypt/notify)
```

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Find PII in S3 | **Macie** |
| Scan EC2 for OS vulnerabilities | **Inspector** |
| Scan Lambda for dependency CVEs | **Inspector** |
| Find credentials leaked in S3 | **Macie** |
| Continuous container vuln scanning | **Inspector** (ECR) |
| Classify S3 data automatically | **Macie** |
| Custom sensitive data pattern | **Macie custom data identifier** |
| Auto-remediate sensitive data finding | Macie → EventBridge → Lambda |
| Centralize vuln findings | Inspector → **Security Hub** |
| Prevent data exfiltration | **GuardDuty** S3 protection (detection) + VPC endpoints (prevention) |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "Inspector scans S3 content" | ❌ That's Macie |
| "Macie scans EC2 for vulnerabilities" | ❌ That's Inspector |
| "Inspector fixes vulnerabilities" | ❌ Only detects |
| "Macie encrypts data" | ❌ Only discovers |
| "GuardDuty = vulnerability scanner" | ❌ GuardDuty = threat detection |
| "Inspector v1 = Inspector v2" | ❌ v2 is agentless, continuous, broader |

---

## 🧠 Decision Framework

| Need | Answer |
|------|--------|
| Vulnerability scanning | Inspector |
| Sensitive data in S3 | Macie |
| Active threat detection | GuardDuty |
| Custom PII pattern | Macie custom data identifier |
| Container image CVEs | Inspector (ECR) |
| Aggregate all findings | Security Hub |

---

## 💡 Golden Sentence

> Inspector finds vulnerabilities (EC2/Lambda/ECR), Macie finds sensitive data (S3), neither prevents nor fixes — both feed Security Hub for centralized visibility and EventBridge for automated response.
