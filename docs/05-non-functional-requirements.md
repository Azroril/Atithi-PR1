# 05 — Non-functional requirements

These targets should be measured during implementation and testing.

## Usability and accessibility

- Responsive layouts for common mobile screen sizes.
- Keyboard-accessible interactive controls.
- Visible focus states and meaningful form labels.
- Text contrast meeting WCAG 2.2 AA targets where applicable.
- Status communicated through text and not colour alone.

## Performance

- Optimise menu images and static assets.
- Avoid unnecessary blocking work on the guest ordering path.
- Define measurable performance budgets before release.
- Provide loading feedback for operations that take noticeable time.

## Reliability

- Validate critical order data on the server.
- Prevent duplicate submissions with idempotency.
- Handle retries and interrupted network connections safely.
- Keep payment and order states reconcilable.

## Security and privacy

- Enforce authentication and authorisation on the server.
- Protect secrets and sensitive data.
- Minimise collection and retention of personal data.
- Record operational events without logging credentials or payment secrets.

## Maintainability

- Separate guest, staff, and kitchen concerns.
- Use documented API contracts.
- Add automated tests for critical order and payment workflows.
- Keep dependencies updated and document configuration.
