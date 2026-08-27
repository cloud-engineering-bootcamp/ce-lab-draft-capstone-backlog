# Capstone Project: SecureTask Cloud

## Overview

SecureTask Cloud is a secure cloud-based task management web application that allows users to create accounts, authenticate, manage personal tasks, and view a dashboard. The application is designed using AWS managed services and follows defense-in-depth, least-privilege, encryption, logging, monitoring, and secure network segmentation principles.

The capstone focuses on demonstrating a production-oriented cloud architecture with security controls integrated from the beginning rather than added after deployment.

## Architecture

- **Frontend:** React hosted in Amazon S3 and delivered through Amazon CloudFront
- **Edge Security:** AWS WAF attached to CloudFront, AWS Shield Standard, HTTPS-only access
- **Authentication:** Amazon Cognito with MFA and email verification
- **Backend:** Node.js REST API running on Amazon ECS Fargate
- **Load Balancing:** Application Load Balancer with HTTPS listener and ACM certificate
- **Database:** Amazon RDS PostgreSQL deployed in private subnets with encryption enabled
- **Secrets:** AWS Secrets Manager for database credentials and application secrets
- **Networking:** Multi-AZ VPC with public and private subnets, security groups, and controlled routing
- **Storage:** Amazon S3 with Block Public Access and server-side encryption
- **Monitoring:** Amazon CloudWatch, AWS CloudTrail, VPC Flow Logs, Amazon GuardDuty, and AWS Security Hub
- **Alerting:** Amazon SNS for critical security notifications
- **Infrastructure as Code:** Terraform
- **Security Testing:** Prowler, Trivy, OWASP ZAP, truffleHog, and manual review

## High-Level Data Flow

1. A user accesses the application through CloudFront over HTTPS.
2. AWS WAF evaluates incoming requests before they reach the application.
3. The React frontend is served from a private S3 origin through CloudFront.
4. Users authenticate through Amazon Cognito with email verification and MFA.
5. API traffic is sent over HTTPS to the Application Load Balancer.
6. The ALB forwards approved requests to ECS Fargate tasks in private subnets.
7. ECS tasks access RDS PostgreSQL using a restricted security group and credentials retrieved from Secrets Manager.
8. CloudTrail, VPC Flow Logs, application logs, GuardDuty, and Security Hub provide monitoring and audit evidence.

## User Stories

1. As a user, I can register an account using my email address.
2. As a user, I can verify my email before activating my account.
3. As a user, I can log in securely with my email and password.
4. As a user, I can enable MFA for additional account protection.
5. As a user, I can log out and invalidate my active session.
6. As a user, I can view my personal dashboard.
7. As a user, I can create a task.
8. As a user, I can update my own tasks.
9. As a user, I can delete my own tasks.
10. As a user, I cannot view or modify another user's tasks.
11. As an administrator, I can review security and operational logs without accessing user passwords.
12. As an operator, I can receive alerts for critical security findings.

## Security Requirements

- MFA must be available for user authentication.
- Email verification must be required for new accounts.
- Passwords must never be stored by the application in plaintext.
- All external communication must use HTTPS/TLS.
- Data must be encrypted at rest using AWS-managed or customer-managed encryption keys where appropriate.
- RDS must not be publicly accessible.
- S3 Block Public Access must be enabled.
- Application secrets must be stored in AWS Secrets Manager rather than source code or Terraform variables committed to Git.
- IAM roles and policies must follow least privilege.
- ECS task roles must not use administrative permissions.
- Security groups must allow only required ports and trusted traffic paths.
- AWS CloudTrail must record account API activity.
- VPC Flow Logs must capture network flow metadata.
- GuardDuty must be enabled for threat detection.
- Security Hub must be used to aggregate security findings and benchmark compliance.
- CloudWatch alarms and SNS notifications must be configured for critical events.
- AWS WAF must protect public web endpoints from common web attacks.
- Infrastructure must be defined using Terraform and reviewed before deployment.
- Container images must be scanned before deployment.
- The application must be tested for common OWASP web vulnerabilities.
- Critical and high-severity findings must be remediated or formally accepted before the final demonstration.

## Scope Boundaries

### In Scope

- AWS cloud infrastructure
- Frontend and backend security
- Authentication and authorization
- Network segmentation
- Data encryption
- Logging and monitoring
- Vulnerability scanning
- Security documentation and evidence

### Out of Scope

- Real payment processing
- Production customer PII
- On-premises infrastructure
- Advanced SOC operations
- 24/7 production incident response staffing
