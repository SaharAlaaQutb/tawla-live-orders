# Tawla: QR Ordering with a Live Kitchen Display

**Software Requirements Specification (SRS)**

| | |
|---|---|
| Product | Tawla (طاولة), repository `tawla-live-orders` |
| Version | 1.0 |
| Baseline | `main` at `f9b1737` |
| Languages | Arabic (RTL) and English (LTR) |
| Related decisions | ADR 0001 (modular monolith), ADR 0002 (transactional outbox), ADR 0003 (WebSocket tickets) in `docs/architecture/decisions/` |

**How to read this document.** "Must" marks an MVP requirement, "should" a strong preference, "may" an option. Every requirement has a stable ID (for example `FR-ORD-03`) that issues, pull requests and tests refer to. Work items are referenced by the ID at the start of the GitHub issue title, such as `TWL-13`.

---

## 1. Introduction

### 1.1 Purpose
This document defines what Tawla must do, how it is structured, and how each requirement is verified. It is the reference for implementation, review and acceptance.

### 1.2 Product summary
Customers scan a QR code at their table, browse the menu and place an order from their phone. The order appears on the kitchen screen immediately, and the customer follows its progress live. The owner manages the menu, prints QR codes and sees sales.

### 1.3 Goals
1. A guest can go from scanning to a placed order without installing anything or signing in.
2. A placed order reaches the kitchen screen within one second, and is never lost if Redis or a browser connection fails.
3. Kitchen staff change an order's status with one tap, and the customer sees it without refreshing.
4. A customer using English and a kitchen using Arabic see the same order correctly.
5. The project demonstrates real-time engineering: event contracts, reconnect and resync, and authorization of sockets.

### 1.4 Scope
**In scope:** menu management, tables and QR codes, cart and ordering, live kitchen board, live tracking, sales dashboard, Arabic/English with RTL, demo data, deployment to one server.

**Out of scope (future work):** online payment, delivery, loyalty and discounts, item modifiers (sizes and extras; customers use notes), several branches, kitchen stations, inventory, customer accounts.

### 1.5 Definitions
| Term | Meaning |
|---|---|
| Table token | Random value in the QR link that identifies one table |
| Tracking token | Secret returned with a new order that lets its customer follow that order |
| Ticket | Signed value, valid for 60 seconds, that authorizes one WebSocket connection |
| Outbox | Database table in which events are saved together with the change that caused them |
| Snapshot | A copy of item names and price stored on the order |
| Order version | Counter that increases with every status change |

---

## 2. Overall Description

### 2.1 Users
| Role | Signs in | Device | Can do |
|---|---|---|---|
| Customer | No | Phone | Browse the menu of a table, order, track own order |
| Kitchen | Yes | Tablet or TV | See the live board, change order status |
| Owner | Yes | Desktop | Everything kitchen can do, plus menu, tables, QR codes and sales |

Each staff user belongs to one restaurant and can never read or change another restaurant's data.

### 2.2 Operating environment
- Browsers: latest two versions of Chrome, Edge, Firefox and Safari, including iOS Safari and Android Chrome.
- Server: Linux host with Docker Compose, nginx, PostgreSQL 16 and Redis 7.

### 2.3 Technology
| Area | Choice |
|---|---|
| Backend | Python 3.12, Django 5, Django REST Framework, SimpleJWT |
| Real time | Django Channels, Daphne, Redis channel layer |
| Database | PostgreSQL 16 |
| Frontend | React, TypeScript, Vite, React Router, TanStack Query (server state), Zustand (cart), i18next |
| UI | Tailwind CSS, shadcn/ui on Radix primitives, lucide-react, Recharts |
| Infrastructure | Docker Compose, nginx with WebSocket upgrade, GitHub Actions, GHCR |
| Quality | ruff, mypy, import-linter, pytest, pytest-asyncio, `channels.testing`, Vitest, Testing Library, MSW, Playwright, axe-core |

