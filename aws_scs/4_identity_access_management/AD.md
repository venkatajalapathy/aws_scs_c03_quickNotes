# AWS Active Directory — SCS-C03 Key Points
---
# 1. AWS Directory Service Options
| Service | Use Case |
|---------|----------|
| AWS Managed Microsoft AD | Full AD in AWS, supports trusts, schema extensions, MFA |
| AD Connector | Proxy to on-prem AD, no data stored in AWS |
| Simple AD | Small/cheap, Samba-based, no trust support |
## Critical Distinctions
- **Managed AD**: Use when you need trusts, LDAPS, schema extensions, or AWS services requiring AD (FSx, RDS, WorkSpaces)
- **AD Connector**: Use when you only need to proxy auth to existing on-prem AD — no users stored in AWS
- **Simple AD**: Never use for enterprise/hybrid — no trust, no MFA, no LDAPS
---
# 2. Forest Trust Relationships
| Trust Type | Direction | Meaning |
|-----------|-----------|---------|
| One-way incoming | On-prem → AWS | AWS trusts on-prem (on-prem users access AWS resources) |
| One-way outgoing | AWS → On-prem | On-prem trusts AWS (AWS users access on-prem resources) |
| Two-way | Bidirectional | Mutual trust |
## Key Points
- Trust requires DNS resolution between domains
- Trust requires specific ports open in BOTH directions
- Forest trust ≠ external trust (forest trust is transitive)
- AWS Managed AD supports forest trust only (not external/shortcut trusts)
---
# 3. DNS — #1 Tested Concept
## Hybrid DNS Architecture
```
On-prem DNS ←→ Route 53 Resolver ←→ AWS Managed AD DNS
```
## Route 53 Resolver Endpoints
| Endpoint | Purpose |
|----------|---------|
| Inbound endpoint | On-prem resolves AWS-hosted domains (queries come IN to AWS) |
| Outbound endpoint | AWS resolves on-prem domains (queries go OUT from AWS) |
## Conditional Forwarders
- AWS Managed AD → forward on-prem domain queries to on-prem DNS
- On-prem DNS → forward AWS domain queries to Route 53 Resolver inbound endpoint
## Exam Clues
- "Trust fails but network/ports confirmed open" → **DNS**
- "Cannot locate domain controller" → **DNS / SRV records**
- "Authentication intermittent" → **DNS or time sync**
---
# 4. Port Forwarding & Security Groups (CRITICAL)
## Required Ports for AD Communication
| Port | Protocol | Purpose |
|------|----------|---------|
| 53 | TCP/UDP | DNS |
| 88 | TCP/UDP | Kerberos |
| 123 | UDP | NTP (time sync) |
| 135 | TCP | RPC Endpoint Mapper |
| 389 | TCP/UDP | LDAP |
| 445 | TCP | SMB/CIFS |
| 464 | TCP/UDP | Kerberos password change |
| 636 | TCP | LDAPS |
| 3268 | TCP | Global Catalog |
| 3269 | TCP | Global Catalog over SSL |
| 5985 | TCP | WinRM |
| 9389 | TCP | AD Web Services |
| 49152-65535 | TCP | RPC dynamic ports (ephemeral) |
## Security Group Rules
- Inbound rules on Managed AD VPC must allow ALL above ports from on-prem CIDR
- Outbound rules must allow responses
- **Exam trap**: Forgetting ephemeral/dynamic RPC ports (49152-65535) causes replication failures
## Network ACLs vs Security Groups
- NACLs are stateless → must allow return traffic explicitly
- Security Groups are stateful → return traffic auto-allowed
- **Exam trap**: NACL blocking return traffic on ephemeral ports
## VPN/Direct Connect Port Forwarding
- Site-to-Site VPN or Direct Connect must carry AD traffic
- Transit Gateway preferred for multi-VPC AD access
- VPC Peering does NOT support transitive routing
---
# 5. Kerberos Authentication
## Key Facts
- Clock skew > 5 minutes = Kerberos FAILS
- SPNs must be unique and correctly registered
- Cross-realm authentication requires trust + DNS
## Exam Clues
- "ticket expired" / "clock drift" / "NTP" → **time sync issue**
- "duplicate SPN" → **authentication failure**
---
# 6. LDAPS (Secure LDAP)
## Two Types
| Type | How |
|------|-----|
| Server-side LDAPS | Enable on Managed AD using enterprise CA or self-signed cert |
| Client-side LDAPS | AD Connector encrypts LDAP traffic to on-prem AD |
## Key Points
- Port 636 must be open
- Cannot use ACM public certs — must use private CA or self-signed
- **Exam**: "encrypt LDAP traffic" → LDAPS
---
# 7. IAM Identity Center (SSO) Integration
| Setup | How |
|-------|-----|
| Managed AD as identity source | Direct integration |
| On-prem AD via AD Connector | Proxy through connector |
| On-prem AD via Managed AD trust | Trust relationship |
## Key Points
- Identity Center supports MFA (built-in or RADIUS)
- Permission sets map to IAM roles
- Supports SAML 2.0 for external apps
- **Best practice**: Use Managed AD + trust for full feature set
---
# 8. MFA with RADIUS
```
User → AWS Managed AD → RADIUS Server (on-prem or EC2)
```
- Managed AD supports MFA via RADIUS only
- AD Connector also supports RADIUS MFA
- Port 1812 (UDP) for RADIUS authentication
- **Exam trap**: MFA with Managed AD always means RADIUS
---
# 9. Domain Join & SSM
| Method | Details |
|--------|---------|
| SSM document `aws:domainJoin` | Automated, recommended |
| Launch script/user data | Manual, less reliable |
| Seamless domain join | For WorkSpaces/AppStream |
## Common Failures
- DNS cannot resolve domain → fix DNS
- Security group blocking AD ports
- Instance profile missing SSM permissions
- Time out of sync → NTP
---
# 10. AWS Services Requiring AD
| Service | AD Requirement |
|---------|---------------|
| Amazon FSx for Windows | Must join to Managed AD or self-managed AD |
| Amazon WorkSpaces | Requires directory |
| Amazon RDS SQL Server | Windows authentication via Managed AD |
| Amazon EC2 Windows | Domain join for GPO/auth |
| Amazon AppStream 2.0 | Domain join for user auth |
| AWS Client VPN | AD authentication option |
---
# 11. Multi-Region & Shared Directories
- Managed AD supports multi-region replication for latency/DR
- Share Managed AD across accounts using **AWS RAM**
- **Exam**: "multiple accounts need same AD" → share via RAM
---
# 12. Schema Extensions
- Only Managed AD supports schema extensions
- **Irreversible** — cannot remove schema changes
- Upload LDIF file to extend schema
- Required for SharePoint, custom LDAP attributes
---
# 13. Security Logging & Monitoring
| Tool | What It Detects |
|------|----------------|
| CloudTrail | API calls to Directory Service |
| CloudWatch Logs | AD security event logs (logon, auth) |
| GuardDuty | Brute force, credential abuse |
- Enable log forwarding from Managed AD to CloudWatch Logs
- Monitor Event IDs: 4624 (logon), 4625 (failed logon), 4768 (Kerberos TGT)
---
# 14. Trust Troubleshooting Order
1. **DNS** — conditional forwarders, SRV records
2. **Time sync** — NTP, clock skew < 5 min
3. **Ports** — all AD ports open including ephemeral
4. **Network** — VPN/DX connectivity, routing
5. **Trust validation** — re-verify trust in console
6. **Kerberos/SPNs** — duplicate SPNs, realm config
---
# 15. Delegation & Least Privilege
- AWS reserves top-level OUs (cannot modify)
- You get a delegated OU for your objects
- AWS admin ≠ AD admin (separate permission models)
- SCPs control AWS API access, NOT AD permissions
---
# EXAM CHEAT SHEET
| Clue in Question | Answer |
|-----------------|--------|
| Trust failure, ports open | DNS |
| Authentication intermittent | Kerberos time sync |
| Need AWS-hosted AD with trusts | Managed Microsoft AD |
| Proxy to existing AD, no storage | AD Connector |
| Corporate SSO to AWS console | IAM Identity Center |
| Encrypt LDAP | LDAPS (port 636) |
| Hybrid DNS resolution | Route 53 Resolver (inbound + outbound endpoints) |
| Multi-account AD access | Share directory via AWS RAM |
| EC2 auto domain join | SSM `aws:domainJoin` document |
| MFA for AD users | RADIUS server |
| Replication failure | Check ephemeral ports (49152-65535) |
| Cannot locate DC | DNS SRV records |
| Need schema changes | Managed AD only |
| FSx Windows auth | Managed AD or self-managed AD join |
| Multi-region AD | Managed AD multi-region replication |
| NACL blocking AD | Allow ephemeral ports for return traffic |
