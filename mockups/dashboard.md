# Mockup: SAP Fiori Overview Page (Inventory Dashboard)

## 1. Screen Layout Overview

The **Inventory Dashboard** provides warehouse managers and inventory controllers with high-level visual KPIs, stock alert summaries, movement trends, and direct navigation to detailed product manage screens.

```
+---------------------------------------------------------------------------------------------------------+
| [SAP Shell Bar]  SAP S/4HANA  |  Smart Inventory Management  |  Search...              (User: S_MOHANTY)|
+---------------------------------------------------------------------------------------------------------+
| Dashboard  |  Product Master  |  Stock Movements  |  Analytics                                           |
+---------------------------------------------------------------------------------------------------------+
|                                                                                                         |
|  +-----------------------+  +-----------------------+  +-----------------------+  +-------------------+ |
|  | TOTAL PRODUCTS        |  | LOW STOCK ALERTS      |  | TOTAL STOCK VALUE     |  | PENDING REORDERS  | |
|  |                       |  |                       |  |                       |  |                   | |
|  |     142               |  |     8  [!]            |  |  EUR 1,245,800.00     |  |     3             | |
|  |                       |  |                       |  |                       |  |                   | |
|  |  +12% vs last month   |  |  Requires Attention   |  |  Active Inventory     |  |  Action Required  | |
|  +-----------------------+  +-----------------------+  +-----------------------+  +-------------------+ |
|                                                                                                         |
|  +---------------------------------------------------+  +---------------------------------------------+ |
|  | CARD 1: Low Stock Items (Critical & Warning)      |  | CARD 2: Stock Movement Breakdown (30 Days)  | |
|  +---------------------------------------------------+  +---------------------------------------------+ |
|  | Product ID | Name           | Current | Min | Stat |  | Goods Receipts (GR) : [################] 65%| |
|  |------------|----------------|---------|-----|------|  | Goods Issues (GI)   : [########      ] 25%| |
|  | PRD-1002   | Sensor Mod X1  | 12      | 25  | [!]  |  | Stock Transfers(TR) : [###           ] 10%| |
|  | PRD-1008   | Hydraulic Hose | 0       | 10  | [X]  |  |                                             | |
|  | PRD-2005   | Bearing Ring   | 5       | 15  | [!]  |  | Total Movements: 420 Transactions           | |
|  | PRD-3012   | Servo Motor    | 2       | 8   | [!]  |  |                                             | |
|  |            |                |         |     |      |  |                                             | |
|  | [ View All Low Stock Items (8) ]                  |  | [ Open Full Analytics ]                     | |
|  +---------------------------------------------------+  +---------------------------------------------+ |
|                                                                                                         |
|  +---------------------------------------------------------------------------------------------------+  |
|  | CARD 3: Recent Stock Movements Audit Stream                                                       |  |
|  +---------------------------------------------------------------------------------------------------+  |
|  | Movement ID | Date       | Product ID | Type | Quantity | Remarks                       | User     |  |
|  |-------------|------------|------------|------|----------|-------------------------------|----------|  |
|  | MVT-9012    | 2026-08-07 | PRD-1002   | GI   | -15      | Dispatched to Line A          | W_USER01 |  |
|  | MVT-9011    | 2026-08-07 | PRD-2005   | GR   | +50      | Inbound PO #45000912          | W_USER02 |  |
|  | MVT-9010    | 2026-08-06 | PRD-1008   | AD   | -2       | Damaged stock write-off       | INV_CTRL |  |
|  +---------------------------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------------------------+
```

---

## 2. Key UX Components & Features

1. **Analytical Header KPIs**:
   * **Total Products**: Numeric aggregate of active material master records.
   * **Low Stock Alerts**: Highlighted in semantic Warning/Critical state (`Critical` count badge).
   * **Total Stock Value**: Dynamic currency aggregation (`SUM(CurrentStock * UnitPrice)`).
   * **Pending Reorders**: Actionable counter indicating active replenishment workflows.

2. **Card 1: Low Stock Items Quick Action**:
   * Table card with direct inline status indicators:
     * `[!]` Yellow Warning badge (`CurrentStock < MinimumStock`).
     * `[X]` Red Critical badge (`CurrentStock == 0`).
   * Clicking a row navigates directly to the target **Product Object Page** with pre-loaded draft actions.

3. **Card 2: Movement Type Breakdown Chart**:
   * Analytical Donut/Bar chart visualization representing stock transaction volume by type.

4. **Card 3: Audit Log Stream**:
   * Chronological feed of top recent inventory movements for immediate operational visibility.
