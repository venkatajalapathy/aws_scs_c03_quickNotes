# 🔑 Cognito + Federation — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

| Component | Purpose | Analogy |
|-----------|---------|---------|
| **User Pool** | Authenticate users | 🏠 User directory (like Auth0) |
| **Identity Pool** | Authorize AWS access | 🎫 Temporary credential broker |

> User Pool does NOT give AWS credentials. Identity Pool does.

---

## 🔄 Flows

### User Pool Flow
```
User login (password/social/SAML) → User Pool → JWT tokens (ID, Access, Refresh)
```
- No AWS credentials here — just app-level auth

### Identity Pool Flow
```
Identity (from User Pool/Google/SAML/OIDC)
  → Identity Pool
  → Maps to IAM Role
  → Returns temporary AWS credentials (via STS)
```

### Combined Architecture
```
User → IdP/User Pool → Identity Pool → IAM Role → Temp Creds → AWS Services
```

---

## 🌐 Federation Types

| Type | Examples | Use Case |
|------|----------|----------|
| **Social** | Google, Facebook, Apple | Mobile/web apps |
| **SAML** | ADFS, Okta, Ping | Corporate SSO |
| **OIDC** | Auth0, Azure AD, Google | Modern federation |

---

## 🎭 Authenticated vs Unauthenticated

Identity Pools support **guest (unauthenticated) users** who can still get temporary AWS credentials.

> ⚠️ Exam trap: Guest users CAN access AWS resources if IAM role allows it.

---

## 🎯 Role Mapping

Identity Pool maps users → IAM roles based on:
- Groups / token claims / provider
- Example: Admin group → Admin role, Regular → ReadOnly role

---

## 🔐 MFA

User Pools support SMS and TOTP MFA.
> Exam prefers **TOTP over SMS** (SMS vulnerable to SIM swap).

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Mobile app users need direct S3 access | User Pool + **Identity Pool** |
| Corporate users login with AD | **SAML federation** |
| Temporary least-privilege AWS creds | Identity Pool + IAM role |
| App users, no AWS access needed | **User Pool only** |
| Guest/anonymous users need limited access | Identity Pool **unauthenticated identities** |

---

## ⚠️ Exam Traps

| Trap | Truth |
|------|-------|
| "User Pool gives AWS credentials" | ❌ Identity Pool does |
| "Identity Pool stores users" | ❌ User Pool stores identities |
| "Identity Pool authenticates users" | ❌ It authorizes AWS access |
| "Federation only works with User Pools" | ❌ Identity Pools support it too |

---

## 🆚 Identity Center vs Cognito

| | IAM Identity Center | Cognito |
|--|-------------------|---------|
| Users | Workforce/employees | App customers |
| Purpose | Enterprise SSO to AWS accounts | Application auth |
| Federation | Enterprise IdPs | Social/SAML/OIDC |
| AWS account access | Direct | Usually indirect |

---

## 💡 Golden Sentence

> User Pool authenticates the user (JWTs). Identity Pool authorizes AWS access using temporary IAM credentials via STS.