### 2.4 Implementation status
| Area | Status |
|---|---|
| Product scope, README with API and event contracts | Done |
| ADRs 0001 to 0003 | Done |
| Backend, frontend, Docker, CI, deployment | Not started |

The repository contains documentation only, so every functional requirement below is **Planned**. Where this document and the README differ, this document applies, and `TWL-35` brings the README in line.

### 2.5 Assumptions and constraints
- One currency and one time zone per restaurant.
- Money is an integer in minor units with an ISO 4217 code.
- All identifiers in the API are UUIDs.
- The backend is one deployable unit (ADR 0001).

---

## 3. Functional Requirements

### 3.1 Authentication and accounts (AUTH)
| ID | Requirement |
|---|---|
| FR-AUTH-01 | Staff must sign in with email and password and receive a short-lived access token and a rotating refresh token. The refresh token is kept in an HttpOnly cookie. |
| FR-AUTH-02 | Each user must have one role, `kitchen` or `owner`, and one restaurant. Every staff request is limited to that restaurant. |
| FR-AUTH-03 | A user must be able to save a preferred language. |

### 3.2 Menu (MENU)
| ID | Requirement |
|---|---|
| FR-MENU-01 | `GET /api/menu/` with a valid table token must return the restaurant, table number, and active categories with their items in display order. An unknown or inactive token returns `table_not_found`. |
| FR-MENU-02 | Sold-out items must stay visible, be labelled "sold out", and not be orderable. |
| FR-MENU-03 | Owners must be able to create, edit, reorder and archive categories and items, with names and descriptions in both languages, a price and an optional photo. |
| FR-MENU-04 | Owners must be able to toggle availability in one action. Open customer menus must update without a refresh. |
| FR-MENU-05 | At least one language name is required. A missing language falls back to the other. |
| FR-MENU-06 | Photos must be JPEG, PNG or WebP, at most 5 MB, checked by content and not by file extension. |

### 3.3 Tables and QR codes (TBL)
| ID | Requirement |
|---|---|
| FR-TBL-01 | Owners must be able to create, rename, deactivate and list tables. Table numbers are unique per restaurant. |
| FR-TBL-02 | Each table must have an unguessable token. Owners must be able to regenerate it, which makes the old QR code stop working. |
| FR-TBL-03 | Owners must be able to download one QR code as PNG and print a sheet of all tables. The link may include `?lang=`. |

### 3.4 Ordering (ORD)
| ID | Requirement |
|---|---|
| FR-ORD-01 | A customer must be able to add items with a quantity (1 to 20) and a note (up to 200 characters), edit the cart, and see live totals. The cart must survive reloads and language changes, and is kept per table. |
| FR-ORD-02 | Placing an order must be allowed only with a valid table token and at least one item. All items must belong to the same restaurant and be available, otherwise `item_unavailable` lists the affected items. |
| FR-ORD-03 | The server must calculate totals from current prices. Prices sent by the client are ignored. |
| FR-ORD-04 | Each order item must store both language names and the unit price at order time. Later menu edits never change it. |
| FR-ORD-05 | `Idempotency-Key` is required. Repeating a request returns the original order; the same key with different content returns `idempotency_conflict`. |
| FR-ORD-06 | Orders must get a short number that restarts at 1 each business day per restaurant, unique under concurrency. |
| FR-ORD-07 | The response must include a tracking token, which is stored only as a hash. |
| FR-ORD-08 | Status changes must follow section 5.3. Any other change returns `invalid_transition`. |
| FR-ORD-09 | A status change must include the expected order version. If it is stale the API returns `version_conflict` with the current version. |
| FR-ORD-10 | The order must store the customer's language. |

### 3.5 Real time (RT)
| ID | Requirement |
|---|---|
| FR-RT-01 | Every event must be written to the outbox in the same transaction as the change, whether the change came by REST or WebSocket, and published only after commit. |
| FR-RT-02 | The dispatcher must deliver each event at least once, in order per order, and retry with backoff while Redis is unavailable. |
| FR-RT-03 | Sockets must be opened with a ticket. Signature, expiry, scope and subject are checked **before** the connection joins a group. Tickets are single-use. |
| FR-RT-04 | Events must follow section 4.3 and contain codes, IDs and both-language names, never translated sentences. |
| FR-RT-05 | Clients must reconnect with exponential backoff and jitter, request a new ticket each time, reload the full state after reconnecting, and ignore duplicate or older events. |
| FR-RT-06 | The server must close idle sockets that miss heartbeats, and clients must detect a dead connection within 45 seconds. |

