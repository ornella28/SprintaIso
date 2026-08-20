# SprintaIso API Structure Plan

## Option A --- Customer Portal with External Operational System

**Status:** Proposed team architecture\
**Purpose:** Define a clear API structure for the internship prototype
while avoiding assumptions about Sprinta's internal staff workflow.

------------------------------------------------------------------------

## 1. Architectural decision

We propose **Option A**:

> SprintaIso is the forest owner's window into business data, not the
> system where company staff perform the operational work.

Deals, deal status, timber measurements, costs, documents, and payments
are assumed to originate in another company system.

Because we do not have access to that external system during the
internship, **seed/test data will simulate synchronized external data**.
This allows us to build and demonstrate the customer portal without
inventing an unconfirmed staff workflow.

### Production concept

``` text
Company operational system
        ↓
Authenticated integration / sync
        ↓
SprintaIso database
        ↓
SprintaIso customer API
        ↓
Customer portal
```

### Internship prototype

``` text
Seed / test data
        ↓
SprintaIso database
        ↓
Customer API
        ↓
Customer portal
```

------------------------------------------------------------------------

## 2. Core API principles

1.  **Customer data is mostly read-only.**\
    Customers can view operational information but cannot create deals,
    change deal status, or register payments.

2.  **Customer writes are deliberately limited.**\
    Normal writes are profile updates, bank-account updates, and
    customer messages.

3.  **The source of truth remains external.**\
    SprintaIso stores a synchronized representation of business records
    instead of creating a competing operational workflow.

4.  **Customer identity comes from authentication.**\
    The backend derives the customer from the authenticated user/token
    rather than trusting a customer ID supplied by the browser.

5.  **Integration is separated from browser roles.**\
    Machine-to-machine synchronization uses a service credential, not an
    `ADMIN` user's browser token.

6.  **Responses and errors are consistent.**\
    All endpoints should follow shared validation, pagination, and error
    conventions.

------------------------------------------------------------------------

## 3. Proposed API structure

``` text
/api/v1
├── /auth
│   ├── POST /login
│   ├── POST /refresh
│   ├── POST /logout
│   └── GET  /me
│
├── /customer
│   ├── GET   /profile
│   ├── PATCH /profile
│   └── PUT   /bank-account
│
├── /deals
│   ├── GET /
│   ├── GET /:dealId
│   ├── GET /:dealId/events
│   ├── GET /:dealId/timber
│   ├── GET /:dealId/costs
│   ├── GET /:dealId/documents
│   └── GET /:dealId/payments
│
├── /messages
│   ├── GET  /deals/:dealId
│   └── POST /deals/:dealId
│
├── /config
│   └── GET /
│
├── /health
│   └── GET /
│
└── /integration
    ├── PUT /customers/:externalCustomerId
    ├── PUT /properties/:externalPropertyId
    ├── PUT /deals/:externalDealId
    ├── PUT /deals/:externalDealId/events
    ├── PUT /deals/:externalDealId/timber
    ├── PUT /deals/:externalDealId/documents
    └── PUT /deals/:externalDealId/payments
```

------------------------------------------------------------------------

## 4. Customer-facing endpoints

### 4.1 Authentication

Authentication establishes who the user is.

``` text
POST /api/v1/auth/login
POST /api/v1/auth/refresh
POST /api/v1/auth/logout
GET  /api/v1/auth/me
```

`GET /auth/me` should return the authenticated user's identity and role.
This allows the frontend to restore the real user after a page refresh
instead of reconstructing incomplete user information from the JWT.

### 4.2 Customer profile

The customer may manage personal portal information:

``` text
GET   /api/v1/customer/profile
PATCH /api/v1/customer/profile
PUT   /api/v1/customer/bank-account
```

This data is intentionally separated from operational deal data.

### 4.3 Deals

Deals are **read-only for customers**.

``` text
GET /api/v1/deals
GET /api/v1/deals/:dealId
GET /api/v1/deals/:dealId/events
GET /api/v1/deals/:dealId/timber
GET /api/v1/deals/:dealId/costs
GET /api/v1/deals/:dealId/documents
GET /api/v1/deals/:dealId/payments
```

The API must return only resources belonging to the authenticated
customer.

------------------------------------------------------------------------

## 5. Ownership and authorization

The browser should not choose which customer it represents.

For example:

``` http
GET /api/v1/deals
Authorization: Bearer <customer-token>
```

The backend should resolve:

``` text
token
  ↓
userId
  ↓
customerId
  ↓
query only that customer's records
```

For a request such as:

``` http
GET /api/v1/deals/:dealId
```

the backend must verify that the requested deal belongs to the
authenticated customer before returning it.

The same ownership rule applies to events, timber, costs, documents,
payments, and messages associated with a deal.

------------------------------------------------------------------------

## 6. Customer writes

Under Option A, customers may perform a small number of writes:

``` text
PATCH /api/v1/customer/profile
PUT   /api/v1/customer/bank-account
POST  /api/v1/messages/deals/:dealId
```

They should **not** be able to perform operational writes such as:

``` text
POST   /api/v1/deals
PATCH  /api/v1/deals/:dealId/status
POST   /api/v1/deals/:dealId/payments
DELETE /api/v1/deals/:dealId
```

Those operations would move SprintaIso toward **Option B**, where the
application becomes the company's operational business system.

------------------------------------------------------------------------

## 7. Integration boundary

In production, operational data needs a controlled path into SprintaIso.

