# 🛡️ GuardDuty + Security Hub — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

| Service | Role | Analogy |
|---------|------|---------|
| **GuardDuty** | Detect threats | 🚨 Security analyst |
| **Security Hub** | Aggregate & manage findings | 📊 SOC dashboard |

---

## 🔴 GuardDuty

### Data Sources

| Source | Detects |
|--------|---------|
| CloudTrail mgmt events | IAM abuse |
| VPC Flow Logs | Port scans, C2 traffic |
| Route 53 DNS | Malware beaconing |
| S3 data events | Exfiltration |
| EKS audit logs | K8s threats |
| Runtime monitoring | Malware (newer) |

### Key Facts
- ✅ ML + anomaly detection
- ✅ Generates findings (low/medium/high severity)
- ❌ Does NOT block, prevent, or remediate
- ❌ Does NOT store logs (analyzes them)
- ❌ Does NOT require agents (mostly agentless)

### Multi-Account: Delegated admin + member accounts

### Remediation Pattern
```
GuardDuty finding → EventBridge → Lambda/SSM → Auto-remediate
```

---

## 📊 Security Hub

### What It Does
- **Centralizes findings** from: GuardDuty, Inspector, Macie, IAM Access Analyzer, Firewall Manager, partners
- Compliance scoring against standards: **CIS, PCI DSS, AWS Best Practices**
- Cross-account aggregation via delegated admin
- Uses **ASFF** (AWS Security Finding Format) for standardization

### Remediation Pattern
```
Security Hub finding → EventBridge → Lambda/SSM → Auto-remediate
```

### Key Facts
- ✅ Compliance dashboard + scoring
- ✅ Aggregates from multiple services
- ❌ Does NOT detect threats itself
- ❌ Does NOT block anything

---

## 🆚 Comparison Table

| Feature | GuardDuty | Security Hub |
|---------|-----------|-------------|
| Main role | Threat detection | Findings aggregation |
| ML/anomaly | Yes | No |
| Compliance checks | No | Yes (CIS, PCI) |
| Generates findings | Yes | Aggregates them |
| Uses CloudTrail/VPC/DNS | Directly | Indirectly |
| Central dashboard | Limited | Yes |

---

## 🏗️ Architecture (memorize)

```
CloudTrail + VPC Logs + DNS → GuardDuty → Security Hub → EventBridge → Lambda/SSM → Response
```

---

## 📝 Exam Decision Tree

| Question | Answer |
|----------|--------|
| "Detect anomalous API behavior?" | **GuardDuty** |
| "Centralized compliance dashboard?" | **Security Hub** |
| "Aggregate GuardDuty findings?" | **Security Hub** |
| "Uses CloudTrail for threat detection?" | **GuardDuty** |
| "Org-wide security visibility?" | **Security Hub** delegated admin |
| "PCI DSS compliance view?" | **Security Hub** |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "GuardDuty prevents attacks" | ❌ Detect only |
| "Security Hub detects threats" | ❌ Aggregates only |
| "Security Hub replaces GuardDuty" | ❌ Complementary |
| "GuardDuty requires agents" | ❌ Mostly agentless |
| "GuardDuty stores logs" | ❌ Analyzes them |

---

## 💡 Golden Sentence

> GuardDuty analyzes AWS telemetry to detect threats; Security Hub centralizes, correlates, and manages findings and compliance status across accounts and services.
