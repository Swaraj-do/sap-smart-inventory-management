# Mockup: SAP Fiori Elements List Report & Object Page

## 1. List Report Screen Mockup

The **Product List Report** provides search, dynamic filtering, multi-attribute sorting, status badges, and triggerable instance actions (`Reorder Stock`).

```
+---------------------------------------------------------------------------------------------------------+
| Products (142)                                                                  [Adapt Filters] [Export]|
+---------------------------------------------------------------------------------------------------------+
| [ Filter Bar ]                                                                                          |
| Product ID: [ PRD-*       ]  Category: [ All Categories v ]  Stock Status: [ Low Stock (Warning/Crit) v]|
|                                                                              [ Go ]  [ Clear ]          |
+---------------------------------------------------------------------------------------------------------+
| Table Toolbar                                                                                           |
| Products (8 filtered)                           [ Reorder Stock ]  [ Create ] [ Delete ] [ Settings ]   |
+---------------------------------------------------------------------------------------------------------+
| [X] | Product ID | Product Name           | Category    | Unit Price | Stock | Min  | Status           |
|-----|------------|------------------------|-------------|------------|-------|------|------------------|
| [ ] | PRD-1001   | Power Supply Unit 500W | Electronics | $ 89.00    | 150   | 20   | [ Status: OK ]   |
| [X] | PRD-1002   | Sensor Module X1       | Electronics | $ 210.50   | 12    | 25   | [!] WARNING      |
| [ ] | PRD-1008   | Hydraulic High Hose    | Mechanical  | $ 45.00    | 0     | 10   | [X] CRITICAL     |
| [ ] | PRD-2005   | Heavy Bearing Ring     | Mechanical  | $ 145.50   | 5     | 15   | [!] WARNING      |
| [ ] | PRD-3012   | Servo Motor 24V        | Automation  | $ 520.00   | 2     | 8    | [!] WARNING      |
|-----|------------|------------------------|-------------|------------|-------|------|------------------|
| Pagination: < 1 of 1 >                                                                                  |
+---------------------------------------------------------------------------------------------------------+
```

---

## 2. Object Page Screen Mockup (Header & Facets)

When a user selects a product row (e.g. `PRD-1002`), the **Fiori Object Page** opens with detailed attributes and child stock movement lists.

```
+---------------------------------------------------------------------------------------------------------+
| < Products  |  Product: Industrial Sensor Module X1 (PRD-1002)             [ Reorder Stock ] [ Edit ]   |
+---------------------------------------------------------------------------------------------------------+
| HEADER FACETS                                                                                           |
| +-------------------------+  +-------------------------+  +-----------------------------------+ |
| | Stock Health Status     |  | Current Inventory       |  | Total Inventory Value             | |
| | [!] WARNING (Low Stock) |  | 12 Units (Min: 25)      |  | EUR 2,526.00                      | |
| +-------------------------+  +-------------------------+  +-----------------------------------+ |
+---------------------------------------------------------------------------------------------------------+
| ANCHOR NAVIGATION BAR                                                                                   |
| [ General Information ]  [ Stock Movement History ]  [ Admin Data ]                                     |
+---------------------------------------------------------------------------------------------------------+
| SECTION 1: General Information                                                                          |
|                                                                                                         |
|   Product ID    : PRD-1002                     Unit Price    : EUR 210.50                            |
|   Product Name  : Industrial Sensor Module X1  Currency      : EUR                                      |
|   Category      : Electronics                  Minimum Stock : 25 Units                                 |
+---------------------------------------------------------------------------------------------------------+
| SECTION 2: Stock Movement History (Composition Items)                                                   |
|                                                                      [ Create Movement ] [ Delete ]     |
| +-----------------------------------------------------------------------------------------------------+ |
| | Movement ID | Date       | Movement Type     | Quantity | Remarks                       | User       | |
| |-------------|------------|-------------------|----------|-------------------------------|------------| |
| | MVT-9012    | 2026-08-07 | Goods Issue (GI)  | 15       | Dispatched to Line A          | W_USER01   | |
| | MVT-8510    | 2026-07-28 | Goods Receipt(GR) | 50       | Vendor Inbound PO #45000810   | INB_RECEIV | |
| | MVT-7201    | 2026-07-15 | Adjustment (AD)   | 3        | Physical inventory count diff | INV_CTRL   | |
| +-----------------------------------------------------------------------------------------------------+ |
+---------------------------------------------------------------------------------------------------------+
```