### 3.6 Kitchen board (KIT)
| ID | Requirement |
|---|---|
| FR-KIT-01 | The board must show New, Preparing and Ready columns, oldest first, with order number, table, items, notes and elapsed time. |
| FR-KIT-02 | New orders must appear without a refresh, with a highlight and an optional sound that staff enable once. |
| FR-KIT-03 | One tap must move an order to its next status. The change shows immediately and is rolled back with a message if the server rejects it. |
| FR-KIT-04 | Kitchen staff must be able to cancel an order that is still `received`, after confirming. |
| FR-KIT-05 | The connection state must always be visible as Live, Reconnecting or Offline, with a manual retry. |

### 3.7 Customer tracking (TRK)
| ID | Requirement |
|---|---|
| FR-TRK-01 | The tracking page must show order number, items, total and a live Received, Preparing, Ready, Served stepper, or Cancelled. |
| FR-TRK-02 | The page must be restorable after a reload with the tracking token stored on the device. |
| FR-TRK-03 | The page should show an estimated wait, based on the average preparation time of the last 20 orders, and hide it when fewer than 5 exist. |

### 3.8 Sales (ANL)
| ID | Requirement |
|---|---|
| FR-ANL-01 | Owners must see revenue, order count, average ticket, top 10 items and average preparation time for a date range of up to 92 days. |
| FR-ANL-02 | Cancelled orders are excluded from revenue. Days follow the restaurant's time zone. |
| FR-ANL-03 | Today's figures must refresh when orders are placed or change status. |

### 3.9 Internationalization (I18N)
| ID | Requirement |
|---|---|
| FR-I18N-01 | Customer, kitchen and owner must each be able to use Arabic or English independently. |
| FR-I18N-02 | Language is chosen in this order: `?lang=` on the QR link, saved choice, staff profile, browser, default (`en`). |
| FR-I18N-03 | Switching language must not reload the page, clear the cart or close the live connection. |
| FR-I18N-04 | Status labels, errors and toasts are translated on the client from codes. API error details are also translated from `Accept-Language`. |
| FR-I18N-05 | Translation files must have identical keys; CI fails on differences and on hard-coded text. |

---

## 4. Interface Requirements

### 4.1 REST API
| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | Database, Redis and outbox lag |
| GET | `/api/menu/?table=&lang=` | Table token | Menu |
| POST | `/api/orders/` | `X-Table-Token` | Place an order; requires `Idempotency-Key` |
| GET | `/api/orders/{id}/` | `X-Tracking-Token` | Tracking snapshot |
| PATCH | `/api/orders/{id}/status/` | Kitchen, owner | Change status with `expected_version` |
| GET | `/api/kitchen/board/` | Kitchen, owner | Board snapshot |
| POST | `/api/realtime/tickets/` | Staff, table or tracking token | Issue a socket ticket |
| POST | `/api/auth/token/`, `/api/auth/refresh/`, `/api/auth/logout/` | Public, cookie | Session |
| GET, PATCH | `/api/auth/me/` | Staff | Profile and language |
| GET, POST | `/api/categories/` | Owner | List or create |
| PATCH, DELETE | `/api/categories/{id}/` | Owner | Edit or archive |
| POST | `/api/categories/reorder/`, `/api/menu-items/reorder/` | Owner | Save display order |
| GET, POST | `/api/menu-items/` | Owner | List or create |
| PATCH, DELETE | `/api/menu-items/{id}/` | Owner | Edit or archive |
| PATCH | `/api/menu-items/{id}/availability/` | Kitchen, owner | Toggle availability |
| GET, POST | `/api/tables/` | Owner | List or create |
| PATCH | `/api/tables/{id}/` | Owner | Rename or deactivate |
| POST | `/api/tables/{id}/regenerate-token/` | Owner | Replace the token |
| GET | `/api/tables/{id}/qr.png` | Owner | QR image |
| GET | `/api/dashboard/sales/?from=&to=` | Owner | Sales figures |

