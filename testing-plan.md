# Security Testing Plan — SecureShop

## Overview

This plan defines the phased approach for validating all security controls prior to the capstone demo. Testing moves from static analysis (no running infrastructure required) through live infrastructure scanning, application-layer testing, and final remediation.

| Phase | When | What | Who |
|-------|------|------|-----|
| Phase 1: Static Analysis | Week 8 | Code, IaC, secrets scanning | All members |
| Phase 2: Infrastructure Testing | Week 9, Day 1-2 | AWS config, IAM, network | Member 1 + 3 |
| Phase 3: Application Testing | Week 9, Day 3-4 | DAST, manual pen test | Member 2 + 4 |
| Phase 4: Remediation | Week 9, Day 5 | Fix findings, re-test | All members |
| Phase 5: Evidence Collection | Week 10 | Screenshots, reports, runbook | Member 4 |

---

## Phase 1: Static Analysis (Week 8)

**Goal:** Find issues before deployment — cheapest and fastest fix cycle.

### 1.1 Terraform / IaC Code Review
- [ ] Run `tfsec` against all Terraform modules; resolve all HIGH and CRITICAL findings
- [ ] Run `terraform validate` and `terraform fmt` in CI — block merge if validation fails
- [ ] Manual review checklist:
  - [ ] No hardcoded secrets or access keys in .tf files
  - [ ] `publicly_accessible = false` on all RDS instances
  - [ ] `block_public_acls = true` on all S3 buckets
  - [ ] IMDSv2 enforced in ECS task definitions
  - [ ] Security groups have no 0.0.0.0/0 inbound rules except ALB on 443

**Tool:** tfsec (`tfsec .`)
**Pass Criteria:** Zero HIGH or CRITICAL findings; all MEDIUM findings documented

### 1.2 Secret Scanning
- [ ] Run truffleHog against full git history: `trufflehog git file://. --only-verified`
- [ ] Run `git grep` for common secret patterns (AWS_SECRET, password=, api_key)
- [ ] Verify `.gitignore` excludes `.env`, `*.pem`, `terraform.tfvars`
- [ ] If any secrets found: rotate immediately, scrub from git history with `git filter-repo`

**Tool:** truffleHog
**Pass Criteria:** Zero verified secrets in git history

### 1.3 Dependency Scanning
- [ ] Run `npm audit --audit-level=high` in all service directories
- [ ] Review Dependabot alerts in GitHub; prioritize CRITICAL and HIGH CVEs
- [ ] Update all packages with critical vulnerabilities; document accepted risks for others

**Tool:** npm audit, GitHub Dependabot
**Pass Criteria:** Zero critical, zero high CVEs in production dependencies

### 1.4 IAM Policy Static Analysis
- [ ] Run `aws-iam-analyzer` or manually review all IAM policies in Terraform
- [ ] Verify each ECS task role is scoped to specific resource ARNs (no `*` resources)
- [ ] Verify no IAM user access keys exist (use IAM roles for all AWS access)

**Pass Criteria:** All IAM policies follow least privilege; no wildcard resource ARNs on sensitive actions

---

## Phase 2: Infrastructure Testing (Week 9, Days 1-2)

**Goal:** Validate AWS configuration matches security requirements on live infrastructure.

### 2.1 Prowler CIS Benchmark Scan

**Command:**
```bash
prowler aws --compliance cis_level2_aws_2.0 -f us-east-1 --output-formats html,json
```

**Key Checks to Verify Pass:**
- [ ] 1.4 — No root account access keys exist
- [ ] 1.5 — MFA enabled for root account
- [ ] 2.1.1 — S3 Block Public Access enabled
- [ ] 2.3.1 — RDS encryption enabled
- [ ] 3.1 — CloudTrail enabled in all regions
- [ ] 3.10 — CloudTrail log file validation enabled
- [ ] 4.1 — VPC Flow Logs enabled

**Pass Criteria:** CIS Level 2 score >= 80%; all Critical findings remediated before demo

