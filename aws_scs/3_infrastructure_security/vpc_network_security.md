# 🌐 VPC Security & Network Controls — SCS-C03 Cheat Sheet

## ⚡ One-Line Summary

> VPC security = layered network controls (SGs + NACLs + endpoints + firewall) to isolate and protect resources

---

## 🆚 Security Groups vs NACLs (most tested)

| | Security Group | NACL |
|--|---------------|------|
| Level | Instance (ENI) | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow both directions) |
| Rules | Allow only | Allow AND Deny |
| Default | Deny all inbound, allow all outbound | Allow all (default NACL) |
| Evaluation | All rules evaluated together | Rules processed in **number order** (first match wins) |

> Exam: "Block specific IP?" → **NACL deny rule** (SGs can't deny)
> Exam: "Stateful firewall at instance level?" → **Security Group**

---

## 🔒 VPC Endpoints (very high frequency)

| Type | Protocol | Use Case |
|------|----------|----------|
| **Gateway Endpoint** | S3, DynamoDB only | Free, route table entry |
| **Interface Endpoint** | All other services (KMS, STS, SSM, etc.) | ENI + PrivateLink, costs money |

### Key Security Points
- Traffic stays on AWS network (never traverses internet)
- **Endpoint policies** restrict which actions/resources are accessible
- Bucket policies can restrict to `aws:sourceVpce` condition

> Exam: "Access S3 without internet" → **Gateway Endpoint**
> Exam: "Access KMS/SSM privately" → **Interface Endpoint (PrivateLink)**

---

## 🧱 AWS Network Firewall

| Feature | Detail |
|---------|--------|
| Layer | 3-7 (stateful + stateless) |
| Deployment | Per VPC, in firewall subnet |
| Rules | Domain filtering, IPS/IDS, protocol inspection |
| Managed rules | AWS + partner threat intelligence |
| Logging | CloudWatch, S3, Kinesis Firehose |

> Exam: "Deep packet inspection inside VPC" → **Network Firewall**
> Exam: "Block traffic to specific domains from VPC" → **Network Firewall domain list rules**

---

## 📊 VPC Flow Logs

| Aspect | Detail |
|--------|--------|
| Captures | IP traffic metadata (src/dst IP, port, protocol, action) |
| Does NOT capture | Packet payload/content |
| Destinations | CloudWatch Logs, S3, Kinesis Firehose |
| Levels | VPC, Subnet, or ENI |

> Exam: "Investigate rejected connections" → **VPC Flow Logs**
> Exam: "Content inspection" → ❌ Not Flow Logs (use Network Firewall or traffic mirroring)

---

## 🔗 AWS PrivateLink

- Expose your service to other VPCs/accounts **without VPC peering or internet**
- Consumer creates Interface Endpoint → connects to provider's NLB
- Traffic never leaves AWS backbone

> Exam: "Share service across accounts securely without peering" → **PrivateLink**

---

## 🏗️ Network Architecture Patterns

### Private S3 Access (no internet)
```
EC2 (private subnet) → Gateway Endpoint → S3
                        + Endpoint policy restricting bucket
                        + Bucket policy with aws:sourceVpce condition
```

### Centralized Egress Inspection
```
Spoke VPCs → Transit Gateway → Inspection VPC (Network Firewall) → NAT Gateway → Internet
```

### Bastion-less Access
```
SSM Session Manager (via Interface Endpoint) → EC2
```
> No bastion host, no SSH, no open ports needed

---

## 📝 Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Block specific IP from reaching subnet | **NACL deny rule** |
| Allow return traffic automatically | **Security Group** (stateful) |
| S3 access without internet | **Gateway Endpoint** |
| KMS/STS/SSM without internet | **Interface Endpoint** |
| Deep packet inspection in VPC | **Network Firewall** |
| Investigate network traffic patterns | **VPC Flow Logs** |
| Share service across accounts privately | **PrivateLink** |
| SSH to EC2 without bastion | **SSM Session Manager** |
| Restrict endpoint to specific S3 bucket | **Endpoint policy** |

---

## ⚠️ Traps

| Trap | Truth |
|------|-------|
| "SGs can deny traffic" | ❌ Allow only; use NACL for deny |
| "NACLs are stateful" | ❌ Stateless — must allow return traffic |
| "Flow Logs capture packet content" | ❌ Metadata only |
| "Gateway Endpoint works for KMS" | ❌ Only S3 + DynamoDB |
| "VPC peering needed for PrivateLink" | ❌ PrivateLink avoids peering |
| "Network Firewall = WAF" | ❌ WAF = Layer 7 HTTP; NF = VPC-level L3-7 |

---

## 🧠 Decision Framework

| Need | Answer |
|------|--------|
| Deny specific IP? | NACL |
| Instance-level allow rules? | Security Group |
| Private AWS service access? | VPC Endpoint |
| Domain/IPS filtering in VPC? | Network Firewall |
| Traffic metadata analysis? | Flow Logs |
| Cross-account service sharing? | PrivateLink |

---

## 💡 Golden Sentence

> VPC security is layered: Security Groups (stateful, instance-level allow), NACLs (stateless, subnet-level deny), VPC Endpoints (private AWS access), and Network Firewall (deep inspection) — each solves a different problem.