Tokens travel in headers, except the table token in the menu link, which is printed on the table anyway.

Example, placing an order:
```json
{ "items": [{ "menu_item_id": "…", "quantity": 2, "notes": "Oat milk" }], "customer_language": "en" }
```
```json
{
  "order_id": "…", "order_number": 112, "status": "received", "version": 1,
  "subtotal": { "amount_minor": 9000, "currency": "EGP" },
  "tracking_token": "…", "created_at": "2026-10-31T09:40:58Z"
}
```

### 4.2 Errors
```json
{ "code": "item_unavailable", "detail": "…", "fields": {}, "request_id": "…" }
```
| Code | HTTP | Meaning |
|---|---|---|
| `validation_error` | 400 | Invalid input; see `fields` |
| `authentication_required` | 401 | Sign-in or token needed |
| `permission_denied` | 403 | Role or restaurant does not allow the action |
| `table_not_found`, `order_not_found`, `not_found` | 404 | Unknown, inactive or not yours |
| `invalid_transition`, `version_conflict`, `idempotency_conflict` | 409 | Conflict with current state |
| `item_unavailable` | 422 | One or more items cannot be ordered |
| `throttled` | 429 | Rate limit reached |
| `server_error` | 500 | Unexpected failure |

### 4.3 WebSocket contract
| Path | Ticket scope | Server events |
|---|---|---|
| `/ws/kitchen/` | `kitchen:read`, `kitchen:write` | `order.placed`, `order.status_changed` |
| `/ws/orders/{order_id}/` | `order:read` for that order | `order.status_changed` |
| `/ws/menu/{restaurant_id}/` | `menu:read` for that restaurant | `menu.item_availability_changed` |
| `/ws/dashboard/` | `dashboard:read` | `order.placed`, `order.status_changed` |

Channel groups are `kitchen.{restaurant_id}`, `order.{order_id}`, `menu.{restaurant_id}` and `dashboard.{restaurant_id}`. Kitchen and dashboard sockets take the restaurant from the ticket, never from client input.

Event envelope:
```json
{
  "event_id": "…", "type": "order.status_changed", "version": 1,
  "occurred_at": "2026-10-31T09:41:12.123Z",
  "payload": {
    "order_id": "…", "restaurant_id": "…", "table_number": 7, "order_number": 112,
    "from_status": "received", "to_status": "preparing", "order_version": 2,
    "items": [{ "id": "…", "menu_item_id": "…", "name": { "en": "Latte", "ar": "لاتيه" }, "quantity": 2, "notes": null }]
  }
}
```
The customer order socket receives the same event without `restaurant_id`.

Client messages: `{"type": "ping"}` is answered with `{"type": "pong"}`. Kitchen sockets may also send `change_status` with a `request_id` and `order_id`, `status` and `expected_version` in `payload`. The reply is `command.ok` or `command.error` with the same `request_id` and, for errors, a code from section 4.2. REST and WebSocket commands run the same use case.

| Close code | Meaning |
|---|---|
| `4401` | Missing, invalid or already used ticket |
| `4403` | Scope or subject does not allow this socket |
| `4408` | Ticket expired, or heartbeat missed |
| `4429` | Rate limited |
| `1011` | Server error |

---

## 5. Data Requirements

