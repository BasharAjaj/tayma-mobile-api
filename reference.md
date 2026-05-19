# Tayma Mobile API — Developer Reference

**Base URL:** `https://{store-domain}/api/v1/mobile`  
**Protocol:** HTTPS only  
**Format:** JSON (`Content-Type: application/json`)  
**Version:** v1

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Response Format](#response-format)
4. [Error Codes](#error-codes)
5. [Rate Limiting](#rate-limiting)
6. [Store](#store)
7. [Catalog](#catalog)
8. [Cart](#cart)
9. [Addresses](#addresses)
10. [Orders](#orders)
11. [Checkout](#checkout)

---

## Overview

The Tayma Mobile API is a multi-tenant REST API. Each store has its own domain — all requests must be sent to the correct store domain.

### Multi-Tenant Setup

Each store operates under its own domain (or subdomain). The API resolves the tenant from the request host, so no tenant identifier is needed in the URL or headers.

```
Store A → https://store-a.example.com/api/v1/mobile/...
Store B → https://store-b.example.com/api/v1/mobile/...
```

---

## Authentication

Authentication uses **OTP-based login** (WhatsApp or SMS). There are no passwords.

After a successful OTP verification, the API returns a **Bearer token** (Laravel Sanctum). Include it in all protected requests:

```
Authorization: Bearer {token}
```

### Login Flow

```
1. POST /auth/request-otp      → Sends OTP to phone/email
2. POST /auth/verify-otp       → Verifies OTP → returns token (or "profile_incomplete")
3. POST /auth/complete-profile → First-time users only — completes registration → returns token
```

### Token Expiry

Tokens expire after **30 days** (configurable via `SANCTUM_TOKEN_EXPIRY`). When a token expires, the API returns `401 unauthorized`. Your app should redirect the user to the login screen to request a new OTP.

```
Token valid   → Normal API usage
Token expired → 401 unauthorized → Redirect to Login → Request new OTP
```

> Store the token securely (e.g. Flutter `flutter_secure_storage`). Never store it in plain SharedPreferences.

---

### Login Types

The `type` field accepts:

| Value | Description |
|---|---|
| `phone` | Mobile number login — requires `country_code` |
| `email` | Email address login |

---

## Response Format

All responses share the same envelope:

```json
{
  "success": true,
  "status": "string_key",
  "message": "Human-readable message (optional)",
  "data": { ... },
  "meta": { ... }
}
```

| Field | Type | Description |
|---|---|---|
| `success` | boolean | `true` for 2xx, `false` for errors |
| `status` | string | Machine-readable status key (e.g. `logged_in`, `cart_retrieved`) |
| `message` | string\|null | User-facing message (localized) |
| `data` | object\|null | Response payload |
| `meta` | object\|null | Pagination and extra context |

### Pagination Meta

Paginated endpoints include a `meta.pagination` object:

```json
{
  "meta": {
    "pagination": {
      "current_page": 1,
      "last_page": 5,
      "per_page": 12,
      "total": 58,
      "has_more": true
    }
  }
}
```

### ID Encoding

All IDs returned by the API are **obfuscated integers** — they are safe to store and send back as-is. Never assume they are sequential. Always use the IDs exactly as returned.

---

## Error Codes

| HTTP | `status` | Description |
|---|---|---|
| 400 | `invalid_request` | Bad request or business logic violation |
| 401 | `unauthorized` | Missing or invalid Bearer token |
| 401 | `invalid_otp` | OTP code is wrong or expired |
| 401 | `invalid_token` | Profile completion token is invalid |
| 404 | `not_found` | Resource does not exist |
| 404 | `store_not_found` | Request domain does not resolve to any store |
| 422 | `validation_error` | Request validation failed — see `errors` field |
| 422 | `cart_empty` | Checkout attempted with an empty cart |
| 422 | `insufficient_stock` | Not enough stock for a cart item |
| 429 | — | Rate limit exceeded |
| 500 | `server_error` | Unexpected server error |

### Validation Error Response

```json
{
  "success": false,
  "status": "validation_error",
  "message": "Validation failed.",
  "errors": {
    "field_name": ["Error message"]
  }
}
```

---

## Rate Limiting

| Endpoint Group | Limit |
|---|---|
| `POST /auth/request-otp` | **5 requests / minute** |
| `POST /auth/verify-otp` | **10 requests / minute** |
| `POST /auth/complete-profile` | **10 requests / minute** |
| `/catalog/*` | 60 requests / minute |
| `/cart/*` | 60 requests / minute |
| `/addresses/*` | 60 requests / minute |
| `/orders/*` | 60 requests / minute |
| `POST /checkout/session` | **10 requests / minute** |

---

## Store

Public endpoints — no authentication required.

---

### GET /store/config

Returns the full store configuration in a single request. Recommended as the first call on app launch.

**Response**

```json
{
  "success": true,
  "status": "success",
  "data": {
    "store": {
      "id": 987654321,
      "name": "My Store",
      "description": "Store description",
      "logo_url": "https://cdn.example.com/logo.png",
      "fav_icon_url": "https://cdn.example.com/favicon.ico",
      "timezone": "Asia/Riyadh",
      "contact": {
        "phone": "+966500000000",
        "whatsapp": "+966500000000",
        "email": "hello@example.com",
        "landline": null,
        "telegram_username": null
      },
      "social": {
        "instagram": "https://instagram.com/store",
        "x_account": null,
        "snapchat": null,
        "tiktok": null,
        "youtube_channel": null,
        "facebook": null
      },
      "default_language": {
        "code": "ar",
        "name": "العربية",
        "direction": "rtl"
      },
      "default_currency": {
        "code": "SAR",
        "symbol": "ر.س",
        "name": "Saudi Riyal"
      }
    },
    "languages": [ ... ],
    "currencies": [ ... ],
    "countries": [ ... ]
  }
}
```

---

### GET /store/languages

Returns the store's supported languages.

**Response**

```json
{
  "success": true,
  "status": "success",
  "data": [
    { "code": "ar", "name": "العربية", "direction": "rtl" },
    { "code": "en", "name": "English", "direction": "ltr" }
  ]
}
```

---

### GET /store/currencies

Returns the store's supported currencies.

---

### GET /store/countries

Returns countries available in the store (used for shipping/addresses).

---

### GET /store/countries/{countryId}/cities

Returns cities for a given country.

**Path Parameters**

| Parameter | Type | Description |
|---|---|---|
| `countryId` | integer | Country ID (as returned by `/store/countries`) |

---

### GET /store/pages/{slug}

Returns a published static page (about-us, privacy-policy, terms, etc.)

**Path Parameters**

| Parameter | Type | Description |
|---|---|---|
| `slug` | string | Page slug (e.g. `about-us`, `privacy-policy`) |

**Response**

```json
{
  "success": true,
  "status": "success",
  "data": {
    "id": 1,
    "slug": "about-us",
    "title": "About Us",
    "content": "<p>HTML content...</p>",
    "page_type": "custom"
  }
}
```

---

### GET /store/social-media

Returns the store's social media links.

---

## Authentication

---

### POST /auth/request-otp

Request an OTP code sent via WhatsApp or SMS.

> **Rate limit:** 5 requests per minute per IP.

**Request Body**

```json
{
  "type": "phone",
  "login_id": "501234567",
  "country_code": "SA"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | Yes | `phone` or `email` |
| `login_id` | string | Yes | Phone number (digits only) or email address |
| `country_code` | string | If `type=phone` | ISO 3166-1 alpha-2 country code (e.g. `SA`, `AE`) |

**Response — 200**

```json
{
  "success": true,
  "status": "otp_sent",
  "message": "OTP sent successfully."
}
```

---

### POST /auth/verify-otp

Verify the OTP code. Returns a Bearer token on success.

**Request Body**

```json
{
  "type": "phone",
  "login_id": "501234567",
  "country_code": "SA",
  "otp": "1234",
  "device_name": "iPhone 15 Pro"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | Yes | `phone` or `email` |
| `login_id` | string | Yes | Phone number or email |
| `country_code` | string | If `type=phone` | ISO 3166-1 alpha-2 |
| `otp` | string | Yes | 4-digit OTP code |
| `device_name` | string | No | Device label for the token (defaults to User-Agent) |

**Response — Existing Customer (200)**

```json
{
  "success": true,
  "status": "logged_in",
  "data": {
    "customer": {
      "id": 123456,
      "first_name": "Ahmed",
      "last_name": "Ali",
      "email": "ahmed@example.com",
      "phone_number": "501234567",
      "avatar": null
    },
    "token": "1|abc123..."
  }
}
```

**Response — New Customer (200)**

Profile is incomplete — proceed to `/auth/complete-profile`.

```json
{
  "success": true,
  "status": "profile_incomplete",
  "message": "Please complete your profile to continue.",
  "data": {
    "token": "temp_token_xyz"
  }
}
```

---

### POST /auth/complete-profile

Complete registration for a new customer. Required only when `verify-otp` returns `profile_incomplete`.

**Request Body**

```json
{
  "token": "temp_token_xyz",
  "login_id": "501234567",
  "type": "phone",
  "country_code": "SA",
  "first_name": "Ahmed",
  "last_name": "Ali",
  "additional_email": "ahmed@example.com",
  "device_name": "iPhone 15 Pro"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `token` | string | Yes | Temporary token from `verify-otp` |
| `login_id` | string | Yes | Same value used in `verify-otp` |
| `type` | string | Yes | `phone` or `email` |
| `country_code` | string | If `type=phone` | ISO 3166-1 alpha-2 |
| `first_name` | string | Yes | Min 2 chars |
| `last_name` | string | Yes | Min 2 chars |
| `additional_email` | string | No | Email (required if `type=phone` and you want email too) |
| `additional_phone` | string | Required if `type=email` | Phone digits (7–15 digits) |
| `additional_country_code` | string | Required if `type=email` | Country code for the phone |
| `device_name` | string | No | Device label |

**Response — 200**

Same as `logged_in` response from `verify-otp`.

---

### GET /auth/profile

**Auth required**

Returns the authenticated customer's profile.

**Response**

```json
{
  "success": true,
  "status": "ok",
  "data": {
    "customer": {
      "id": 123456,
      "first_name": "Ahmed",
      "last_name": "Ali",
      "full_name": "Ahmed Ali",
      "email": "ahmed@example.com",
      "phone_number": "501234567",
      "phone": "+966501234567",
      "avatar_url": "https://cdn.example.com/avatars/xyz.jpg",
      "birthday": "1990-05-15",
      "gender": "male",
      "country_id": 1,
      "profile_complete": true,
      "status": "active",
      "created_at": "2025-01-01T00:00:00Z",
      "updated_at": "2025-05-15T10:00:00Z"
    }
  }
}
```

---

### PUT /auth/profile

**Auth required**

Update the authenticated customer's profile.

**Request Body** — `multipart/form-data` (if uploading avatar) or `application/json`

| Field | Type | Required | Description |
|---|---|---|---|
| `first_name` | string | No | Min 2, max 255 chars |
| `last_name` | string | No | Min 2, max 255 chars |
| `avatar` | file | No | JPEG/PNG/WebP, max 2MB |
| `birthday` | date | No | Format: `YYYY-MM-DD`, must be in the past |
| `gender` | string | No | `male`, `female`, or `other` |

**Response — 200**

```json
{
  "success": true,
  "status": "profile_updated",
  "message": "Profile updated successfully.",
  "data": {
    "customer": { ... }
  }
}
```

---

### POST /auth/logout

**Auth required**

Revokes the current Bearer token.

**Response — 200**

```json
{
  "success": true,
  "status": "logged_out",
  "message": "Logged out successfully."
}
```

---

## Catalog

Public endpoints — no authentication required.

---

### GET /catalog/products

Returns a paginated list of products.

**Query Parameters**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `q` | string | — | Search query (name, description) |
| `category_id` | integer | — | Filter by category ID |
| `brand_id` | integer | — | Filter by brand ID |
| `min` | number | — | Minimum price |
| `max` | number | — | Maximum price (must be ≥ min) |
| `sort` | string | `newest` | `newest`, `oldest`, `price_low`, `price_high`, `name` |
| `stock` | boolean | — | `true` = in-stock only |
| `sale` | boolean | — | `true` = on-sale only |
| `per_page` | integer | `12` | Items per page (max 50) |
| `page` | integer | `1` | Page number |

**Response — 200**

```json
{
  "success": true,
  "status": "success",
  "data": {
    "items": [
      {
        "id": 987654,
        "name": "Product Name",
        "slug": "product-name",
        "description": "Short description",
        "type": "simple",
        "default_image_url": "https://cdn.example.com/products/xyz.jpg",
        "status": "active",
        "has_variants": false,
        "has_form": false,
        "can_add_to_cart": true,
        "brand": {
          "id": 111,
          "name": "Brand Name",
          "slug": "brand-name",
          "image": "https://cdn.example.com/brands/brand.png"
        },
        "categories": [
          { "id": 222, "name": "Category", "slug": "category" }
        ],
        "pricing": {
          "sale_price": 99.00,
          "discount_price": 79.00,
          "has_active_discount": true,
          "discount_percentage": 20,
          "discount_end_date": "2025-12-31T23:59:59Z",
          "currency": "SAR",
          "display_price": 79.00
        },
        "stock": {
          "is_available": true,
          "unlimited_quantity": false
        },
        "web_url": "https://store.example.com/products/987654/product-name"
      }
    ]
  },
  "meta": {
    "pagination": {
      "current_page": 1,
      "last_page": 5,
      "per_page": 12,
      "total": 58,
      "has_more": true
    }
  }
}
```

**Product `type` values**

| Value | Description |
|---|---|
| `simple` | Simple product — no variants |
| `variable` | Product with variants (color, size, etc.) |
| `digital` | Digital product (file download or card) |
| `service` | Service product |

---

### GET /catalog/products/{id}

Returns full details of a single product, including images, attributes, variants, and product form.

**Path Parameters**

| Parameter | Type | Description |
|---|---|---|
| `id` | integer | Obfuscated product ID |

**Response — 200**

Extends the product list object with additional fields:

```json
{
  "success": true,
  "status": "success",
  "data": {
    "id": 987654,
    "name": "Product Name",
    "...": "all list fields included...",
    "images": [
      { "id": 1, "url": "https://cdn.example.com/img1.jpg", "is_default": true },
      { "id": 2, "url": "https://cdn.example.com/img2.jpg", "is_default": false }
    ],
    "attributes": [
      {
        "id": 10,
        "name": "Color",
        "type": "select",
        "is_color": true,
        "is_image": false,
        "attribute_values": [
          {
            "id": 101,
            "attribute_id": 10,
            "value": "Red",
            "meta_value": "#FF0000",
            "image_url": null
          }
        ]
      }
    ],
    "variants": [
      {
        "id": 555555,
        "product_id": 987654,
        "name": "Red / Large",
        "sku": "PROD-RED-L",
        "barcode": null,
        "weight": 0.5,
        "weight_unit": "kg",
        "min_purchase": 1,
        "max_purchase": 10,
        "pricing": { "...": "same pricing structure" },
        "stock": { "is_available": true, "unlimited_quantity": false },
        "attribute_values": [ { "...": "value objects" } ]
      }
    ],
    "product_form": null
  }
}
```

**Product Form** (when `has_form: true`)

```json
"product_form": {
  "id": 1,
  "name": "Custom Text Form",
  "description": "Enter your custom text",
  "form_fields": [
    {
      "id": 1,
      "label": "Your Name",
      "type": "text",
      "required": true,
      "placeholder": "Enter your name"
    }
  ]
}
```

---

### GET /catalog/categories

Returns the full categories tree (all levels nested).

**Response — 200**

```json
{
  "success": true,
  "status": "success",
  "data": {
    "items": [
      {
        "id": 222,
        "name": "Electronics",
        "slug": "electronics",
        "image": "https://cdn.example.com/cats/electronics.jpg",
        "children": [
          {
            "id": 333,
            "name": "Phones",
            "slug": "phones",
            "image": null,
            "children": []
          }
        ]
      }
    ]
  }
}
```

---

### GET /catalog/brands

Returns a paginated list of brands.

**Query Parameters**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `q` | string | — | Search by brand name |
| `sort` | string | `name` | `name`, `newest`, `oldest` |
| `per_page` | integer | `20` | Items per page (max 50) |
| `page` | integer | `1` | Page number |

**Response — 200**

```json
{
  "success": true,
  "status": "success",
  "data": {
    "items": [
      {
        "id": 111,
        "name": "Brand Name",
        "slug": "brand-name",
        "image": "https://cdn.example.com/brands/brand.png"
      }
    ]
  },
  "meta": {
    "pagination": { "..." : "..." }
  }
}
```

---

## Cart

**Auth required** for all cart endpoints.

---

### GET /cart

Returns the current customer's cart.

**Response — 200**

```json
{
  "success": true,
  "status": "cart_retrieved",
  "data": {
    "id": 444444,
    "items": [
      {
        "id": 666666,
        "quantity": 2,
        "unit_price": 79.00,
        "line_total": 158.00,
        "product": {
          "id": 987654,
          "name": "Product Name",
          "slug": "product-name",
          "image": "https://cdn.example.com/products/xyz.jpg",
          "type": "simple",
          "has_variants": false
        },
        "selected_variant": null,
        "options": {},
        "form_data": null
      }
    ],
    "summary": {
      "items_count": 1,
      "total_quantity": 2,
      "subtotal": 158.00,
      "discount": 0.00,
      "has_discount": false,
      "total": 158.00,
      "currency": "SAR"
    }
  }
}
```

---

### POST /cart/items

Add a product to the cart.

**Request Body**

```json
{
  "product_id": 987654,
  "quantity": 2,
  "variant_id": 555555,
  "options": { "gift_wrap": true },
  "form_submission_data": { "custom_text": "Happy Birthday!" }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `product_id` | integer | Yes | Product ID (obfuscated) |
| `quantity` | integer | Yes | Min 1 |
| `variant_id` | integer | No | Required if product `has_variants: true` |
| `options` | object | No | Extra options key-value pairs |
| `form_submission_data` | object | No | Form field answers (when `has_form: true`) |

**Response — 201**

Returns the updated cart object (same structure as `GET /cart`).

```json
{
  "success": true,
  "status": "item_added",
  "message": "Product added to cart.",
  "data": { "...": "cart object" }
}
```

---

### PATCH /cart/items/{item}

Update item quantity. Setting quantity to `0` removes the item.

**Path Parameters**

| Parameter | Type | Description |
|---|---|---|
| `item` | integer | Cart item ID (obfuscated) |

**Request Body**

```json
{ "quantity": 3 }
```

| Field | Type | Required | Description |
|---|---|---|---|
| `quantity` | integer | Yes | Min 0. `0` = remove item |

**Response — 200**

```json
{
  "success": true,
  "status": "item_updated",
  "data": { "...": "updated cart" }
}
```

When `quantity=0`:

```json
{
  "success": true,
  "status": "item_removed",
  "data": { "...": "updated cart" }
}
```

---

### DELETE /cart/items/{item}

Remove a specific item from the cart.

**Path Parameters**

| Parameter | Type | Description |
|---|---|---|
| `item` | integer | Cart item ID (obfuscated) |

**Response — 200** — Returns updated cart with `status: "item_removed"`.

---

### DELETE /cart/items/all

Clear the entire cart.

**Response — 200**

```json
{
  "success": true,
  "status": "cart_cleared",
  "message": "Cart cleared.",
  "data": {
    "id": 444444,
    "items": [],
    "summary": {
      "items_count": 0,
      "total_quantity": 0,
      "subtotal": 0.00,
      "discount": 0.00,
      "has_discount": false,
      "total": 0.00,
      "currency": "SAR"
    }
  }
}
```

---

## Addresses

**Auth required** for all address endpoints.

---

### GET /addresses

Returns all addresses for the authenticated customer.

**Response — 200**

```json
{
  "success": true,
  "status": "addresses_retrieved",
  "data": {
    "items": [
      {
        "id": 777777,
        "district": "Al-Malaz",
        "street": "King Fahd Road",
        "building": "Building 12",
        "house_description": "3rd floor, Apt 301",
        "zip_code": "12345",
        "address_type": "shipping",
        "is_default": true,
        "country_id": 1,
        "city_id": 5,
        "country": {
          "id": 1,
          "code": "sa",
          "name": "Saudi Arabia",
          "flag": "🇸🇦",
          "mobile_code": "+966"
        },
        "city": {
          "id": 5,
          "name": "Riyadh",
          "country_id": 1
        }
      }
    ]
  }
}
```

---

### POST /addresses

Create a new address.

**Request Body**

```json
{
  "district": "Al-Malaz",
  "street": "King Fahd Road",
  "building": "Building 12",
  "house_description": "3rd floor, Apt 301",
  "zip_code": "12345",
  "address_type": "shipping",
  "is_default": true,
  "country_id": 1,
  "city_id": 5
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `district` | string | Yes | Max 255 chars |
| `street` | string | Yes | Max 255 chars |
| `building` | string | No | Max 255 chars |
| `house_description` | string | No | Max 500 chars |
| `zip_code` | string | No | Max 20 chars |
| `address_type` | string | No | `shipping` or `billing` |
| `is_default` | boolean | No | Sets as default address |
| `country_id` | integer | Yes | Must exist in `/store/countries` |
| `city_id` | integer | Yes | Must belong to the selected country |

**Response — 201**

```json
{
  "success": true,
  "status": "address_created",
  "data": { "...": "address object" }
}
```

---

### GET /addresses/{id}

Get a single address.

**Path Parameters**

| Parameter | Type | Description |
|---|---|---|
| `id` | integer | Address ID (obfuscated) |

**Response — 200** — Returns address object.

---

### PATCH /addresses/{id}

Update an address. Only send the fields you want to update.

**Request Body** — Same fields as `POST /addresses`, all optional (use `sometimes` validation).

**Response — 200**

```json
{
  "success": true,
  "status": "address_updated",
  "data": { "...": "address object" }
}
```

---

### DELETE /addresses/{id}

Delete an address.

**Response — 200**

```json
{
  "success": true,
  "status": "address_deleted",
  "message": "Address deleted."
}
```

---

### PATCH /addresses/{id}/set-default

Set an address as the default shipping address.

**Response — 200**

```json
{
  "success": true,
  "status": "address_set_default",
  "data": { "...": "address object with is_default: true" }
}
```

---

## Orders

**Auth required** for all order endpoints.

---

### GET /orders

Returns a paginated list of the authenticated customer's orders.

**Query Parameters**

| Parameter | Type | Description |
|---|---|---|
| `status` | string | Filter by order status (see table below) |
| `page` | integer | Page number (10 items per page) |

**Order Status Values**

| Value | Label |
|---|---|
| `pending_review` | Pending Review |
| `processing` | Processing |
| `ready` | Ready |
| `shipped` | Shipped |
| `delivered` | Delivered |
| `completed` | Completed |
| `cancelled` | Cancelled |

**Response — 200**

```json
{
  "success": true,
  "status": "orders_retrieved",
  "data": {
    "data": [
      {
        "id": 888888,
        "reference_no": "ORD-2025-0001",
        "status": {
          "value": "processing",
          "label": "Processing",
          "color": "info"
        },
        "payment_status": {
          "value": "paid",
          "label": "Paid"
        },
        "items_count": 3,
        "total": 237.00,
        "currency": "SAR",
        "created_at": "May 15, 2025"
      }
    ],
    "pagination": {
      "current_page": 1,
      "last_page": 3,
      "per_page": 10,
      "total": 28,
      "has_more": true
    }
  }
}
```

**Status `color` values** (for UI badge coloring)

| Color | Meaning |
|---|---|
| `warning` | `pending_review` |
| `info` | `processing` |
| `primary` | `ready`, `shipped` |
| `success` | `delivered`, `completed` |
| `danger` | `cancelled` |

---

### GET /orders/{id}

Returns full details of a single order.

**Path Parameters**

| Parameter | Type | Description |
|---|---|---|
| `id` | integer | Order ID (obfuscated) |

**Response — 200**

```json
{
  "success": true,
  "status": "order_retrieved",
  "data": {
    "id": 888888,
    "reference_no": "ORD-2025-0001",
    "status": { "value": "processing", "label": "Processing" },
    "payment_status": { "value": "paid", "label": "Paid" },
    "shipping_status": { "value": "not_shipped", "label": "Not Shipped" },
    "totals": {
      "subtotal": 200.00,
      "discount": 20.00,
      "shipping": 15.00,
      "tax": 28.50,
      "total": 223.50,
      "currency": "SAR",
      "has_discount": true,
      "has_tax": true
    },
    "items": [
      {
        "id": 1,
        "product_id": 987654,
        "name": "Product Name",
        "slug": "product-name",
        "image": "https://cdn.example.com/products/xyz.jpg",
        "sku": "PROD-RED-L",
        "quantity": 2,
        "unit_price": 79.00,
        "discount_amount": 0.00,
        "total": 158.00,
        "delivery_type": "shipping",
        "variant": {
          "id": 555555,
          "name": "Red / Large",
          "sku": "PROD-RED-L",
          "image": null,
          "attributes": [
            { "attribute": "Color", "value": "Red" },
            { "attribute": "Size", "value": "Large" }
          ]
        },
        "digital_cards": [],
        "digital_files": [],
        "form_submission": null
      }
    ],
    "shipping_address": {
      "district": "Al-Malaz",
      "street": "King Fahd Road",
      "city": "Riyadh",
      "country": "Saudi Arabia"
    },
    "payment": {
      "method": "card",
      "gateway": "Stripe",
      "paid_at": "2025-05-15T10:30:00Z"
    },
    "shipment": {
      "tracking_number": "1Z999AA10123456784",
      "carrier": "Aramex",
      "estimated_delivery": "2025-05-18"
    },
    "progress_steps": [
      { "key": "pending_review", "label": "Pending Review", "completed": true },
      { "key": "processing",     "label": "Processing",     "completed": true },
      { "key": "ready",          "label": "Ready",          "completed": false },
      { "key": "shipped",        "label": "Shipped",        "completed": false },
      { "key": "completed",      "label": "Completed",      "completed": false }
    ],
    "order_notes": "Please gift wrap.",
    "created_at": "May 15, 2025"
  }
}
```

---

## Checkout

**Auth required.** Rate limited to **10 requests per minute.**

---

### POST /checkout/session

Creates (or refreshes) a checkout session for the authenticated customer's current cart.

The response contains a `checkout_url` — open it in a **WebView** inside your mobile app. The web checkout page is rendered in mobile mode automatically.

**Response — 201**

```json
{
  "success": true,
  "status": "checkout_session_created",
  "data": {
    "checkout_url": "https://store.example.com/checkout/sess_abc123?mobile=1",
    "session_id": "sess_abc123",
    "expires_at": "2025-05-15T11:00:00Z"
  }
}
```

**Error Responses**

| HTTP | `status` | Cause |
|---|---|---|
| 422 | `cart_empty` | Cart has no items |
| 422 | `insufficient_stock` | One or more items exceed available stock |

---

## SDK & Integration Tips

### Headers

```
Content-Type: application/json
Accept: application/json
Authorization: Bearer {token}
Accept-Language: ar          ← Optional: ar, en — controls response language
X-Currency: SAR              ← Optional: SAR, USD — controls displayed prices
```

> If `Accept-Language` or `X-Currency` are omitted, the store's default language and currency are used.

### OTP Authentication Flow (Flutter/React Native)

```
1. POST /auth/request-otp   → { "type": "phone", "login_id": "5XXXXXXXX", "country_code": "SA" }
2. Show OTP input to user
3. POST /auth/verify-otp    → { "otp": "1234", ... }
4a. status == "logged_in"         → save token, proceed
4b. status == "profile_incomplete" → save temp token, show registration form
5. (if 4b) POST /auth/complete-profile → save token, proceed
```

### Checkout WebView Flow

```
1. POST /checkout/session → get checkout_url
2. Open checkout_url in WebView
3. Listen for URL changes:
   - success: URL contains /checkout/success → order placed
   - cancel:  URL contains /checkout/cancel  → back to cart
4. Close WebView, refresh cart
```

### Pagination

All paginated endpoints support `?page=N`. Use `meta.pagination.has_more` to determine if a next page exists.

```dart
// Flutter example
if (pagination['has_more']) {
  fetchPage(pagination['current_page'] + 1);
}
```

---

## Changelog

| Version | Date | Changes |
|---|---|---|
| v1.1 | 2025-05-19 | **Security:** throttle on `verify-otp` (10/min) and `complete-profile` (10/min). `store_not_found` 404 when domain has no store. Store `id` now obfuscated via Optimus. TenantScope: middleware returns 404 instead of continuing silently. Checkout cart query scoped to current store `team_id`. `CartEmptyException` fix (was returning 500). **Profile:** added `birthday`, `gender` to response. Avatar upload now fail-safe (upload → DB → delete old). Profile completion token lookup moved inside DB transaction with `lockForUpdate`. **Orders:** fixed `progress_steps` (removed non-existent `delivered` step, uses enum labels). Fixed order item field mapping (`product_name`, `product_image`, `total_price`). **Maintenance:** `sanctum:prune-expired` added to daily schedule. |
| v1.0 | 2025-05-17 | Initial public release |
