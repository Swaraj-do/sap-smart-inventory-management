# ABAP Service Definition Sample (`ZUI_SMART_INVENTORY.srvd`)

The **Service Definition** explicitly exposes the selected CDS projection views to consumers, establishing the API surface for the Smart Inventory Management System.

```sql
@EndUserText.label: 'Smart Inventory Management Service Exposure'
define service ZUI_SMART_INVENTORY {
  expose ZC_Product_TP       as Product;
  expose ZC_StockMovement_TP as StockMovement;
}
```

---

## Technical Notes & ABAP Best Practices

1. **Exposition Aliasing**: The `as Product` and `as StockMovement` aliases establish clean, readable OData entity names that conform to REST API conventions, masking technical CDS names (`ZC_Product_TP`).
2. **Readiness for Multiple Protocols**: The service definition remains protocol-agnostic. It can be bound to either OData V2, OData V4, or InA (Information Access) bindings without modifying entity exposure semantics.
