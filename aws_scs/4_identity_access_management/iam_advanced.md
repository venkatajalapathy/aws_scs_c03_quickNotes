# 🛡️ IAM Advanced Patterns — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Advanced IAM = permission boundaries + SCPs + policy evaluation logic + ABAC + Access Analyzer

---

## 🎯 Policy Evaluation Logic (must memorize)

```
1. Explicit DENY → WINS (always)
2. SCP allows? (Org level)
3. Resource policy allows? (bucket/key policy)
4. Permission boundary allows?
5. Session policy allows?
6. Identity policy allows?
→ If none explicitly allows → IMPLICIT DENY
```

> **Explicit Deny > Everything > Implicit Deny**

---

## 🔲 Permission Boundaries (very high frequency)

### What It Is
- An IAM policy that sets the **maximum permissions** an entity CAN have
- Attached to IAM users or roles
- Does NOT grant permissions — only limits them

### Effective Permissions:
```
Effective = Identity Policy ∩ Permission Boundary
```
(Intersection — must be allowed by BOTH)

### Use Case:
- Delegated administration: let developers create roles but limit what those roles can do
- Prevent privilege escalation

> Exam: "Allow devs to create roles without exceeding certain permissions" → **Permission Boundary**

---

## 🏢 SCPs (Service Control Policies)

### What It Is
- Attached to OU or account in AWS Organizations
- Sets **maximum permissions** for entire account/OU
- Does NOT grant — only restricts
- Does NOT affect management account

### Key Facts:
- Explicit deny in SCP = denied for entire account
- Must explicitly allow services (if using allow-list strategy)
- Even root user in member account is constrained by SCP

> Exam: "Prevent any account from disabling CloudTrail" → **SCP deny**
> Exam: "Restrict all accounts to specific regions" → **SCP with condition `aws:RequestedRegion`**

---

## 🏷️ ABAC (Attribute-Based Access Control)

### What It Is
- Use **tags** as authorization conditions
- Scale permissions without creating many policies

### Example:
```json
"Condition": { "StringEquals": { "aws:ResourceTag/Project": "${aws:PrincipalTag/Project}" } }
```
= User can only access resources tagged with their same project.

### Benefits:
- Fewer policies needed
- Scales with teams/projects
- Dynamic — no policy update when teams change

> Exam: "Access control based on project/team tags" → **ABAC**

---

## 🔎 IAM Access Analyzer

### What It Does:
- Finds resources shared **outside your account/org** (zone of trust)
- Generates findings for: S3, IAM roles, KMS, Lambda, SQS, Secrets Manager

### Key Capabilities:
- **External access findings** — who outside can access your resources?
- **Unused access findings** — permissions granted but never used
- **Policy validation** — checks policies against best practices
- **Policy generation** — generates least-privilege policy from CloudTrail activity

> Exam: "Identify resources accessible to external accounts" → **IAM Access Analyzer**
> Exam: "Generate least-privilege policy from actual usage" → **Access Analyzer policy generation**

---

## 📋 Session Policies

- Passed during `AssumeRole`, `GetFederationToken`, etc.
- Further **restrict** the role's permissions for that session
- Effective = Role policy ∩ Session policy

> Exam: "Different permissions for same role per session" → **Session policy**

---

## 🔑 Policy Types Summary

| Policy Type | Grants? | Restricts? | Attached To |
|-------------|---------|-----------|-------------|
| Identity policy | ✅ | ✅ (deny) | User/Role/Group |
| Resource policy | ✅ | ✅ (deny) | Resource (S3, KMS, SQS) |
| **Permission Boundary** | ❌ | ✅ | User/Role |
| **SCP** | ❌ | ✅ | Account/OU |
| **Session policy** | ❌ | ✅ | Session |

---

## 🆚 Permission Boundary vs SCP

| | Permission Boundary | SCP |
|--|-------------------|-----|
| Scope | Single user/role | Entire account/OU |
| Affects root? | No (only IAM entities) | Yes (in member accounts) |
| Managed in | IAM | Organizations |
| Use case | Delegated admin | Org-wide guardrails |

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Prevent privilege escalation by devs | **Permission Boundary** |
| Block all accounts from leaving org | **SCP deny** on `organizations:LeaveOrganization` |
| Restrict to specific AWS regions | **SCP** with `aws:RequestedRegion` |
| Find externally shared resources | **IAM Access Analyzer** |
| Generate policy from actual usage | **Access Analyzer policy generation** |
| Tag-based access control at scale | **ABAC** |
| Limit role permissions for one session | **Session policy** |
| AdministratorAccess but can't do X | Check **SCP** or **Permission Boundary** |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "Permission boundary grants permissions" | ❌ Only limits |
| "SCP affects management account" | ❌ Never |
| "SCP grants permissions" | ❌ Only restricts |
| "Implicit deny = explicit deny" | ❌ Explicit deny overrides allows; implicit deny is just absence of allow |
| "Resource policy can't grant cross-account" | ❌ It can (e.g., S3 bucket policy) |
| "Access Analyzer blocks access" | ❌ Only identifies — doesn't enforce |

---

## 🧠 Decision Framework

| Need | Answer |
|------|--------|
| Org-wide guardrail? | SCP |
| Limit what devs can create? | Permission Boundary |
| Scale access by tags? | ABAC |
| Find exposed resources? | Access Analyzer |
| Least-privilege from usage? | Access Analyzer policy generation |
| Per-session restriction? | Session policy |

---

## 💡 Golden Sentence

> Advanced IAM: SCPs set org-wide guardrails, permission boundaries cap individual entities, ABAC scales via tags, and Access Analyzer identifies over-exposure — none of these grant permissions, they only restrict or detect.
