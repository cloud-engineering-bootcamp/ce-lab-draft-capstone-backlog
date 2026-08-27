# Capstone Responsibilities - Solo Project Plan

## Project Model

This capstone is planned as an individual project. One project owner is responsible for all workstreams, while responsibilities are separated logically to ensure that infrastructure, application security, data protection, monitoring, compliance, and testing are all explicitly covered.

## Role 1: Infrastructure & Networking Owner

### Responsibilities

- Design the AWS VPC architecture.
- Configure public, private application, and private database subnets.
- Configure route tables and required gateways/endpoints.
- Configure ALB and network traffic paths.
- Implement least-privilege security groups.
- Review Network ACL requirements.
- Enable VPC Flow Logs.
- Build infrastructure using Terraform.

### Deliverables

- VPC architecture
- Terraform networking code
- Security group rules
- VPC Flow Log configuration
- Network-security evidence

## Role 2: Application Security Owner

### Responsibilities

- Configure Cognito authentication.
- Implement MFA and email verification.
- Validate authentication tokens in the backend.
- Implement object-level authorization.
- Implement server-side input validation.
- Use parameterized database queries.
- Configure AWS WAF protections.
- Review authentication and session security.

### Deliverables

- Authentication flow
- Authorization controls
- Input-validation controls
- WAF rules
- Application security test evidence

## Role 3: Data Protection & IAM Owner

### Responsibilities

- Enable encryption for RDS and S3.
- Store credentials in AWS Secrets Manager.
- Ensure RDS is private.
- Configure S3 Block Public Access.
- Design ECS execution and task roles.
- Review IAM policies for least privilege.
- Review data handling and sensitive configuration.

### Deliverables

- Encryption configuration
- Secrets Manager configuration
- IAM policies
- Data-protection evidence

## Role 4: Monitoring, Detection & Incident Response Owner

### Responsibilities

- Enable CloudTrail.
- Enable GuardDuty.
- Enable Security Hub.
- Configure CloudWatch Logs and alarms.
- Configure SNS security notifications.
- Review VPC Flow Logs and application logs.
- Write an incident response runbook.

### Deliverables

- Monitoring configuration
- Alerting rules
- Security findings
- Incident response runbook

## Role 5: Security Testing & Compliance Owner

### Responsibilities

- Run Terraform and configuration reviews.
- Run truffleHog secret scanning.
- Run Prowler AWS assessment.
- Run Trivy container scanning.
- Run OWASP ZAP application scanning.
- Perform manual authentication and authorization tests.
- Record findings and remediation status.
- Maintain the compliance matrix and final evidence pack.

### Deliverables

- Prowler report
- Trivy results
- OWASP ZAP report
- Manual test notes
- Compliance matrix
- Risk register
- Final remediation evidence

## RACI-Style Summary

Because this is a solo project, the project owner is both Responsible and Accountable for each workstream. External sources such as AWS documentation, course materials, and security tool output are Consulted, while the instructor/team reviewer is Informed through repository documentation and the final demonstration.

| Workstream | Responsible | Accountable |
|---|---|---|
| Infrastructure & Networking | Project Owner | Project Owner |
| Application Security | Project Owner | Project Owner |
| Data Protection & IAM | Project Owner | Project Owner |
| Monitoring & Incident Response | Project Owner | Project Owner |
| Security Testing & Compliance | Project Owner | Project Owner |

## Working Method

1. Implement infrastructure and security controls in small increments.
2. Review Terraform plans before deployment.
3. Test each major security control after implementation.
4. Record findings immediately in the security backlog.
5. Fix critical and high-severity issues before lower-priority improvements.
6. Preserve reports and screenshots as final evidence.
