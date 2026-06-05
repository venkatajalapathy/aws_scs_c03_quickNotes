# 🏢 IAM Identity Center + Active Directory — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Identity Center = **One login → many AWS accounts/apps** (formerly AWS SSO)

---

## 🏗️ Core Architecture

```
AWS Organizations → IAM Identity Center → Permission Sets → Multiple AWS Accounts
                          ↑
            Identity Source (AD / Okta / Azure AD / built-in)
```

---

## 🔑 Key Concepts

| Concept | What It Is |
|---------|-----------|
| **Identity Center** | Centralized SSO + permission management |
| **Permission Sets** | Access templates → become IAM roles in target accounts |
| **Identity Source** | Where users live (built-in, AD, external IdP) |

### Critical Security Points
- ✅ **Temporary credentials** (no permanent access keys)
- ✅ Replaces IAM user sprawl across accounts
- ✅ Uses SAML 2.0 + STS internally
- ✅ Least privilege via scoped permission sets

---

## 📂 AWS Directory Service Types

| Type | Purpose | Key Detail |
|------|---------|-----------|
| **Managed Microsoft AD** | Full managed AD in AWS | Real AD, trusts, Kerberos |
| **AD Connector** | Proxy to on-prem AD | ⚠️ Stores NOTHING, just forwards |
| **Simple AD** | Basic Samba directory | Low importance for exam |

---

## 🔄 Federation Flow (memorize)

```
Corporate User → Active Directory → IAM Identity Center → Permission Set → Assume IAM Role → Temp Creds
```

---

## 🆚 Identity Center vs Cognito

| | Identity Center | Cognito |
|--|----------------|---------|
| **Users** | Workforce/employees | App customers |
| **Purpose** | Enterprise SSO to AWS | Application auth |
| **AWS account access** | Yes (direct) | Usually indirect |
| **Mobile/web apps** | Limited | Primary use |

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| SSO across many AWS accounts | **IAM Identity Center** |
| Use existing AD without syncing | **AD Connector** |
| Centralized workforce auth with AD | Identity Center + **Managed Microsoft AD** |
| Temporary AWS account access | Identity Center **permission sets** |
| Org-wide permission management | Identity Center + **AWS Organizations** |

---

## ⚠️ Exam Traps

| Trap | Truth |
|------|-------|
| "Identity Center creates IAM users" | ❌ Federates users, temp sessions |
| "AD Connector stores users" | ❌ Only proxies to existing AD |
| "Permission Sets are IAM policies" | ❌ They *generate* IAM roles/policies |
| "Users get permanent credentials" | ❌ Always temporary |

---

## 🔑 Protocols to Know

| Protocol | Purpose |
|----------|---------|
| **SAML 2.0** | Enterprise federation |
| **SCIM** | User provisioning/sync |
| **Kerberos** | AD authentication |

---

## 🎯 Exam Keywords → Think Identity Center

Workforce identities • centralized AWS access • enterprise SSO • AD federation • permission sets • AWS Organizations

---

## 💡 Golden Sentence

> IAM Identity Center centralizes workforce authentication across AWS accounts using federation, permission sets, and temporary IAM role credentials, integrated with AD or external IdPs.
