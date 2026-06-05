# 🤖 Amazon Bedrock — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> Bedrock = fully managed generative AI service to access foundation models (FMs) via API — no infrastructure to manage.

---

## 🎯 #1 Concept: Security & Access Control

```
IAM Policies → control who can invoke models
Resource-based policies → cross-account access to custom models
```

> Exam clue: "secure access to foundation models / least privilege for AI" → IAM + Bedrock resource policies

---

## 🏗️ Key Components

| Component | Purpose |
|-----------|---------|
| Foundation Models (FMs) | Pre-trained models (Claude, Titan, Llama, etc.) |
| Custom Models | Fine-tuned on your data |
| Knowledge Bases | RAG (Retrieval Augmented Generation) with your data sources |
| Agents | Orchestrate multi-step tasks using FMs |
| Guardrails | Content filtering & safety controls |

---

## 🔐 Data Protection & Privacy

| Fact | Detail |
|------|--------|
| Data isolation | Your data is NOT used to train base models |
| Encryption at rest | ✅ AWS managed or **Customer managed KMS keys** |
| Encryption in transit | ✅ TLS 1.2+ |
| VPC connectivity | ✅ VPC Endpoints (PrivateLink) — no internet traversal |
| Model customization data | Stored in your account, encrypted with your KMS key |
| CloudTrail logging | ✅ All API calls logged |

> Exam trap: Bedrock does NOT share your data across customers or use it to improve base models.

---

## 🚨 Guardrails (Security Focus)

- **Content filters** — block harmful/toxic input and output
- **Denied topics** — prevent model from responding to specific subjects
- **Word filters** — block specific words/phrases
- **Sensitive information filters** — detect & redact PII (SSN, credit cards, etc.)
- **Contextual grounding** — reduce hallucinations

> Exam clue: "prevent AI from leaking PII / sensitive data" → Bedrock Guardrails with sensitive info filters

---

## 🌐 Networking & Isolation

```
Private access:  VPC → VPC Endpoint (PrivateLink) → Bedrock
```

- No public internet required
- Use **VPC Endpoint Policies** to restrict which models/actions are accessible

> Exam clue: "invoke Bedrock without traversing internet" → VPC Endpoint (Interface type)

---

## 📋 Logging & Monitoring

| Service | What it captures |
|---------|-----------------|
| CloudTrail | API calls (InvokeModel, CreateModelCustomizationJob, etc.) |
| CloudWatch | Invocation metrics, latency, errors |
| Model Invocation Logging | Full input/output prompts (to S3 or CloudWatch Logs) |

> ⚠️ Model invocation logging must be explicitly enabled — disabled by default for privacy.

---

## 🎫 IAM & Cross-Account

- **Service role** needed for model customization jobs (access training data in S3)
- **Resource-based policies** for sharing custom models cross-account
- Fine-grained actions: `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`, `bedrock:CreateGuardrail`

---

## 🛡️ Compliance & Governance

| Fact | Detail |
|------|--------|
| SOC, ISO, HIPAA eligible | ✅ |
| Data residency | Model invocations processed in the region you choose |
| No data leaves region | Unless you explicitly configure cross-region inference |

---

## 🧠 Exam Quick Triggers

| Scenario | Answer |
|----------|--------|
| "Generative AI without managing infra" | Bedrock |
| "Prevent AI from exposing PII" | Bedrock Guardrails |
| "Private access to AI models" | VPC Endpoint (PrivateLink) |
| "Log all prompts and responses" | Model Invocation Logging (S3/CW Logs) |
| "Encrypt fine-tuning data with own key" | Customer Managed KMS key |
| "Cross-account model sharing" | Resource-based policy on custom model |
