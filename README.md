# Tayma Mobile API

> REST API for building mobile e-commerce apps powered by [Tayma](https://tayma.io) stores.

[![API Version](https://img.shields.io/badge/API-v1.1-blue)](./reference.md)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0-green)](./openapi.yaml)
[![License](https://img.shields.io/badge/license-MIT-orange)](./LICENSE)

---

## Overview

Tayma is a multi-tenant SaaS e-commerce platform. Each store runs on its own domain. This API lets you build a native mobile app (Flutter, React Native, etc.) for any Tayma store.

```
Base URL:  https://{store-domain}/api/v1/mobile
Protocol:  HTTPS only
Format:    JSON
Version:   v1
```

---

## Authentication

OTP-based login via **WhatsApp or SMS** — no passwords.

```
1. POST /auth/request-otp      → OTP sent to phone or email
2. POST /auth/verify-otp       → Returns Bearer token
   (new users only)
3. POST /auth/complete-profile → Returns Bearer token
```

Include the token in all protected requests:

```http
Authorization: Bearer {your-token}
```

Tokens expire after **30 days**. On expiry, `401` is returned — redirect to login for a new OTP.

---

## Quick Example

```bash
# 1. Request OTP
curl -X POST https://your-store.tayma.io/api/v1/mobile/auth/request-otp \
  -H "Content-Type: application/json" \
  -d '{"type": "phone", "login_id": "501234567", "country_code": "SA"}'

# 2. Verify OTP
curl -X POST https://your-store.tayma.io/api/v1/mobile/auth/verify-otp \
  -H "Content-Type: application/json" \
  -d '{"type": "phone", "login_id": "501234567", "country_code": "SA", "otp": "1234"}'

# 3. Get products (public)
curl https://your-store.tayma.io/api/v1/mobile/catalog/products \
  -H "Accept-Language: ar" \
  -H "X-Currency: SAR"
```

---

## Endpoints

| Group | # | Auth |
|---|---|---|
| **Auth** — OTP login, profile, logout | 6 | Mixed |
| **Store** — config, languages, currencies, pages | 7 | Public |
| **Catalog** — products, categories, brands | 4 | Public |
| **Cart** — add, update, remove, clear | 5 | Required |
| **Addresses** — CRUD + set default | 6 | Required |
| **Orders** — list + detail | 2 | Required |
| **Checkout** — create session (WebView) | 1 | Required |

---

## Response Format

All responses use the same envelope:

```json
{
  "success": true,
  "status": "machine_readable_key",
  "message": "Human-readable message (optional)",
  "data": { },
  "meta": { "pagination": { } }
}
```

---

## Rate Limits

| Endpoint | Limit |
|---|---|
| `POST /auth/request-otp` | 5 / minute |
| `POST /auth/verify-otp` | 10 / minute |
| `POST /auth/complete-profile` | 10 / minute |
| `POST /checkout/session` | 10 / minute |
| All other endpoints | 60 / minute |

---

## Optional Request Headers

| Header | Example | Effect |
|---|---|---|
| `Accept-Language` | `ar` | Response language (`ar`, `en`) |
| `X-Currency` | `SAR` | Display currency (`SAR`, `USD`, …) |

---

## Documentation

| Format | Link | Description |
|---|---|---|
| **Interactive Docs** | [View →](https://basharajaj.github.io/tayma-mobile-api) | Rendered OpenAPI (Redoc) |
| **Full Reference** | [reference.md](./reference.md) | Complete Markdown reference |
| **OpenAPI Spec** | [openapi.yaml](./openapi.yaml) | Import into Postman or Swagger UI |

---

## Import into Postman

1. Open Postman → **Import**
2. Choose **Link** → paste:
   ```
   https://raw.githubusercontent.com/BasharAjaj/tayma-mobile-api/main/openapi.yaml
   ```
3. Done — all 27 endpoints are ready to test.

---

## Changelog

| Version | Date | Summary |
|---|---|---|
| v1.1 | 2025-05-19 | Security fixes, order items fixed, profile fields added |
| v1.0 | 2025-05-17 | Initial release |

---

## License

MIT — free to use for building apps on Tayma stores.
