# Team Responsibilities — SecureShop Capstone

## Team Structure

| Member | Role | Focus Area |
|--------|------|-----------|
| Member 1 | Infrastructure Lead | VPC, networking, CI/CD security |
| Member 2 | Application Security Lead | Auth, input validation, secrets |
| Member 3 | Data Protection Lead | Encryption, S3, compliance |
| Member 4 | Security Operations Lead | Monitoring, testing, IR |

---

## Member 1 — Infrastructure & Networking

**Owns:** Secure foundation that all other work depends on.

### Terraform / Infrastructure
- [ ] Author VPC Terraform module (public/private subnets, IGW, NAT Gateway)
- [ ] Configure security groups with least-privilege rules for ALB, ECS, RDS, ElastiCache
- [ ] Configure Network ACLs as secondary defense layer
- [ ] Set `publicly_accessible = false` on RDS and ElastiCache
- [ ] Enable IMDSv2 on all ECS task definitions

### CI/CD Security
- [ ] Configure GitHub OIDC provider for AWS authentication (eliminate long-lived access keys)
- [ ] Set up branch protection rules on `main` (require 2 PR approvals, pass CI checks)
- [ ] Configure Terraform state backend: S3 (versioning + MFA delete) + DynamoDB locking
- [ ] Add `terraform fmt`, `terraform validate`, and `tfsec` checks to CI pipeline

### Network Monitoring
- [ ] Enable VPC Flow Logs on all subnets; ship to CloudWatch Logs
- [ ] Configure CloudWatch log group for Flow Logs (90-day retention)

**Key Deliverables:**
- Terraform modules for VPC, security groups, and ECS task definitions
- GitHub Actions workflow with OIDC auth and security gates
- Evidence screenshots: VPC diagram, security group rules, Flow Logs enabled

---

## Member 2 — Application Security

**Owns:** Protecting the application layer and user identity.

### Authentication
- [ ] Configure Cognito user pool (email/password + email verification)
- [ ] Enable MFA (TOTP) enforcement for all users in Cognito
- [ ] Configure JWT access tokens (15-min expiry) and rotating refresh tokens
- [ ] Set HttpOnly, Secure, SameSite=Strict on authentication cookies
- [ ] Create separate Cognito admin user pool with stricter MFA

### Authorization & Input Validation
- [ ] Implement RBAC middleware for Express (validate JWT claims on every protected route)
- [ ] Write Joi/Zod validation schemas for all API request bodies and query parameters
- [ ] Audit all SQL queries — enforce 100% parameterized queries
- [ ] Add URL validation middleware for any server-side HTTP requests (SSRF prevention)
- [ ] Enforce server-side price calculation in order service

### Application Hardening
- [ ] Add helmet.js middleware (HSTS, X-Frame-Options, X-Content-Type-Options)
- [ ] Implement global error handler (sanitized responses to clients)
- [ ] Update Dockerfiles: non-root user (`USER node`), read-only root filesystem
- [ ] Migrate all secrets from environment variables to Secrets Manager SDK calls

**Key Deliverables:**
- Cognito user pool configuration and MFA enforcement
- Joi validation schemas for all endpoints
- Secure Dockerfile with non-root user
- Evidence: Cognito config screenshot, code review of auth flow

---

## Member 3 — Data Protection & Compliance

**Owns:** Ensuring data is protected at rest, in transit, and throughout its lifecycle.

### Encryption & Storage
- [ ] Enable S3 Block Public Access at the AWS account level
- [ ] Audit all S3 bucket policies; remove wildcard GetObject permissions
- [ ] Enable S3 default encryption (SSE-KMS) on all buckets
- [ ] Create KMS Customer Managed Key (CMK) for RDS, S3, and CloudWatch Logs
- [ ] Enable RDS encryption at rest using KMS CMK
- [ ] Enable ElastiCache encryption at rest and in transit

### Secrets Management
- [ ] Migrate all secrets (DB credentials, Stripe API key, SES credentials) to Secrets Manager
- [ ] Verify no secrets committed to git (run truffleHog on git history)
- [ ] Configure Secrets Manager rotation for RDS credentials (30-day schedule)

### Compliance & Evidence
- [ ] Enable Security Hub with CIS AWS Foundations Benchmark
- [ ] Evaluate AWS Config rules: s3-bucket-public-read-prohibited, rds-instance-public-access-check, iam-root-access-key-check
- [ ] Build compliance matrix mapping controls to CIS Benchmark requirements
- [ ] Collect evidence screenshots for all data protection controls

**Key Deliverables:**
- S3 and RDS encryption configuration in Terraform
- Secrets Manager migration (no plaintext secrets anywhere)
- Compliance matrix document
- Security Hub CIS Benchmark score screenshot

---

## Member 4 — Monitoring, Testing & Incident Response

**Owns:** Detecting threats and validating that all other controls work correctly.

### Monitoring Setup
- [ ] Enable CloudTrail in all regions with log file integrity validation
- [ ] Enable GuardDuty; configure SNS alert to team email for High/Critical findings
- [ ] Create CloudWatch Alarm: unauthorized API calls (>5 AccessDenied errors in 5 min)
- [ ] Create CloudWatch Alarm: AWS root account usage (any activity)
- [ ] Configure CloudWatch log group for audit logs (1-year retention, KMS encrypted)

### Security Testing
- [ ] Run Prowler CIS Benchmark scan; document all findings in findings log
- [ ] Add Trivy image scan to GitHub Actions CI; configure to block on critical CVEs
- [ ] Run OWASP ZAP active scan against staging; triage all Medium+ findings
- [ ] Run IAM Access Analyzer; review and resolve all external access findings
- [ ] Perform manual penetration testing of auth flow and order flow

### Incident Response
- [ ] Write incident response runbook (account compromise, data breach, DDoS)
- [ ] Document all accepted risks with justification and owner signature
- [ ] Prepare final security evidence package for capstone demo presentation

**Key Deliverables:**
- Prowler HTML report with remediation notes
- OWASP ZAP scan report
- Trivy CI pipeline integration
- Incident response runbook
- Final demo evidence package

---

## Solo Plan (if working alone)

If completing this project individually, use the following prioritized weekly schedule:

| Week | Focus | Tasks |
|------|-------|-------|
| Week 7 | Foundation | VPC, security groups, Cognito, Secrets Manager migration |
| Week 8 | App Security | Input validation, parameterized queries, Dockerfiles, WAF |
| Week 8 | Data Protection | S3 Block Public Access, RDS encryption, KMS CMK |
| Week 9 Day 1-2 | Monitoring | CloudTrail, GuardDuty, CloudWatch Alarms, Security Hub |
| Week 9 Day 3-4 | Testing | Prowler, Trivy, OWASP ZAP, IAM Access Analyzer |
| Week 9 Day 5 | Remediation | Fix Critical/High findings, document accepted risks |
| Week 10 | Presentation | Evidence package, compliance matrix, runbook, demo prep |
