# Data Model & Data Dictionary Specification

## 1. Data Model Overview

The Smart Inventory Management System data model comprises two relational entities structured in a parent-child hierarchy:
* **Product** (Header Entity / Root)
* **StockMovement** (Item Entity / Child)

A **Product** represents a stocked item in the warehouse master catalog. A **StockMovement** represents an individual transactional record representing stock intake, dispatch, transfer, or adjustment.

---

## 2. Entity Relationship Diagram (ERD)

```
+------------------------------------+           +------------------------------------+
|            PRODUCT                 |           |           STOCK_MOVEMENT           |
+------------------------------------+           +------------------------------------+
| PK  ProductUUID      : RAW(16)     |<---1   *--| PK  MovementUUID     : RAW(16)     |
| UK  ProductID        : CHAR(10)    |           | FK  ParentUUID       : RAW(16)     |
|     ProductName      : CHAR(40)    |           | UK  MovementID       : CHAR(10)    |
|     Category         : CHAR(20)    |           |     ProductID        : CHAR(10)    |
|     UnitPrice        : CURR(15,2)  |           |     MovementType     : CHAR(2)     |
|     CurrencyCode     : CUKY(5)     |           |     Quantity         : INT4        |
|     CurrentStock     : INT4        |           |     MovementDate     : DATS        |
|     MinimumStock     : INT4        |           |     Remarks          : CHAR(100)   |
|     StockStatus      : CHAR(1)     |           |     CreatedBy        : CHAR(12)    |
|     CreatedBy        : CHAR(12)    |           |     CreatedAt        : DEC(21,7)   |
|     CreatedAt        : DEC(21,7)   |           |     LastChangedBy    : CHAR(12)    |
|     LastChangedBy    : CHAR(12)    |           |     LastChangedAt    : DEC(21,7)   |
|     LastChangedAt    : DEC(21,7)   |           |     LocalLastChangedAt: DEC(21,7)  |
|     LocalLastChangedAt: DEC(21,7)  |           +------------------------------------+
+------------------------------------+
```

---

## 3. Data Dictionary (DDIC) Table Specifications

### 3.1 Header Table: `ZINT_PRODUCT`

| Field Name | Key | Data Element | Domain / Data Type | Length | Dec | Description |
| :--- | :---: | :--- | :--- | :---: | :---: | :--- |
| `CLIENT` | **K** | `MANDT` | `CLNT` | 3 | 0 | Client / Tenant |
| `PRODUCT_UUID` | **K** | `SYSUUID_X16` | `RAW` | 16 | 0 | Technical Primary Key (UUID) |
| `PRODUCT_ID` | | `ZINT_PRODUCT_ID` | `CHAR` | 10 | 0 | Semantic Product ID (e.g. PRD-1001) |
| `PRODUCT_NAME` | | `ZINT_PROD_NAME` | `CHAR` | 40 | 0 | Product Commercial Name |
| `CATEGORY` | | `ZINT_CATEGORY` | `CHAR` | 20 | 0 | Product Category (Electronics, Furniture, etc.) |
| `UNIT_PRICE` | | `SAP_EDIT_PRICE` | `CURR` | 15 | 2 | Unit Price Amount |
| `CURRENCY_CODE` | | `WAERS` | `CUKY` | 5 | 0 | Price Currency Unit (EUR, USD, INR) |
| `CURRENT_STOCK` | | `ZINT_STOCK_QTY` | `INT4` | 10 | 0 | Total Aggregate Stock On-Hand |
| `MINIMUM_STOCK` | | `ZINT_STOCK_QTY` | `INT4` | 10 | 0 | Minimum Reorder Stock Threshold |
| `STOCK_STATUS` | | `ZINT_STATUS` | `CHAR` | 1 | 0 | Stock Health Status (1=OK, 2=WARNING, 3=CRITICAL) |
| `CREATED_BY` | | `ABP_CREATION_USER` | `CHAR` | 12 | 0 | Audit: Created By User |
| `CREATED_AT` | | `ABP_CREATION_TSTMP` | `DEC` | 21 | 7 | Audit: Created At Timestamp |
| `LAST_CHANGED_BY` | | `ABP_LASTCHANGE_USER`| `CHAR` | 12 | 0 | Audit: Last Changed By User |
| `LAST_CHANGED_AT` | | `ABP_LASTCHANGE_TSTMP`| `DEC` | 21 | 7 | Audit: Total Change Timestamp |
| `LOCAL_LAST_CHANGED_AT` | | `ABP_LOCL_LASTCHANGE_TSTMP` | `DEC` | 21 | 7 | Audit: Local Instance ETag Timestamp |

