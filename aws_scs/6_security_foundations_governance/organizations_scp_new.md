# 🏛️ AWS Organizations & SCPs — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Organizations + SCPs = centralized multi-account governance — SCPs set the maximum permissions guardrails for all accounts.

---

## 🎯 #1 Concept: SCPs are Guardrails, NOT Grants

```
SCP = maximum permission boundary for an OU/account
SCP does NOT grant permissions — only restricts what IAM policies CAN allow
```

> Exam clue: "prevent any account from doing X" → SCP Deny policy

---

## 🏗️ Organization Structure

```
Root (Management Account)
├── OU: Security
│   └── Log Archive Account, Security Tooling Account
├── OU: Production
│   └── Prod workload accounts
├── OU: Development
│   └── Dev accounts
└── OU: Sandbox
    └── Experimentation accounts
```

---

## 🚨 SCP Key Rules (most tested)

| Rule | Detail |
|------|--------|
| Does NOT affect management account | ⚠️ Even if attached to root |
| Affects only member accounts | ✅ |
| Does NOT grant permissions | Only restricts |
| Default: `FullAWSAccess` | Must be attached or all actions blocked |
| Inheritance | Flows down from Root → OU → Sub-OU → Account |
| Effective permissions | SCP ∩ IAM policy (intersection) |

> Exam trap: SCP on root does NOT restrict the management account. Never run workloads in management account!

---

## 📋 Common SCP Patterns (exam favorites)

### Prevent Leaving Organization
```json
{
  "Effect": "Deny",
  "Action": "organizations:LeaveOrganization",
  "Resource": "*"
}
```

### Restrict Regions
```json
{
  "Effect": "Deny",
  "NotAction": ["cloudfront:*", "iam:*", "route53:*", "support:*"],
  "Resource": "*",
  "Condition": {
    "StringNotEquals": { "aws:RequestedRegion": ["us-east-1", "eu-west-1"] }
  }
}
```

### Prevent Disabling GuardDuty / CloudTrail
```json
{
  "Effect": "Deny",
  "Action": ["guardduty:DeleteDetector", "cloudtrail:StopLogging", "cloudtrail:DeleteTrail"],
  "Resource": "*"
}
```

---

## 🔒 Delegated Administrator

| Feature | Detail |
|---------|--------|
| Purpose | Avoid using management account for service admin |
| Supported by | GuardDuty, Security Hub, Config, Detective, Security Lake, etc. |
| Best practice | Designate Security Tooling account as delegated admin |

---

## 🆚 SCPs vs Permission Boundaries vs IAM Policies

| Scope | SCPs | Permission Boundaries | IAM Policies |
|-------|------|----------------------|--------------|
| Level | Organization/OU/Account | IAM User/Role | IAM User/Role |
| Grants permissions? | ❌ No | ❌ No | ✅ Yes |
| Restricts? | ✅ Max boundary | ✅ Max boundary | Depends |
| Affects root user? | ✅ Yes (in member accounts) | ❌ No | ❌ No |

---

## 🛡️ AWS Control Tower (built on Organizations)

| Feature | Detail |
|---------|--------|
| Purpose | Automated multi-account setup with best-practice guardrails |
| Landing Zone | Pre-configured multi-account environment |
| Guardrails | Preventive (SCPs) + Detective (Config rules) + Proactive (CloudFormation hooks) |
| Account Factory | Automated new account provisioning |

> Exam clue: "set up multi-account with guardrails quickly" → Control Tower

---

## 🧠 Exam Quick Triggers

| Scenario | Answer |
|----------|--------|
| "Prevent all accounts from disabling CloudTrail" | SCP Deny |
| "Restrict accounts to specific regions" | SCP with `aws:RequestedRegion` |
| "Management account not restricted by SCP" | ✅ Correct — SCP doesn't affect it |
| "Centralized guardrails across org" | SCPs |
| "Automated multi-account landing zone" | Control Tower |
| "Delegate GuardDuty admin to security account" | Delegated administrator |
| "SCP allows action but user can't do it" | IAM policy must also allow |