### 2.2 Security Hub Compliance Check
- [ ] Review Security Hub findings dashboard
- [ ] Filter to CRITICAL and HIGH findings; assign remediation owner and due date
- [ ] Verify CIS AWS Foundations score and AWS Foundational Security Best Practices score

**Pass Criteria:** No open Critical findings; all High findings have documented remediation or accepted risk

### 2.3 AWS Config Rules Evaluation
- [ ] `s3-bucket-public-read-prohibited` — all buckets NON_COMPLIANT triggers alert
- [ ] `rds-instance-public-access-check` — all RDS instances must be COMPLIANT
- [ ] `iam-root-access-key-check` — must be COMPLIANT (no root keys)
- [ ] `cloudtrail-enabled` — must be COMPLIANT in all regions
- [ ] `guardduty-enabled-centralized` — must be COMPLIANT

**Pass Criteria:** All listed Config rules show COMPLIANT

### 2.4 IAM Access Analyzer
- [ ] Review all Access Analyzer findings for external access
- [ ] Resolve or archive all findings with documented justification
- [ ] Re-run after any IAM policy changes

**Pass Criteria:** Zero unarchived Access Analyzer findings indicating unintended external access

### 2.5 Network Security Validation
- [ ] Verify RDS is unreachable from internet: `nmap -p 5432 <RDS-endpoint>` from external host — expect filtered/closed
- [ ] Verify ALB redirects HTTP to HTTPS: `curl -I http://<ALB-DNS>` — expect 301 redirect
- [ ] Verify HTTPS only accepts TLS 1.2+: `nmap --script ssl-enum-ciphers -p 443 <ALB-DNS>`
- [ ] Verify S3 static site only accessible via CloudFront (direct S3 URL returns 403)

**Pass Criteria:** RDS not reachable externally; HTTP redirects; TLS 1.0/1.1 rejected; S3 only via CDN

---

## Phase 3: Application Testing (Week 9, Days 3-4)

**Goal:** Find vulnerabilities in the running application before users do.

### 3.1 Docker Image Scanning (Trivy)

**Command:**
```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 <ECR-repo>:<tag>
```

**Checks:**
- [ ] OS package vulnerabilities (base image CVEs)
- [ ] Application dependency vulnerabilities (node_modules)
- [ ] Dockerfile misconfigurations (running as root, exposed secrets)

**Pass Criteria:** Zero CRITICAL CVEs; HIGH CVEs documented with remediation plan or accepted risk

### 3.2 OWASP ZAP Web Application Scan

**Passive Scan (authenticated):**
```bash
zap-baseline.py -t https://staging.secureshop.example.com -r zap-baseline-report.html
```

**Active Scan (with authentication configured):**
```bash
zap-full-scan.py -t https://staging.secureshop.example.com -r zap-full-report.html
```

**Key Checks:**
- [ ] SQL Injection — expect no findings (parameterized queries in place)
- [ ] XSS (Reflected and Stored) — expect no findings (React auto-escapes, helmet CSP)
- [ ] Missing security headers — expect pass (helmet.js configured)
- [ ] CSRF — expect pass (SameSite=Strict cookies)
- [ ] Sensitive data in responses — expect no credit card or password data in responses
- [ ] Directory traversal — expect no findings

**Pass Criteria:** Zero High risk findings; all Medium findings triaged and documented

### 3.3 Manual Authentication Testing

**Test Cases:**
- [ ] **Session fixation:** Log in, capture session token, log out, verify old token is invalid
- [ ] **JWT tampering:** Modify JWT payload (change role claim); verify server rejects modified token
- [ ] **MFA bypass:** Attempt to skip MFA step in auth flow; verify server enforces it
- [ ] **Brute force protection:** Submit 6+ failed logins; verify account lockout occurs
- [ ] **Password reset flow:** Verify reset tokens are single-use and expire after 15 minutes
- [ ] **Concurrent sessions:** Log in from two browsers; verify session management behavior

