# 07 — Security and privacy

## Threat areas

- Guessable or reusable table links.
- Unauthorised access to another table's order.
- Guest tampering with prices or item availability.
- Staff account compromise or privilege escalation.
- Duplicate order/payment submissions.
- Injection, cross-site scripting, and cross-site request forgery.
- Exposure of customer details through logs or screenshots.

## Mitigations to design and test

- Use high-entropy, scoped, and revocable table tokens where needed.
- Authorise every order read/update on the server.
- Derive prices and totals from trusted server-side menu data.
- Use secure session handling and role-based access control.
- Apply rate limiting and input validation.
- Use payment-provider tokens; do not store raw card data.
- Protect secrets and restrict production access.
- Avoid sensitive data in logs and repository assets.
- Define data retention, deletion, and incident-response procedures.

## Privacy principles

Collect only what is necessary to fulfil an order. Explain why personal information is requested, how it is used, and how long it is retained. Confirm applicable legal and regulatory requirements before deployment.

## Status

The items above are design requirements. They have not been implemented or independently audited.
