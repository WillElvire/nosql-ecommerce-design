# Initial NoSQL Schema Design (Part 1)

## 1) Key Entities

- `users`
- `products`
- `orders`

## 2) Chosen NoSQL Model

Primary model: **Document database** (MongoDB-style).

Why:
- Flexible JSON documents fit evolving e-commerce data.
- Product and order data have nested structures (variants, items, statuses).
- Good support for indexing and text search.

Supporting model (optional for speed): **Key-value cache** (Redis-style) for hot product pages and search result pages.

## 3) Collections and Example Schemas

### `users`

```json
{
  "_id": "user_123",
  "email": "alice@example.com",
  "name": "Alice Doe",
  "phone": "+1-555-0101",
  "defaultAddress": {
    "street": "10 Main St",
    "city": "Austin",
    "country": "US",
    "zip": "73301"
  },
  "createdAt": "2026-03-23T10:00:00Z",
  "updatedAt": "2026-03-23T10:00:00Z"
}
```

### `products`

```json
{
  "_id": "prod_1001",
  "sku": "SKU-1001",
  "name": "Wireless Keyboard",
  "description": "Low-profile bluetooth keyboard",
  "category": "Electronics",
  "brand": "WoolfTech",
  "tags": ["keyboard", "wireless", "bluetooth"],
  "price": 59.99,
  "currency": "USD",
  "inventory": 2500,
  "isActive": true,
  "createdAt": "2026-03-23T10:00:00Z",
  "updatedAt": "2026-03-23T10:00:00Z"
}
```

### `orders`

```json
{
  "_id": "ord_90001",
  "userId": "user_123",
  "customerSnapshot": {
    "name": "Alice Doe",
    "email": "alice@example.com",
    "deliveryAddress": {
      "street": "10 Main St",
      "city": "Austin",
      "country": "US",
      "zip": "73301"
    }
  },
  "items": [
    {
      "productId": "prod_1001",
      "sku": "SKU-1001",
      "name": "Wireless Keyboard",
      "unitPrice": 59.99,
      "quantity": 2,
      "lineTotal": 119.98
    }
  ],
  "orderTotal": 119.98,
  "currency": "USD",
  "paymentStatus": "PAID",
  "deliveryStatus": "PROCESSING",
  "statusHistory": [
    {
      "status": "CREATED",
      "at": "2026-03-23T10:05:00Z"
    },
    {
      "status": "PAID",
      "at": "2026-03-23T10:05:15Z"
    }
  ],
  "createdAt": "2026-03-23T10:05:00Z",
  "updatedAt": "2026-03-23T10:05:15Z"
}
```

## 4) Query Patterns and Index Strategy

### Product browsing and search

Expected queries:
- Browse by category
- Filter by brand, price range
- Full-text search by name/description/tags

Indexes:
- `{ category: 1, isActive: 1, price: 1 }`
- `{ brand: 1, isActive: 1 }`
- Text index on `name`, `description`, `tags`
- Unique index on `sku`

### Order operations

Expected queries:
- Create order (high write throughput)
- Get order by ID
- List user orders sorted by date
- Track delivery status

Indexes:
- `{ userId: 1, createdAt: -1 }`
- `{ deliveryStatus: 1, updatedAt: -1 }`
- `{ createdAt: -1 }`

## 5) Relationships

- `orders.userId -> users._id` (reference)
- `orders.items.productId -> products._id` (reference + product snapshot fields in each order item)

Design choice:
- Keep product/customer snapshots in orders to preserve historical correctness and reduce expensive joins.

## 6) Scalability and Consistency

Scalability:
- Horizontal scale via sharding (planned in Part 2).
- High write throughput by using append-friendly order writes and targeted indexes.

Consistency:
- Use strong consistency for order creation and status updates (e.g., write concern majority / transactional write for order + stock reservation event).
- Product catalog can tolerate eventual consistency for search indexes and cached pages.
