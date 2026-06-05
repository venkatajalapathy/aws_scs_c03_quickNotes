# Route 53 DNS Security - SCS-C03 Cheat Sheet

## One-Line Summary

> Route 53 security = DNSSEC (integrity) + Resolver Firewall (DNS filtering) + DNS query logging (visibility)

---

## DNSSEC (DNS Security Extensions)

### What It Does
- Cryptographically signs DNS responses
- Proves DNS answers have not been tampered with (integrity)
- Protects against DNS spoofing / cache poisoning

### Key Facts

| Fact | Detail |
|------|--------|
| Signing | Route 53 signs hosted zone (KSK + ZSK) |
| Validation | Resolvers validate signatures |
| KSK management | AWS KMS (customer managed key in **us-east-1**) |
| Supports | Public hosted zones only |
| Does NOT support | Private hosted zones |

> Exam: "Prevent DNS spoofing / cache poisoning" -> **DNSSEC**
> Exam: "Prove DNS response integrity" -> **DNSSEC**

---

## Route 53 Resolver DNS Firewall

### What It Does
- Filter/block DNS queries from VPCs
- Allow-list or block-list domains
- Protect against DNS exfiltration + malware C2

### Key Facts
- Works at **VPC level**
- Uses **domain lists** (managed + custom)
- Actions: ALLOW, BLOCK, ALERT
- AWS provides **managed domain lists** (malware, botnet C2)

> Exam: "Block DNS queries to malicious domains" -> **Resolver DNS Firewall**
> Exam: "Prevent DNS-based data exfiltration" -> **Resolver DNS Firewall**

---

## DNS Query Logging

### What It Logs
- All DNS queries from VPC resources
- Domain name, query type, response code, source IP

### Destinations
- CloudWatch Logs
- S3
- Kinesis Data Firehose

> Exam: "Visibility into DNS queries from VPC" -> **Route 53 Resolver query logging**

---

## DNSSEC vs DNS Firewall vs Query Logging

| Feature | DNSSEC | DNS Firewall | Query Logging |
|---------|--------|-------------|---------------|
| Purpose | Response integrity | Block bad domains | Visibility |
| Protects against | Spoofing/poisoning | Malware/exfiltration | Nothing (monitoring) |
| Scope | Public zones | VPC DNS queries | VPC DNS queries |
| Action | Validates signatures | Block/Allow/Alert | Logs only |

---

## Route 53 DDoS Resilience

- Route 53 is inherently DDoS-resilient (global anycast)
- Shield Advanced can protect Route 53 hosted zones
- Health checks enable health-based DDoS detection (Shield Advanced)

---

## Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Prevent DNS cache poisoning | **DNSSEC** |
| Block DNS queries to malware domains | **Resolver DNS Firewall** |
| Detect DNS exfiltration | **Resolver DNS Firewall** (block) + **Query Logging** (detect) |
| Audit all DNS queries from VPC | **DNS Query Logging** |
| Centralized DNS filtering across org | **Firewall Manager + Resolver DNS Firewall** |
| Protect public hosted zone integrity | **DNSSEC** |
| DNS-level DDoS protection | **Shield Advanced** on Route 53 |

---

## Traps

| Trap | Truth |
|------|-------|
| "DNSSEC encrypts DNS traffic" | No - Signs only (integrity, not confidentiality) |
| "DNSSEC works on private hosted zones" | No - Public zones only |
| "DNS Firewall blocks IP-based attacks" | No - Domain-based filtering only |
| "Query logging blocks queries" | No - Logging only, no enforcement |
| "DNSSEC KSK can be in any region" | No - Must be **us-east-1** |

---

## Decision Framework

| Need | Answer |
|------|--------|
| DNS integrity (anti-spoofing) | DNSSEC |
| Block malicious domains | Resolver DNS Firewall |
| Monitor DNS activity | Query Logging |
| Org-wide DNS filtering | Firewall Manager + Resolver Firewall |
| DDoS on DNS | Shield Advanced |

---

## Golden Sentence

> DNSSEC provides DNS response integrity (anti-spoofing); Resolver DNS Firewall blocks queries to malicious domains (anti-exfiltration); Query Logging gives visibility - together they secure the DNS layer.