### 5.1 Entities
```mermaid
erDiagram
    RESTAURANT ||--o{ STAFF_USER : employs
    RESTAURANT ||--o{ TABLE : has
    RESTAURANT ||--o{ CATEGORY : has
    CATEGORY ||--o{ MENU_ITEM : contains
    RESTAURANT ||--o{ ORDER : receives
    TABLE ||--o{ ORDER : originates
    ORDER ||--|{ ORDER_ITEM : contains
    MENU_ITEM ||--o{ ORDER_ITEM : "snapshotted as"
    ORDER ||--o{ ORDER_STATUS_CHANGE : records
    RESTAURANT { uuid id string name_ar string name_en string currency string timezone }
    TABLE { uuid id int number string token bool is_active }
    CATEGORY { uuid id string name_ar string name_en int sort_order bool is_archived }
    MENU_ITEM { uuid id string name_ar string name_en int price_minor bool is_available image photo int sort_order }
    ORDER { uuid id int number date business_date string status int version int subtotal_minor string currency string customer_language string tracking_token_hash string idempotency_key }
    ORDER_ITEM { uuid id string name_ar string name_en int unit_price_minor int quantity string notes }
    ORDER_STATUS_CHANGE { string from_status string to_status datetime changed_at }
    OUTBOX_EVENT { uuid event_id string type json payload datetime occurred_at datetime published_at int attempts }
```

### 5.2 Integrity rules
| Rule | Enforced by |
|---|---|
| Table number unique per restaurant; table token unique | Unique constraints |
| Order number unique per restaurant and business date | Unique constraint plus a locked counter row |
| One idempotency key per table | Unique constraint |
| Quantity from 1 to 20, price zero or more | Check constraints |
| Referenced menu items are archived, not deleted | `PROTECT` foreign key |
| No lost status updates | Compare-and-set on `version` |

Published outbox rows are deleted after 7 days.

### 5.3 Order states
```mermaid
stateDiagram-v2
    [*] --> received
    received --> preparing
    received --> cancelled
    preparing --> ready
    ready --> served
    served --> [*]
    cancelled --> [*]
```
Transitions live in one table in the domain layer. The time of each change is stored and used for preparation time (`preparing` to `ready`).

---

## 6. Architecture

### 6.1 Structure
```text
backend/
  config/            settings, ASGI, URL and socket routing
  tawla/
    shared/          Money, LocalizedText, events, ports, outbox
    accounts/  menu/  ordering/  analytics/  realtime/
    container.py     composition root
  tests/             unit, application, integration, contract
frontend/
  src/app/           providers, router, themes
  src/shared/        api, realtime, i18n, ui
  src/features/      menu, cart, orders, tracking, kitchen, owner
  playwright/
deploy/              nginx, docker, compose
```
Each context has `presentation`, `application`, `domain` and `infrastructure` layers. `domain` uses only the standard library, `application` defines ports, and `infrastructure` implements them. `import-linter` enforces this in CI.

### 6.2 SOLID mapping
| Principle | Where |
|---|---|
| Single responsibility | `Order` owns transitions, `PriceCalculator` owns totals, consumers only translate messages |
| Open/closed | New transitions are table entries; new events are new `DomainEvent` classes |
| Liskov substitution | `ChannelsEventPublisher` and `InMemoryEventPublisher` are interchangeable |
| Interface segregation | `OrderReader` and `OrderWriter` are separate; the board needs only the reader |
| Dependency inversion | Use cases depend on `OrderRepository`, `EventPublisher` and `Clock`, never on Channels |

### 6.3 Order flow
```mermaid
sequenceDiagram
    participant C as Customer
    participant API
    participant DB as PostgreSQL
    participant D as Dispatcher
    participant R as Redis
    participant K as Kitchen
    C->>API: POST /api/orders/
    API->>DB: order, items and outbox row (one transaction)
    API-->>C: 201 Created
    D->>DB: read unpublished events
    D->>R: send to kitchen and dashboard groups
    R-->>K: order.placed
    K->>API: PATCH status
    API->>DB: status and outbox row (one transaction)
    D->>R: send to kitchen, order and dashboard groups
    R-->>C: order.status_changed
```
The dispatcher runs as its own process (`python manage.py dispatch_outbox --watch`).

### 6.4 Frontend
Server data lives in TanStack Query and the cart in Zustand. `useOrderSocket` owns connection, heartbeat, reconnect and deduplication. The socket factory is injected through context so that tests use a fake socket. Live events update the query cache.

