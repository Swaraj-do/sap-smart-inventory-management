# Mockup: Goods Movement Entry Dialog & History

## 1. Stock Movement Transaction Entry Dialog

When a user clicks **[ Create Movement ]** on the Product Object Page, a modal popup appears to record a new stock transaction in draft mode.

```
+-----------------------------------------------------------------------------------+
| Create Stock Movement for Product PRD-1002                                    [X] |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  * Product ID       : [ PRD-1002                          ] (Read-only)           |
|    Product Name     : Industrial Sensor Module X1                                 |
|    Available Stock  : 12 Units                                                    |
|                                                                                   |
|  * Movement Type    : [ Goods Issue (GI)                v ]                       |
|                       | Goods Receipt (GR)              |                         |
|                       | Goods Issue (GI)                |                         |
|                       | Transfer (TR)                   |                         |
|                       | Stock Adjustment (AD)           |                         |
|                                                                                   |
|  * Movement Date    : [ 2026-08-07                      ] [DatePicker]            |
|                                                                                   |
|  * Quantity         : [ 15                              ] Units                   |
|                       (Error: Quantity 15 exceeds available stock 12!)           |
|                                                                                   |
|    Remarks          : [ Dispatched to Production Line A                         ] |
|                                                                                   |
+-----------------------------------------------------------------------------------+
|                                                         [ Apply ]   [ Cancel ]    |
+-----------------------------------------------------------------------------------+
```

---

## 2. Validation State Display & Toast Notification

### 2.1 Error State (Validation Triggered)
If the user attempts to post a Goods Issue exceeding current inventory (`Quantity > CurrentStock`), the dialog displays inline SAP Fiori Message Strip:

```
+-----------------------------------------------------------------------------------+
| [!] ERROR: Goods Issue quantity (15) exceeds available stock (12).               |
|     Adjust movement quantity or post a Goods Receipt first.                       |
+-----------------------------------------------------------------------------------+
```

### 2.2 Success Toast Notification
Upon entering valid details (e.g. `Goods Receipt`, `Quantity: +50`) and clicking **[ Apply ]** followed by **[ Save / Activate ]**:

```
+-----------------------------------------------------------------------------------+
|  [Check Icon]  Stock Movement MVT-9013 created successfully.                      |
|                Product stock updated: 12 -> 62 Units. [ Status: OK ]             |
+-----------------------------------------------------------------------------------+
```
