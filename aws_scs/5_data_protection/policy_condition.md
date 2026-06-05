

# A. Identity-based conditions (WHO)

## 1. aws:PrincipalArn

Who is calling?

```text id="c2"
Restrict to specific IAM role/user
```

---

## 2. aws:PrincipalOrgID

Restrict to AWS Organization

```text id="c3"
Only accounts in my org
```

Very high-yield.

---

## 3. aws:userid

Specific user session identity

---

# B. Source-based conditions (WHERE request comes from)

---

## 4. aws:SourceIp

IP address restriction

```text id="c4"
Only corporate IP ranges allowed
```

---

## 5. aws:SourceVpc

Request must come from specific VPC

Used in:

* VPC endpoint policies

---

## 6. aws:SourceVpce

Must come via specific VPC endpoint

Very important for data perimeter.

---

## 7. aws:SourceVpcAccount

Account owning VPC

---

# C. Resource-based conditions (WHAT is accessed)

---

## 8. aws:ResourceAccount

Very important for S3 / endpoints

```text id="c5"
Only allow resources owned by account X
```

Used for:

* data perimeter
* S3 endpoint policies

---

## 9. aws:ResourceOrgID

Restrict resource ownership to AWS Organization

---

## 10. aws:ResourceTag/key

Tag-based resource control

```text id="c6"
Allow only tagged resources
```

---

# D. Encryption / TLS conditions (HOW request happens)

---

## 11. aws:SecureTransport

Enforces HTTPS

```text id="c7"
Deny if HTTP used
```

VERY common S3 policy condition.

---

## 12. s3:x-amz-server-side-encryption

Enforce SSE type

Used in S3 upload protection.

---

## 13. kms:EncryptionContext

Used in KMS fine-grained control

---

## 14. kms:RotationPeriodInDays

Controls key rotation settings (advanced exam topic)

---

# E. Service-specific important conditions

---

## 15. s3:prefix

Folder-level access control in S3

---

## 16. s3:delimiter

Used in listing restrictions

---

## 17. ec2:Vpc

Restrict EC2 API calls by VPC

---

## 18. ec2:Region

Restrict region usage

---

# F. Session / authentication conditions

---

## 19. aws:MultiFactorAuthPresent

Require MFA

```text id="c8"
Extra security for sensitive actions
```

---

## 20. aws:TokenIssueTime

Session-based restrictions

---

# G. Principal matching conditions (cross-account security)

---

## 21. aws:PrincipalOrgPaths

Advanced org-based control

---

## 22. aws:PrincipalTag/key

ABAC (Attribute-Based Access Control)

Very important modern AWS design.

---

# 3. MOST IMPORTANT CONDITIONS FOR SCS-C03

If you remember only these, you are safe:

---

## TOP TIER (must know)

| Condition           | Use case                  |
| ------------------- | ------------------------- |
| aws:SourceIp        | IP restriction            |
| aws:SecureTransport | Force HTTPS               |
| aws:SourceVpce      | VPC endpoint control      |
| aws:ResourceAccount | Data perimeter            |
| aws:PrincipalOrgID  | AWS Organizations control |
| aws:PrincipalTag    | ABAC access control       |

---

# 4. DATA PERIMETER SPECIAL SET (VERY HIGH-YIELD)

These are heavily tested together:

## 1. aws:SourceVpce

→ must come via approved VPC endpoint

## 2. aws:ResourceAccount

→ must belong to org account

## 3. aws:PrincipalOrgID

→ must be internal AWS org

---

# 5. EASY EXAM PATTERN RECOGNITION

---

## Pattern: “Only from corporate network”

→ aws:SourceIp

---

## Pattern: “Only from VPC”

→ aws:SourceVpce

---

## Pattern: “Only organization resources”

→ aws:ResourceAccount

---

## Pattern: “Only HTTPS”

→ aws:SecureTransport = true

---

## Pattern: “Only company accounts”

→ aws:PrincipalOrgID

---

## Pattern: “Tag-based access control”

→ aws:PrincipalTag / aws:ResourceTag

---

# 6. SIMPLE MEMORY MODEL

```text id="c9"
Source = where request comes from
Principal = who is calling
Resource = what is accessed
SecureTransport = how request travels
OrgID = organizational boundary
Vpce = private network boundary
```

---

# 7. FINAL CHEAT SHEET

```text id="c10"
aws:SourceIp → network restriction
aws:SourceVpce → VPC endpoint restriction
aws:SecureTransport → HTTPS enforcement
aws:ResourceAccount → org bucket restriction
aws:PrincipalOrgID → org identity boundary
aws:PrincipalTag → ABAC model
aws:PrincipalArn → specific IAM identity
```

---

If you want, I can next give:

* “policy condition decision tree (how to pick correct key in exam)”
* or “top 25 AWS policy traps SCS-C03 repeatedly uses”
