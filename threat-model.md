# Capstone Threat Model (STRIDE) — SecureShop

## Assets

| Asset | Classification | Owner |
|-------|---------------|-------|
| User credentials (email, hashed password) | Confidential | Auth service |
| Customer PII (name, address, phone) | Confidential | User service |
| Payment tokens (Stripe) | Restricted | Order service |
| Order history and receipts | Confidential | Order service |
| Product data and inventory | Internal | Admin service |
| Application secrets (DB password, API keys) | Restricted | Secrets Manager |
| Session tokens / JWTs | Confidential | Auth service |
| Infrastructure config (Terraform state) | Restricted | DevOps |
| CloudTrail and audit logs | Internal | Security team |

---

## Trust Boundaries

1. **Internet → CloudFront/ALB** — untrusted users interact with public endpoints
2. **ALB → ECS Fargate** — internal VPC traffic; containers must still validate input
3. **ECS → RDS/ElastiCache** — service-to-database; credentials from Secrets Manager
4. **ECS → AWS APIs** — via IAM task roles; must be scoped to least privilege
5. **CI/CD → AWS** — GitHub Actions deploying infrastructure; high-risk boundary

---

## Threats & Mitigations (STRIDE)

---

### S — Spoofing

**Threat 1: Attacker steals or forges session cookies**
- **Impact:** Account takeover, access to PII and orders
- **Mitigation:**
  - HttpOnly + Secure + SameSite=Strict cookie flags
  - Short-lived JWTs (15-minute expiry) with refresh token rotation
  - Cognito MFA required for all user accounts
  - Session invalidation on password change or logout
- **Priority:** Critical
- **Backlog Items:**
  - Implement Cognito user pool with MFA enforcement
  - Configure JWT expiry and refresh token rotation
  - Set HttpOnly/Secure/SameSite cookie attributes

**Threat 2: Attacker impersonates admin via privilege escalation**
- **Impact:** Full platform compromise, data exfiltration
- **Mitigation:**
  - Separate admin Cognito user pool with stricter MFA
  - RBAC enforced at API middleware layer
- **Priority:** Critical
- **Backlog Items:**
  - Implement RBAC middleware for all admin routes
  - Create separate admin identity pool in Cognito

**Threat 3: Credential stuffing attack on login endpoint**
- **Impact:** Mass account takeover
- **Mitigation:**
  - WAF rate limiting on /auth/login (10 requests/minute per IP)
  - Cognito account lockout after 5 failed attempts
  - CAPTCHA on login after 3 failures
- **Priority:** High
- **Backlog Items:**
  - Configure WAF rate-based rules on auth endpoints
  - Enable Cognito advanced security (adaptive authentication)

---

### T — Tampering

**Threat 4: SQL injection modifies or exfiltrates database data**
- **Impact:** Data breach, data corruption, unauthorized access
- **Mitigation:**
  - Parameterized queries with $1 placeholders throughout
  - Input validation with Joi/Zod schemas on all endpoints
  - WAF SQL injection managed rule group enabled
- **Priority:** Critical
- **Backlog Items:**
  - Audit all database queries for parameterization
  - Add Joi schema validation to all API request handlers
  - Enable WAF AWSManagedRulesSQLiRuleSet

**Threat 5: Attacker modifies order amount via API tampering**
- **Impact:** Financial loss, fraudulent discounts
- **Mitigation:**
  - Server-side price calculation only (never trust client-submitted price)
  - Order total re-validated against product catalog before payment
- **Priority:** Critical
- **Backlog Items:**
  - Enforce server-side price calculation in order service
  - Add server-side cart validation before Stripe charge

**Threat 6: Attacker tampers with Terraform state or CI/CD pipeline**
- **Impact:** Infrastructure backdoor, malicious deployments
- **Mitigation:**
  - Terraform state in S3 with versioning + DynamoDB locking
  - GitHub Actions uses OIDC (no long-lived AWS keys)
  - Branch protection rules on main; require PR reviews
- **Priority:** High
- **Backlog Items:**
  - Configure GitHub OIDC provider for AWS authentication
  - Enable S3 versioning and MFA delete on Terraform state bucket

---

### R — Repudiation

**Threat 7: User disputes order or denies account actions**
- **Impact:** Fraud claims, legal liability, chargebacks
- **Mitigation:**
  - Application-level audit log for all user actions (login, checkout, address change)
  - Logs stored in CloudWatch Logs with immutable retention policy
  - Stripe webhooks provide authoritative payment event log
- **Priority:** Medium
- **Backlog Items:**
  - Implement audit logging middleware (user ID, action, timestamp, IP)
  - Configure CloudWatch log group with 1-year retention
  - Store Stripe webhook events in DynamoDB for dispute resolution

**Threat 8: Admin denies performing privileged action**
- **Impact:** Insider threat, unaccountable privilege abuse
- **Mitigation:**
  - CloudTrail captures all AWS API calls with identity
  - CloudTrail log file validation enabled
- **Priority:** Medium
- **Backlog Items:**
  - Enable CloudTrail with log file integrity validation
  - Implement admin action audit trail in application logs

