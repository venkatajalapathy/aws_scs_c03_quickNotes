# 🚨 Incident Response & Forensics — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> IR on AWS = isolate → preserve evidence → investigate → remediate → lessons learned

---

## 🏗️ IR Workflow (memorize this)

```
1. DETECT     → GuardDuty / Security Hub / CloudWatch Alarm
2. ISOLATE    → Swap SG to "no traffic" / remove from ASG
3. PRESERVE   → EBS snapshot + memory dump + metadata capture
4. INVESTIGATE → CloudTrail + VPC Flow Logs + forensic instance
5. REMEDIATE  → Patch / terminate / rotate credentials
6. RECOVER    → Restore from clean backup
7. POST-MORTEM → Document + update runbooks
```

---

## 🔒 EC2 Isolation (most tested IR pattern)

### Steps:
1. **Swap Security Group** → attach "forensic SG" (deny all inbound/outbound)
2. **Detach from ASG** (prevent termination by auto-scaling)
3. **Remove IAM role** or restrict permissions (stop lateral movement)
4. **Do NOT terminate** — preserve for investigation

### Forensic Security Group:
```
Inbound:  NONE
Outbound: NONE (or limited to forensic tools)
```

> ⚠️ Exam trap: Do NOT stop/terminate the instance before capturing evidence

---

## 💾 Evidence Preservation

| Evidence | How to Capture |
|----------|---------------|
| **Disk** | EBS snapshot (point-in-time, immutable) |
| **Memory** | Memory dump tool before stopping instance |
| **Metadata** | Instance metadata, SG, route tables, tags |
| **Logs** | CloudTrail, VPC Flow Logs, application logs |
| **Network** | VPC Traffic Mirroring (packet capture) |

### EBS Snapshot for Forensics:
```
Compromised EC2 → Snapshot EBS → Attach to forensic EC2 (isolated VPC) → Analyze
```

> Exam: "Preserve evidence of compromised EC2" → **EBS snapshot + memory dump + isolate (don't terminate)**

---

## 🔑 Credential Compromise Response

| Step | Action |
|------|--------|
| 1 | Identify compromised credentials (CloudTrail) |
| 2 | **Deactivate** access keys (don't delete yet — need for investigation) |
| 3 | Revoke active sessions (inline deny policy or `aws:TokenIssueTime` condition) |
| 4 | Review CloudTrail for unauthorized actions |
| 5 | Rotate/create new credentials |
| 6 | Assess blast radius |

### Revoke All Sessions (IAM Role):
```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": { "DateLessThan": { "aws:TokenIssueTime": "2026-05-23T00:00:00Z" } }
}
```

> Exam: "Immediately revoke all role sessions" → **Inline deny with `aws:TokenIssueTime`**

---

## 🤖 Automated IR Patterns

### Pattern 1: Auto-isolate compromised EC2
```
GuardDuty finding → EventBridge → Lambda → Swap SG + Snapshot EBS + Tag instance
```

### Pattern 2: Auto-revoke leaked credentials
```
GuardDuty (UnauthorizedAccess:IAMUser) → EventBridge → Lambda → Deactivate keys + notify
```

### Pattern 3: Auto-block malicious IP
```
GuardDuty finding → EventBridge → Lambda → Update NACL / WAF IP set
```

---

## 🧪 Forensic Analysis Environment

Best practice:
- Dedicated **forensic AWS account** (isolated)
- Share EBS snapshots cross-account
- Analyze in clean, isolated VPC
- Pre-built forensic AMIs (tools installed)

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Compromised EC2 — first action | **Isolate** (swap SG, preserve evidence) |
| Need disk evidence | **EBS snapshot** |
| Need memory evidence | **Memory dump before stopping** |
| Compromised IAM keys | **Deactivate keys** (don't delete) + check CloudTrail |
| Revoke all active sessions | Inline deny policy with **aws:TokenIssueTime** |
| Automate IR response | GuardDuty → **EventBridge → Lambda** |
| Packet-level capture | **VPC Traffic Mirroring** |
| Investigate who did what | **CloudTrail** |
| Investigate network connections | **VPC Flow Logs** |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "Terminate compromised instance immediately" | ❌ Preserve first! |
| "Delete compromised access keys" | ❌ Deactivate (keep for investigation) |
| "Stop instance to capture memory" | ❌ Memory lost on stop — dump first |
| "Rebooting clears the threat" | ❌ Persistence mechanisms may survive |
| "CloudTrail shows network traffic" | ❌ That's VPC Flow Logs |

---

## 🧠 IR Decision Framework

| Need | Tool/Action |
|------|-------------|
| Detect threat | GuardDuty |
| API activity forensics | CloudTrail |
| Network forensics | VPC Flow Logs / Traffic Mirroring |
| Disk forensics | EBS snapshot → forensic EC2 |
| Automate response | EventBridge + Lambda |
| Revoke sessions immediately | Inline deny + TokenIssueTime |

---

## 💡 Golden Sentence

> AWS IR: isolate (don't terminate), preserve (snapshot + memory), investigate (CloudTrail + Flow Logs), and automate (EventBridge + Lambda) — evidence preservation always comes before remediation.
