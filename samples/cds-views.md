# ABAP Core Data Services (CDS) Implementation Samples

This document contains complete, interview-ready ABAP CDS View code snippets, DDIC database table definitions, Metadata Extensions, and Data Control Language (DCL) access rules for the **Smart Inventory Management System**.

---

## 1. Database Table DDL (Data Dictionary SQL DDL)

### 1.1 Product Master Active Table (`ZINT_PRODUCT`)
```sql
@EndUserText.label : 'Smart Inventory - Product Master Table'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zint_product {
  key client            : abap.clnt not null;
  key product_uuid      : sysuuid_x16 not null;
  product_id            : zint_product_id;
  product_name          : zint_prod_name;
  category              : zint_category;
  @Semantics.amount.currencyCode : 'zint_product.currency_code'
  unit_price            : abap.curr(15,2);
  currency_code         : waers;
  current_stock         : zint_stock_qty;
  minimum_stock         : zint_stock_qty;
  stock_status          : zint_status;
  created_by            : abp_creation_user;
  created_at            : abp_creation_tstmp;
  last_changed_by       : abp_lastchange_user;
  last_changed_at       : abp_lastchange_tstmp;
  local_last_changed_at : abp_locl_lastchange_tstmp;
}
```

### 1.2 Stock Movement Active Table (`ZINT_STOCKMVT`)
```sql
@EndUserText.label : 'Smart Inventory - Stock Movement Table'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zint_stockmvt {
  key client            : abap.clnt not null;
  key movement_uuid     : sysuuid_x16 not null;
  parent_uuid           : sysuuid_x16 not null;
  movement_id           : zint_mvt_id;
  product_id            : zint_product_id;
  movement_type         : zint_mvt_type;
  quantity              : zint_stock_qty;
  movement_date         : datum;
  remarks               : zint_remarks;
  created_by            : abp_creation_user;
  created_at            : abp_creation_tstmp;
  last_changed_by       : abp_lastchange_user;
  last_changed_at       : abp_lastchange_tstmp;
  local_last_changed_at : abp_locl_lastchange_tstmp;
}
```

---

## 2. CDS Interface / Data Model Layer (Data Definition Language)

### 2.1 Child Interface View: `ZI_StockMovement_TP`
```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Stock Movement Interface Entity'
define view entity ZI_StockMovement_TP
  as select from zint_stockmvt
  association to parent ZI_Product_TP as _Product on $projection.ParentUUID = _Product.ProductUUID
{
  key movement_uuid     as MovementUUID,
      parent_uuid       as ParentUUID,
      movement_id       as MovementID,
      product_id        as ProductID,
      movement_type     as MovementType,
      quantity          as Quantity,
      movement_date     as MovementDate,
      remarks           as Remarks,
      
      @Semantics.user.createdBy: true
      created_by        as CreatedBy,
      @Semantics.systemDateTime.createdAt: true
      created_at        as CreatedAt,
      @Semantics.user.lastChangedBy: true
      last_changed_by   as LastChangedBy,
      @Semantics.systemDateTime.lastChangedAt: true
      last_changed_at   as LastChangedAt,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      local_last_changed_at as LocalLastChangedAt,

      _Product
}
```

### 2.2 Root Interface View: `ZI_Product_TP`
```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Product Master Root Interface Entity'
define root view entity ZI_Product_TP
  as select from zint_product
  composition [0..*] of ZI_StockMovement_TP as _StockMovement
{
  key product_uuid      as ProductUUID,
      product_id        as ProductID,
      product_name      as ProductName,
      category          as Category,
      
      @Semantics.amount.currencyCode: 'CurrencyCode'
      unit_price        as UnitPrice,
      currency_code     as CurrencyCode,
      current_stock     as CurrentStock,
      minimum_stock     as MinimumStock,
      stock_status      as StockStatus,
      
      @Semantics.user.createdBy: true
      created_by        as CreatedBy,
      @Semantics.systemDateTime.createdAt: true
      created_at        as CreatedAt,
      @Semantics.user.lastChangedBy: true
      last_changed_by   as LastChangedBy,
      @Semantics.systemDateTime.lastChangedAt: true
      last_changed_at   as LastChangedAt,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      local_last_changed_at as LocalLastChangedAt,

      _StockMovement
}
```

