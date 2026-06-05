# 🌐 CloudFront + WAF + Shield — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

| Service | Layer | Purpose |
|---------|-------|---------|
| **CloudFront** | CDN/Edge | Cache + protect origins + TLS |
| **WAF** | Layer 7 | HTTP threats (SQLi, XSS, bots, floods) |
| **Shield Standard** | Layer 3/4 | Basic DDoS (free, automatic) |
| **Shield Advanced** | Layer 3/4 | Enterprise DDoS + DRT + cost protection |

---

## 🏗️ Traffic Flow

```
Internet → CloudFront (edge) → WAF inspection → Origin (S3/ALB/EC2)
```

**Why powerful:** Traffic blocked at edge, before reaching origin.

---

## 🎯 WAF Attaches To

| Resource | ✅ |
|----------|---|
| CloudFront | Yes |
| ALB | Yes |
| API Gateway | Yes |
| AppSync | Yes |

> CloudFront + WAF = most common exam architecture

---

## 🛡️ Origin Protection

| Origin | Protection Method |
|--------|------------------|
| **S3** | OAC (modern) / OAI (legacy) |
| **ALB** | Security group allowing only CloudFront IPs |
| **Custom** | Shared secret / custom header |

> AWS prefers **OAC** over OAI (supports SSE-KMS, better security)

---

## 🔒 Content Access Control

| Method | Best For |
|--------|----------|
| **Signed URL** | Single object (one private video) |
| **Signed Cookie** | Multiple objects (premium site) |
| **Geo Restriction** | Country-level blocking |
| **Field-Level Encryption** | Encrypt sensitive form fields before origin |

---

## 🧱 WAF Rule Types

| Type | Use |
|------|-----|
| **Managed Rules** | SQLi, XSS, bad inputs (easy protection) |
| **Custom Rules** | IP blocks, URI matching, headers |
| **Rate-Based Rules** | HTTP floods, brute-force, API abuse |
| **Bot Control** | Credential stuffing, scraping |

> Exam: "repeated requests / brute force / API abuse" → **Rate-Based Rule**

Rules processed in **priority order**. Web ACL has default allow OR deny.

---

## 🆚 Shield Standard vs Advanced

| | Standard | Advanced |
|--|---------|----------|
| Cost | Free | Paid |
| Layer | 3/4 | 3/4 (enhanced) |
| DRT access | No | Yes |
| Cost protection | No | Yes |
| Advanced metrics | No | Yes |

---

## 📋 WAF Logging

Destinations: Kinesis Data Firehose, S3, OpenSearch

---

## 🔐 CloudFront TLS

- ACM certificate must be in **us-east-1** for CloudFront
- Supports HTTPS termination + enforcement

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Protect against SQLi globally | WAF managed rules on **CloudFront** |
| Reduce DDoS impact on ALB | CloudFront + Shield + WAF |
| Prevent direct S3 access | **OAC** + private bucket |
| Temporary access to one video | **Signed URL** |
| Temporary access to many files | **Signed Cookies** |
| Encrypt form fields before origin | **Field-Level Encryption** |
| Block abusive IPs / excessive requests | WAF **Rate-Based Rules** |
| Country restrictions | CloudFront **Geo Restriction** |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| WAF protects Layer 3/4 | ❌ Layer 7 only (Shield does 3/4) |
| Shield stops SQL injection | ❌ WAF does |
| OAI works for ALB | ❌ OAI/OAC is S3 only |
| CloudFront cert can be any region | ❌ Must be **us-east-1** |
| Signed URL for entire site | ❌ Use Signed Cookies |

---

## 🧠 Decision Framework

| Question | Answer |
|----------|--------|
| Layer 7 protection? | **WAF** |
| DDoS protection? | **Shield** |
| Origin exposure concern? | **OAC/OAI** + private origin |
| Temporary content access? | Signed URLs/Cookies |
| Request abuse? | Rate-based rules |

---

## 💡 Golden Sentence

> CloudFront absorbs attacks at edge; WAF protects Layer 7 (SQLi/XSS/floods); Shield handles Layer 3/4 DDoS; OAC secures S3 origins; signed URLs/cookies control temporary access.
