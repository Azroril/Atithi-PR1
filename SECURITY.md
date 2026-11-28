# Security Policy

## Project status

Atithi is currently in the planning/documentation stage. A production application and security controls have not yet been implemented. The guidance below is a baseline for future development, not a claim that these controls are already active.

## Reporting a vulnerability

Please do not publish exploitable details or sensitive data in a public issue. Contact the repository maintainer through the contact method listed on the maintainer's GitHub profile and include:

- A concise description of the issue.
- Steps to reproduce, where safe.
- Potential impact.
- A suggested mitigation, if known.

Do not include real customer data, credentials, payment information, or access tokens.

## Security requirements for future implementation

- Keep secrets in environment variables or a dedicated secret manager.
- Validate and authorise every server-side request.
- Enforce table/order ownership and staff role permissions.
- Use HTTPS in deployed environments.
- Store passwords using a modern password-hashing algorithm.
- Avoid storing raw payment-card data; use a compliant payment provider.
- Validate and encode untrusted input.
- Apply rate limits to authentication and sensitive endpoints.
- Log security events without recording passwords, tokens, or payment details.
- Define retention and deletion rules for personal data.
- Keep dependencies patched and scan them regularly.

## Scope

This policy covers this repository. Deployment infrastructure and third-party providers will require their own security review.
