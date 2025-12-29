Part 3: Low-Stock Alerts API – Implementation & Reasoning
Context

This part focuses on implementing a backend API that generates low-stock alerts for a company operating multiple warehouses.

The objective is not just to fetch data, but to translate business rules into actionable insights that help companies proactively manage inventory and suppliers.

Edge Cases Considered

Products with no recent sales are excluded to avoid false alerts
Warehouses are evaluated independently to avoid incorrect aggregation
Missing supplier data does not block alert generation
Very low or zero stock automatically results in immediate alerts

These considerations improve reliability and reduce unnecessary alerts.

Implementation

@app.route('/api/companies/<int:company_id>/alerts/low-stock')
def low_stock_alerts(company_id):
    alerts = []

    inventories = (
        db.session.query(Inventory)
        .join(Warehouse)
        .filter(Warehouse.company_id == company_id)
        .all()
    )

    for inv in inventories:
        avg_daily_sales = get_avg_daily_sales(inv.product_id, inv.warehouse_id)

        # Skip products with no recent sales
        if avg_daily_sales <= 0:
            continue

        threshold = get_low_stock_threshold(inv.product.product_type)

        if inv.quantity < threshold:
            days_left = int(inv.quantity / avg_daily_sales)

            supplier = get_supplier_for_product(inv.product_id)

            alerts.append({
                "product_id": inv.product.id,
                "product_name": inv.product.name,
                "sku": inv.product.sku,
                "warehouse_id": inv.warehouse.id,
                "warehouse_name": inv.warehouse.name,
                "current_stock": inv.quantity,
                "threshold": threshold,
                "days_until_stockout": days_left,
                "supplier": supplier
            })

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }

    
