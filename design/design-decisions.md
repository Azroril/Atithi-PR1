# Design decisions

This document records current product-design principles. These are planning decisions and should be revisited through usability testing.

## 1. Separate guest and operational experiences

Guests need a simple menu-to-order journey. Staff and kitchen teams need task-focused screens with clear order states. These experiences should have distinct navigation and permissions.

## 2. Make table context visible

The guest should be able to confirm the table before ordering. The system should show a clear error when a table reference is invalid, expired, or unavailable rather than silently accepting it.

## 3. Keep ordering steps predictable

The intended guest journey is: verify table → browse menu → customise item → review cart → checkout → confirmation → track order.

## 4. Communicate state changes

Order states should use consistent labels and accessible visual indicators. Colour must not be the only way to communicate status.

## 5. Handle failure states explicitly

Payment, network, item availability, and order submission failures need recovery guidance. The interface should preserve safe, non-sensitive progress where possible.

## 6. Minimise personal data

The ordering journey should collect only information necessary to fulfil the order. Payment details should be handled by a suitable provider rather than stored by the application.
