# Capstone Project: SecureShop — Cloud-Native E-Commerce Platform

## Overview
SecureShop is a cloud-native e-commerce web application that allows users to browse products, manage shopping carts, place orders, and process payments. The platform is built with a modern microservices architecture deployed on AWS, supporting thousands of concurrent users with high availability and security-first design.

## Architecture

- **Frontend:** React SPA hosted on S3 + CloudFront (CDN with HTTPS enforcement)
- **Backend:** Node.js REST API running on ECS Fargate (containerized microservices)
- **Database:** RDS PostgreSQL (Multi-AZ) in private subnets
- **Cache:** ElastiCache Redis for session storage and product caching
- **Queue:** SQS for order processing and async notifications
- **Auth:** Amazon Cognito for user identity management
- **Storage:** S3 for product images and order receipts
- **DNS / TLS:** Route 53 + ACM (AWS Certificate Manager)
- **Load Balancer:** ALB with WAF attached
- **Secrets:** AWS Secrets Manager for DB credentials and API keys
- **CI/CD:** GitHub Actions deploying via Terraform + ECR

```
Internet → Route 53 → CloudFront → S3 (static assets)
                              ↘
                         ALB + WAF → ECS Fargate (API containers)
                                          ↓              ↓
                                    ElastiCache     RDS PostgreSQL
                                      (Redis)      (private subnet)
                                          ↓
                                        SQS → Lambda (notifications)
```

## User Stories

1. As a **guest**, I can browse products without an account
2. As a **user**, I can register an account with email verification
3. As a **user**, I can log in with email/password and MFA
4. As a **user**, I can add items to my cart and place orders
5. As a **user**, I can view my order history and account details
6. As a **user**, I can update my shipping address and payment method
7. As an **admin**, I can manage product listings and inventory
8. As an **admin**, I can view sales reports and user analytics
9. As an **admin**, I can suspend accounts flagged for suspicious activity
10. As the **system**, I process payments via Stripe and send order confirmations via SES

## Security Requirements

- Authentication with MFA (TOTP via Cognito)
- All data encrypted at rest (AES-256) and in transit (TLS 1.2+)
- HTTPS only — HTTP redirected at CloudFront and ALB
- Least-privilege IAM roles per ECS task and Lambda function
- CloudTrail enabled in all regions with log integrity validation
- VPC Flow Logs enabled on all subnets
- RDS and ElastiCache deployed in private subnets (no public access)
- S3 Block Public Access enabled on all buckets
- WAF rules for OWASP Top 10 on ALB
- GuardDuty and Security Hub enabled
- Secrets stored in Secrets Manager (no hardcoded credentials)
- Payment data never stored — Stripe tokenization used exclusively
- GDPR-compliant data handling (right to deletion, data export)
