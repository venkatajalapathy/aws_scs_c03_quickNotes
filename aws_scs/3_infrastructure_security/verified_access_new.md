# 🔐 AWS Verified Access — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Verified Access = Zero Trust network access to corporate apps — no VPN needed, validates identity + device posture per request.

---

## 🎯 #1 Concept: Zero Trust without VPN

```
User (browser) → Verified Access Endpoint → Corporate App (in VPC)
                       ↓
         Evaluates: Identity (IdP) + Device Trust (MDM)
                       ↓
              Allow / Deny per-request (Cedar policy)
```

> Exam clue: "access internal app without VPN / zero trust" → AWS Verified Access

---

## 🏗️ Key Components

| Component | Purpose |
|-----------|---------|
| **Trust Providers** | Identity (IAM Identity Center, OIDC IdP) + Device (CrowdStrike, Jamf, etc.) |
| **Verified Access Instance** | Container for configuration |
| **Verified Access Group** | Collection of endpoints with shared policy |
| **Verified Access Endpoint** | Maps to your application (ALB or network interface) |
| **Access Policies** | Cedar language — fine-grained allow/deny |

---

## 📜 Cedar Policy Language

```cedar
permit(principal, action, resource)
when {
    context.identity.email.verified == true &&
    context.device.posture == "compliant"
};
```

- Policies evaluate **identity claims** + **device context**
- Default deny — must explicitly permit

---

## 🔐 Security Features

| Feature | Detail |
|---------|--------|
| No VPN required | ✅ Browser-based access |
| Per-request evaluation | Every request re-evaluated (not session-based) |
| Identity verification | OIDC / IAM Identity Center |
| Device posture | 3rd party MDM integration |
| Encryption | TLS end-to-end |
| Logging | ✅ Access logs to S3, CloudWatch, or Firehose |
| WAF integration | ✅ Attach AWS WAF for additional protection |

---

## 🆚 Verified Access vs Alternatives

| Solution | When to Use |
|----------|-------------|
| **Verified Access** | Zero trust to internal apps, no VPN |
| **Client VPN** | Full network access needed, legacy apps |
| **PrivateLink** | Service-to-service private connectivity |
| **ALB + Cognito** | Public app with authentication |

---

## 🌐 Networking

- Endpoint types: **Load balancer** (ALB) or **Network interface** (ENI)
- App stays private in VPC — never exposed to internet directly
- Verified Access acts as reverse proxy

---

## 🧠 Exam Quick Triggers

| Scenario | Answer |
|----------|--------|
| "Access internal apps without VPN" | Verified Access |
| "Zero trust network access on AWS" | Verified Access |
| "Validate device compliance before app access" | Verified Access + device trust provider |
| "Replace VPN with identity-based access" | Verified Access |
| "Per-request authorization to corporate apps" | Verified Access (Cedar policies) |
| "Need full network tunnel access" | Client VPN (not Verified Access) |
