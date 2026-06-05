# 🏢 Firewall Manager + Organizations — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Firewall Manager = centrally manage WAF, Shield Advanced, SGs, Network Firewall, and Route 53 Resolver Firewall policies across all org accounts

---

## 🎯 What Firewall Manager Does

| Capability | Detail |
|-----------|--------|
| **Centralized WAF rules** | Deploy WAF policies across all accounts |
| **Shield Advanced** | Auto-enroll resources across org |
| **Security Group policies** | Enforce common SG rules + audit unused |
| **Network Firewall** | Deploy network firewall policies centrally |
| **Route 53 Resolver Firewall** | DNS filtering across accounts |

---

## 🔑 Prerequisites (exam favorite)

To use Firewall Manager you need **ALL THREE**:

1. ✅ **AWS Organizations** (all features enabled)
2. ✅ **AWS Config** enabled in all accounts/regions
3. ✅ **Firewall Manager administrator account** designated

> Exam trap: "Firewall Manager not working" → Check if Config is enabled everywhere

---

## 🏗️ Architecture

```
Management Account (or delegated admin)
        ↓
Firewall Manager Policy
        ↓
Auto-applied to all member accounts/resources matching scope
```

### Policy Scope Options:
- All accounts in org
- Specific OUs
- Accounts with specific tags
- Include/exclude resource types

---

## 📋 Security Policy Types

| Policy Type | What It Manages |
|-------------|----------------|
| **WAF policy** | Web ACLs + rule groups across accounts |
| **Shield Advanced policy** | Auto-protect resources (CloudFront, ALB, EIP) |
| **Security Group policy** | Common SGs, audit/cleanup unused rules |
| **Network Firewall policy** | VPC-level firewall rules |
| **Route 53 Resolver Firewall** | DNS query filtering |

---

## 🆚 Firewall Manager vs WAF vs Shield

| | Firewall Manager | WAF | Shield |
|--|-----------------|-----|--------|
| Scope | **Multi-account management** | Single resource protection | DDoS protection |
| Does it protect? | Deploys policies | ✅ L7 protection | ✅ L3/4 protection |
| Standalone? | No (manages WAF/Shield/SGs) | Yes | Yes |

> Firewall Manager doesn't protect directly — it **centrally deploys and enforces** protection policies.

---

## 🔒 Security Group Policies (important)

### Types:
| Type | Purpose |
|------|---------|
| **Common SG policy** | Ensure specific rules exist on all resources |
| **Audit SG policy** | Find overly permissive or unused SG rules |
| **Usage audit** | Identify unused security groups |

> Exam: "Find overly permissive SGs across all accounts" → **Firewall Manager audit SG policy**

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Deploy WAF rules across all org accounts | **Firewall Manager WAF policy** |
| Auto-enroll all ALBs in Shield Advanced | **Firewall Manager Shield policy** |
| Audit overly permissive SGs across org | **Firewall Manager audit SG policy** |
| Centralized DNS filtering | **Firewall Manager + Route 53 Resolver Firewall** |
| Enforce Network Firewall in all VPCs | **Firewall Manager Network Firewall policy** |
| "Firewall Manager won't deploy policies" | Check: **Config enabled?** Org all-features? Admin designated? |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "Firewall Manager works without Organizations" | ❌ Requires Organizations |
| "Firewall Manager works without Config" | ❌ Config must be enabled |
| "Firewall Manager replaces WAF" | ❌ It manages/deploys WAF policies |
| "Only management account can be FM admin" | ❌ Can delegate to member account |
| "FM auto-fixes noncompliant SGs" | ✅ Can auto-remediate depending on policy config |

---

## 🧠 Decision Framework

| Need | Answer |
|------|--------|
| Org-wide WAF policy | Firewall Manager |
| Single-account WAF rule | WAF directly |
| Org-wide Shield enrollment | Firewall Manager |
| Audit SGs across accounts | Firewall Manager audit policy |
| Centralized Network Firewall | Firewall Manager |
| DNS filtering across org | Firewall Manager + Resolver Firewall |

---

## 💡 Golden Sentence

> Firewall Manager centrally deploys and enforces WAF, Shield Advanced, Security Groups, Network Firewall, and DNS firewall policies across all AWS Organization accounts — requires Organizations + Config + designated admin.
