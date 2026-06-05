# 🛡️ DDoS Resilience Architecture — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> DDoS resilience = absorb + distribute + filter using CloudFront + Shield + WAF + auto-scaling + Route 53

---

## 🏗️ Resilient Architecture (memorize)

```
Route 53 (DNS) → CloudFront (edge absorption) → WAF (L7 filtering) → ALB (auto-scaling targets)
       ↑                    ↑                          ↑                        ↑
  Shield Advanced     Shield Advanced          Rate-based rules         Auto Scaling Group
  (DNS protection)    (edge DDoS)              (HTTP flood)             (absorb load)
```

---

## 🎯 Services by Layer

| Layer | Attack Type | Defense |
|-------|-------------|---------|
| **Layer 3/4** | Volumetric (UDP flood, SYN flood) | **Shield Standard/Advanced** + CloudFront |
| **Layer 7** | HTTP flood, slowloris | **WAF rate-based rules** + CloudFront |
| **DNS** | DNS flood | **Route 53** (built-in DDoS resilience) + Shield Advanced |
| **Application** | Targeted abuse | **WAF custom rules** + auto-scaling |

---

## 🆚 Shield Standard vs Advanced (revisited for DDoS)

| | Standard | Advanced |
|--|---------|----------|
| Cost | Free | ~$3,000/month + data fees |
| Protection | Basic L3/4 | Enhanced L3/4/7 |
| **DRT** (DDoS Response Team) | ❌ | ✅ 24/7 access |
| **Cost protection** | ❌ | ✅ (credits for scaling costs) |
| **Health-based detection** | ❌ | ✅ (uses Route 53 health checks) |
| **Proactive engagement** | ❌ | ✅ (DRT contacts you) |
| WAF included | ❌ | ✅ (WAF fees waived) |

> Exam: "Need DRT support during attack" → **Shield Advanced**
> Exam: "Protection against scaling cost from DDoS" → **Shield Advanced cost protection**

---

## 🌐 Global Accelerator for DDoS

- Anycast IPs at AWS edge
- Absorbs volumetric attacks at edge before reaching origin
- Integrates with Shield Advanced

> Exam: "Non-HTTP workloads (TCP/UDP) need DDoS protection at edge" → **Global Accelerator + Shield Advanced**

---

## 📋 AWS DDoS Resilience Best Practices

| Practice | Why |
|----------|-----|
| Put CloudFront in front of everything | Edge absorption |
| Enable WAF with rate-based rules | L7 flood protection |
| Use auto-scaling | Absorb legitimate traffic spikes |
| Hide origin IPs | Prevent direct-to-origin attacks |
| Use Route 53 | Built-in DNS DDoS resilience |
| Enable Shield Advanced | DRT + cost protection + visibility |
| Health-based detection | Faster, accurate detection |

---

## 🔑 Health-Based Detection (Shield Advanced)

- Associate Route 53 health checks with Shield Advanced protected resources
- Enables **faster and more sensitive** detection
- DRT uses health check status for proactive engagement

> Exam: "Improve DDoS detection accuracy" → **Health-based detection with Route 53 health checks**

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Basic DDoS protection (free) | **Shield Standard** (automatic) |
| Enterprise DDoS with expert support | **Shield Advanced + DRT** |
| HTTP flood mitigation | WAF **rate-based rules** on CloudFront |
| Protect against scaling costs | Shield Advanced **cost protection** |
| TCP/UDP DDoS at edge | **Global Accelerator** + Shield Advanced |
| Reduce origin exposure | **CloudFront** + hidden origin |
| Faster DDoS detection | **Health-based detection** (Route 53 health checks) |
| Absorb traffic surge | **Auto Scaling** |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "Shield Advanced blocks L7 attacks alone" | ❌ Need WAF for L7 |
| "Shield Standard requires activation" | ❌ Automatic for all accounts |
| "WAF stops volumetric L3 attacks" | ❌ WAF = L7 only |
| "Auto-scaling prevents DDoS" | ❌ Absorbs load but doesn't filter |
| "Only CloudFront gets Shield Advanced" | ❌ Also: ALB, EIP, Global Accelerator, Route 53 |

---

## 💡 Golden Sentence

> DDoS resilience: Shield (L3/4) + WAF (L7) + CloudFront (edge absorption) + auto-scaling (capacity) + Route 53 (DNS resilience) — Shield Advanced adds DRT, cost protection, and proactive engagement.
