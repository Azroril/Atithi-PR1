# 03 — User flows

## Guest ordering

1. Guest opens the restaurant's table-specific QR entry.
2. System validates the table reference.
3. Guest sees the confirmed table context.
4. Guest browses categories or searches the menu.
5. Guest opens an item, chooses available options, and sets quantity.
6. Guest adds the item to the cart.
7. Guest reviews items, quantities, and prices.
8. Guest proceeds through checkout and payment-provider hand-off.
9. Guest receives confirmation only after the server confirms order creation.
10. Guest tracks the order state.

## Table verification failure

1. Guest opens an invalid, expired, or unavailable table link.
2. System explains that the table could not be verified.
3. Guest is given a safe next step, such as scanning the table QR again or asking staff.

## Item becomes unavailable

1. Guest has an item in the cart.
2. Server revalidates availability at checkout.
3. If unavailable, the item is identified clearly.
4. Guest can remove it or return to the menu.
5. The order is not submitted with stale availability.

## Staff order handling

1. Staff authenticates.
2. Staff sees incoming orders and their current states.
3. Staff opens an order to review items and table context.
4. Staff updates permitted statuses or coordinates with the kitchen.
5. Staff can inspect table details and assistance requests.

## Kitchen preparation

1. Kitchen staff authenticates.
2. Kitchen queue displays actionable orders.
3. Staff begins preparation.
4. Staff marks an order ready when complete.
5. The status becomes visible to authorised staff and the guest.

## Payment failure

1. Payment attempt fails or is cancelled.
2. The interface explains that payment was not confirmed.
3. The guest can retry or choose a supported alternative.
4. The system checks payment state before creating or duplicating an order.
