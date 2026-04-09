## Database Schema Diagram

```mermaid
erDiagram
    %% Primary application database
    customers {
        INTEGER id PK
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR email UK
        VARCHAR phone
        VARCHAR street_address
        VARCHAR city
        VARCHAR state
        VARCHAR postal_code
        VARCHAR country
        VARCHAR source
        DATETIME created_at
    }

    products {
        INTEGER id PK
        VARCHAR sku UK
        VARCHAR name
        TEXT description
        NUMERIC price
        BOOLEAN active
        INTEGER reorder_threshold
        DATETIME created_at
    }

    ingredients {
        INTEGER id PK
        VARCHAR name UK
        NUMERIC stock_quantity
        VARCHAR unit
        VARCHAR supplier_name
        VARCHAR supplier_contact
        NUMERIC reorder_threshold
        DATETIME created_at
    }

    batches {
        INTEGER id PK
        VARCHAR batch_code UK
        VARCHAR status
        DATETIME started_at
        DATETIME ended_at
        TEXT notes
    }

    product_batches {
        INTEGER id PK
        INTEGER batch_id FK
        INTEGER product_id FK
        VARCHAR lot_number UK
        INTEGER units_produced
        INTEGER units_available
        DATE expiry_date
        DATETIME created_at
    }

    orders {
        INTEGER id PK
        INTEGER customer_id FK
        VARCHAR order_number UK
        VARCHAR platform
        NUMERIC total_amount
        VARCHAR status
        DATETIME placed_at
        DATETIME updated_at
    }

    order_items {
        INTEGER id PK
        INTEGER order_id FK
        INTEGER product_id FK
        INTEGER product_batch_id FK
        INTEGER quantity
        NUMERIC unit_price
    }

    batch_ingredients {
        INTEGER id PK
        INTEGER batch_id FK
        INTEGER ingredient_id FK
        NUMERIC quantity_used
        VARCHAR unit
    }

    order_status_events {
        INTEGER id PK
        INTEGER order_id FK
        VARCHAR event_status
        TEXT message
        DATETIME created_at
    }

    shipments {
        INTEGER id PK
        INTEGER order_id FK
        VARCHAR carrier
        VARCHAR tracking_number UK
        VARCHAR tracking_url
        DATETIME shipped_at
        DATETIME delivered_at
        DATETIME created_at
    }

    %% Separate auth database bind
    admin_users {
        INTEGER id PK
        VARCHAR email UK
        VARCHAR password_hash
        VARCHAR full_name
        BOOLEAN is_active
        INTEGER failed_login_count
        DATETIME locked_until
        DATETIME last_login_at
        DATETIME created_at
    }

    customers ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : sold_as
    product_batches o|--o{ order_items : fulfills
    batches ||--o{ product_batches : produces
    products ||--o{ product_batches : packaged_as
    batches ||--o{ batch_ingredients : consumes
    ingredients ||--o{ batch_ingredients : used_in
    orders ||--o{ order_status_events : logs
    orders ||--o| shipments : ships_via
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