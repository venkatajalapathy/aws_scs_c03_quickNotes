# Data Encryption In Transit (SCS-C03) — High-Yield Exam Notes

This section is about:

## protecting data while it moves over networks

Focus:

* TLS / HTTPS
* certificates
* cipher suites
* API front doors
* load balancers
* edge services

Using:

Amazon CloudFront
AWS Certificate Manager
Application Load Balancer
Amazon API Gateway

---

# 1. BIG PICTURE: WHAT “IN TRANSIT ENCRYPTION” MEANS

Data is:

```text id="t1"
moving between systems
```

Examples:

* browser → website
* mobile app → API
* service → service
* edge → backend

Goal:

# prevent eavesdropping + tampering

---

# 2. TLS / HTTPS ENFORCEMENT (VERY HIGH-YIELD)

This is the most tested concept.

---

# HTTPS ENFORCEMENT MECHANISMS

## 1. ALB HTTPS enforcement

Using:

Application Load Balancer

You configure:

* HTTPS listener (443)
* redirect HTTP → HTTPS

---

# Key exam idea

If question says:

```text id="t2"
force encryption between client and app
```

Think:
✔ ALB listener 443
✔ redirect 80 → 443

---

# 2. CloudFront HTTPS enforcement

Using:

Amazon CloudFront

You configure:

* Viewer Protocol Policy = HTTPS only

---

# Common exam wording

| Requirement            | Answer                |
| ---------------------- | --------------------- |
| enforce HTTPS globally | CloudFront            |
| edge TLS termination   | CloudFront            |
| origin protection      | Origin HTTPS required |

---

# VERY IMPORTANT FLOW

```text id="t3"
User → CloudFront (HTTPS)
          ↓
      ALB (HTTPS)
          ↓
      App (HTTPS optional/mTLS)
```

---

# 3. ACM CERTIFICATES (CRITICAL)

Using:

AWS Certificate Manager

Used for:

* ALB HTTPS listener
* CloudFront HTTPS
* API Gateway custom domains

---

# Key exam rule

## ACM = TLS certificates provider

Not a CA you manage manually.

---

# Common trap

| Wrong assumption           | Correct            |
| -------------------------- | ------------------ |
| CloudFront generates certs | ACM provides certs |
| ALB needs self-signed cert | ACM integration    |

---

# 4. PERFECT FORWARD SECRECY (PFS)

This is a very common SCS-C03 keyword.

---

# What is PFS?

Even if:

```text id="t4"
server private key is compromised later
```

Past traffic:
✔ cannot be decrypted

---

# Simple analogy

Each session uses:

```text id="t5"
temporary lock key
```

Not reusable master key.

---

# HOW AWS SUPPORTS PFS

Services:

* ALB
* CloudFront

They automatically use:
✔ modern TLS cipher suites (ECDHE)

---

# Exam clue

If question says:

```text id="t6"
ensure forward secrecy
modern cipher suites
```

Think:
✔ ALB / CloudFront TLS policy

NOT:

* manual crypto config
* EC2 OpenSSL tuning

---

# IMPORTANT CIPHER SUITES IDEA

PFS uses:

* ephemeral Diffie-Hellman (ECDHE)

---

# 5. API GATEWAY + CUSTOM DOMAINS

Using:

Amazon API Gateway

---

# What is happening?

You expose APIs like:

```text id="t7"
api.company.com
```

instead of:

```text id="t8"
random-api-id.execute-api.region.amazonaws.com
```

---

# TLS security setup

You attach:
✔ ACM certificate
✔ custom domain
✔ base path mapping

---

# KEY EXAM IDEA

API Gateway handles:

* TLS termination
* authentication integration
* request validation

---

# 6. END-TO-END TLS ARCHITECTURE

Very important design question type.

---

# Option A (typical secure design)

```text id="t9"
Client → CloudFront (HTTPS)
       → ALB (HTTPS)
       → EC2 (HTTPS optional)
```

---

# Option B (API architecture)

```text id="t10"
Client → API Gateway (HTTPS + ACM cert)
       → Lambda / backend
```

---

# 7. COMMON EXAM PATTERNS

---

## Pattern 1 — Force HTTPS

If question says:

```text id="t11"
ensure all traffic encrypted in transit
```

Answer:
✔ ALB HTTPS redirect
✔ CloudFront HTTPS only
✔ API Gateway custom domain TLS

---

## Pattern 2 — Internet-facing secure API

Answer:
✔ API Gateway + ACM cert

---

## Pattern 3 — Global secure delivery

Answer:
✔ CloudFront + ACM + HTTPS policy

---

## Pattern 4 — Internal TLS enforcement

Answer:
✔ ALB + HTTPS listener

---

## Pattern 5 — Forward secrecy requirement

Answer:
✔ ALB / CloudFront modern TLS policy (PFS enabled by default)

---

# 8. COMMON MISCONCEPTIONS (EXAM TRAPS)

---

## Trap 1

```text id="t12"
EC2 should handle TLS termination
```

❌ Not preferred in AWS security architecture

✔ Use ALB / CloudFront / API Gateway

---

## Trap 2

```text id="t13"
Need to configure cipher suites manually
```

❌ AWS managed services handle this

---

## Trap 3

```text id="t14"
ACM certs can be used anywhere
```

❌ Only supported services (ALB, CloudFront, API Gateway, etc.)

---

# 9. HIGH-YIELD COMPARISON TABLE

| Service     | TLS Role                      |
| ----------- | ----------------------------- |
| CloudFront  | Edge HTTPS enforcement        |
| ALB         | Load balancer TLS termination |
| API Gateway | API TLS + auth                |
| ACM         | Certificate provider          |

---

# 10. MOST IMPORTANT EXAM PRINCIPLES

## 1. TLS should be enforced at edge or load balancer

---

## 2. ACM is the standard certificate provider

---

## 3. PFS is automatic in modern AWS TLS services

---

## 4. API Gateway is preferred for secure APIs

---

## 5. CloudFront is best for global HTTPS enforcement

---

# FINAL MEMORY SHORTCUT

```text id="t15"
CloudFront = global HTTPS + edge TLS
ALB = internal/external HTTPS load balancing
API Gateway = secure API front door
ACM = TLS certificates
PFS = automatic modern TLS security
```

---

If you want next step, I can map this into:

* “which service to choose in exam scenarios”
* or “top 30 in-transit encryption exam questions patterns”
