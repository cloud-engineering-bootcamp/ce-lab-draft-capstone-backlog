# Lab M8.10 - Draft Capstone Backlog & Responsibilities

## Solution Overview

This lab defines the security planning foundation for the capstone project before implementation begins.

The selected capstone project is **SecureTask Cloud**, a secure AWS-based task management web application. The solution applies security-by-design principles including:

- Defense in depth
- Least-privilege IAM
- Network segmentation
- Encryption at rest and in transit
- Strong authentication with MFA
- Centralized logging and monitoring
- Threat modeling using STRIDE
- Infrastructure and application security testing
- Risk-based remediation

This lab is a **planning and documentation exercise**. No AWS resources need to be deployed specifically to complete Lab M8.10.

---

## Project Selected

### SecureTask Cloud

SecureTask Cloud is a cloud-hosted task management application that allows users to:

- Register and verify accounts
- Authenticate securely
- Use MFA
- View a personal dashboard
- Create, update, and delete tasks
- Access only their own application data
- Receive secure HTTPS-only application access

The architecture is designed for AWS and will be implemented using Terraform.

---

## High-Level Architecture

```text
                         Internet
                            |
                            v
                    +----------------+
                    | Amazon         |
                    | CloudFront     |
                    +----------------+
                            |
                    +----------------+
                    | AWS WAF        |
                    | Shield Standard|
                    +----------------+
                            |
                 +----------+----------+
                 |                     |
                 v                     v
        +----------------+     +------------------+
        | Amazon S3      |     | Application      |
        | React Frontend |     | Load Balancer    |
        +----------------+     | HTTPS only       |
                               +------------------+
                                         |
                                         v
                                +------------------+
                                | ECS Fargate      |
                                | Private Subnets  |
                                | Node.js API      |
                                +------------------+
                                         |
                                         v
                                +------------------+
                                | RDS PostgreSQL   |
                                | Private Subnets  |
                                | Encrypted        |
                                +------------------+

Supporting Security Services:
- Amazon Cognito + MFA
- AWS Secrets Manager
- AWS CloudTrail
- VPC Flow Logs
- Amazon GuardDuty
- AWS Security Hub
- Amazon CloudWatch
- Amazon SNS
- AWS IAM
```

---

# Step 1 - Define Project Scope

Created:

```text
capstone-scope.md
```

The project scope documents:

- Project overview
- AWS architecture
- Application components
- High-level data flow
- User stories
- Security requirements
- In-scope controls
- Out-of-scope items

### Main Architecture Components

| Layer | Technology / Service |
|---|---|
| Frontend | React |
| Static Hosting | Amazon S3 |
| CDN | Amazon CloudFront |
| Edge Protection | AWS WAF + Shield Standard |
| Authentication | Amazon Cognito |
| Backend | Node.js REST API |
| Compute | Amazon ECS Fargate |
| Load Balancer | Application Load Balancer |
| Database | Amazon RDS PostgreSQL |
| Secrets | AWS Secrets Manager |
| Networking | Amazon VPC |
| Infrastructure as Code | Terraform |
| Logging | CloudTrail, CloudWatch, VPC Flow Logs |
| Detection | GuardDuty |
| Security Posture | Security Hub |
| Alerts | Amazon SNS |

### Key Security Requirements

The project requires:

- MFA-enabled authentication
- Email verification
- HTTPS-only external communication
- Encryption at rest
- Private database deployment
- S3 Block Public Access
- Secrets Manager for credentials
- Least-privilege IAM roles
- Restricted security groups
- CloudTrail logging
- VPC Flow Logs
- GuardDuty
- Security Hub
- CloudWatch alarms
- AWS WAF protection
- Container vulnerability scanning
- OWASP application testing

---

# Step 2 - Create Threat Model

Created:

```text
threat-model.md
```

The threat model uses the **STRIDE** framework.

## STRIDE Summary

| STRIDE Category | Example Threat | Priority | Primary Mitigation |
|---|---|---:|---|
| Spoofing | Stolen authentication token | High | MFA, short-lived tokens, HTTPS |
| Spoofing | Compromised AWS credentials | Critical | IAM roles, MFA, least privilege |
| Tampering | SQL injection | Critical | Parameterized queries, validation, WAF |
| Tampering | Unauthorized Terraform modification | High | PR review, protected branches, plan review |
| Repudiation | User denies sensitive action | Medium | Application audit logs |
| Repudiation | Administrator denies AWS change | High | CloudTrail |
| Information Disclosure | Public S3 exposure | Critical | Block Public Access, encryption |
| Information Disclosure | Secrets committed to Git | Critical | Secrets Manager, truffleHog |
| Denial of Service | Request flooding | High | CloudFront, WAF rate limiting, Shield |
| Elevation of Privilege | Over-permissive ECS task role | Critical | Least-privilege IAM |
| Elevation of Privilege | Broken object-level authorization | Critical | Server-side authorization checks |

## Assets Identified

Important assets include:

- User identities
- Authentication tokens
- User task data
- Database records
- Application secrets
- Database credentials
- Terraform configuration
- Terraform state
- Container images
- IAM roles and policies
- CloudTrail logs
- Application audit logs
- Security findings

