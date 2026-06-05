# Data Encryption At Rest — High-Yield SCS-C03 Notes

This section is heavily tested in:

* S3
* KMS
* RDS
* DynamoDB
* Aurora
* EBS
* Snapshot sharing
* Cross-account encryption

Core security goals:

# Confidentiality + Integrity

Using:

Amazon Simple Storage Service
AWS Key Management Service
Amazon Relational Database Service
Amazon DynamoDB
Amazon Elastic Block Store

---

# 1. BIG PICTURE MEMORY MAP

| Service    | Encryption Focus                 |
| ---------- | -------------------------------- |
| S3         | SSE-S3 / SSE-KMS / Bucket policy |
| RDS/Aurora | Encryption at creation           |
| DynamoDB   | Always encrypted                 |
| EBS        | Default account-level encryption |
| KMS        | Key permissions + sharing        |
| Snapshots  | Cross-account key access         |

---

# 2. S3 ENCRYPTION TYPES (VERY IMPORTANT)

Most tested topic.

---

# SSE-S3

## Server-Side Encryption with S3-managed keys

AWS manages:

* encryption
* keys
* rotation

Simplest option.

---

# Exam clue

Question says:

```text id="jlwm0g"
minimal management overhead
```

Think:

# SSE-S3

---

# SSE-KMS

Using:

AWS Key Management Service

AWS KMS manages keys.

You get:
✔ audit logging
✔ IAM control
✔ key policies
✔ rotation
✔ cross-account controls

Most enterprise-preferred.

---

# VERY IMPORTANT

SSE-KMS:
✔ supports CloudTrail logging

SSE-S3:
❌ does not provide detailed KMS audit events

Huge exam distinction.

---

# Exam clue

Question says:

```text id="jlwm9b"
audit access to encryption keys
centralized key control
```

Think:

# SSE-KMS

---

# SSE-C

## Customer-provided keys

Customer sends encryption key with every request.

AWS:
❌ does NOT store key

Rarely used.

Operationally painful.

---

# Exam clue

Question says:

```text id="w5rtnr"
AWS must never store encryption keys
```

Think:

# SSE-C

---

# EASY MEMORY TABLE

| Type    | Who Manages Key |
| ------- | --------------- |
| SSE-S3  | AWS S3          |
| SSE-KMS | AWS KMS         |
| SSE-C   | Customer        |

---

# 3. ENFORCING S3 ENCRYPTION (VERY HIGH-YIELD)

Questions often ask:

```text id="jlwm3x"
How to FORCE encryption?
```

Answer:

# Bucket Policy

---

# Common bucket policy conditions

---

# Require HTTPS

```json id="jlwm1y"
"aws:SecureTransport": "false"
```

DENY non-HTTPS traffic.

---

# Easy meaning

```text id="jlwm7w"
Only allow encrypted transport (TLS)
```

---

# Require server-side encryption

Using:

```text id="jlwm2h"
s3:x-amz-server-side-encryption
```

---

# Example requirement

```text id="jlwm6x"
Deny uploads unless SSE-KMS used
```

---

# HUGE EXAM PRINCIPLE

## Bucket policies enforce compliance

Not application logic.

---

# Common exam trap

Question asks:

```text id="jlwm0r"
prevent unencrypted uploads
```

Correct:
✔ bucket policy

NOT:

* IAM only
* app-side validation
* Lambda remediation

---

# 4. S3 OBJECT LOCK (VERY HIGH-YIELD)

WORM =

# Write Once Read Many

Prevents:

* deletion
* overwrite
* ransomware tampering

---

# Two modes

| Mode       | Can Admin Override?    |
| ---------- | ---------------------- |
| Governance | Yes (with permissions) |
| Compliance | No                     |

---

# Governance Mode

Admins with special permissions:
✔ can bypass retention

---

# Compliance Mode

❌ absolutely immutable

Even root cannot delete before retention expires.

Huge compliance topic.

---

# Exam clue

Question says:

```text id="jlwm3i"
SEC compliance
legal hold
immutable backups
ransomware protection
```

Think:

# S3 Object Lock

---

# VERY IMPORTANT

Object Lock requires:
✔ versioning enabled

Huge exam trap.

---

# 5. DATABASE ENCRYPTION (VERY IMPORTANT)

---

# RDS / Aurora Encryption

Using:

* KMS CMKs
* storage-level encryption

Encrypts:

* storage
* snapshots
* replicas
* logs

---

# HUGE EXAM RULE

## Encryption usually enabled at creation time

Cannot directly encrypt existing unencrypted RDS instance.

Need:

```text id="jlwm7q"
snapshot → copy encrypted → restore
```

Very commonly tested.

---

# Exam clue

Question says:

```text id="jlwm8b"
existing unencrypted database must become encrypted
```