---

## 3. CDS Projection Layer (Consumption Views)

### 3.1 Product Projection View: `ZC_Product_TP`
```sql
@EndUserText.label: 'Product Projection Entity for UI'
@AccessControl.authorizationCheck: #CHECK
@Metadata.allowExtensions: true
@Search.searchable: true
define root view entity ZC_Product_TP
  provider contract transactional_query
  as projection on ZI_Product_TP
{
  key ProductUUID,
      @Search.defaultSearchElement: true
      @Search.fuzzinessThreshold: 0.8
      ProductID,
      @Search.defaultSearchElement: true
      ProductName,
      Category,
      UnitPrice,
      CurrencyCode,
      CurrentStock,
      MinimumStock,
      StockStatus,
      CreatedBy,
      CreatedAt,
      LastChangedBy,
      LastChangedAt,
      LocalLastChangedAt,

      _StockMovement : redirected to composition child ZC_StockMovement_TP
}
```

### 3.2 Stock Movement Projection View: `ZC_StockMovement_TP`
```sql
@EndUserText.label: 'Stock Movement Projection Entity'
@AccessControl.authorizationCheck: #CHECK
@Metadata.allowExtensions: true
define view entity ZC_StockMovement_TP
  as projection on ZI_StockMovement_TP
{
  key MovementUUID,
      ParentUUID,
      MovementID,
      ProductID,
      MovementType,
      Quantity,
      MovementDate,
      Remarks,
      CreatedBy,
      CreatedAt,
      LastChangedBy,
      LastChangedAt,
      LocalLastChangedAt,

      _Product : redirected to parent ZC_Product_TP
}
```

---

## 4. Metadata Extension (`ZC_Product_TP.asddm`)

```sql
@Metadata.layer: #CUSTOMER
@UI: {
  headerInfo: {
    typeName: 'Product',
    typeNamePlural: 'Products',
    title: { type: #STANDARD, value: 'ProductName' },
    description: { value: 'ProductID' }
  }
}
annotate view ZC_Product_TP with
{
  @UI.facet: [
    {
      id: 'ProductHeaderFacet',
      purpose: #HEADER,
      type: #DATAPOINT_REFERENCE,
      targetQualifier: 'StockStatusDataPoint',
      position: 10
    },
    {
      id: 'GeneralInfo',
      purpose: #STANDARD,
      type: #IDENTIFICATION_REFERENCE,
      label: 'General Information',
      position: 10
    },
    {
      id: 'StockMovements',
      purpose: #STANDARD,
      type: #LINEITEM_REFERENCE,
      label: 'Stock Movement History',
      targetElement: '_StockMovement',
      position: 20
    }
  ]

  @UI.hidden: true
  ProductUUID;

  @UI: {
    lineItem: [ 
      { position: 10, label: 'Product ID', importance: #HIGH },
      { type: #FOR_ACTION, dataAction: 'reorderStock', label: 'Reorder Stock', position: 1 }
    ],
    identification: [ { position: 10 } ],
    selectionField: [ { position: 10 } ]
  }
  ProductID;

  @UI: {
    lineItem: [ { position: 20, label: 'Product Name', importance: #HIGH } ],
    identification: [ { position: 20 } ]
  }
  ProductName;

  @UI: {
    lineItem: [ { position: 30, label: 'Category' } ],
    identification: [ { position: 30 } ],
    selectionField: [ { position: 20 } ]
  }
  Category;

  @UI: {
    lineItem: [ { position: 40, label: 'Unit Price' } ],
    identification: [ { position: 40 } ]
  }
  UnitPrice;

  @UI: {
    lineItem: [ { position: 50, label: 'Current Stock', importance: #HIGH } ],
    identification: [ { position: 50 } ]
  }
  CurrentStock;

  @UI: {
    lineItem: [ { position: 60, label: 'Minimum Stock' } ],
    identification: [ { position: 60 } ]
  }
  MinimumStock;

  @UI: {
    lineItem: [ { position: 70, label: 'Stock Status', criticality: 'StockStatus' } ],
    dataPoint: { qualifier: 'StockStatusDataPoint', title: 'Stock Status', criticality: 'StockStatus' }
  }
  StockStatus;
}
```
