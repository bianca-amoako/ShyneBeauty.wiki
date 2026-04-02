## Database Schema Diagram

```mermaid
erDiagram
  %% ADMIN_USERS lives in the separate auth bind/database.
  CUSTOMERS ||--o{ ORDERS : customer_id
  ORDERS ||--o{ ORDER_ITEMS : order_id
  PRODUCTS ||--o{ ORDER_ITEMS : product_id
  PRODUCT_BATCHES o|--o{ ORDER_ITEMS : product_batch_id
  PRODUCTS ||--o{ PRODUCT_BATCHES : product_id
  BATCHES ||--o{ PRODUCT_BATCHES : batch_id
  INGREDIENTS ||--o{ BATCH_INGREDIENTS : ingredient_id
  BATCHES ||--o{ BATCH_INGREDIENTS : batch_id
  ORDERS ||--o{ ORDER_STATUS_EVENTS : order_id
  ORDERS ||--o| SHIPMENTS : order_id

  CUSTOMERS {
    integer id PK
    text first_name
    text last_name
    text email
    text phone
    text street_address
    text city
    text state
    text postal_code
    text country
    datetime created_at
  }

  ORDERS {
    integer id PK
    integer customer_id FK
    text order_number
    text platform
    numeric total_amount
    text status
    datetime placed_at
    datetime updated_at
  }

  ORDER_ITEMS {
    integer id PK
    integer order_id FK
    integer product_id FK
    integer product_batch_id FK
    integer quantity
    numeric unit_price
  }

  PRODUCTS {
    integer id PK
    text sku
    text name
    text description
    numeric price
    boolean active
    integer reorder_threshold
    datetime created_at
  }

  INGREDIENTS {
    integer id PK
    text name
    numeric stock_quantity
    text unit
    text supplier_name
    text supplier_contact
    numeric reorder_threshold
    datetime created_at
  }

  BATCHES {
    integer id PK
    text batch_code
    text status
    datetime started_at
    datetime ended_at
    text notes
  }

  BATCH_INGREDIENTS {
    integer id PK
    integer batch_id FK
    integer ingredient_id FK
    numeric quantity_used
    text unit
  }

  PRODUCT_BATCHES {
    integer id PK
    integer batch_id FK
    integer product_id FK
    text lot_number
    integer units_produced
    integer units_available
    date expiry_date
    datetime created_at
  }

  ORDER_STATUS_EVENTS {
    integer id PK
    integer order_id FK
    text event_status
    text message
    datetime created_at
  }

  SHIPMENTS {
    integer id PK
    integer order_id FK
    text carrier
    text tracking_number
    text tracking_url
    datetime shipped_at
    datetime delivered_at
    datetime created_at
  }

  ADMIN_USERS {
    integer id PK
    text email
    text password_hash
    text full_name
    boolean is_active
    integer failed_login_count
    datetime locked_until
    datetime last_login_at
    datetime created_at
  }
```



## Relationship Summary

1. One `Customer` has many `Order` records.
2. One `Order` has many `OrderItem` records.
3. One `Order` has many `OrderStatusEvent` records.
4. One `Order` has one `Shipment`.
5. One `Product` appears in many `OrderItem` records.
6. One `Batch` has many `BatchIngredient` records.
7. One `Batch` has many `ProductBatch` records.
8. One `Ingredient` appears in many `BatchIngredient` records.
9. One `ProductBatch` can fulfill many `OrderItem` records.

## Integrity Rules

1. Unique identifiers for `email`, `sku`, `batch_code`, `lot_number`, `order_number`, and `tracking_number`.
2. Foreign key relationships enforce order, inventory, and shipment consistency.
3. Indexes support frequent lookups by customer/order/status and inventory traceability.