---

### 3.2 Child Table: `ZINT_STOCKMVT`

| Field Name | Key | Data Element | Domain / Data Type | Length | Dec | Description |
| :--- | :---: | :--- | :--- | :---: | :---: | :--- |
| `CLIENT` | **K** | `MANDT` | `CLNT` | 3 | 0 | Client / Tenant |
| `MOVEMENT_UUID` | **K** | `SYSUUID_X16` | `RAW` | 16 | 0 | Technical Movement Key (UUID) |
| `PARENT_UUID` | | `SYSUUID_X16` | `RAW` | 16 | 0 | Foreign Key to `ZINT_PRODUCT.PRODUCT_UUID` |
| `MOVEMENT_ID` | | `ZINT_MVT_ID` | `CHAR` | 10 | 0 | Semantic Movement ID (e.g. MVT-9001) |
| `PRODUCT_ID` | | `ZINT_PRODUCT_ID` | `CHAR` | 10 | 0 | Semantic Product ID Reference |
| `MOVEMENT_TYPE` | | `ZINT_MVT_TYPE` | `CHAR` | 2 | 0 | Movement Type (`GR`, `GI`, `TR`, `AD`) |
| `QUANTITY` | | `ZINT_STOCK_QTY` | `INT4` | 10 | 0 | Movement Quantity |
| `MOVEMENT_DATE` | | `DATUM` | `DATS` | 8 | 0 | Transaction Execution Date |
| `REMARKS` | | `ZINT_REMARKS` | `CHAR` | 100 | 0 | Notes / Document Reference |
| `CREATED_BY` | | `ABP_CREATION_USER` | `CHAR` | 12 | 0 | Audit: Created By User |
| `CREATED_AT` | | `ABP_CREATION_TSTMP` | `DEC` | 21 | 7 | Audit: Created At Timestamp |
| `LAST_CHANGED_BY` | | `ABP_LASTCHANGE_USER`| `CHAR` | 12 | 0 | Audit: Last Changed By User |
| `LAST_CHANGED_AT` | | `ABP_LASTCHANGE_TSTMP`| `DEC` | 21 | 7 | Audit: Total Change Timestamp |
| `LOCAL_LAST_CHANGED_AT` | | `ABP_LOCL_LASTCHANGE_TSTMP` | `DEC` | 21 | 7 | Audit: Local Instance ETag Timestamp |

---

## 4. Movement Types & Stock Impact Matrix

| Movement Type | Code | Description | Stock Impact Formula |
| :--- | :---: | :--- | :--- |
| **Goods Receipt** | `GR` | Stock intake from vendor purchase or production output | `CurrentStock = CurrentStock + MovementQuantity` |
| **Goods Issue** | `GI` | Stock deduction for customer sales order or internal consumption | `CurrentStock = CurrentStock - MovementQuantity` |
| **Transfer** | `TR` | Stock relocation between bins/warehouses | `CurrentStock = CurrentStock` (Net Zero internal shift) |
| **Adjustment** | `AD` | Inventory count reconciliation / damage write-off | `CurrentStock = CurrentStock +/- AdjustmentQuantity` |

---

## 5. Data Validation & Business Integrity Rules

1. **Stock Non-Negativity Rule**: A Goods Issue (`GI`) movement must never result in `CurrentStock < 0`. If `Quantity > CurrentStock`, validation raises a state message.
2. **Positive Quantity Constraint**: `MovementQuantity` must strictly be greater than zero (`Quantity > 0`).
3. **Threshold Consistency Rule**: `MinimumStock` must be greater than or equal to zero (`MinimumStock >= 0`).
4. **Currency Code Constraint**: `UnitPrice` requires a valid ISO currency code bound via `CUKY` field reference `@Semantics.amount.currencyCode: 'CurrencyCode'`.
