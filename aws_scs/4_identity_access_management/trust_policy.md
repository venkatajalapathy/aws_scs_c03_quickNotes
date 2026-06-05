# 🤝 IAM Trust Policy — SCS-C03 Cheat Sheet

## ⚡ The ONE Rule

| Policy | Controls |
|--------|----------|
| **Trust Policy** | **WHO** can assume the role |
| **Permissions Policy** | **WHAT** the role can do |

```
Principal → (Trust Policy) → Assume Role → (Permissions Policy) → AWS Resources
```

---

## 🏷️ Principal Types

| Type | Example | STS Action |
|------|---------|-----------|
| **Service** | `ec2.amazonaws.com`, `lambda.amazonaws.com` | AssumeRole |
| **AWS Account** | `arn:aws:iam::222222222222:root` | AssumeRole |
| **IAM Role/User** | specific ARN | AssumeRole |
| **Federated (SAML)** | SAML provider ARN | **AssumeRoleWithSAML** |
| **Federated (OIDC)** | OIDC provider ARN | **AssumeRoleWithWebIdentity** |
| `*` | Everyone | ⚠️ Dangerous |

---

## 🔧 Common Service Principals (memorize)

| Service | Principal |
|---------|-----------|
| EC2 | `ec2.amazonaws.com` |
| Lambda | `lambda.amazonaws.com` |
| ECS Tasks | `ecs-tasks.amazonaws.com` |
| Config | `config.amazonaws.com` |
| CloudFormation | `cloudformation.amazonaws.com` |
| EventBridge | `events.amazonaws.com` |

> ⚠️ **Trap**: Config monitors S3, but principal is `config.amazonaws.com` NOT `s3.amazonaws.com`
> Rule: Principal = **who acts**, not what's monitored.

---

## 🌐 Cross-Account Trust

Account A role trusts Account B:
```json
{ "Principal": { "AWS": "arn:aws:iam::222222222222:root" } }
```

Requires **both**: trust policy in A + AssumeRole permission in B.

---

## 🛡️ Key Condition Keys

| Condition | Purpose |
|-----------|---------|
| `sts:ExternalId` | Prevent **confused deputy** (3rd-party access) |
| `aws:MultiFactorAuthPresent` | Require MFA |
| `aws:SourceIp` | Restrict source IP |
| `aws:PrincipalOrgID` | Restrict to AWS Organization |

### Confused Deputy Prevention
```json
"Condition": { "StringEquals": { "sts:ExternalId": "my-company-123" } }
```
> Exam: 3rd-party vendor access → **ExternalId required**

---

## 🔄 Federation Mapping

| Type | Action | Principal Key |
|------|--------|--------------|
| SAML (enterprise) | `AssumeRoleWithSAML` | `"Federated": "saml-provider-arn"` |
| OIDC (GitHub, EKS IRSA, Cognito) | `AssumeRoleWithWebIdentity` | `"Federated": "oidc-provider-arn"` |

---

## 📝 Exam Scenarios

| Scenario | Principal |
|----------|-----------|
| Lambda execution role | `lambda.amazonaws.com` |
| EC2 instance role | `ec2.amazonaws.com` |
| Config monitoring S3 | `config.amazonaws.com` (NOT s3) |
| GitHub Actions federation | OIDC provider + AssumeRoleWithWebIdentity |
| Cross-account auditor | AWS account ARN + trust policy + IAM perms |
| 3rd-party vendor access | ExternalId condition |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| Confusing trust vs permissions policy | Trust = WHO, Permissions = WHAT |
| AssumeRole = automatic permissions | ❌ Role still needs permissions policy |
| `Principal: "*"` is safe | ❌ Very insecure |
| Forgetting ExternalId for vendors | Common mistake |
| Wrong service principal | Principal = who ACTS, not what's monitored |

---

## 🧠 For Every IAM Role Question Ask:

1. **Who is acting?** → Trust policy principal
2. **What should they do?** → Permissions policy

---

## 💡 Golden Sentence

> Trust policy controls WHO can assume a role (principal + conditions); permissions policy controls WHAT the role can do. Cross-account and federation both require correct trust policy configuration.
