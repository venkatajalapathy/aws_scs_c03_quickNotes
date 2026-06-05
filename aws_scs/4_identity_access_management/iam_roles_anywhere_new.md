# 🎫 IAM Roles Anywhere — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> IAM Roles Anywhere = use X.509 certificates to get temporary AWS credentials for workloads OUTSIDE AWS (on-prem, other clouds).

---

## 🎯 #1 Concept: Certificate-Based Identity for Non-AWS Workloads

```
On-prem server (with X.509 cert) → IAM Roles Anywhere → Temporary STS credentials
                                          ↓
                              Trust Anchor (CA) validates cert
                              Profile maps to IAM Role
```

> Exam clue: "on-prem server needs AWS access without long-term keys" → IAM Roles Anywhere

---

## 🏗️ Key Components

| Component | Purpose |
|-----------|---------|
| **Trust Anchor** | Certificate Authority (CA) that you trust — AWS Private CA or external CA |
| **Profile** | Maps certificate attributes to IAM role + session policies |
| **IAM Role** | The role assumed by the external workload |
| **Credential Helper** | Tool on workload that handles cert exchange for credentials |

---

## 🔐 How It Works

1. Workload presents X.509 certificate to Roles Anywhere endpoint
2. Roles Anywhere validates cert against **Trust Anchor** (CA)
3. Certificate attributes (CN, OU, etc.) matched to **Profile**
4. Temporary credentials issued (same as STS AssumeRole)
5. Credentials auto-rotate (short-lived)

---

## 🆚 IAM Roles Anywhere vs Alternatives

| Method | Use Case | Risk |
|--------|----------|------|
| **Roles Anywhere** | On-prem/hybrid workloads | ✅ No long-term keys |
| Long-term access keys | Legacy / bad practice | ❌ Key leakage risk |
| SSM Hybrid Activations | On-prem managed by SSM | Limited to SSM actions |
| Federation (SAML/OIDC) | Human users | Not for machine workloads |

---

## 🔒 Security Controls

| Feature | Detail |
|---------|--------|
| Certificate revocation | ✅ CRL (Certificate Revocation List) support |
| Session duration | Configurable (15 min to 12 hours) |
| Condition keys | `x509Subject/CN`, `x509Issuer/OU`, etc. in IAM policies |
| CloudTrail logging | ✅ All `CreateSession` calls logged |
| Least privilege | Profile can include session policy to further restrict |

---

## 🏗️ Trust Anchor Options

| CA Type | Detail |
|---------|--------|
| **AWS Private CA** | Fully managed, integrated, recommended |
| External CA | Upload CA certificate bundle |
| Self-signed CA | Supported but not recommended for production |

---

## 🧠 Exam Quick Triggers

| Scenario | Answer |
|----------|--------|
| "On-prem server needs S3 access without access keys" | IAM Roles Anywhere |
| "Eliminate long-term credentials for hybrid workloads" | IAM Roles Anywhere |
| "Certificate-based authentication to AWS" | IAM Roles Anywhere |
| "Rotate credentials automatically for on-prem" | IAM Roles Anywhere (short-lived creds) |
| "Revoke access for compromised on-prem server" | Revoke certificate (CRL) |
| "Which CA to use with Roles Anywhere?" | AWS Private CA (recommended) |
