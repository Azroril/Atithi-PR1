# 08 — Testing and acceptance

## Planned test levels

- Unit tests: pricing, cart calculations, validation, and state transitions.
- Integration tests: API, persistence, and payment-provider callbacks.
- End-to-end tests: table entry through order confirmation and tracking.
- Role tests: guest, staff, and kitchen access boundaries.
- Accessibility tests: keyboard, screen reader labels, contrast, and focus.
- Responsive tests: supported mobile and desktop viewport sizes.
- Security tests: input validation, authorisation, rate limits, and duplicate submissions.

## Core acceptance scenarios

1. A valid table reference opens the correct guest ordering context.
2. An invalid table reference cannot create an order.
3. A guest can browse categories and search items.
4. A guest can customise an available item and update the cart.
5. The server rejects stale prices or unavailable items.
6. Repeated order submission does not create duplicate orders.
7. Failed payment is not shown as successful.
8. A confirmed order has a traceable order identifier.
9. A guest can see only the order information they are authorised to access.
10. Staff and kitchen users can access only their permitted functions.
11. Order status transitions are validated and timestamped.
12. Network and empty states provide understandable recovery guidance.

## Release gate

Do not call the system production-ready until critical flows pass, security and privacy reviews are complete, accessibility issues are addressed, and operational monitoring and recovery procedures exist.
