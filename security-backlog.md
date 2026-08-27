# Security Backlog

## Priority Definitions

- **P0 - Critical:** Must be completed before any production-like deployment or final demo.
- **P1 - High:** Must be completed before security sign-off.
- **P2 - Medium:** Important defense-in-depth or operational control.
- **P3 - Low:** Improvement that can follow core security controls.

## Epic 1: Authentication & Authorization

- [ ] **P0** Configure Amazon Cognito user pool with secure password policy.
- [ ] **P1** Require email verification during registration.
- [ ] **P1** Enable MFA using TOTP.
- [ ] **P0** Validate JWT issuer, audience, signature, and expiration in the backend.
- [ ] **P1** Use short-lived authentication tokens and secure session handling.
- [ ] **P0** Enforce server-side object ownership checks for every task operation.
- [ ] **P0** Create least-privilege ECS task IAM role.
- [ ] **P1** Separate ECS execution-role permissions from application task-role permissions.

## Epic 2: Data Protection & Secrets

- [ ] **P0** Enable RDS encryption at rest.
- [ ] **P0** Set RDS `publicly_accessible = false`.
- [ ] **P1** Enable S3 default encryption.
- [ ] **P0** Enable S3 Block Public Access on all application and log buckets.
- [ ] **P0** Store database credentials in AWS Secrets Manager.
- [ ] **P1** Rotate or replace exposed development secrets before final deployment.
- [ ] **P0** Configure HTTPS-only external access using ACM certificates.
- [ ] **P1** Enforce secure TLS policies on CloudFront and the ALB.

## Epic 3: Network & Edge Security

- [ ] **P0** Deploy a VPC with separate public and private subnets across multiple Availability Zones.
- [ ] **P0** Place ECS application tasks in private subnets.
- [ ] **P0** Place RDS in private database subnets.
- [ ] **P0** Restrict the RDS security group to PostgreSQL traffic from the ECS security group only.
- [ ] **P1** Restrict ECS inbound traffic to the ALB security group only.
- [ ] **P1** Restrict ALB inbound traffic to required HTTPS access.
- [ ] **P1** Enable VPC Flow Logs.
- [ ] **P2** Review Network ACLs and document why default or custom rules are used.
- [ ] **P1** Attach AWS WAF to the public web entry point.
- [ ] **P1** Enable AWS managed WAF rule groups for common threats.
- [ ] **P1** Configure a WAF rate-based rule for abusive request volumes.
- [ ] **P2** Confirm AWS Shield Standard protection for public AWS endpoints.

## Epic 4: Logging, Monitoring & Incident Response

- [ ] **P0** Enable multi-region AWS CloudTrail.
- [ ] **P1** Protect CloudTrail log storage with encryption and restrictive bucket policies.
- [ ] **P1** Enable Amazon GuardDuty.
- [ ] **P1** Enable AWS Security Hub and relevant security standards.
- [ ] **P1** Send ECS application logs to CloudWatch Logs.
- [ ] **P1** Create CloudWatch alarms for root-account activity.
- [ ] **P1** Create CloudWatch alarms for unauthorized API activity or relevant security events.
- [ ] **P2** Create alarms for ALB 5xx errors and abnormal request rates.
- [ ] **P2** Create alarms for high RDS connections, CPU, or storage pressure.
- [ ] **P1** Configure SNS notifications for critical security alerts.
- [ ] **P1** Create an incident response runbook with triage, containment, recovery, and evidence steps.

## Epic 5: Infrastructure as Code & Supply Chain Security

- [ ] **P0** Keep Terraform state and secret values out of source control.
- [ ] **P1** Run `terraform fmt` and `terraform validate` before merge.
- [ ] **P1** Perform peer/self-review of every Terraform plan before apply.
- [ ] **P1** Scan the Git repository with truffleHog for secrets.
- [ ] **P1** Scan container images with Trivy before deployment.
- [ ] **P2** Pin container base images and important dependency versions.
- [ ] **P2** Remove unnecessary packages and tools from the production container image.
- [ ] **P1** Run the application container as a non-root user where technically feasible.

## Epic 6: Compliance, Evidence & Documentation

- [ ] **P1** Create a security control/compliance matrix.
- [ ] **P2** Map controls to CIS AWS Foundations Benchmark categories where applicable.
- [ ] **P1** Save Prowler, Trivy, ZAP, and secret-scan evidence.
- [ ] **P2** Document data flows and trust boundaries.
- [ ] **P1** Document accepted risks with owner, reason, and review date.
- [ ] **P2** Document security architecture and operational assumptions.
- [ ] **P1** Prepare final security demonstration evidence.

## Epic 7: Security Testing & Remediation

- [ ] **P1** Run Prowler against the AWS environment.
- [ ] **P1** Review IAM permissions with IAM Access Analyzer.
- [ ] **P1** Review Security Hub findings.
- [ ] **P1** Scan the application with OWASP ZAP.
- [ ] **P0** Test SQL injection resistance.
- [ ] **P0** Test object-level authorization/IDOR protections.
- [ ] **P1** Test authentication failure, token expiry, and logout behavior.
- [ ] **P1** Test HTTPS enforcement and HTTP redirect behavior.
- [ ] **P1** Verify that S3 and RDS are not publicly accessible.
- [ ] **P0** Remediate all unresolved critical findings before final demo.
- [ ] **P1** Remediate high findings or document formal risk acceptance.
- [ ] **P1** Re-run security tests after remediation.

## Definition of Done for Security Items

A security backlog item is considered complete only when:

1. The control is implemented or the risk is formally accepted.
2. The configuration or code has been reviewed.
3. Evidence is captured where applicable.
4. Testing confirms the control behaves as expected.
5. Related documentation is updated.
