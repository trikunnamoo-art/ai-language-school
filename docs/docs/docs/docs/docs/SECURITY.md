
# Security Policy

## 1. Security Objectives

Protect the platform, source code, user accounts, personal data, and infrastructure.

## 2. Authentication

Use secure authentication providers.

Support:
- Email verification
- Secure password handling
- Session management
- Multi-factor authentication where appropriate

## 3. Authorization

Use role-based access control.

Apply least-privilege permissions to users, developers, and AI agents.

## 4. Secret Management

- Never store secrets in source code
- Use environment variables
- Use GitHub Secrets for CI/CD
- Rotate exposed credentials
- Restrict access to secrets

## 5. Repository Security

- Use private repositories during initial development
- Protect important branches
- Require Pull Request reviews
- Run automated security checks

## 6. Database Security

- Apply Row Level Security where supported
- Restrict database permissions
- Protect backups
- Monitor suspicious access

## 7. Incident Management

Record security incidents, investigate causes, and document corrective actions.

## 8. Human Approval

Sensitive security changes require human review and approval.
