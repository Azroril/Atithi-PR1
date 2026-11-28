# 06 — Proposed architecture

This is a conceptual starting point, not a description of an existing implementation. Choose the final stack after confirming requirements and deployment constraints.

## Logical components

1. Guest web client — menu, cart, checkout hand-off, tracking.
2. Staff client — incoming orders, tables, assistance.
3. Kitchen client — preparation queue and status updates.
4. Application API — validates requests and applies business rules.
5. Database — menu, tables, orders, order items, users, and audit events.
6. Payment provider — securely handles payment credentials and payment lifecycle.
7. Notification channel — communicates order-state changes where required.

## Suggested domain entities

- Restaurant
- Table
- MenuCategory
- MenuItem
- MenuOption
- User
- Role
- Order
- OrderItem
- PaymentReference
- AssistanceRequest
- AuditEvent

## Important boundaries

- Never trust prices, permissions, table IDs, or availability supplied by the client.
- Recalculate totals on the server.
- Use idempotency for order and payment operations.
- Keep payment-card data out of the application database.
- Restrict staff and kitchen endpoints by role.
- Record order-state transitions with actor and timestamp.

## Future API areas

- Table validation
- Menu and category retrieval
- Cart validation
- Order creation and retrieval
- Payment intent/provider callbacks
- Order status updates
- Staff authentication and operational queues
- Assistance request creation and resolution

## Open decisions

Technology stack, hosting, database, real-time updates, authentication provider, payment provider, and restaurant integration remain to be selected.