**Pass Criteria:** All test cases behave as expected per security requirements

### 3.4 Manual Authorization Testing

**Test Cases:**
- [ ] **IDOR — Order access:** Authenticated as User A, attempt to GET /orders/<User B's order ID> — expect 403
- [ ] **IDOR — Profile access:** Attempt to access /users/<other user ID> — expect 403
- [ ] **Admin endpoint access:** Authenticated as regular user, attempt GET /admin/users — expect 403
- [ ] **Price tampering:** Submit checkout with client-modified price field — verify server uses catalog price
- [ ] **Horizontal privilege escalation:** Attempt to modify another user's cart — expect 403

**Pass Criteria:** All IDOR and privilege escalation tests return 403; no unauthorized data returned

### 3.5 Input Validation Testing

**Test Cases:**
- [ ] **SQL injection:** Submit `' OR 1=1--` in search field, login form, and order ID params — expect 400 or safe empty result
- [ ] **XSS payloads:** Submit `<script>alert(1)</script>` in product review, name field — verify not reflected
- [ ] **Oversized payload:** Submit 10 MB request body — verify 413 rejection before processing
- [ ] **Path traversal:** Submit `../../../../etc/passwd` in any file parameter — expect 400

**Pass Criteria:** No injection payloads execute or return unintended data

---

## Phase 4: Remediation (Week 9, Day 5)

**Goal:** Fix all critical and high findings; document accepted risks for medium/low.

### Remediation Process
1. Triage all findings by severity (Critical > High > Medium > Low)
2. For each Critical and High finding:
   - [ ] Assign owner and create GitHub Issue with finding details
   - [ ] Implement fix in a feature branch
   - [ ] Re-test to verify finding is resolved
   - [ ] Merge and close issue
3. For each Medium and Low finding:
   - [ ] Document in `accepted-risks.md` with: finding description, business justification, owner, review date
4. Re-run Prowler and OWASP ZAP after remediations to confirm resolution

### Accepted Risk Template
```
Finding: [Tool] - [Finding Name]
Severity: Medium / Low
Description: [What the finding is]
Justification: [Why we are accepting this risk for now]
Compensating Control: [What other control reduces the risk]
Owner: [Team member responsible]
Review Date: [Date to re-evaluate — typically 30 days]
```

---

## Phase 5: Evidence Collection (Week 10)

**Goal:** Compile proof that all security controls are implemented and tested.

### Evidence Package Contents
- [ ] Architecture diagram with security controls annotated
- [ ] Prowler HTML report (before and after remediation)
- [ ] OWASP ZAP HTML report (active scan)
- [ ] Trivy image scan output (zero critical CVEs)
- [ ] Security Hub CIS Benchmark score screenshot
- [ ] CloudTrail enabled screenshot (all regions)
- [ ] GuardDuty enabled screenshot
- [ ] S3 Block Public Access screenshot (account level)
- [ ] RDS encryption and private subnet screenshot
- [ ] IAM Access Analyzer — zero unarchived findings screenshot
- [ ] Accepted risks document
- [ ] Incident response runbook
- [ ] Compliance matrix (controls mapped to CIS Benchmark)

---

## Testing Deliverables Summary

| Deliverable | Format | Owner | Due |
|-------------|--------|-------|-----|
| tfsec scan results | Console output / CI log | Member 1 | Week 8 |
| truffleHog scan results | Console output | Member 3 | Week 8 |
| Prowler CIS report | HTML report | Member 4 | Week 9 Day 2 |
| Security Hub score | Screenshot | Member 3 | Week 9 Day 2 |
| OWASP ZAP report | HTML report | Member 4 | Week 9 Day 4 |
| Trivy image scan | CI pipeline artifact | Member 2 | Week 9 Day 3 |
| Manual test results | Markdown checklist | Member 2 | Week 9 Day 4 |
| Accepted risks doc | Markdown file | All | Week 9 Day 5 |
| Final evidence package | ZIP / shared drive | Member 4 | Week 10 |