---

## 7. User Experience

### 7.1 Direction
One brand, three themes:
| Theme | Audience | Direction |
|---|---|---|
| `customer` | Phones | Warm cream background, large food photos, one-thumb use, sticky cart bar |
| `kitchen` | Tablet or TV | Dark, high contrast, 24px or larger, readable from 2 metres |
| `owner` | Desktop | Light, simple, tables and charts |

### 7.2 Screens
| Audience | Screens |
|---|---|
| Customer | Menu with sticky category tabs, item sheet, cart, order placed and tracking |
| Kitchen | Login, live board, order detail |
| Owner | Menu manager, tables and QR sheet, sales, profile |

### 7.3 Wireframes
Customer menu:
```
+----------------------------+
| Cafe Nile   Table 7  [ع]   |
| [Hot][Cold][Food][Dessert] |
|----------------------------|
| [img]  Latte        45 EGP |
|        Espresso, milk  [+] |
| [img]  Cappuccino   50 EGP |
|        ...             [+] |
|----------------------------|
| [ View cart (3)   140 EGP ]|
+----------------------------+
```
Kitchen board:
```
+----------------------------------------------------+
| KITCHEN            (o) Live         12:41          |
|----------------------------------------------------|
| NEW (2)       | PREPARING (3)   | READY (1)        |
| #112 Table 7  | #109 Table 2    | #107 Table 5     |
| 2x Latte      | 1x Burger       | 2x Tea           |
| 1x Cake  3min | note: no onion  | [ Served ]       |
| [  START  ]   | [   READY   ]   |                  |
+----------------------------------------------------+
```
The tracking page is a vertical stepper with the current step pulsing.

### 7.4 States and behaviour
| Situation | Behaviour |
|---|---|
| Loading | Menu skeletons |
| Unknown table | "This QR code is no longer valid. Please ask the staff." |
| Sold out | Badge and disabled add button; if the item is in the cart, it is flagged and must be removed |
| Order confirmation | Shown only after the server confirms |
| Empty board | "No orders right now" |
| Rejected status change | Card returns to its column with a toast |
| Card movement | Columns keep their width; movement is animated unless reduced motion is requested |

### 7.5 Design tokens
```css
:root {
  --color-primary: #EA580C;   --color-primary-hover: #C2410C;
  --color-bg: #FFFBF5;        --color-surface: #FFFFFF;
  --color-text: #1C1917;      --color-muted: #78716C;     --color-border: #E7E5E4;
  --status-received: #2563EB; --status-preparing: #D97706;
  --status-ready: #16A34A;    --status-cancelled: #DC2626;
  --radius: 16px;
  --font-sans: "Tajawal", "Inter", system-ui, sans-serif;
}
[data-theme="kitchen"] { --color-bg: #0C0A09; --color-surface: #1C1917; --color-text: #FAFAF9; font-size: 1.25rem; }
```
White text on `#EA580C` has a contrast of about 3.6:1, so use it only for large or bold text, and use `#C2410C` behind normal-size text. Status is always shown with an icon and a label as well as colour.

### 7.6 Layout and RTL
The customer app targets 360 to 430px and uses a centred column on larger screens. The board targets 1024x768 and 1920x1080, and becomes one swipeable column on phones. Use logical CSS properties, mirror arrows and stepper direction, and format prices with `Intl.NumberFormat`.

---

## 8. Non-Functional Requirements

