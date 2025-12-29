Part 2: Database Design – Schema & Reasoning

Context
The goal of this database design is to support a B2B inventory management platform where companies manage products across multiple warehouses, track inventory changes over time, and maintain supplier relationships.

The schema is designed with a focus on:
Data consistency
Scalability across multiple warehouses
Clear separation of responsibilities between entities
Ability to audit and analyze inventory changes
High-Level Design Approach

Before defining tables, I identified a few core principles:
A product is a global entity and should not be tied to a single warehouse.
Inventory is warehouse-specific, not product-specific.
Inventory changes must be traceable over time.
The schema should remain flexible for incomplete or evolving requirements.
Based on these principles, I designed the following core entities.

Core Tables & Relationships
1. Companies
Represents organizations using the platform.


| Column     | Type      | Description               |
| ---------- | --------- | ------------------------- |
| id         | INT (PK)  | Unique company identifier |
| name       | VARCHAR   | Company name              |
| created_at | TIMESTAMP | Record creation time      |

2. Warehouses
Represents physical storage locations owned by a company.

| Column     | Type     | Description          |
| ---------- | -------- | -------------------- |
| id         | INT (PK) | Warehouse identifier |
| company_id | INT (FK) | Owning company       |
| name       | VARCHAR  | Warehouse name       |
| location   | VARCHAR  | Physical location    |

A company can own multiple warehouses.

3. Products
Represents sellable items managed across warehouses.

| Column       | Type             | Description              |
| ------------ | ---------------- | ------------------------ |
| id           | INT (PK)         | Product identifier       |
| name         | VARCHAR          | Product name             |
| sku          | VARCHAR (UNIQUE) | Global product SKU       |
| price        | DECIMAL          | Product price            |
| product_type | VARCHAR          | Used for threshold logic |
| created_at   | TIMESTAMP        | Creation time            |

Products are warehouse-independent and can exist in multiple warehouses.

4. Inventory
Maps products to warehouses and tracks current stock levels.

| Column       | Type      | Description         |
| ------------ | --------- | ------------------- |
| id           | INT (PK)  | Inventory record    |
| product_id   | INT (FK)  | Product reference   |
| warehouse_id | INT (FK)  | Warehouse reference |
| quantity     | INT       | Current stock level |
| updated_at   | TIMESTAMP | Last update         |

Constraint:

UNIQUE(product_id, warehouse_id) prevents duplicate inventory rows.
This table is the core of multi-warehouse support.

5. Inventory Logs
Tracks changes in inventory over time for auditing and analysis.

| Column            | Type      | Description            |
| ----------------- | --------- | ---------------------- |
| id                | INT (PK)  | Log entry              |
| inventory_id      | INT (FK)  | Inventory record       |
| previous_quantity | INT       | Quantity before change |
| new_quantity      | INT       | Quantity after change  |
| reason            | VARCHAR   | Reason for change      |
| changed_at        | TIMESTAMP | Change timestamp       |

This allows:
Stock audits
Sales trend analysis
Debugging incorrect inventory changes

6. Suppliers
Represents vendors supplying products.

| Column        | Type     | Description         |
| ------------- | -------- | ------------------- |
| id            | INT (PK) | Supplier identifier |
| name          | VARCHAR  | Supplier name       |
| contact_email | VARCHAR  | Contact email       |

7. Product–Supplier Mapping
Supports flexible supplier relationships.

| Column           | Type |
| ---------------- | ---- |
| product_id (FK)  | INT  |
| supplier_id (FK) | INT  |

This allows:
One product → multiple suppliers
One supplier → multiple products

8. Product Bundles
Represents bundled products composed of other products.

| Column                 | Type | Description       |
| ---------------------- | ---- | ----------------- |
| bundle_product_id (FK) | INT  | Parent product    |
| child_product_id (FK)  | INT  | Component product |
| quantity               | INT  | Units in bundle   |

This design supports nested and reusable bundles without duplicating product data.

Indexing & Constraints
Unique index on SKU → ensures global product identity
Composite index on (product_id, warehouse_id) → fast inventory lookups
Foreign keys → enforce relational integrity
Inventory logs kept append-only → reliable audit trail


Summary

This schema is designed to support real-world inventory workflows while remaining flexible for future feature expansion.
By separating products, warehouses, and inventory, the system avoids duplication and scales naturally as companies grow.
The design intentionally balances normalization, performance, and clarity — making it suitable for both operational use and analytical queries.