## Trust Boundaries

The main trust boundaries are:

1. Internet to CloudFront/WAF
2. CloudFront to frontend origin
3. Internet/API client to Application Load Balancer
4. ALB to ECS Fargate
5. ECS to RDS
6. ECS to Secrets Manager and AWS APIs
7. Administrators to the AWS control plane
8. Developer/CI environment to Terraform and container registry

---

# Step 3 - Build Security Backlog

Created:

```text
security-backlog.md
```

The backlog was organized into security epics and contains more than the minimum required **20 tasks**.

## Security Epics

### Epic 1 - Authentication & Authorization

Examples:

- User registration
- Email verification
- MFA
- Secure authentication
- Short-lived sessions
- Logout/session invalidation
- Object-level authorization
- Least-privilege IAM

### Epic 2 - Data Protection

Examples:

- RDS encryption
- S3 encryption
- S3 Block Public Access
- HTTPS-only communication
- Secrets Manager
- Secret rotation
- Secure Terraform state handling

### Epic 3 - Network Security

Examples:

- Multi-AZ VPC
- Public/private subnet separation
- Restricted security groups
- Private RDS deployment
- VPC Flow Logs
- WAF controls
- Rate limiting

### Epic 4 - Monitoring & Incident Response

Examples:

- CloudTrail
- GuardDuty
- Security Hub
- CloudWatch
- SNS alerts
- Root-account monitoring
- Unauthorized API call monitoring
- Incident-response runbook

### Epic 5 - Compliance & Auditing

Examples:

- Security control documentation
- Compliance matrix
- Evidence collection
- Risk register
- Security review evidence

### Epic 6 - Security Testing

Examples:

- Terraform review
- truffleHog
- IAM Access Analyzer
- Prowler
- Trivy
- OWASP ZAP
- Manual authentication testing
- Manual authorization testing
- Remediation and retesting

## Priority Model

| Priority | Meaning |
|---|---|
| Critical | Must be addressed before final release/demo |
| High | Major security control or significant exposure |
| Medium | Important hardening or detection improvement |
| Low | Useful improvement with limited immediate risk |

---

# Step 4 - Assign Responsibilities

Created:

```text
team-responsibilities.md
```

Because the capstone is planned as an **individual project**, responsibilities were assigned to one project owner across multiple functional roles.

## Responsibility Areas

### Infrastructure & Networking

Responsible for:

- VPC
- Subnets
- Routing
- Security groups
- Network ACL strategy
- VPC Flow Logs
- Terraform networking

### Application Security

Responsible for:

- Cognito
- MFA
- Authentication
- Authorization
- Input validation
- Parameterized queries
- WAF

### Data Protection & IAM

Responsible for:

- Encryption
- Secrets Manager
- Private RDS
- S3 controls
- IAM role design
- Least privilege

### Monitoring & Incident Response

Responsible for:

- CloudTrail
- GuardDuty
- Security Hub
- CloudWatch
- SNS
- Incident-response documentation

### Security Testing & Compliance

Responsible for:

- Prowler
- Trivy
- OWASP ZAP
- truffleHog
- Manual testing
- Compliance matrix
- Risk register
- Remediation evidence

## Solo RACI Model

| Workstream | Responsible | Accountable |
|---|---|---|
| Infrastructure & Networking | Project Owner | Project Owner |
| Application Security | Project Owner | Project Owner |
| Data Protection & IAM | Project Owner | Project Owner |
| Monitoring & Incident Response | Project Owner | Project Owner |
| Security Testing & Compliance | Project Owner | Project Owner |

---

# Step 5 - Create Security Testing Plan

Created:

```text
testing-plan.md
```

The testing plan is divided into phases.

## Phase 1 - Static Analysis and Pre-Deployment Review

**Timeline:** Week 8

Planned checks:

```bash
terraform fmt -check
terraform validate
terraform plan
```

Additional checks:

- Terraform security review
- truffleHog secret scanning
- IAM policy review
- IAM Access Analyzer

### Exit Criteria

- Terraform syntax is valid
- No plaintext secrets in source control
- No unexplained administrative IAM policies
- Critical architecture issues added to the backlog

---

## Phase 2 - Infrastructure Security Testing

**Timeline:** Week 9, Day 1-2

Tests include:

- Prowler assessment
- CIS AWS Foundations checks
- Security Hub findings
- GuardDuty review
- CloudTrail verification
- VPC Flow Log verification
- RDS public-access check
- S3 Block Public Access verification
- Encryption verification
- Security-group review
- ECS IAM review

---

## Phase 3 - Container and Dependency Testing

**Timeline:** Week 9, Day 2

Tests include:

- Trivy container scan
- Dependency vulnerability review
- Secret-file inspection
- Container privilege review

---

## Phase 4 - Application Security Testing

**Timeline:** Week 9, Day 3-4

### Automated

- OWASP ZAP scan
- Security-header checks
- HTTPS verification
- Injection checks

### Authentication

