# Security Backlog — SecureShop

> **Total items: 32 tasks across 6 epics**
> Priority levels: Critical > High > Medium > Low

---

## Epic 1: Authentication & Authorization

**Goal:** Ensure only legitimate users access appropriate resources, with strong identity verification.

- [ ] **[Critical]** Implement Cognito user pool with email/password sign-up and email verification
- [ ] **[Critical]** Enforce MFA (TOTP) for all user accounts via Cognito advanced security
- [ ] **[Critical]** Configure JWT access tokens (15-min expiry) and rotating refresh tokens (7-day expiry)
- [ ] **[Critical]** Set HttpOnly, Secure, and SameSite=Strict flags on all authentication cookies
- [ ] **[Critical]** Implement RBAC middleware — validate user role on every protected API route
- [ ] **[High]** Create separate Cognito user pool for admin accounts with hardware MFA requirement
- [ ] **[High]** Configure Cognito adaptive authentication (account lockout after 5 failed attempts)
- [ ] **[High]** Implement WAF rate-based rule on /auth/login (10 requests/minute per IP)
- [ ] **[Medium]** Add CAPTCHA challenge on login after 3 consecutive failures
- [ ] **[Medium]** Implement session invalidation on password change, email change, and explicit logout

---

## Epic 2: Data Protection

**Goal:** Protect data confidentiality and integrity at rest and in transit.

- [ ] **[Critical]** Enable S3 Block Public Access at the AWS account level (blocks all current and future public ACLs)
- [ ] **[Critical]** Audit all S3 bucket policies — deny s3:GetObject from wildcard principal
- [ ] **[Critical]** Enable default encryption (AES-256 or KMS) on all S3 buckets
- [ ] **[Critical]** Enable RDS encryption at rest using KMS Customer Managed Key (CMK)
- [ ] **[Critical]** Store all secrets (DB password, Stripe key, SES credentials) in Secrets Manager — remove all hardcoded values
- [ ] **[High]** Configure ALB listener to redirect HTTP (port 80) to HTTPS (port 443); reject non-TLS traffic
- [ ] **[High]** Enforce TLS 1.2+ minimum on ALB (disable TLS 1.0 and 1.1 via security policy)
- [ ] **[High]** Implement pre-signed S3 URLs (15-minute expiry) for all receipt and document downloads
- [ ] **[Medium]** Enable ElastiCache (Redis) encryption at rest and in transit (TLS)
- [ ] **[Medium]** Enable RDS automated backups (7-day retention) with encrypted snapshots

---

## Epic 3: Network Security

**Goal:** Enforce network segmentation and minimize attack surface.

- [ ] **[Critical]** Deploy VPC with public subnets (ALB only) and private subnets (ECS, RDS, ElastiCache)
- [ ] **[Critical]** Verify RDS publicly_accessible = false in Terraform; no inbound internet route to DB subnet
- [ ] **[High]** Configure security groups with least privilege — ECS SG allows inbound from ALB SG only; RDS SG allows inbound from ECS SG only
- [ ] **[High]** Enable VPC Flow Logs on all subnets; ship logs to CloudWatch Logs with 90-day retention
- [ ] **[High]** Enforce IMDSv2 on all ECS task definitions (disable IMDSv1 hop limit)
- [ ] **[Medium]** Configure Network ACLs as secondary defense layer (deny known malicious CIDR ranges)
- [ ] **[Medium]** Restrict ECS task egress — only allow outbound to RDS, ElastiCache, SQS, Secrets Manager, and ECR endpoints

---

## Epic 4: Monitoring & Incident Response

**Goal:** Detect threats in real time and ensure a tested incident response process.

