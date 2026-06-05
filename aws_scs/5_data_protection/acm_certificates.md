# 🔏 Certificate & TLS Management — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> ACM = free managed TLS certificates for AWS services; ACM Private CA = internal PKI for private certificates

---

## 📜 ACM (AWS Certificate Manager)

### Key Facts
- **Free** public TLS/SSL certificates
- Auto-renews (no manual rotation)
- Cannot export private key (managed by AWS)
- Integrates with: CloudFront, ALB, API Gateway, NLB

### Validation Methods
| Method | Use Case |
|--------|----------|
| **DNS validation** | Preferred — automated, no email needed |
| Email validation | Legacy, less common |

### Critical Region Rule
| Service | ACM Cert Region |
|---------|----------------|
| **CloudFront** | Must be **us-east-1** |
| ALB/API GW | Same region as resource |

> Exam: "CloudFront HTTPS with custom domain" → ACM cert in **us-east-1**

---

## 🏢 ACM Private CA

### What It Is
- Managed private certificate authority
- Issues **private certificates** for internal services
- Hierarchical CA (root + subordinate)
- Certificates CAN be exported

### Use Cases
- Internal microservice mTLS
- IoT device certificates
- Code signing
- Internal APIs (not public-facing)

> Exam: "Private certificates for internal services" → **ACM Private CA**
> Exam: "mTLS between microservices" → **ACM Private CA**

---

## 🆚 ACM Public vs ACM Private CA

| | ACM Public | ACM Private CA |
|--|-----------|---------------|
| Cost | Free | Paid ($400/month per CA) |
| Trust | Publicly trusted | Internal trust only |
| Export key | ❌ No | ✅ Yes |
| Use case | Public websites | Internal services/IoT |
| Auto-renew | ✅ | ✅ |

---

## 🔐 TLS Termination Patterns

| Pattern | Where TLS Terminates | Use Case |
|---------|---------------------|----------|
| **At CloudFront** | Edge | Public CDN |
| **At ALB** | Load balancer | Standard web apps |
| **End-to-end** | Backend instance | Compliance requiring full encryption |
| **At API Gateway** | API layer | Serverless APIs |

### End-to-End Encryption:
```
Client → (HTTPS) → ALB → (HTTPS) → EC2/ECS
```
Both ALB listener AND target group use HTTPS.

---

## 🔄 Certificate Rotation/Renewal

| Type | Rotation |
|------|----------|
| ACM managed | **Auto-renewal** (no action needed) |
| Imported certs | ⚠️ Manual — you must reimport before expiry |
| ACM Private CA | Auto-renewal if issued by ACM |

> Exam trap: "Imported certificate" = YOUR responsibility to renew

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| HTTPS for public website on ALB | **ACM public cert** (same region) |
| Custom domain on CloudFront | **ACM cert in us-east-1** |
| Internal mTLS between services | **ACM Private CA** |
| Certificate auto-renewal | **ACM managed** (not imported) |
| Need to export private key | **ACM Private CA** |
| IoT device certificates | **ACM Private CA** |
| Third-party cert on ALB | **Import into ACM** (manual renewal) |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "ACM cert works in any region for CloudFront" | ❌ Must be us-east-1 |
| "ACM public certs can be exported" | ❌ Private key not exportable |
| "Imported certs auto-renew" | ❌ Manual responsibility |
| "ACM Private CA is free" | ❌ $400/month per CA |
| "ACM works on EC2 directly" | ❌ Must use ALB/NLB/CloudFront in front |

---

## 💡 Golden Sentence

> ACM provides free auto-renewing public TLS certs for AWS services (CloudFront needs us-east-1); ACM Private CA handles internal PKI with exportable certificates for mTLS and IoT.