We propose a separate `/integration` API for **machine-to-machine
synchronization**.

Example:

``` http
PUT /api/v1/integration/deals/SB-2026-0001
Authorization: Bearer <service-credential>
```

This endpoint should use service authentication rather than a normal
`ADMIN` browser session.

Using `PUT` with a stable external identifier supports **idempotent
synchronization**: if the external system sends the same record again,
SprintaIso can update the existing record instead of creating a
duplicate.

Conceptually:

``` text
External system
      ↓
service authentication
      ↓
validate incoming data
      ↓
upsert synchronized record
      ↓
SprintaIso database
```

For the internship prototype, we do not need to build the entire
integration immediately. Seed/test data can continue to represent the
external source.

------------------------------------------------------------------------

## 8. Internal UUIDs and external IDs

SprintaIso should keep its UUID as the internal primary key while also
storing stable identifiers from the source system.

``` text
External company record ID
        ↓
externalId (unique)
        ↓
SprintaIso UUID (internal primary key)
```

The existing `Deal.externalId` concept fits Option A well.

Other synchronized resources may also need external IDs once an actual
source-system contract is available.

------------------------------------------------------------------------

## 9. Synchronization timestamp

Because SprintaIso displays information originating elsewhere, data
freshness matters.

Synchronized records should keep a timestamp such as:

``` text
syncedAt
```

The frontend can optionally display this in a user-friendly way:

``` text
Senast uppdaterad 09:00
```

This makes it clearer to customers that they are viewing synchronized
information.

------------------------------------------------------------------------

## 10. API response conventions

### Paginated collections

Example:

``` http
GET /api/v1/deals?page=1&limit=20&status=ONGOING
```

Response:

``` json
{
  "data": [
    {
      "id": "uuid",
      "externalId": "SB-2026-0001",
      "title": "Gallring Granliden östra",
      "status": "ONGOING"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 42,
    "totalPages": 3
  }
}
```

### Errors

All API errors should use the same structure:

``` json
{
  "error": "Affären hittades inte.",
  "code": "NOT_FOUND",
  "statusCode": 404
}
```

Validation errors may additionally contain a `details` field.

A consistent error contract allows the frontend to use one reliable
error-handling function.

------------------------------------------------------------------------

## 11. Suggested backend organization

As the project grows, separate routes, middleware, and business logic:

``` text
routes/
  auth.ts
  customer.ts
  deals.ts
  messages.ts
  integration.ts

middleware/
  auth.ts
  customerOwnership.ts
  serviceAuth.ts
  validate.ts

services/
  customerService.ts
  dealService.ts
  messageService.ts
  integrationService.ts
```

The intended flow should be:

``` text
HTTP request
    ↓
route
    ↓
authentication / authorization
    ↓
validation
    ↓
service
    ↓
Prisma / database
    ↓
response
```

Routes should mainly validate input, call a service, and return a
response. Business rules and synchronization logic should move into
services as the project grows.

------------------------------------------------------------------------

## 12. Implementation plan

### Phase 1 --- Stabilize the customer portal

Focus on the API we already need:

-   authentication and `GET /auth/me`
-   customer profile
-   deals and deal details
-   payments
-   messages
-   strict customer ownership checks
-   UUID parameter validation
-   consistent API errors
-   pagination/filtering where needed

### Phase 2 --- Demonstrate the integration architecture

Implement one prototype integration endpoint, for example:

``` text
PUT /api/v1/integration/deals/:externalDealId
```

Protect it with service authentication and use `externalId` to
demonstrate idempotent synchronization.

### Phase 3 --- Extend integration if required

If needed later, add synchronization for:

-   customers
-   properties
-   deal events
-   timber data
-   documents
-   payments

The exact endpoints should be finalized only when the real
external-system requirements are known.

------------------------------------------------------------------------

## 13. What to do with the current admin area

We do not need to delete existing admin functionality immediately,
especially if it is useful for development and demos.

However, under Option A we should **avoid expanding it into a complete
operational deal-management system** unless that becomes a confirmed
requirement.

Existing create-deal functionality can be documented as
**prototype/development tooling**, rather than assumed production
behavior.

------------------------------------------------------------------------

## 14. Decision summary

### Recommended assumption

SprintaIso is currently designed as a **customer-facing portal**.

Operational business data is assumed to originate from an external
company system. Because that integration is unavailable during
development, seeded/test data simulates synchronized external data.

### Most important architectural rule

> There should be one owner of the operational business truth.

SprintaIso should receive and present that data rather than creating a
second browser-based workflow that independently modifies the same
deals, statuses, measurements, and payments.

### Future flexibility

Choosing Option A now does **not** prevent the application from evolving
toward Option B later.

If Sprinta eventually confirms that company staff should work directly
inside SprintaIso, we can retain the authentication, database models,
services, and customer API and add a dedicated staff workflow.

This lets us build what we can justify today without locking the project
into assumptions we cannot currently verify.

------------------------------------------------------------------------

## 15. Open questions / assumptions

The following should remain explicitly documented rather than guessed:

-   What the real source system is.
-   How synchronization will be triggered.
-   Which service-authentication mechanism will be used in production.
-   Which synchronized resources require external IDs.
-   How company-side message handling should work.
-   Document-storage requirements.
-   Audit and retention requirements.
-   Whether SprintaIso will eventually need a full staff workflow.

These points can be refined if/when the team receives confirmed business
requirements.
