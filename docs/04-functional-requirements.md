# 04 — Functional requirements

These are proposed requirements, not implemented features.

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Validate a table-specific entry before enabling an order | Must |
| FR-02 | Display menu categories and active items | Must |
| FR-03 | Search menu items by relevant text | Should |
| FR-04 | Display item description, price, and options | Must |
| FR-05 | Support item customisation and quantity | Must |
| FR-06 | Add, update, and remove cart items | Must |
| FR-07 | Revalidate price and availability on the server | Must |
| FR-08 | Submit an order using an idempotent server operation | Must |
| FR-09 | Show confirmation only after confirmed order creation | Must |
| FR-10 | Display order status and relevant timestamps | Must |
| FR-11 | Authenticate staff and kitchen users | Must |
| FR-12 | Enforce role-based staff/kitchen permissions | Must |
| FR-13 | Display incoming orders to authorised staff | Must |
| FR-14 | Allow authorised kitchen users to update preparation state | Must |
| FR-15 | Allow guests to request assistance | Should |
| FR-16 | Provide clear empty, loading, and error states | Must |
| FR-17 | Support menu administration | Later |
| FR-18 | Provide operational reporting | Later |

## Order state proposal

A possible lifecycle is: `received → accepted → preparing → ready → served`, with explicit cancellation and failure handling. The final state model must be agreed with restaurant operations before implementation.
