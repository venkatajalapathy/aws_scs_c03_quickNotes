# 🔐 AWS KMS — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> KMS = managed key service. It encrypts **data keys** (not your data directly) → **Envelope Encryption**

---

## 🎯 #1 Concept: Envelope Encryption

```
KMS Master Key (CMK) → encrypts → Data Key → encrypts → Your Data
```

**Why?** KMS can't handle bulk data. Data keys encrypt locally = performance + scalability.

> Exam clue: "large files / scalable / high throughput encryption" → Envelope Encryption (GenerateDataKey API)

---

## 🗝️ Key Types

| Type | Managed By | Control |
|------|-----------|---------|
| AWS Owned | AWS (invisible) | None |
| AWS Managed (`aws/s3`, `aws/ebs`) | AWS in your account | View only |
| **Customer Managed (CMK)** | You | Full (rotation, policy, deletion, grants) |

---

## 🚨 Authorization Model (biggest exam trap)

### KMS access requires BOTH:

```
Key Policy (WHO can use key)  +  IAM Policy (WHAT actions allowed)
```

> ⚠️ AdministratorAccess IAM policy but **no key policy** = AccessDeniedException

---

## 🔄 Key Rotation

| Fact | Detail |
|------|--------|
| Supports auto-rotation | ✅ Customer-managed **symmetric** keys only |
| NOT supported for | Asymmetric, imported key material |
| What changes | Backing cryptographic material |
| What stays same | Key ARN, ID, alias, policies |
| Old data | ✅ Still decryptable (old material retained) |
| Frequency | ~1 year (configurable now) |

> Exam trap: Rotation does NOT change ARN. Old data does NOT become unreadable.

---

## 🎫 Grants

- Temporary delegated access to KMS keys
- Used automatically by AWS services (e.g., EC2 → encrypted EBS)
- Exam clue: "temporary access" or "immediate permissions" → Grants

---

## 🔑 Symmetric vs Asymmetric

| Type | Use |
|------|-----|
| **Symmetric** | S3, EBS, RDS, Secrets Manager (most exam Qs) |
| **Asymmetric** | Digital signatures, external encryption |

---

## 🌐 Multi-Region Keys

- Cryptographically identical across regions
- Use case: DR, global apps
- ⚠️ Does NOT replicate data — only keys

---

## 📥 Imported Key Material (BYOK)

- External compliance / HSM requirements
- ⚠️ **No auto-rotation** supported
- ⚠️ If material deleted/expires → data **permanently undecryptable**

---

## 🆚 KMS vs CloudHSM

| | KMS | CloudHSM |
|--|-----|---------|
| Managed | Fully | You manage cluster |
| Tenancy | Multi-tenant | **Single tenant** |
| Hardware | Shared | **Dedicated HSM** |
| FIPS 140-2 | Level 2 | **Level 3** |
| Ease | Easy | Complex |

> Exam: "dedicated hardware / exclusive HSM / FIPS 140-2 Level 3" → **CloudHSM**

---

## 🔗 Cross-Account Access

Requires **both**:
1. Key Policy in owning account (allow external account)
2. IAM permissions in requesting account

---

## 📊 SSE-S3 vs SSE-KMS

| Feature | SSE-S3 | SSE-KMS |
|---------|--------|---------|
| Key control | Minimal | Full |
| CloudTrail audit | Limited | ✅ Detailed |
| Key policies | No | Yes |
| Separation of duties | Weak | ✅ Strong |

> Exam: "audit trail / compliance / key control / granular permissions" → **SSE-KMS**

---

## 🔧 Important APIs

| API | Purpose |
|-----|---------|
| `GenerateDataKey` | Envelope encryption |
| `Encrypt` / `Decrypt` | Small data |
| `ReEncrypt` | Migrate ciphertext without plaintext exposure |

---

## ⏳ Key Deletion

- Minimum **7 days** waiting period, max 30 days
- ❌ Immediate deletion impossible

---

## 📝 Exam Decision Framework

| Question | Answer |
|----------|--------|
| Bulk scalable encryption? | Envelope Encryption |
| Dedicated hardware compliance? | CloudHSM |
| Cross-account decrypt fails? | Key policy + IAM |
| Detailed audit trail? | SSE-KMS |
| Temporary delegated access? | Grants |
| Global DR encryption? | Multi-region keys |
| Re-encrypt without plaintext? | ReEncrypt API |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| IAM alone controls KMS | ❌ Key policy required too |
| KMS encrypts huge files directly | ❌ Envelope encryption |
| Rotation changes ARN | ❌ ARN stays same |
| Imported keys auto-rotate | ❌ Not supported |
| CloudHSM needed for all compliance | ❌ KMS suffices usually |

---

## 💡 Golden Sentence

> KMS manages cryptographic keys; envelope encryption handles bulk data; access requires both key policy + IAM; CloudHSM is for dedicated single-tenant HSM needs.
