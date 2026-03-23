# Refactored NoSQL Schema Design (Part 2)

## New Requirements Addressed

- Large-scale analytics for product trends and sales
- High availability and partition tolerance for growing traffic

## 1) Refactor Strategy

Combined strategy:
- **Sharding** for scale
- **Replication** for availability
- **Denormalization + pre-aggregation** for analytics speed
- **Polyglot persistence**: keep OLTP in document store and add analytical wide-column store

## 2) Updated Architecture

### OLTP layer (document database)
- Collections: `users`, `products`, `orders`
- Purpose: transactional app queries (browse, checkout, order tracking)

### Analytics layer (wide-column or columnar NoSQL)
- Tables/collections:
  - `sales_by_day_product`
  - `sales_by_category_day`
  - `top_products_by_week`
- Purpose: trend analysis, dashboards, heavy scans over time windows

Data flow:
1. New order written to `orders` (OLTP).
2. Order event published to stream/queue.
3. Aggregation worker updates analytics tables in near real-time.

## 3) Sharding Plan

### `orders` sharding
- Shard key: hashed `_id` (or hashed `userId` if user-centric traffic dominates)
- Goal: distribute write load evenly across shards to sustain thousands of TPS.

### `products` sharding
- Shard by hashed `_id` with secondary indexes for category/brand/text search.
- Keep search index external (e.g., Atlas Search / Elasticsearch) for better full-text performance under load.

## 4) Replication and Availability

- Deploy each shard as a 3-node replica set (1 primary, 2 secondaries).
- Multi-zone setup (different availability zones/regions).
- Read preference:
  - Primary for critical order status reads.
  - Secondary for non-critical catalog reads/analytics API.
- Automatic failover maintains availability during node failures.

## 5) Denormalized Analytics Schemas

### `sales_by_day_product`

```json
{
  "day": "2026-03-23",
  "productId": "prod_1001",
  "productName": "Wireless Keyboard",
  "category": "Electronics",
  "unitsSold": 842,
  "grossSales": 50436.58,
  "orderCount": 790,
  "lastUpdatedAt": "2026-03-23T23:59:00Z"
}
```

Partition key recommendation:
- `(day)` with clustering/index by `productId`

### `sales_by_category_day`

```json
{
  "day": "2026-03-23",
  "category": "Electronics",
  "unitsSold": 12032,
  "grossSales": 934120.40
}
```

### `top_products_by_week`

```json
{
  "week": "2026-W13",
  "rank": 1,
  "productId": "prod_1001",
  "unitsSold": 5422,
  "grossSales": 324773.78
}
```

## 6) CAP Trade-offs After Refactor

- For customer checkout/order state: prefer **CP-leaning behavior** on write path (correctness over stale writes).
- For catalog browsing and analytics: prefer **AP-friendly reads** (eventual consistency acceptable).
- System overall improves resilience by tolerating partitions with replica failover and async analytics pipelines.

## 7) Query Performance Improvements

- Product search: offloaded to dedicated search index.
- Order writes: horizontally distributed by sharding.
- Analytics: pre-aggregated tables avoid full scans of raw orders.
- Dashboard latency reduced from seconds/minutes to near real-time reads.
