# Atithi — QR-Based Restaurant Ordering Experience

Atithi is a proposed restaurant ordering system designed to let guests browse a menu, customise dishes, place orders, and track progress from their own device. Staff and kitchen views support order handling and table-side assistance.

> **Project status:** Documentation and product-design planning. This repository is currently being established; application code, backend services, integrations, and automated tests are not yet implemented. Screenshots will be added from the actual Figma design export once available.

## Product goals

- Make table-based ordering straightforward for guests.
- Present menu categories, item details, options, and availability clearly.
- Provide a predictable cart, checkout, confirmation, and order-tracking journey.
- Give staff a clear view of incoming orders and table requests.
- Give kitchen staff a focused preparation queue.
- Document security, privacy, accessibility, and testing expectations from the start.

## Experience overview

| Area | Main capabilities |
|---|---|
| Guest | Table verification, menu browsing, search, item customisation, cart, checkout, order tracking |
| Staff | Staff login, incoming orders, order details, table overview, assistance requests |
| Kitchen | Kitchen login, preparation queue, order status updates, ready-to-serve view |
| Exceptions | Invalid/unavailable table, unavailable item, payment failure, network issue, order submission failure |

## Design previews

Actual Figma screenshots are not yet committed. The following locations are reserved for verified exports:

- `assets/previews/atithi-overview.png`
- `assets/screenshots/guest-menu.png`
- `assets/screenshots/cart-checkout.png`
- `assets/screenshots/order-tracking.png`
- `assets/screenshots/staff-dashboard.png`
- `assets/screenshots/kitchen-dashboard.png`

Do not treat these paths as implemented screenshots until image files are present.

## Repository structure

```text
.
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE-STATUS.md
├── assets/
│   ├── previews/
│   └── screenshots/
├── design/
│   ├── design-decisions.md
│   ├── visual-system.md
│   └── information-architecture.md
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-screen-inventory.md
│   ├── 03-user-flows.md
│   ├── 04-functional-requirements.md
│   ├── 05-non-functional-requirements.md
│   ├── 06-proposed-architecture.md
│   ├── 07-security-and-privacy.md
│   ├── 08-testing-and-acceptance.md
│   └── 09-roadmap-and-limitations.md
├── prototype/
│   └── prototype-notes.md
├── src/
├── backend/
└── tests/
```

## Documentation

- [Project overview](docs/01-project-overview.md)
- [Screen inventory](docs/02-screen-inventory.md)
- [User flows](docs/03-user-flows.md)
- [Functional requirements](docs/04-functional-requirements.md)
- [Non-functional requirements](docs/05-non-functional-requirements.md)
- [Proposed architecture](docs/06-proposed-architecture.md)
- [Security and privacy](docs/07-security-and-privacy.md)
- [Testing and acceptance](docs/08-testing-and-acceptance.md)
- [Roadmap and limitations](docs/09-roadmap-and-limitations.md)
- [Design decisions](design/design-decisions.md)
- [Visual system](design/visual-system.md)
- [Information architecture](design/information-architecture.md)
- [Prototype notes](prototype/prototype-notes.md)

## Development status

| Component | Status |
|---|---|
| Product scope and UX documentation | In progress |
| Figma design exports in repository | Pending |
| Guest-facing frontend | Not implemented |
| Staff and kitchen interfaces | Not implemented |
| Backend and database | Not implemented |
| Payment/provider integration | Not implemented |
| Automated tests and CI | Not implemented |

## Getting started

There is no runnable application in this repository yet. Start with the product and design documents before implementation. When source code is added, this section should be updated with verified prerequisites, installation commands, environment variables, and run/test instructions.

## Security

Never commit passwords, API keys, payment credentials, customer information, production data, or private environment files. See [SECURITY.md](SECURITY.md).

## License

No open-source license has been selected yet. See [LICENSE-STATUS.md](LICENSE-STATUS.md). Until a license is added, do not assume the code or documentation may be reused under an open-source license.

## Author

Maintained by [Azroril](https://github.com/Azroril).