- Invalid credentials rejected
- MFA tested
- Expired tokens rejected
- Malformed tokens rejected
- Logout/session termination tested

### Authorization

Two test users will be created.

Verification includes:

- User A cannot view User B's task
- User A cannot modify User B's task
- User A cannot delete User B's task
- Normal users cannot access admin functions

This explicitly tests for **IDOR / Broken Object Level Authorization**.

### Injection

Testing includes:

- SQL injection payloads
- Invalid data types
- Very long strings
- Malformed JSON
- Frontend-validation bypass attempts

---

## Phase 5 - Monitoring and Detection Validation

**Timeline:** Week 9, Day 4

Validation includes:

- Application logging
- CloudTrail events
- CloudWatch alarms
- SNS notification delivery
- GuardDuty visibility
- Security Hub visibility
- Log retention

---

## Phase 6 - Remediation and Re-Test

**Timeline:** Week 9, Day 5

Actions:

- Consolidate all findings
- Assign severity
- Fix critical findings
- Fix high findings
- Document residual risks
- Re-run affected tests
- Capture evidence

---

# Security Testing Tools

| Tool | Purpose |
|---|---|
| Terraform | Infrastructure validation |
| truffleHog | Secret scanning |
| IAM Access Analyzer | IAM/resource access analysis |
| Prowler | AWS security assessment |
| Security Hub | Security posture and compliance |
| GuardDuty | Threat detection |
| Trivy | Container vulnerability scanning |
| OWASP ZAP | Web application security scanning |
| Manual Testing | Authentication, authorization, injection validation |

---

# Risk Handling

| Severity | Required Treatment |
|---|---|
| Critical | Must be fixed before final demonstration unless formally accepted |
| High | Fix or explicitly document risk acceptance and compensating controls |
| Medium | Fix where practical or retain in backlog |
| Low | Document for future improvement |

---

# Deliverables Created

The following required lab files were created:

```text
capstone-scope.md
threat-model.md
security-backlog.md
team-responsibilities.md
testing-plan.md
SOLUTION.md
```

Repository structure:

```text
ce-lab-draft-capstone-backlog/
├── README.md
├── SOLUTION.md
├── capstone-scope.md
├── threat-model.md
├── security-backlog.md
├── team-responsibilities.md
└── testing-plan.md
```

---

# Verification

## Verify Required Files

```bash
ls -la
```

Expected required files:

```text
capstone-scope.md
threat-model.md
security-backlog.md
team-responsibilities.md
testing-plan.md
```

## Verify Security Backlog Task Count

```bash
grep -c -- "- \[ \]" security-backlog.md
```

The result should be **20 or greater**.

## Verify STRIDE Coverage

```bash
grep "^### " threat-model.md
```

The threat model includes:

```text
Spoofing
Tampering
Repudiation
Information Disclosure
Denial of Service
Elevation of Privilege
```

## Verify Markdown Files

```bash
find . -maxdepth 1 -name "*.md" -type f -print
```

---

# Verification Checklist

- [x] Project scope clearly defined
- [x] Architecture documented
- [x] User stories documented
- [x] Security requirements documented
- [x] STRIDE threat model completed
- [x] Security assets identified
- [x] Trust boundaries identified
- [x] Threats assigned priorities
- [x] Threat mitigations documented
- [x] Security backlog created
- [x] More than 20 backlog tasks included
- [x] Backlog organized into security epics
- [x] Responsibilities assigned
- [x] Individual/solo ownership model documented
- [x] Security testing timeline created
- [x] Terraform validation included
- [x] Secret scanning included
- [x] IAM analysis included
- [x] Prowler testing included
- [x] Trivy testing included
- [x] OWASP ZAP testing included
- [x] Manual security testing included
- [x] Remediation and re-testing included
- [x] Security acceptance criteria defined

---

# Key Security Decisions

## 1. Private Application and Database Tiers

ECS workloads and RDS are placed in private subnets to reduce direct internet exposure.

## 2. HTTPS Everywhere

All externally accessible application traffic must use TLS. HTTP should be redirected to HTTPS where applicable.

## 3. Least-Privilege IAM

Application workloads must receive only the permissions required for their specific functions. Administrative policies must not be attached to ECS task roles.

## 4. Centralized Secret Management

Database credentials, API keys, and other secrets are stored in AWS Secrets Manager rather than source code.

## 5. Defense in Depth

```text
Identity
   +
Edge Protection
   +
Network Segmentation
   +
Application Controls
   +
Data Protection
   +
Logging
   +
Threat Detection
   +
Security Testing
```

## 6. Risk-Based Remediation

Critical and high findings receive priority over lower-risk improvements.

---

# Conclusion

Lab M8.10 established a complete security planning baseline for the SecureTask Cloud capstone.

The solution includes:

- A clearly defined capstone scope
- AWS security architecture
- STRIDE threat modeling
- Risk priorities and mitigations
- A security backlog containing more than 20 tasks
- Defined individual responsibilities
- A phased security testing plan
- Remediation and re-testing criteria
- Final security acceptance criteria

The capstone can now move into implementation with security requirements, ownership, risks, controls, and testing activities defined before deployment.