| ID | Requirement | Verified by |
|---|---|---|
| NFR-PERF-01 | An order reaches the kitchen screen within 1 second of confirmation (95th percentile) on the demo server | E2E timing |
| NFR-PERF-02 | Largest Contentful Paint of the menu is under 2.5 s on a simulated mid-range phone | Lighthouse CI |
| NFR-REL-01 | No committed order is missing from the board after a Redis, dispatcher or browser interruption | Integration and E2E tests |
| NFR-SEC-01 | Access tokens never appear in socket URLs; tickets are scoped, single-use and expire after 60 s; tokens are redacted from access logs | Consumer tests, nginx config |
| NFR-SEC-02 | Tenant isolation: staff can never read or receive another restaurant's data | API and consumer tests |
| NFR-SEC-03 | Rate limits on login, ordering (10/min per table) and tickets (30/min per client) | API tests |
| NFR-SEC-04 | Notes and menu text are rendered as plain text; uploads are validated | Tests |
| NFR-SEC-05 | Production uses HTTPS and WSS only, secure cookies and an allowed-origin check on sockets | Settings and consumer tests |
| NFR-OBS-01 | Structured logs carry a request or event ID; `/health` reports outbox lag | Tests |
| NFR-A11Y-01 | WCAG 2.1 AA; 7:1 contrast on the board; 48px targets; `aria-live="polite"` for tracking; reduced motion respected | axe, Lighthouse of at least 90 |
| NFR-MNT-01 | Backend coverage of at least 85% overall and 95% on `domain` and `application`; 80% for frontend stores, hooks and formatters | CI gate |
| NFR-MNT-02 | ruff, mypy, import-linter, ESLint and `tsc` pass | CI gate |

---

## 9. Verification
| Level | Scope |
|---|---|
| Unit | State machine (every pair of statuses), Money, LocalizedText, price calculation |
| Application | Use cases with fakes, `InMemoryEventPublisher` and a fixed clock |
| Integration | Repositories, outbox and API on real PostgreSQL; consumers with `WebsocketCommunicator` |
| Contract | Event schema, and absence of locale-dependent text |
| Component and hook | Every screen state; reconnect, deduplication and rollback with a fake socket |
| End to end | Two browser contexts: an English customer and an Arabic kitchen |
| Visual | Screenshots in both languages for all three themes |

---

## 10. Delivery

**Pipeline.** Pull requests run lint, type checks, import rules, tests, coverage and translation checks. A merge to `main` builds images, pushes them to GHCR, deploys over SSH, runs migrations, then runs a smoke test that opens a real WebSocket, with rollback on failure.

**Configuration.** `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DATABASE_URL`, `REDIS_URL`, `CORS_ALLOWED_ORIGINS`, `JWT_SIGNING_KEY`, `REALTIME_TICKET_KEY`, `PUBLIC_BASE_URL`, `SENTRY_DSN` (optional).

**Milestones**
| Milestone | Outcome | Issues |
|---|---|---|
| M1 Foundation | One-command stack and CI | `TWL-01` to `TWL-04` |
| M2 Domain and menu | Tested domain, staff login, menu and table APIs | `TWL-05` to `TWL-11` |
| M3 Ordering and real time | Orders flow from API to sockets | `TWL-12` to `TWL-17` |
| M4 User interfaces | Customer, kitchen and owner apps | `TWL-18` to `TWL-30` |
| M5 Quality and delivery | Public live demo | `TWL-31` to `TWL-35` |

**Acceptance.** The MVP is accepted when every "must" requirement passes its tests, CI is green, a live HTTPS demo has a QR code that a client can scan, and the README has an event-flow diagram, Arabic and English screenshots, and a recording of a phone ordering while the kitchen screen updates.

---

## 11. Traceability
| Requirements | Issues |
|---|---|
| FR-AUTH | TWL-07, TWL-18 |
| FR-MENU | TWL-08, TWL-09, TWL-10, TWL-21, TWL-27 |
| FR-TBL | TWL-08, TWL-11, TWL-28 |
| FR-ORD | TWL-06, TWL-12, TWL-13, TWL-15, TWL-22, TWL-23 |
| FR-RT | TWL-14, TWL-16, TWL-17, TWL-19 |
| FR-KIT | TWL-15, TWL-25, TWL-26 |
| FR-TRK | TWL-15, TWL-24 |
| FR-ANL | TWL-29, TWL-30 |
| FR-I18N | TWL-05, TWL-18, TWL-32 |
| NFR | TWL-01 to TWL-04, TWL-20, TWL-31 to TWL-35 |
