Part 1: Code Review & Debugging – Analysis

Context

The provided API endpoint is responsible for creating a new product and initializing its inventory in a warehouse.
Although the code compiles and works in basic scenarios, it does not fully align with the business requirements of a B2B inventory management system operating at scale.
My analysis focuses on identifying technical risks, business logic mismatches, and production reliability issues that could surface & help in real-world usage.

Identified Issues

1. Lack of Input Validation
The API directly accesses fields from request.json without validating their presence or correctness.
If any required field is missing, or null, the API will show a runtime error.
In a production system, APIs must fail and return error messages instead of crashing.

2. SKU Uniqueness Not Enforced
The SKU is used as a global identifier for products, yet the code does not verify whether a SKU already exists in the system.
This can lead to duplicate products sharing the same SKU, which would break downstream systems such as inventory tracking, reporting, and order fulfillment.

3. Incorrect Product–Warehouse Coupling
The product entity is created with a warehouse_id, implicitly assuming that a product belongs to only one warehouse.
However, the business context specifies that products can exist in multiple warehouses.
This design decision limits scalability and introduces data redundancy when the same product must be added to multiple locations.

4. Missing Transaction Management
The product creation and inventory creation are committed as two separate database transactions.
If the product is created successfully but inventory creation fails, the database ends up in an inconsistent state with orphaned products that have no inventory records.

5. No Error Handling or Rollback Strategy
The API does not handle database exceptions or unexpected failures.
In case of an error, the session is not rolled back, which can corrupt the session state and require manual cleanup.

6. Price Precision Risk
The price field is stored without explicitly handling decimal precision.
For financial values, floating-point arithmetic can introduce rounding errors, leading to incorrect pricing and accounting discrepancies.

7. Inventory Duplication Risk
There is no check to prevent multiple inventory records for the same product and warehouse combination.
This can result in duplicated inventory rows, causing inaccurate stock counts.

Impact on Production Systems

If deployed as-is, this endpoint could cause:

1.API crashes due to invalid input
2.Duplicate SKUs leading to data integrity issues
3.Inconsistent inventory data across warehouses
4.Partial writes that are difficult to recover from
5.Financial inaccuracies due to improper price handling
These issues would directly affect system reliability, user trust, and operational decision-making.

Improved Approach (Conceptual)

To address these issues, I am approaching the fixes with the following principles:

1.Validate all required inputs before processing
2.Enforce business constraints such as SKU uniqueness
3.Decouple product identity from warehouse inventory
4.0Treat product creation and inventory initialization as a single atomic transaction
5.Add proper exception handling and rollback logic
6.Use precise data types for monetary values
7.Prevent duplicate inventory mappings using constraints

The corrected implementation shows these principles while keeping the API simple and readable.

This analysis tells us how code that appears correct at a glance can fail under real production conditions.
By aligning the implementating with business rules and applying backend best practices such as transaction safety and data validation, the system will be significantly more robust and highly scalable.

Code Solution

from decimal import Decimal
from flask import request, jsonify

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json or {}

    # Validate required fields
    required = ['name', 'sku', 'price', 'warehouse_id']
    if not all(field in data for field in required):
        return jsonify({"error": "Missing required fields"}), 400

    # Check SKU uniqueness
    if Product.query.filter_by(sku=data['sku']).first():
        return jsonify({"error": "SKU already exists"}), 409

    try:
        # Create product (not tied to a warehouse)
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=Decimal(str(data['price']))
        )
        db.session.add(product)
        db.session.flush()  # get product.id

        # Create inventory for warehouse
        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=data.get('initial_quantity', 0)
        )
        db.session.add(inventory)

        # Single transaction
        db.session.commit()

        return jsonify({
            "message": "Product created successfully",
            "product_id": product.id
        }), 201

    except Exception:
        db.session.rollback()
        return jsonify({"error": "Something went wrong"}), 500
