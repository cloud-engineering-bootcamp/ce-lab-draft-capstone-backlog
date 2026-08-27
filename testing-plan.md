# Security Testing Plan

## Objective

The testing plan validates the capstone across source code, infrastructure, identity, container, network, application, monitoring, and remediation controls. Testing is prioritized by risk, with critical and high-severity findings addressed before the final demonstration.

## Phase 1: Static Analysis & Pre-Deployment Review (Week 8)

- [ ] Run `terraform fmt -check`.
- [ ] Run `terraform validate`.
- [ ] Review Terraform code for public exposure, encryption, logging, and IAM issues.
- [ ] Review `terraform plan` before any apply.
- [ ] Run truffleHog against the repository for committed secrets.
- [ ] Review IAM policies for wildcard actions and resources.
- [ ] Use IAM Access Analyzer to identify unintended external or public access where applicable.

### Exit Criteria

- Terraform is syntactically valid.
- No plaintext secrets are intentionally stored in source control.
- No unexplained administrative IAM policies remain.
- Critical architecture issues identified during review are added to the backlog.

## Phase 2: Infrastructure Security Testing (Week 9 - Day 1 to Day 2)

- [ ] Run Prowler security assessment.
- [ ] Review relevant CIS AWS Foundations checks.
- [ ] Review Security Hub findings.
- [ ] Review GuardDuty status and findings.
- [ ] Verify CloudTrail is enabled and generating events.
- [ ] Verify VPC Flow Logs are enabled.
- [ ] Verify RDS is not publicly accessible.
- [ ] Verify S3 Block Public Access is enabled.
- [ ] Verify encryption is enabled for RDS and S3.
- [ ] Verify security groups do not expose database ports to the internet.
- [ ] Verify ECS task IAM roles follow least privilege.

### Exit Criteria

- No unresolved critical infrastructure finding.
- Any high finding is either remediated or documented with formal risk acceptance.
- Required logs and security services are operational.

## Phase 3: Container & Dependency Testing (Week 9 - Day 2)

- [ ] Scan the backend container image with Trivy.
- [ ] Review critical and high OS/package vulnerabilities.
- [ ] Review application dependencies for known vulnerabilities.
- [ ] Verify the image does not contain credentials or secret files.
- [ ] Verify the production container runs with the minimum required privileges.

### Exit Criteria

- No known exploitable critical vulnerability remains without documented acceptance.
- Container image contains no embedded production credentials.

## Phase 4: Application Security Testing (Week 9 - Day 3 to Day 4)

### Automated Testing

- [ ] Run OWASP ZAP baseline/full scan against the test application.
- [ ] Review security headers.
- [ ] Test HTTPS-only behavior.
- [ ] Review common injection findings.

### Manual Authentication Testing

- [ ] Verify unverified accounts cannot bypass required verification controls.
- [ ] Verify invalid credentials are rejected.
- [ ] Verify MFA works as designed.
- [ ] Verify expired or malformed tokens are rejected.
- [ ] Verify logout/session termination behaves correctly.

### Manual Authorization Testing

- [ ] Create two test users.
- [ ] Verify User A cannot read User B's task by changing an object identifier.
- [ ] Verify User A cannot modify User B's task.
- [ ] Verify User A cannot delete User B's task.
- [ ] Verify privileged/admin endpoints reject normal users.

### Input & Injection Testing

- [ ] Test SQL injection payloads against user-controlled API inputs.
- [ ] Test unexpected data types, long strings, and malformed JSON.
- [ ] Verify server-side validation is enforced even if frontend validation is bypassed.

### Edge & DoS-Control Testing

- [ ] Confirm WAF is attached to the intended public endpoint.
- [ ] Confirm managed WAF rules are enabled.
- [ ] Test the rate-based rule using controlled requests within a safe test environment.

### Exit Criteria

- No reproducible critical authentication, authorization, or injection vulnerability remains.
- All high-severity application findings are fixed or formally accepted.
- Retesting confirms fixes.

## Phase 5: Monitoring & Detection Validation (Week 9 - Day 4)

- [ ] Generate a normal application request and confirm relevant logs are produced.
- [ ] Confirm CloudTrail records AWS API activity.
- [ ] Confirm CloudWatch alarms exist for defined security events.
- [ ] Confirm SNS notification delivery to the configured test recipient/channel.
- [ ] Review GuardDuty and Security Hub dashboards for visibility.
- [ ] Verify log retention settings match the project plan.

### Exit Criteria

- Security-relevant events can be traced through logs.
- At least one alert path is tested end to end.

## Phase 6: Remediation & Re-Test (Week 9 - Day 5)

- [ ] Consolidate findings from Prowler, Trivy, ZAP, Security Hub, and manual testing.
- [ ] Assign severity and owner to each finding.
- [ ] Fix all critical findings.
- [ ] Fix high findings where practical.
- [ ] Document accepted residual risks with justification.
- [ ] Re-run affected tests after fixes.
- [ ] Capture final evidence for the capstone demonstration.

## Severity Handling

| Severity | Required Action |
|---|---|
| Critical | Must be fixed before final demonstration unless an exceptional formal acceptance is documented |
| High | Fix before final demonstration or document explicit risk acceptance and compensating controls |
| Medium | Fix where feasible; otherwise record in backlog with planned treatment |
| Low | Document and prioritize for future improvement |

## Testing Deliverables

- Terraform validation and plan-review notes
- truffleHog secret-scan results
- IAM Access Analyzer review notes
- Prowler HTML/CSV report or captured results
- Security Hub findings review
- GuardDuty status/findings evidence
- Trivy container scan results
- OWASP ZAP report
- Manual authentication test notes
- Manual authorization/IDOR test notes
- Injection test notes
- Monitoring and alert validation evidence
- Risk acceptance records, if any
- Final remediation and re-test summary

## Final Security Acceptance Criteria

The capstone is ready for final demonstration when:

1. All required security controls are implemented or explicitly documented as accepted risks.
2. No known unresolved critical vulnerability remains.
3. High-severity findings are remediated or formally accepted with rationale.
4. RDS and sensitive S3 content are not publicly accessible.
5. HTTPS is enforced.
6. IAM permissions are reviewed for least privilege.
7. CloudTrail, VPC Flow Logs, GuardDuty, Security Hub, and application logging are enabled as planned.
8. Prowler, Trivy, OWASP ZAP, and manual security testing have been completed.
9. Remediation has been re-tested.
10. Security evidence is available for the final presentation.
