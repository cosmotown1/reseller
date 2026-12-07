# Cosmotown Reseller API v2.25

This document is the canonical public reference for the Cosmotown Reseller domain APIs. It documents the v2.25 endpoints used for domain-related reseller integrations.


## Versioning

- The examples in this document target the **v2.25** API. Paths include the `/v2.25/` segment.
- When newer versions are released we will publish a changelog and migration notes.

## Authentication

All endpoints require an API key provided in the `x-api-key` header unless explicitly noted. Keep your API key private and never embed it in public client-side code.

Example (curl):

```bash
curl -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  https://cosmotown.com/api/reseller/v2.25/domain/check
```

## Docs site and Postman collection

- Browsable reference: https://cosmotown1.github.io/reseller/ (read-only; it does not send API requests).
- Postman collection: [cosmotown-reseller-v2.25.postman_collection.json](https://cosmotown1.github.io/reseller/cosmotown-reseller-v2.25.postman_collection.json)

To run requests from Postman, import the collection, create an environment with a variable named `apiKey` set to your key, and select that environment. The collection sends the key in the `x-api-key` header and uses the production `baseUrl`.

## Table of Contents

- [Supported TLDs](#supported-tlds)
- [API Overview](#api-overview)
- [APIs](#apis)
  - [Health](#health)
  - [Ping](#ping)
  - [Domain Check](#domain-check)
  - [Domain Register](#domain-register)
    - [Async Request (Recommended)](#async-request)
    - [Async Request with Name Servers](#async-request-with-name-servers)
    - [Sync Request](#sync-request)
    - [Domain Registration with Contact Information](#domain-registration-with-contact-information)
  - [Job Status](#job-status)
  - [Domain Status](#domain-status)
  - [Domain Info](#domain-info)
  - [Get Domain Auth Code](#get-domain-auth-code)
  - [Domain Lock](#domain-lock)
  - [Domain Unlock](#domain-unlock)
  - [Change Domain Name Servers](#change-domain-name-servers)
  - [Domain Contact Update](#domain-contact-update)
  - [Get Default Contact Information](#get-default-contact-information)
  - [Update Default Contact Information](#update-default-contact-information)
  - [Fetch Domain Contacts](#fetch-domain-contacts)
  - [Get My Domains](#get-my-domains)
  - [Get Account Balance](#get-account-balance)
  - [Get TLD Prices](#get-tld-prices)
  - [Get TLD Product Information](#get-tld-product-information)
  - [Get Domain DNS Settings](#get-domain-dns-settings)
  - [Save Domain DNS Settings](#save-domain-dns-settings)
  - [Change Domain Options](#change-domain-options)
  - [Domain Renewal](#domain-renewal)
  - [Domain Transfer](#domain-transfer)
  - [Domain Transfer-Out](#domain-transfer-out)
- [Quick start](#quick-start)
  - [Typical Integration Workflow](#typical-integration-workflow)
  - [API Design Principles](#api-design-principles)
  - [Naming and formatting conventions](#naming-and-formatting-conventions)
  - [Rate limiting and throttling](#rate-limiting-and-throttling)
  - [Asynchronous Processing](#asynchronous-processing)
  - [How to handle errors](#how-to-handle-errors)
  - [Common result codes](#common-result-codes)
  - [Validation](#validation)
- [Notes](#notes)
- [Support](#support)
- [Changelog](#changelog)
- [FAQ & Troubleshooting](#faq-troubleshooting)

---

## Supported TLDs

The active TLD catalog can change as registry configuration changes. Use
`GET /v2.25/tld/products` to retrieve the current supported TLD list before
building a price request.

---

## API Overview

The Reseller API is organized around common domain management workflows.
Core capabilities include:

#### Base URL

https://cosmotown.com/api/reseller/

#### General

- `GET /health` (no auth)
- `GET /ping`

#### Registration

- `POST /v2.25/domain/check`
- `POST /v2.25/domain/register`
- `GET /v2.25/domain/jobs/{jobId}`
- `GET /v2.25/domain/status/{domain}`

#### Domain Management

- `POST /v2.25/domain/info`
- `GET /v2.25/domain/authcode?domain={domain}`
- `POST /v2.25/domain/lock`
- `POST /v2.25/domain/unlock`
- `POST /v2.25/domain/change-nameserver`
- `GET /v2.25/domain/list`
- `POST /v2.25/domain/options`
- `GET /v2.25/domain/dns-settings`
- `POST /v2.25/domain/dns-settings`

#### Account / Customer

- `GET /v2.25/account/balance`
- `GET /v2.25/tld/price`
- `GET /v2.25/tld/products`

#### Contacts

- `POST /v2.25/domain/contacts/save`
- `GET /v2.25/domain/contacts/{domain}`
- `GET /v2.25/domain/contacts/default`
- `POST /v2.25/domain/contacts/default`

#### Renewal

- `POST /v2.25/domain/renew`

#### Transfer-In

- `POST /v2.25/domain/transfer`

#### Transfer-Out

- `GET /v2.25/domain/transfer-out`

# APIs

## Health

#### Request

```http
GET /health
```

#### Example response

```json
{
  "status": "ok"
}
```


## Ping

#### Request

```http
GET /ping
x-api-key: YOUR_API_KEY
```

#### Example response

```json
{
  "status": "ok",
  "ip": "your.server.ip.address",
  "server_time": "2026-04-07T16:57:16.989Z"
}
```

---

## Domain Check

#### Request

```http
POST /v2.25/domain/check
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example1123.com"
}
```

#### Parameters
- **domain**: string — *required*. The fully qualified domain name to check (example: "example.com").


#### Example response

```json
{
  "success": true,
  "data": {
    "data": [
      {
        "name": "example1123.com",
        "available": false
      }
    ],
    "result": {
      "code": 1000,
      "message": "Command completed successfully"
    }
  }
}
```

---
## Domain Register

### Async Request

```http
POST /v2.25/domain/register
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example-doc-20260407-01.com",
  "years": 1
}
```

#### Parameters
Common request fields (single-item or per-item in `items`):

- **domain**: string — *required*. The fully qualified domain name to register.
- **idn_language**: string — *optional*. Verisign IDN language tag. Required for IDN (Punycode) registrations handled by Verisign; omit for ordinary ASCII registrations. See the [Verisign IDN registration guide](docs/guides/idn-registration.md) for request examples, valid tags, and language-specific restrictions.
- **years**: integer — *required*. Number of years to register (registry limits may apply).
- **ns**: array[string] — *optional*. Name servers to set for the domain (e.g., `["ndns1.cosmotown.com", "ndns2.cosmotown.com"]`).
- **contact_info**: object — *optional*. Contact objects (`registrant`, `administrative`, `technical`, `billing`) with standard contact fields (firstName, lastName, email, phone, address1, city, state, zip, country).
- **options**: object — *optional*. Registration options such as `enable_private_whois` and `enable_auto_billing`.
- **sync**: boolean — *optional*. When `true`, request attempts synchronous processing and returns per-item `result` entries.
- **items**: array[object] — *optional*. Batch registration format; each item accepts the same fields as above.

#### Example response (async)

```json
{
  "success": true,
  "status": "processing",
  "jobId": "216"
}
```

### Async Request with Name Servers
Recommended for New Integrations.

```http
POST /v2.25/domain/register
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "items": [
    {
      "domain": "example12470.com",
      "years": 1,
      "ns": [
        "ndns1.cosmotown.com",
        "ndns2.cosmotown.com"
      ]
    }
  ]
}
```

#### Example response (async)

```json
{
  "success": true,
  "status": "processing",
  "jobId": "51040"
}
```

---

### Sync Request

```http
POST /v2.25/domain/register
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example1123.com",
  "years": 1,
  "sync": true
}
```

#### Example response (sync error)

```json
{
  "success": false,
  "result": [
    {
      "success": false,
      "result": {
        "code": 2302,
        "message": "Domain already exists",
        "description": "Command failed; object exists"
      }
    }
  ]
}
```

For a synchronous batch with at least one successful item and one failed item, the
top-level `success` value is `true`, while the HTTP status is `207 Multi-Status`.
Inspect each entry in `result`; failed items remain individually
`"success": false`.

If every item in a synchronous request fails with `INSUFFICIENT_FUNDS`, the HTTP status
is `402 Payment Required`. Top up the account before retrying.

#### Example response (sync success)

```http
POST /v2.25/domain/register
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example12471.com",
  "years": 1,
  "sync": true
}
```

```json
{
  "success": true,
  "result": [
    {
      "success": true,
      "result": {
        "code": 1000,
        "message": "Command completed successfully",
        "description": "Command completed successfully"
      },
      "data": {
        "reseller_order_id": "472",
        "customer_id": "101",
        "reseller_customer_id": "1",
        "domain": "example12471.com",
        "action": "createDomain",
        "status": "processing",
        "processed": false,
        "price": "9.50",
        "total_price": "9.50",
        "years": 1,
        "domain_created": "2026-06-24T04:41:54Z",
        "domain_expires": "2027-06-24T04:41:54Z",
        "created": "2026-06-24T04:41:54.890Z",
        "updated": "2026-06-24T04:41:54.890Z",
        "payment_status": "completed",
        "ns": [],
        "customer_product_id": null,
        "order_id": null,
        "invoice_id": null,
        "contacts": {},
        "item_num": 1,
        "options": null
      }
    }
  ]
}
```

---

### Domain Registration with Contact Information

#### Request

```http
POST /v2.25/domain/register
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example12473.com",
  "years": 1,
  "ns": [
    "ndns1.cosmotown.com",
    "ndns2.cosmotown.com"
  ],
  "contact_info": {
    "registrant": {
      "firstName": "John",
      "lastName": "Doe",
      "company": "Example Corp",
      "phone": "+1.5551234567",
      "extension": "123",
      "fax": "+1.5551234568",
      "city": "New York",
      "state": "NY",
      "zip": "10001",
      "country": "US",
      "email": "john.doe@example.com",
      "address1": "123 Main St",
      "address2": "Suite 456"
    },
    "administrative": {
      "firstName": "Jane",
      "lastName": "Smith",
      "company": "Example Corp",
      "phone": "+1.5559876543",
      "city": "New York",
      "state": "NY",
      "zip": "10001",
      "country": "US",
      "email": "jane.smith@example.com",
      "address1": "123 Main St"
    },
    "technical": {
      "firstName": "Bob",
      "lastName": "Johnson",
      "company": "Tech Support Inc",
      "phone": "+1.5555555555",
      "city": "Los Angeles",
      "state": "CA",
      "zip": "90210",
      "country": "US",
      "email": "bob.johnson@example.com",
      "address1": "456 Tech Blvd"
    },
    "billing": {
      "firstName": "Alice",
      "lastName": "Brown",
      "company": "Billing Dept",
      "phone": "+1.5551112222",
      "city": "Chicago",
      "state": "IL",
      "zip": "60601",
      "country": "US",
      "email": "alice.brown@example.com",
      "address1": "789 Finance Ave"
    }
  },
  "options": {
    "enable_private_whois": true,
    "enable_auto_billing": true
  }
}
```

#### Response

> The response format is identical to the Async or Sync registration examples shown above, depending on whether the request is submitted asynchronously or with `"sync": true`.

---
## Job Status

The Job Status API returns the current status and final result of asynchronous domain operations initiated through supported domain APIs.

#### Current Endpoint

```http
GET /v2.25/domain/jobs/{jobId}
x-api-key: YOUR_API_KEY
```

#### Parameters
- **jobId**: string — *required* (path). Identifier returned by async registration requests. Use this value with `GET /v2.25/domain/jobs/{jobId}` to retrieve processing results.

The outer `state` shows where the job is in processing. Use the `success`,
`data.status`, and `data.processed` values in each `result` entry to understand the
domain operation.

Errors:
- `400` — the `jobId` is invalid.
- `401` — missing or invalid API key.
- `403` — the job does not belong to the calling customer.
- `404` — the job was not found (`Job not found`).

When a registration initially failed but a recovery operation later completed it,
the job response is refreshed from the final order. The result is returned with
`success: true` and `data.status: "completed"` instead of preserving the original
failure flag.


#### Example response

```json
{
  "jobId": "216",
  "state": "completed",
  "result": [
    {
      "success": false,
      "result": {
        "code": 2302,
        "message": "Domain already exists",
        "description": "Command failed; object exists"
      }
    }
  ],
  "createdAt": 1775582512847,
  "processedAt": 1775582512854,
  "finishedAt": 1775582515224
}
```

#### Example request (job success)

```http
GET /v2.25/domain/jobs/51040
x-api-key: YOUR_API_KEY
```

```json
{
  "jobId": "51040",
  "state": "completed",
  "result": [
    {
      "success": true,
      "result": {
        "code": 1000,
        "message": "Command completed successfully",
        "description": "Command completed successfully"
      },
      "data": {
        "reseller_order_id": "471",
        "customer_id": "101",
        "reseller_customer_id": "1",
        "domain": "example12470.com",
        "action": "createDomain",
        "status": "completed",
        "processed": true,
        "price": "9.50",
        "total_price": "9.50",
        "years": 1,
        "domain_created": "2026-06-24T04:40:59.000Z",
        "domain_expires": "2027-06-24T04:40:59.000Z",
        "created": "2026-06-24T04:40:58.977Z",
        "updated": "2026-06-24T04:40:59.100Z",
        "payment_status": "completed",
        "ns": [
          "ndns1.cosmotown.com",
          "ndns2.cosmotown.com"
        ],
        "customer_product_id": "17564",
        "order_id": "78718",
        "invoice_id": "15157",
        "contacts": {},
        "item_num": 1,
        "options": null
      }
    }
  ],
  "createdAt": 1782276058972,
  "processedAt": 1782276058973,
  "finishedAt": 1782276059059
}
```

---

## Domain Status

> **Recommendation:** For asynchronous registration requests, query the **Job Status API** (`GET /v2.25/domain/jobs/{jobId}`) for job progress. Use the Domain Status API to fetch the latest stored order state; batch lookup is also available.

#### Request

```http
GET /v2.25/domain/status/example1123.com
x-api-key: YOUR_API_KEY
```

#### Parameters 

- **domain**: string — *required* (path). The domain to query.

#### Example response

```json
{
  "success": true,
  "data": {
    "reseller_order_id": "153",
    "domain": "example1123.com",
    "action": "createDomain",
    "status": "failed",
    "processed": false,
    "years": 1,
    "price": "7.10",
    "total_price": "7.10",
    "domain_created": null,
    "domain_expires": null,
    "payment_status": "pending",
    "ns": null,
    "customer_product_id": null,
    "order_id": null,
    "invoice_id": null,
    "whois_privacy": null,
    "locked": null,
    "auto_billing": null,
    "domain_registry_roid": null,
    "created": "2026-04-07T17:21:27.655Z",
    "updated": "2026-04-07T17:21:29.990Z"
  }
}
```

#### Example response (success)

```http
GET /v2.25/domain/status/example12470.com
x-api-key: YOUR_API_KEY
```

```json
{
  "success": true,
  "data": {
    "reseller_order_id": "471",
    "domain": "example12470.com",
    "action": "createDomain",
    "status": "completed",
    "processed": true,
    "years": 1,
    "price": "9.50",
    "total_price": "9.50",
    "domain_created": "2026-06-24T04:40:59.000Z",
    "domain_expires": "2027-06-24T04:40:59.000Z",
    "payment_status": "completed",
    "ns": [
      "ndns1.cosmotown.com",
      "ndns2.cosmotown.com"
    ],
    "customer_product_id": "17564",
    "order_id": "78718",
    "invoice_id": "15157",
    "whois_privacy": false,
    "locked": false,
    "auto_billing": false,
    "domain_registry_roid": "143845493_DOMAIN_COM-VRSN",
    "created": "2026-06-24T04:40:58.977Z",
    "updated": "2026-06-24T04:40:59.100Z"
  }
}
```

---
## Domain Info

The Domain Info API retrieves the latest registry information for a domain, including its status, name servers, contacts, important dates, and classification.

#### Request

```http
POST /v2.25/domain/info
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example12470.com"
}
```

#### Parameters
- **domain**: string — *required*. The fully qualified domain name to query information for.
- **fromDatabase**: boolean — *optional*, default `false`. Set to `true` in the JSON body or query string to use the customer's stored domain and order data instead of querying the registry.

#### Default behavior (live registry lookup)

By default, Domain Info checks that the calling customer owns the domain, then requests a live registry lookup. It waits up to 15 seconds for a result, which may be reused for up to 60 seconds. See [Rate limiting and throttling](#rate-limiting-and-throttling) for pending-lookup limits.

If the lookup has not finished within 15 seconds, the API returns `success: true`, `data: null`, and `classification: "unknown"`. Poll again shortly.

During a deployment, POST requests to this endpoint—including stored-data lookups—return HTTP `503` with `code: "DEPLOYMENT_LOCKED"`. Retry after the deployment completes.

#### Stored-data lookup

The response shape is the same, but registry-only fields are empty:

- `status` is `[]`, `contacts.administrative`, `contacts.technical`, and `contacts.billing` are `null`, `registrant` is `null`, `transferredAt` is `null`, `authInfoRequired` is `null`.
- `result` is `null`.
- `roid` is the registry ROID stored on the order. `name`, `nameServers`, `createdAt`, `expiresAt`, and `updatedAt` come from the order.
- `classification` is `managed_here`.

Which record is used, for the calling customer:

- The domain is in the customer's product records: the response uses the latest order for the domain. If no order exists, it uses the product record: `roid` and `expiresAt` come from the product, `nameServers` is `[]`, and `createdAt` and `updatedAt` come from the product. If the latest order failed and was later recovered, the recovered order is used.
- The domain is not in product records, but the latest order is `completed`: the response uses that order.
- The domain is not in product records and the latest order is not `completed` (for example `processing` or `failed`): HTTP `409` with `success: false` and `code: "REGISTRATION_NOT_COMPLETED"`. Retry after registration completes.
- The domain is neither a product nor an order for this customer: HTTP `403` with `success: false` and `code: "UNAUTHORIZED_ACCESS"`.

#### Example response (stored-data lookup)

```json
{
  "success": true,
  "data": {
    "name": "example12470.com",
    "roid": "143845493_DOMAIN_COM-VRSN",
    "status": [],
    "registrant": null,
    "contacts": {
      "administrative": null,
      "technical": null,
      "billing": null
    },
    "nameServers": [
      "NDNS1.COSMOTOWN.COM",
      "NDNS2.COSMOTOWN.COM"
    ],
    "createdAt": "2026-06-24T04:40:59Z",
    "expiresAt": "2027-06-24T04:40:59Z",
    "updatedAt": "2026-06-24T04:40:59Z",
    "transferredAt": null,
    "authInfoRequired": null
  },
  "result": null,
  "classification": "managed_here"
}
```

#### Example response (default live registry lookup, locked domain)

```json
{
  "success": true,
  "data": {
    "name": "example12470.com",
    "roid": "143845493_DOMAIN_COM-VRSN",
    "status": [
      {
        "value": "clientDeleteProhibited",
        "lang": "en"
      },
      {
        "value": "clientTransferProhibited",
        "lang": "en"
      },
      {
        "value": "clientRenewProhibited",
        "lang": "en"
      },
      {
        "value": "clientUpdateProhibited",
        "lang": "en"
      }
    ],
    "contacts": {},
    "nameServers": [
      "NDNS1.COSMOTOWN.COM",
      "NDNS2.COSMOTOWN.COM"
    ],
    "createdAt": "2026-06-24T04:40:59Z",
    "expiresAt": "2027-06-24T04:40:59Z",
    "updatedAt": "2026-06-24T04:56:45Z",
    "authInfoRequired": false
  },
  "result": {
    "code": 1000,
    "message": "Command completed successfully"
  },
  "classification": "managed_here"
}
```

#### Example response (unlocked domain)

```json
{
  "success": true,
  "data": {
    "name": "example12470.com",
    "roid": "143845493_DOMAIN_COM-VRSN",
    "status": [
      {
        "value": "ok",
        "lang": "en"
      }
    ],
    "contacts": {},
    "nameServers": [
      "NDNS1.COSMOTOWN.COM",
      "NDNS2.COSMOTOWN.COM"
    ],
    "createdAt": "2026-06-24T04:40:59Z",
    "expiresAt": "2027-06-24T04:40:59Z",
    "updatedAt": "2026-06-24T05:00:11Z",
    "authInfoRequired": false
  },
  "result": {
    "code": 1000,
    "message": "Command completed successfully"
  },
  "classification": "managed_here"
}
```

---

## Get TLD Prices

Returns active live-phase TLD prices for the authenticated customer. An active customer-specific price overrides the system price; otherwise the system price is returned.

#### Request

```http
GET /v2.25/tld/price?tlds=com,net&product_type=registration&years=1,2
x-api-key: YOUR_API_KEY
```

#### Query parameters

- **tld** or **tlds**: string — *optional*. One TLD or a comma-separated list. A leading dot is optional.
- **product_type**: string — *optional*. One product type or a comma-separated list, such as `registration`, `renewal`, or `transfer`.
- **year** or **years**: integer — *optional*. One year value or a comma-separated list of positive integers.

Filters accept comma-separated values or a single value. Use lowercase product types in requests. A leading dot is accepted for compatibility but is not required in TLD values. Prices are resolved per authenticated customer: an active customer-specific price is preferred when it exists, and the active system price is used as fallback. Results contain one row per TLD, product type, and registration year. The registration year is the key under each product type. System-priced rows contain `price`. Customer-overridden rows additionally contain `customPrice: true` and `originalPrice`, which is the system price before the override.

#### Example response (system price)

```json
{
  "success": true,
  "data": {
    "com": {
      "registration": {
        "1": {
          "price": 7.5
        }
      }
    }
  }
}
```

#### Example response (customer override)

```json
{
  "success": true,
  "data": {
    "com": {
      "registration": {
        "1": {
          "price": 7.5,
          "customPrice": true,
          "originalPrice": 9.5
        }
      }
    }
  }
}
```

#### Validation errors

Invalid filter values return HTTP `400`. Missing authentication returns HTTP `401`.

## Get TLD Product Information

Returns the catalog values used to construct targeted price requests. It provides active TLD names, product types, and the maximum years accepted for each supported product type.

#### Request

```http
GET /v2.25/tld/products
x-api-key: YOUR_API_KEY
```

This endpoint does not require query parameters. For v2.25, the public catalog is currently fixed and limited to TLDs `com` and `net` and product types `registration`, `renewal`, and `transfer`. The catalog will expand after additional v2 registry integrations are completed.

#### Example response

```json
{
  "success": true,
  "data": {
    "tlds": ["com", "net"],
    "product_types": ["registration", "renewal", "transfer"],
    "max_years_by_product_type": {
      "registration": 10,
      "renewal": 10,
      "transfer": 1
    }
  }
}
```

The response is a catalog for constructing a targeted request to `GET /v2.25/tld/price`. `tlds` is the list of allowed TLD values, and `product_types` is the list of allowed product filters. Use `max_years_by_product_type` to validate the `years` value before requesting prices.

Common year guidance:

- `registration`: maximum `10` years.
- `renewal`: maximum `10` years.
- `transfer`: maximum `1` year because a transfer generally extends the registration by one year.

The maximum is a product-level validation limit; a specific TLD or registry may support fewer years. Missing authentication returns HTTP `401`.

## Get Domain Auth Code

Returns the authorization code stored for a domain owned by the authenticated customer. The API verifies domain ownership before returning the code.

#### Request

```http
GET /v2.25/domain/authcode?domain=example12470.com
x-api-key: YOUR_API_KEY
```

#### Query parameters

- **domain**: string — *required*. The fully qualified domain name whose authorization code should be retrieved.

#### Example response

```json
{
  "success": true,
  "data": {
    "domain": "example12470.com",
    "authCode": "AUTH-123"
  }
}
```

#### Behavior and errors

- The domain is normalized to lowercase before validation and lookup.
- The authenticated customer must own the domain through the reseller account.
- Missing or invalid domains return HTTP `400`.
- Missing authentication returns HTTP `401`.
- A domain owned by another customer returns HTTP `403`.
- A domain without a stored authorization code returns HTTP `404`.

#### Example error response

```json
{
  "success": false,
  "error": "Unauthorized: customer does not own this domain",
  "code": "UNAUTHORIZED_ACCESS"
}
```

---

## Domain Lock

Adds client lock statuses to a domain at the registry. If `status` is omitted, the API
adds the four supported client-prohibited statuses. If `status` is supplied, only the
listed statuses are added; other statuses already on the domain are left unchanged.

#### Request

```http
POST /v2.25/domain/lock
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example12470.com",
  "status": [
    "clientDeleteProhibited",
    "clientTransferProhibited"
  ]
}
```

#### Parameters
- **domain**: string — *required*. Domain to lock at the registry.
- **status**: string array — *optional*. Statuses to add. Supported values are
  `clientDeleteProhibited`, `clientTransferProhibited`, `clientRenewProhibited`, and
  `clientUpdateProhibited`. If omitted, all four are used. When supplied, only the
  requested statuses are changed.

#### Common status and Admin Lock behavior
- `clientHold` is not supported in the `status` array. Lock and unlock requests do not
  add or remove it.
- An existing `clientHold` does not stop the supported status changes. The registry may
  still reject an update under its own rules.
- Admin Lock is an account-level control, separate from EPP statuses. Lock requests are
  accepted while Admin Lock is enabled. Unlock requests return HTTP `403` with
  `DOMAIN_ADMIN_LOCKED` while Admin Lock is enabled.


#### Example response

```json
{
  "success": true,
  "data": {
    "domain": "example12470.com",
    "customer_product_id": "17564",
    "action": "lock",
    "locked": true
  },
  "result": {
    "code": 1000,
    "message": "Command completed successfully"
  }
}
```

---

## Domain Unlock

Removes client lock statuses from a domain at the registry. If `status` is omitted, the
API removes the four supported client-prohibited statuses. If `status` is supplied,
only the listed statuses are removed; other statuses already on the domain are left
unchanged.

#### Request

```http
POST /v2.25/domain/unlock
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example12470.com",
  "status": [
    "clientTransferProhibited"
  ]
}
```

#### Parameters
- **domain**: string — *required*. Domain to unlock at the registry.
- **status**: string array — *optional*. Statuses to remove. Supported values are
  `clientDeleteProhibited`, `clientTransferProhibited`, `clientRenewProhibited`, and
  `clientUpdateProhibited`. If omitted, all four are used. When supplied, only the
  requested statuses are changed.

#### Common status and Admin Lock behavior
- See [Domain Lock](#domain-lock) for the shared `clientHold` and Admin Lock behavior.


#### Example response

```json
{
  "success": true,
  "data": {
    "domain": "example12470.com",
    "customer_product_id": "17564",
    "action": "unlock",
    "locked": false,
    "result": {
      "code": 1000,
      "message": "Command completed successfully"
    }
  },
  "result": {
    "code": 1000,
    "message": "Command completed successfully"
  }
}
```

---

## Change Domain Name Servers

Updates the authoritative name servers for a managed domain.

#### Request

```http
POST /v2.25/domain/change-nameserver
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example12470.com",
  "ns": [
    "ndns1.cosmotown.com"
  ]
}
```

#### Parameters
- **domain**: string — *required*.
- **ns**: array[string] — *required*. List of name servers to set for the domain.


#### Example response

```json
{
  "success": true,
  "data": {
    "domain": "example12470.com",
    "nameservers": [
      "ndns1.cosmotown.com"
    ],
    "previous_nameservers": [
      "NDNS1.COSMOTOWN.COM",
      "NDNS2.COSMOTOWN.COM"
    ]
  }
}
```

---
## Domain Contact Update

Updates one or more domain contacts. Supported contact types are:

- `registrant`
- `administrative`
- `technical`
- `billing`

#### Request

```http
POST /v2.25/domain/contacts/save
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example123557.com",
  "contact_info": {
    "technical": {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com",
      "phone": "+1.1234567890",
      "address1": "123 Main St",
      "city": "Anytown",
      "state": "CA",
      "zip": "12345",
      "country": "US"
    }
  }
}
```

#### Parameters
- **domain**: string — *required*. Domain to update contacts for.
- **contact_info**: object — *required*. One or more contact roles (`registrant`, `administrative`, `technical`, `billing`) with standard contact fields (firstName, lastName, email, phone, address1, city, state, zip, country).


#### Example response

```json
{
  "success": true,
  "data": {
    "domain": "example123557.com",
    "savedContacts": {
      "registrant": "138443"
    },
    "results": [
      {
        "type": "registrant",
        "contact_type_id": 2,
        "contact_info_id": "138443",
        "status": "saved"
      }
    ]
  }
}
```

---

## Get Default Contact Information

Retrieves the authenticated customer's default domain contact information.

#### Request

```http
GET /v2.25/domain/contacts/default
x-api-key: YOUR_API_KEY
```

#### Example response

```json
{
  "success": true,
  "data": {
    "registrant": {
      "FirstName": "Jane",
      "LastName": "Doe",
      "Email": "jane@example.com",
      "Address1": "123 Main St",
      "Address2": "Suite 100",
      "City": "Anytown",
      "State": "CA",
      "Zip": "12345",
      "Country": "US",
      "Phone": "+1.1234567890",
      "Extension": "",
      "Fax": "",
      "Company": "Acme Corp"
    },
    "administrative": {},
    "technical": {},
    "billing": {}
  }
}
```

---

## Update Default Contact Information

Saves or updates the authenticated customer's default domain contact information.

#### Request

```http
POST /v2.25/domain/contacts/default
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "contact_info": {
    "registrant": {
      "firstName": "Jane",
      "lastName": "Doe",
      "email": "jane@example.com",
      "phone": "+1.1234567890",
      "address1": "123 Main St",
      "city": "Anytown",
      "state": "CA",
      "zip": "12345",
      "country": "US"
    }
  }
}
```

#### Parameters
- **contact_info**: object — *required*. One or more defaults for `registrant`, `administrative`, `technical`, or `billing`.
- Allowed contact fields: `firstName` / `FirstName`, `lastName` / `LastName`, `company` / `Company`, `email` / `Email`, `phone` / `Phone`, `extension` / `Extension`, `fax` / `Fax`, `address1` / `Address1`, `address2` / `Address2`, `city` / `City`, `state` / `State`, `zip` / `Zip`, `country` / `Country`.

#### Example response

```json
{
  "success": true,
  "data": {
    "registrant": {
      "FirstName": "Jane",
      "LastName": "Doe",
      "Email": "jane@example.com",
      "Address1": "123 Main St",
      "Address2": "",
      "City": "Anytown",
      "State": "CA",
      "Zip": "12345",
      "Country": "US",
      "Phone": "+1.1234567890",
      "Company": "Acme Corp"
    }
  }
}
```

---

## Get My Domains

Returns the authenticated customer's managed domain list.

#### Request

```http
GET /v2.25/domain/list?limit=20&offset=0&sort=expiration_date&order=desc
x-api-key: YOUR_API_KEY
```

#### Query parameters
- **domain**: string — *optional*. Return only the specified domain. Exact match only; there is no substring search.
- **limit**: integer — *optional*. Maximum number of records, default `20`, maximum `100`.
- **offset**: integer — *optional*. Result offset, default `0`.
- **sort**: string — *optional*. One of `domain`, `auto_billing`, `whois_privacy`, `locked`, `created`, `expiration_date`. Default `expiration_date`.
- **order**: string — *optional*. `asc` or `desc`. Default `desc`.

#### Example response

```json
{
  "domains": [
    {
      "domain": "example12470.com",
      "auto_billing": false,
      "whois_privacy": false,
      "locked": false,
      "created": "2026-06-24T04:40:58.977Z",
      "expiration_date": "2027-06-24T04:40:59.000Z"
    }
  ]
}
```

---

## Get Account Balance

Returns the account balance for the authenticated customer. The customer is resolved from the API key.

#### Request

```http
GET /v2.25/account/balance
x-api-key: YOUR_API_KEY
```

#### Example response

```json
{
  "success": true,
  "data": {
    "balance": 78877.43
  }
}
```

`balance` is returned as a number. If the customer does not have a fund record, the API returns `0`.

#### Authentication error

```json
{
  "success": false,
  "data": null,
  "error": "Authentication required"
}
```

This response uses HTTP `401`. Backend failures use HTTP `500` with the same error response shape.

---

## Get Domain DNS Settings

Retrieves the configured DNS settings for a managed domain.

#### Request

```http
GET /v2.25/domain/dns-settings?domain=example12470.com
x-api-key: YOUR_API_KEY
```

For an IDN, pass its Punycode form as the value of the `domain` parameter:

```http
GET /v2.25/domain/dns-settings?domain=xn--v52b19lba372bmqnq7bb2ai7f.com
x-api-key: YOUR_API_KEY
```


#### Query parameters
- **domain**: string — *required*. Domain to retrieve DNS settings for.

#### Example response

```json
{
  "success": true,
  "data": {
    "domain": "example12470.com",
    "nameservers": [
      "ndns1.cosmotown.com",
      "ndns2.cosmotown.com"
    ],
    "records": [
      {
        "type": "A",
        "name": "@",
        "value": "1.2.3.4",
        "ttl": 3600
      }
    ]
  }
}
```

---

## Save Domain DNS Settings

Updates the DNS settings for a managed domain.

#### Request

```http
POST /v2.25/domain/dns-settings
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "xn--v52b19lba372bmqnq7bb2ai7f.com",
  "records": {
    "@": [
      { "type": "A", "value": "1.2.3.4", "ttl": 3600 }
    ]
  },
  "mode": "merge"
}
```

#### Parameters
- **domain**: string — *required*. Domain to update.
- **records**: object — *optional*. Record data to save for the domain.
- **mode**: string — *optional*. `merge` (default) or `delete`.
- **all**: boolean — *optional*. When `true` with `mode: delete`, the endpoint deletes all records for the domain.

#### Behavior
- If `records` is provided, the endpoint saves the DNS records.
- If `records` is provided and `mode` is `delete`, the endpoint deletes those DNS records provided for the domain.
- If `mode` is `delete` and `all` is `true`, the endpoint deletes all DNS records for the domain.
- If no `records` are provided and delete-all is not requested, the endpoint performs a DNS settings refresh/update.

#### Example response

```json
{
  "success": true,
  "data": {
    "domain": "example12470.com",
    "updated": true
  }
}
```

---

## Change Domain Options

Updates domain-level options such as privacy, lock status, and auto billing. Supports single-domain payloads or bulk updates via `items`.

#### Request (single domain)

```http
POST /v2.25/domain/options
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example12470.com",
  "options": {
    "enable_private_whois": true,
    "lock_domain": true,
    "enable_auto_billing": false
  }
}
```

#### Request (bulk)

```http
POST /v2.25/domain/options
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "items": [
    {
      "domain": "example12470.com",
      "options": {
        "enable_private_whois": true,
        "lock_domain": false,
        "enable_auto_billing": true
      }
    }
  ]
}
```

#### Parameters
- **domain**: string — *required* for single-domain payloads.
- **items**: array[object] — *optional*. Batch updates.
- **options**: object — *required*. Supported fields:
  - `enable_private_whois`: boolean
  - `lock_domain`: boolean
  - `enable_auto_billing`: boolean

#### Example response

```json
{
  "success": true,
  "results": [
    {
      "success": true,
      "domain": "example12470.com",
      "whois_privacy": false,
      "locked": true,
      "auto_billing": false
    }
  ]
}
```

---

## Fetch Domain Contacts

Retrieves the contact information currently associated with a managed domain.

#### Request

```http
GET /v2.25/domain/contacts/example123557.com
Content-Type: application/json
x-api-key: YOUR_API_KEY
```

#### Parameters
- **domain**: string — *required* (path). Domain to fetch contacts for.


#### Example response

```json
{
  "success": true,
  "data": {
    "domain": "example123557.com",
    "contacts": {
      "administrative": {
        "contact_info_id": "138442",
        "contact_type_id": "3",
        "type": "administrative",
        "firstName": "John",
        "lastName": "Doe",
        "company": "",
        "email": "john@example.com",
        "phone": "+1.1234567890",
        "extension": "",
        "fax": "",
        "address1": "123 Main St",
        "address2": "",
        "city": "Anytown",
        "state": "CA",
        "zip": "12345",
        "country": "US"
      }
    }
  }
}
```

---

## Domain Renewal

The Domain Renewal API renews an existing domain registration.

#### Request

```http
POST /v2.25/domain/renew
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "domain": "example123570.com",
  "years": 1,
  "sync": true
}
```

#### Parameters
- **domain**: string — *required*. Domain to renew.
- **years**: integer — *required*. Number of years to renew.
- **sync**: boolean — *optional*. When `true`, attempt synchronous processing.


#### Example response

```json
{
  "success": true,
  "result": [
    {
      "success": true,
      "result": {
        "code": 1000,
        "message": "Command completed successfully",
        "description": "Command completed successfully"
      },
      "data": {
        "reseller_order_id": "473",
        "customer_id": "101",
        "reseller_customer_id": "1",
        "domain": "example123570.com",
        "action": "renewDomain",
        "status": "completed",
        "processed": false,
        "price": "9.49",
        "total_price": "9.49",
        "years": 1,
        "domain_created": null,
        "domain_expires": "2029-06-24T01:42:38Z",
        "created": "2026-06-24T05:05:16.868Z",
        "updated": "2026-06-24T05:05:16.868Z",
        "payment_status": "completed",
        "ns": [],
        "customer_product_id": null,
        "order_id": null,
        "invoice_id": null,
        "contacts": {},
        "item_num": 1,
        "options": null
      }
    }
  ]
}
```

---
## Domain Transfer

Bulk domain transfers are supported via the `items` array. Up to **50 items per request** are supported and the HTTP body limit is 1 MB.

#### Request

```http
POST /v2.25/domain/transfer
Content-Type: application/json
x-api-key: YOUR_API_KEY

{
  "items": [
    {
      "domain": "example123570.com",
      "authCode": "QVVUSC0xMjM="
    }
  ],
  "sync": true
}
```

#### Example response (sync)

```json
{
  "success": true,
  "result": [
    {
      "success": true,
      "result": {
        "code": 1001,
        "message": "Command completed successfully; action pending",
        "description": "Command completed successfully; action pending",
        "transfer_status": "pending"
      },
      "data": {
        "reseller_order_id": "474",
        "domain": "example123570.com",
        "action": "transferDomain",
        "status": "completed",
        "transfer_status": "pending"
      }
    }
  ]
}
```

Refer to `GET /v2.25/domain/status/{domain}` to fetch final domain details.

---

## Domain Transfer-Out

Returns transfer-out requests for domains belonging to the authenticated customer. By default, only records without a customer reply are returned.

#### Request

```http
GET /v2.25/domain/transfer-out
x-api-key: YOUR_API_KEY
```

#### Query parameters

- **domain_name**: string — *optional*. Return only the specified domain's transfer-out records.
- **reply**: string — *optional*. One of `accept`, `reject`, or `all`. `all` includes records with no reply. When omitted, only records with no reply are returned.
- **limit**: integer — *optional*. Maximum number of records to return. Default `20`, maximum `100`.
- **offset**: integer — *optional*. Result offset, default `0`.
- **sort**: string — *optional*. One of `domain_name`, `created`, `updated`, `status`, or `reply`. Default `created`.
- **order**: string — *optional*. `asc` or `desc`. Default `desc`.

#### Example request

```http
GET /v2.25/domain/transfer-out?reply=all&offset=0&limit=20&sort=created&order=desc
x-api-key: YOUR_API_KEY
```

#### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 123,
      "domain_name": "sample1.com",
      "status": "auto_approved",
      "reply": null,
      "auto_complete_at": "2024-12-28T05:33:14Z",
      "created": "2024-12-23T05:35:08.115Z",
      "updated": null
    },
    {
      "id": 124,
      "domain_name": "sample2.com",
      "status": "auto_approved",
      "reply": null,
      "auto_complete_at": "2024-09-06T18:09:23Z",
      "created": "2024-09-01T18:10:13.296Z",
      "updated": null
    }
  ]
}
```

#### Status values

| Status | Meaning |
|---|---|
| `pending` | The transfer-out confirmation has been sent and the customer has not replied yet. |
| `approved` | The customer replied `accept`. |
| `rejected` | The customer replied `reject`. |
| `auto_approved` | No reply was received and the registry auto-complete date has passed, so the transfer was approved automatically. |

Any other stored status is returned exactly as stored.

#### Reply values

| Reply | Meaning |
|---|---|
| `accept` | The customer accepted the transfer-out. |
| `reject` | The customer rejected the transfer-out. |
| `null` | The customer has not replied to the confirmation request. |

#### Validation errors

An invalid `domain_name` returns HTTP `400` with the error envelope and an error code:

```json
{
  "success": false,
  "data": null,
  "error": "Invalid domain name format",
  "code": "INVALID_DOMAIN"
}
```

An invalid `reply` value returns HTTP `400`:

```json
{
  "success": false,
  "data": null,
  "error": "reply must be accept, reject, all, or omitted"
}
```

Missing authentication returns HTTP `401` with the same envelope shape.

---

## Quick start

### Typical Integration Workflow

A minimal, recommended integration flow for reseller systems:

1. Obtain an API key from Cosmotown support and store it securely.
2. Use the Domain Check API to verify availability: `POST /v2.25/domain/check`.
3. Submit registration, transfer, or renewal requests with the appropriate endpoint (prefer async).
4. Poll the Job Status API `GET /v2.25/domain/jobs/{jobId}` to retrieve results.
5. After processing, fetch domain/order details with `GET /v2.25/domain/status/{domain}`.
6. Manage contacts and nameservers as needed via contacts and change-nameserver endpoints.

Integration tips:

- Verify connectivity and your key first with `GET /ping`.
- Store the `jobId` and domain in your own system so you can resume tracking after a restart.
- A missing job result does not by itself mean the registration failed; check `GET /v2.25/domain/status/{domain}` and the returned order and payment fields.

This README contains full examples and per-endpoint parameter details below.

### API Design Principles

- RESTful resource-oriented endpoints.
- JSON request and response bodies (`Content-Type: application/json`).
- API Key authentication using the `x-api-key` header.
- Batch registration, renewal, transfer, and domain-status requests accept up to **50 items/domains per request**. The HTTP body limit is **1 MB**.

### Naming and formatting conventions

- Domains: use lowercase fully-qualified domain names (FQDN). IDNs should be sent in punycode when required by the registry.
- Dates: ISO 8601 in UTC (e.g., `2026-06-24T04:40:59Z`).
- Monetary values are decimal string (e.g., `"9.50"`).

### Rate limiting and throttling

A request must stay within every limit that applies to it. For a standard authenticated API key, the default limits are:

| Scope | Limit | Applies to |
| --- | ---: | --- |
| Client IP | 300 requests per minute | All requests from that IP |
| Customer | 600 requests per minute | All requests for that customer |
| Customer and endpoint | 60 requests per minute | General endpoints such as domain info, auth codes, lock/unlock, domain list and options, DNS settings/sync, account balance, and TLD prices/products |

Domain check, registration, renewal, transfer, nameserver changes, contact operations, job status, and domain status use the customer-wide limit rather than the 60-per-endpoint limit. The effective limits for a request are returned in the `x-ratelimit-limit`, `x-ratelimit-remaining`, and `x-ratelimit-reset` response headers.

Domain CHECK and INFO also allow each customer at most 20 pending lookups at once. When exceeded, they return HTTP `429` with `DOMAIN_CHECK_RATE_LIMITED` or `DOMAIN_INFO_RATE_LIMITED`.

For `429 Too Many Requests`, pause before retrying and use exponential backoff with jitter. Avoid immediate retry loops.

### Asynchronous Processing

The asynchronous endpoints immediately return a `jobId` while processing continues in the background, poll the Job Status API to read the final result.

Typical lifecycle:

> submitted → processing → completed

OR

> submitted → processing → failed

When polling jobs, use exponential backoff and cap total polling time to a sensible limit appropriate for your integration.

When `"sync": true` is supplied, the request attempts to perform the operation synchronously and returns per-item results.

### How to handle errors

Treat HTTP status codes first, then inspect the response envelope for details:

- `400` — client error (fix request payload). Do not retry.
- `401` — invalid API key. Refresh credentials or contact support. Do not retry.
- `403` — insufficient permission. Check account configuration. Do not retry.
- `404` — resource not found. Verify request path/parameters.
- `422` — validation error. Inspect `error.details` and correct input.
- `429` — rate limited. Follow the guidance in [Rate limiting and throttling](#rate-limiting-and-throttling).
- `5xx` — server error. Retry with backoff; if persistent contact support.

### Common result codes

The API frequently uses numeric `code` values inside `result` objects. Below are common codes observed in examples; this list should be extended as the service publishes a full mapping.

Examples: 
 
 | Code |  Description |
 | --- | --- |
 | 1000 |  Command completed successfully |
 | 1001  |  Command accepted; action pending |
 | 2302  |  Object already exists |

If the server uses a different error envelope, the authoritative format will be published here.

### Validation

General validation rules:

-   Valid FQDN.
-   Registry-supported registration period.
-   Valid nameserver hostnames.
-   Valid email addresses.
-   Phone numbers should follow E.164 where possible.

Some registries require additional fields depending on the TLD.

## Notes

- Use the **v2.25** endpoints for all integrations. Earlier versions are no longer documented.
- For asynchronous operations, submit the request and use the returned `jobId` with the **Job Status API** (`GET /v2.25/domain/jobs/{jobId}`) to retrieve the operation result.
- The Domain Status API provides the latest reseller order and domain information after processing.
- Both single-domain registration requests and the newer `items` array request format are supported for backward compatibility.
- Domain registration supports optional custom name servers (`ns`), contact information (`contact_info`), and registration options (`options`) when provided.
- Contact updates support the following contact types:
  - `registrant`
  - `administrative`
  - `technical`
  - `billing`

## Support

For API questions, contact Cosmotown support with the endpoint, domain, and response details. Never include your API key.

## Changelog

For complete release history and migration notes, see [CHANGELOG.md](./changelog.md).

## FAQ & Troubleshooting

- **Q: I received EPP code `2302` (object exists) when registering — what now?**
  - A: `2302` commonly means the domain already exists at the registry. Clients should treat this as a conflict: do not retry immediately. If you expect the domain to be available, contact Cosmotown support with the domain and the jobId.

- **Q: I submitted a batch and some items succeeded while others failed — how should I handle this?**
  - A: Check each `result` entry and retry or reconcile only failed items. For asynchronous requests, poll the job for the results.

- **Q: A failed registration later completed during recovery. Will Job Status still show failure?**
  - A: See [Job Status](#job-status); it reports the final result, including registrations completed during recovery.

- **Q: What does the `processed` field mean in responses?**
  - A: `processed` is `true` once Cosmotown has finished updating your domain records after registration. A successful registration can show `status: "processing"` and `processed: false` until that work completes; poll again shortly.


---

 [⬆ Back to Top](#versioning)  
 [Table of Contents](#table-of-contents)