Answer pattern:

```text id="6wljlwm"
snapshot → encrypted copy → restore
```

---

# 6. DynamoDB Encryption

Using:

Amazon DynamoDB

DynamoDB:
✔ always encrypted at rest

Options:

* AWS owned key
* AWS managed key
* customer managed KMS key

---

# Common exam trick

People think:

```text id="jlwm4j"
Must manually enable encryption
```

❌ Wrong.

DynamoDB encryption is automatic.

---

# 7. Snapshot Sharing (VERY HIGH-YIELD)

Most confusing encryption topic.

---

# Unencrypted snapshots

✔ can share directly cross-account

---

# Encrypted snapshots

Require:
✔ KMS key permissions
✔ CMK sharing

---

# HUGE EXAM RULE

AWS-managed KMS keys:
❌ cannot share cross-account

Customer managed keys:
✔ can share cross-account

Massive exam concept.

---

# Exam clue

Question says:

```text id="jlwm0i"
cross-account encrypted snapshot sharing
```

Need:
✔ customer managed CMK

---

# Common solution pattern

```text id="jlwm6n"
Create snapshot
    ↓
Copy using customer-managed CMK
    ↓
Share CMK permissions
    ↓
Share snapshot
```

---

# 8. Cross-Region Snapshot Copy

Commonly tested.

Encrypted snapshots copied across Regions:
✔ require KMS key in destination Region

Because:

# KMS keys are regional

Huge principle.

---

# Easy memory shortcut

```text id="jlwm9q"
Snapshots move
Keys do not
```

---

# 9. EBS ENCRYPTION (VERY HIGH-YIELD)

Using:

Amazon Elastic Block Store

---

# Default EBS Encryption

Account/region setting.

When enabled:
✔ all new EBS volumes encrypted automatically

Very common governance question.

---

# Exam clue

Question says:

```text id="jlwm3p"
ensure all future EBS volumes encrypted automatically
```

Answer:

# Enable EBS encryption by default

---

# VERY IMPORTANT

This setting is:
✔ regional

NOT global.

Huge trap.

---

# 10. EBS Snapshot Encryption Rules

| Source Volume | Snapshot             |
| ------------- | -------------------- |
| Encrypted     | Snapshot encrypted   |
| Unencrypted   | Snapshot unencrypted |

---

# Copy behavior

When copying snapshot:
✔ may encrypt during copy

Very commonly tested.

---

# 11. KMS HIGH-YIELD CONCEPTS

---

# AWS-managed key

Created automatically by AWS service.

Limited control.

---

# Customer managed key (CMK)

Most enterprise control.

Supports:
✔ rotation
✔ policies
✔ sharing
✔ audit

---

# Imported key material

You provide key material.

Important:
❌ automatic rotation unavailable

---

# 12. VERY COMMON EXAM TRAPS

---

# Trap 1

```text id="jlwm1d"
Need CloudTrail audit of key usage
```

Answer:
✔ SSE-KMS

NOT SSE-S3.

---

# Trap 2

```text id="wjtzfu"
Need immutable backup
```

Answer:
✔ S3 Object Lock Compliance mode

---

# Trap 3

```text id="jlwm7b"
Need cross-account encrypted snapshot sharing
```

Need:
✔ customer-managed CMK

---

# Trap 4

```text id="jlwm5a"
Need automatic future EBS encryption
```

Answer:
✔ Enable EBS encryption by default

---

# Trap 5

```text id="jlwm2n"
Need to encrypt existing RDS
```

Answer:
✔ snapshot-copy-restore process

---

# 13. HIGH-YIELD MEMORY TABLE

| Requirement                       | Correct Answer         |
| --------------------------------- | ---------------------- |
| Simplest S3 encryption            | SSE-S3                 |
| Audit key usage                   | SSE-KMS                |
| AWS must not store keys           | SSE-C                  |
| Prevent unencrypted uploads       | Bucket policy          |
| Immutable objects                 | Object Lock            |
| Absolute retention                | Compliance mode        |
| Cross-account encrypted snapshots | Customer CMK           |
| Encrypt all future EBS            | Default EBS encryption |
| Existing RDS encryption           | Snapshot-copy-restore  |

---

# 14. MOST IMPORTANT EXAM PRINCIPLES

## 1. KMS keys are regional

---

## 2. AWS-managed keys cannot usually be shared cross-account

---

## 3. Customer-managed keys provide enterprise governance

---

## 4. S3 bucket policy is how you ENFORCE encryption

---

## 5. Object Lock Compliance mode is truly immutable

---

# FINAL MEMORY SHORTCUT

```text id="jlwm0u"
SSE-S3 = simple
SSE-KMS = control + audit
Object Lock = immutable
CMK = cross-account flexibility
EBS default encryption = future governance
```
