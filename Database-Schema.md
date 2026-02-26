## Database Schema Diagram

```mermaid
erDiagram

  CUSTOMER ||--o{ CUSTOMER_NOTE : has
  CUSTOMER ||--o{ ORDER : places
  ORDER ||--o{ ORDER_ITEM : contains
  PRODUCT ||--o{ ORDER_ITEM : ordered_as
  PRODUCT ||--o{ PRODUCT_BATCH : produced_in
  BATCH ||--o{ PRODUCT_BATCH : yields
  INGREDIENT ||--o{ BATCH_INGREDIENT : used_in
  BATCH ||--o{ BATCH_INGREDIENT : consumes
  ORDER ||--o{ ORDER_STATUS_EVENT : tracks
  ORDER ||--o| SHIPMENT : ships_via

  CUSTOMER {
    int customer_id PK
    string full_name
    string email
    string phone
    string shipping_address
    string billing_address
    date created_at
  }

  CUSTOMER_NOTE {
    int note_id PK
    int customer_id FK
    string note_text
    date created_at
  }

  ORDER {
    int order_id PK
    int customer_id FK
    string order_number
    string source_platform
    string status
    float subtotal
    float tax
    float shipping_cost
    float total
    date placed_at
    date updated_at
  }

  ORDER_ITEM {
    int order_item_id PK
    int order_id FK
    int product_id FK
    int batch_id FK
    int quantity
    float unit_price
    float line_total
  }

  PRODUCT {
    int product_id PK
    string sku
    string name
    string description
    string size_label
    float price
    boolean active
    int reorder_threshold
    date created_at
  }

  INGREDIENT {
    int ingredient_id PK
    string name
    string supplier_name
    string supplier_sku
    string unit
    float unit_cost
    float on_hand_qty
    float reorder_threshold
    date updated_at
  }

  BATCH {
    int batch_id PK
    string batch_code
    string batch_type
    date started_at
    date completed_at
    string status
    string notes
  }

  BATCH_INGREDIENT {
    int batch_ingredient_id PK
    int batch_id FK
    int ingredient_id FK
    float qty_used
    string unit
  }

  PRODUCT_BATCH {
    int product_batch_id PK
    int product_id FK
    int batch_id FK
    int units_produced
    int units_available
    date produced_at
    date expires_at
  }

  SHIPMENT {
    int shipment_id PK
    int order_id FK
    string carrier
    string tracking_number
    date shipped_at
    date delivered_at
  }

  ORDER_STATUS_EVENT {
    int event_id PK
    int order_id FK
    string status
    string message
    date occurred_at
  }
```

## Core Entities

- Customer
- Product
- Ingredient
- Batch
- ProductBatch
- Order
- OrderItem
- BatchIngredient
- OrderStatusEvent
- Shipment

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