- [ ] **[Critical]** Enable CloudTrail in all AWS regions with log file integrity validation enabled
- [ ] **[High]** Enable GuardDuty in all regions; configure SNS alert for High/Critical findings to team email
- [ ] **[High]** Enable Security Hub with CIS AWS Foundations Benchmark and AWS Foundational Security Best Practices
- [ ] **[High]** Create CloudWatch Alarm for unauthorized API calls (ErrorCode = AccessDenied, >5 in 5 min)
- [ ] **[High]** Create CloudWatch Alarm for AWS root account usage (any root sign-in or API call)
- [ ] **[Medium]** Implement application-level audit log middleware (user ID, action, endpoint, IP, timestamp)
- [ ] **[Medium]** Configure CloudWatch log group for audit logs with 1-year retention and KMS encryption
- [ ] **[Medium]** Create incident response runbook covering: account compromise, data breach, DDoS, ransomware
- [ ] **[Medium]** Store Stripe webhook events in DynamoDB for payment dispute resolution audit trail
- [ ] **[Low]** Conduct tabletop exercise simulating an S3 data exposure incident

---

## Epic 5: Application Security

**Goal:** Harden the application layer against OWASP Top 10 and supply chain risks.

- [ ] **[Critical]** Implement input validation with Joi/Zod schemas on all API request bodies and query params
- [ ] **[Critical]** Audit all database queries — confirm 100% parameterized (no string concatenation in SQL)
- [ ] **[Critical]** Enforce server-side price calculation in order service; reject any client-submitted price
- [ ] **[High]** Configure AWS WAF on ALB with managed rule groups: AWSManagedRulesCommonRuleSet, AWSManagedRulesSQLiRuleSet, AWSManagedRulesKnownBadInputsRuleSet
- [ ] **[High]** Add helmet.js middleware to Express (sets X-Frame-Options, X-Content-Type-Options, HSTS, removes X-Powered-By)
- [ ] **[High]** Implement global error handler — return generic error message to client; log full stack trace to CloudWatch only
- [ ] **[High]** Update all Dockerfiles to run as non-root user (USER node) with read-only root filesystem
- [ ] **[High]** Add URL validation middleware for any server-side HTTP requests (allowlist only known external services)
- [ ] **[Medium]** Configure Dependabot for automated npm dependency PRs with security fix priority
- [ ] **[Medium]** Add npm audit --audit-level=high to CI pipeline; fail build on high/critical CVEs

---

## Epic 6: Security Testing & Compliance

**Goal:** Validate all controls through automated and manual testing before launch.

- [ ] **[Critical]** Run Prowler CIS Benchmark scan against AWS account; remediate all Critical findings
- [ ] **[High]** Add Trivy image scan to GitHub Actions CI pipeline; block deployment on critical CVEs in Docker images
- [ ] **[High]** Conduct OWASP ZAP active scan against staging environment; triage all High findings
- [ ] **[High]** Run truffleHog secret scanner against entire git history; rotate any discovered secrets immediately
- [ ] **[High]** Run IAM Access Analyzer — review all findings; eliminate unintended external access
- [ ] **[Medium]** Perform manual security review of authentication flow (registration, login, MFA, logout, session expiry)
- [ ] **[Medium]** Perform manual security review of order flow (price validation, payment tokenization, receipt access)
- [ ] **[Medium]** Document all accepted risks with business justification and owner sign-off
- [ ] **[Medium]** Run AWS Config rules: s3-bucket-public-read-prohibited, rds-instance-public-access-check, iam-root-access-key-check
- [ ] **[Low]** Prepare security controls evidence package for capstone demo (screenshots, scan reports, Terraform config)

---

## Backlog Summary

| Epic | Total Tasks | Critical | High | Medium | Low |
|------|------------|---------|------|--------|-----|
| 1: Auth & Authorization | 10 | 5 | 3 | 2 | 0 |
| 2: Data Protection | 10 | 5 | 3 | 2 | 0 |
| 3: Network Security | 7 | 2 | 3 | 2 | 0 |
| 4: Monitoring & IR | 10 | 1 | 4 | 4 | 1 |
| 5: Application Security | 10 | 3 | 5 | 2 | 0 |
| 6: Testing & Compliance | 10 | 1 | 5 | 3 | 1 |
| **Total** | **57** | **17** | **23** | **15** | **2** |