---

### I — Information Disclosure

**Threat 9: S3 bucket exposes customer data or source code**
- **Impact:** Data breach, PII exposure, GDPR violation
- **Mitigation:**
  - Block Public Access enabled on all S3 buckets
  - Bucket policies deny s3:GetObject from wildcard principal
  - Pre-signed URLs (15-min expiry) for authorized file access
- **Priority:** Critical
- **Backlog Items:**
  - Enable S3 Block Public Access at account level
  - Audit all bucket policies and ACLs
  - Implement pre-signed URL generation for receipt downloads

**Threat 10: Verbose error messages expose stack traces or DB schema**
- **Impact:** Information leakage enabling targeted attacks
- **Mitigation:**
  - Global error handler returns generic 500 Internal Server Error
  - Stack traces logged internally (CloudWatch), never returned to client
  - Sensitive HTTP headers removed (helmet.js)
- **Priority:** Medium
- **Backlog Items:**
  - Implement global error handler with sanitized responses
  - Add helmet.js middleware to Express application

**Threat 11: RDS snapshot or backup exposed**
- **Impact:** Full database dump accessible to attacker
- **Mitigation:**
  - RDS automatic backups encrypted with KMS CMK
  - RDS in private subnet with no public accessibility
- **Priority:** High
- **Backlog Items:**
  - Verify publicly_accessible = false in Terraform RDS config
  - Configure KMS CMK for RDS encryption

---

### D — Denial of Service

**Threat 12: DDoS attack floods the application**
- **Impact:** Service unavailability, revenue loss
- **Mitigation:**
  - AWS Shield Standard on CloudFront/ALB (automatic)
  - WAF rate-based rules (1000 req/5min per IP on API)
  - ECS auto-scaling to handle legitimate traffic spikes
- **Priority:** Medium
- **Backlog Items:**
  - Configure WAF rate-based rule on ALB
  - Set ECS service auto-scaling policies (CPU/memory triggers)

**Threat 13: Resource exhaustion via large payload uploads**
- **Impact:** API slowdown, memory exhaustion in containers
- **Mitigation:**
  - Express body-parser size limit set to 100 KB
  - S3 pre-signed upload URL restricts file type and size
- **Priority:** Medium
- **Backlog Items:**
  - Configure Express body size limits in application middleware
  - Enforce content-type and size constraints on S3 pre-signed URLs

---

### E — Elevation of Privilege

**Threat 14: ECS task role has overly permissive IAM policy**
- **Impact:** Attacker in container can access any AWS resource
- **Mitigation:**
  - Each ECS task has a dedicated least-privilege IAM role
  - Roles scoped to specific ARNs (S3 buckets, SQS queues, Secrets Manager)
  - IMDSv2 enforced; IMDSv1 disabled
- **Priority:** Critical
- **Backlog Items:**
  - Create per-service IAM task roles with least privilege
  - Enable IMDSv2 on all ECS tasks
  - Run IAM Access Analyzer on all roles

**Threat 15: Dependency vulnerability allows container escape or RCE**
- **Impact:** Full host compromise, lateral movement within VPC
- **Mitigation:**
  - Trivy scans Docker images in CI/CD pipeline (block on critical CVEs)
  - npm audit in CI; Dependabot for automated PRs
  - Non-root container user in Dockerfile (USER node)
- **Priority:** High
- **Backlog Items:**
  - Add Trivy scan step to GitHub Actions pipeline
  - Configure Dependabot for npm dependency updates
  - Update Dockerfiles to run as non-root user

**Threat 16: SSRF allows attacker to query EC2 instance metadata**
- **Impact:** Theft of IAM credentials from metadata service
- **Mitigation:**
  - Require IMDSv2 (session-oriented tokens) on all ECS tasks
  - Validate and allowlist URLs before server-side HTTP requests
- **Priority:** High
- **Backlog Items:**
  - Enforce IMDSv2 in ECS task definitions
  - Add URL validation middleware for any server-side fetch operations

---

## Risk Summary Matrix

| Threat | Category | Likelihood | Impact | Priority |
|--------|----------|-----------|--------|----------|
| Session cookie theft | Spoofing | High | High | Critical |
| Admin impersonation | Spoofing | Medium | Critical | Critical |
| SQL injection | Tampering | High | Critical | Critical |
| Order price tampering | Tampering | Medium | High | Critical |
| S3 data exposure | Info Disclosure | Medium | Critical | Critical |
| ECS over-privileged role | Elevation | Medium | Critical | Critical |
| Credential stuffing | Spoofing | High | High | High |
| CI/CD tampering | Tampering | Low | Critical | High |
| RDS snapshot exposure | Info Disclosure | Low | Critical | High |
| Dependency RCE | Elevation | Medium | High | High |
| SSRF to metadata | Elevation | Medium | High | High |
| DDoS | DoS | High | Medium | Medium |
| Verbose error responses | Info Disclosure | High | Low | Medium |
| Audit repudiation | Repudiation | Medium | Medium | Medium |
| Payload exhaustion | DoS | Medium | Medium | Medium |
