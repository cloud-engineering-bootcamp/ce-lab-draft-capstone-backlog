# Capstone Threat Model (STRIDE)

## Method

The project uses the STRIDE threat-modeling framework to identify threats across identity, application, network, data, and AWS control-plane components.

## Assets

- User identities and authentication tokens
- User email addresses and profile information
- User-created task data
- Database records
- Application secrets and API keys
- Database credentials
- Terraform state and infrastructure configuration
- Container images
- AWS IAM roles and policies
- CloudTrail and application audit logs
- Security findings and alerting channels

## Trust Boundaries

1. Internet user to CloudFront/WAF
2. CloudFront to frontend origin
3. Internet/API client to Application Load Balancer
4. ALB to ECS Fargate application tasks
5. ECS application to RDS database
6. ECS application to Secrets Manager and other AWS APIs
7. AWS administrators/operators to AWS management plane
8. CI/CD or developer workstation to Terraform and container registry

## Threats & Mitigations

### Spoofing

#### S1: Stolen user session or token

- **Threat:** An attacker steals a valid authentication token and impersonates a legitimate user.
- **Impact:** Unauthorized access to the victim's account and task data.
- **Mitigation:** MFA, HTTPS-only transport, short-lived tokens, secure cookie attributes where cookies are used, token validation, and logout/session revocation controls.
- **Priority:** High
- **Backlog Item:** Implement secure authentication and session management.

#### S2: Unauthorized AWS identity use

- **Threat:** Compromised long-lived AWS credentials are used to impersonate an administrator or workload.
- **Impact:** Infrastructure modification, secret access, or data compromise.
- **Mitigation:** IAM roles instead of embedded access keys, MFA for privileged users, least privilege, CloudTrail monitoring, and credential rotation.
- **Priority:** Critical
- **Backlog Item:** Remove static credentials and enforce least-privilege IAM roles.

### Tampering

#### T1: SQL injection changes database records

- **Threat:** Malicious input is used to alter SQL queries and modify or delete application data.
- **Impact:** Data corruption, unauthorized changes, or database compromise.
- **Mitigation:** Parameterized queries, ORM-safe query patterns, server-side validation, least-privilege database accounts, and AWS WAF managed SQL injection protections.
- **Priority:** Critical
- **Backlog Item:** Implement parameterized queries and input validation.

#### T2: Unauthorized modification of infrastructure code

- **Threat:** Terraform files or CI/CD configuration are modified to weaken security controls.
- **Impact:** Public exposure, excessive IAM privileges, disabled logging, or persistence.
- **Mitigation:** Pull-request review, protected branches, Terraform plan review, secret scanning, and version-controlled infrastructure.
- **Priority:** High
- **Backlog Item:** Require IaC security review before deployment.

### Repudiation

#### R1: User denies performing a sensitive action

- **Threat:** A user disputes creating, modifying, or deleting data.
- **Impact:** Lack of accountability and difficulty investigating incidents.
- **Mitigation:** Application audit events with user ID, action, resource ID, timestamp, and request correlation ID.
- **Priority:** Medium
- **Backlog Item:** Implement application audit logging.

#### R2: AWS administrator denies infrastructure change

- **Threat:** A privileged user denies changing an AWS resource or IAM policy.
- **Impact:** Weak forensic evidence and accountability.
- **Mitigation:** Multi-region CloudTrail, centralized protected log storage, and alerts for sensitive control-plane actions.
- **Priority:** High
- **Backlog Item:** Enable and protect CloudTrail audit logging.

### Information Disclosure

#### I1: S3 data becomes publicly accessible

- **Threat:** Bucket policy or ACL misconfiguration exposes application content or logs.
- **Impact:** Unauthorized disclosure of application or audit data.
- **Mitigation:** S3 Block Public Access, private origins, encryption, restrictive bucket policies, and access logging where appropriate.
- **Priority:** Critical
- **Backlog Item:** Configure S3 security controls.

#### I2: Secrets are committed to source control

- **Threat:** Database passwords, API keys, or tokens are stored in Git history or Terraform code.
- **Impact:** Credential compromise and unauthorized system access.
- **Mitigation:** Secrets Manager, truffleHog scanning, `.gitignore`, short-lived credentials, and secret rotation.
- **Priority:** Critical
- **Backlog Item:** Implement secrets management and repository secret scanning.

### Denial of Service

#### D1: Public endpoint receives a DDoS or request flood

- **Threat:** Attackers overwhelm CloudFront, ALB, or the application with excessive requests.
- **Impact:** Application unavailability or increased cost.
- **Mitigation:** CloudFront, AWS Shield Standard, WAF rate-based rules, ECS scaling limits, and CloudWatch alarms.
- **Priority:** High
- **Backlog Item:** Configure edge protection and request rate limiting.

#### D2: Database connection exhaustion

- **Threat:** Excessive application requests consume available RDS connections.
- **Impact:** API failures and service degradation.
- **Mitigation:** Connection pooling, application rate limiting, alarms on database connections, and controlled ECS scaling.
- **Priority:** Medium
- **Backlog Item:** Configure database connection limits and monitoring.

### Elevation of Privilege

#### E1: ECS task role has excessive permissions

- **Threat:** An application compromise allows the attacker to use an overprivileged task role.
- **Impact:** Access to unrelated AWS resources, secrets, or control-plane actions.
- **Mitigation:** Dedicated task roles, resource-scoped IAM policies, IAM Access Analyzer review, and separation of execution and application permissions.
- **Priority:** Critical
- **Backlog Item:** Create least-privilege ECS IAM roles.

#### E2: Broken authorization permits cross-user access

- **Threat:** A logged-in user changes an object identifier to access another user's task.
- **Impact:** Unauthorized read, modification, or deletion of user data.
- **Mitigation:** Server-side ownership checks on every object operation, deny-by-default authorization, and negative authorization tests.
- **Priority:** Critical
- **Backlog Item:** Enforce object-level authorization and test IDOR scenarios.

## Risk Summary

| ID | STRIDE Category | Risk | Priority |
|---|---|---|---|
| S1 | Spoofing | Stolen session/token | High |
| S2 | Spoofing | Compromised AWS identity | Critical |
| T1 | Tampering | SQL injection | Critical |
| T2 | Tampering | IaC modification | High |
| R1 | Repudiation | User denies action | Medium |
| R2 | Repudiation | Admin denies infrastructure change | High |
| I1 | Information Disclosure | Public S3 exposure | Critical |
| I2 | Information Disclosure | Secrets committed to Git | Critical |
| D1 | Denial of Service | Request flood/DDoS | High |
| D2 | Denial of Service | DB connection exhaustion | Medium |
| E1 | Elevation of Privilege | Overprivileged ECS role | Critical |
| E2 | Elevation of Privilege | Broken object authorization | Critical |

## Threat-Model Review Trigger

The threat model will be reviewed whenever a new public endpoint, data store, IAM role, third-party integration, authentication mechanism, or major architecture component is introduced.
