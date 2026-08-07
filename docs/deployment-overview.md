# SAP S/4HANA Deployment & Landscape Management

## 1. SAP Transport & System Landscape Overview

The **Smart Inventory Management System** is developed across a standard 3-tier SAP S/4HANA landscape:

```
[ DEV Client 100 ] -------------> [ QAS Client 200 ] -------------> [ PRD Client 300 ]
  Development &                     Quality Assurance,                Production Runtime,
  Unit Testing                      Integration Testing               Real-time Operations
  (DEVK900001)                      (TR Import & Validation)          (Live Warehouse)
```

---

## 2. Package & Software Component Assignment

* **Development Package**: `ZSMART_INVENTORY` (Local Transportable Package)
* **Software Component**: `HOME` or `ZLOCAL` (Customer Extensions)
* **Application Component**: `MM-IM` (Materials Management - Inventory Management Extension)
* **Super-Package**: `ZEXT_SOLUTIONS`

---

## 3. ABAP Development Tools (ADT) & Git Workflow

### 3.1 ADT Object Transport Checklist

When promoting objects from DEV to QAS via Transport Organizer (`STMS`), the workbench transport request (`DEVK900001`) must include the following object types:

| Object Type | Name / Pattern | Description |
| :--- | :--- | :--- |
| **TABL** | `ZINT_PRODUCT`, `ZINT_STOCKMVT` | Data Dictionary Active Tables |
| **TABL** | `ZINT_PROD_D`, `ZINT_STKMVT_D` | Data Dictionary Draft Tables |
| **DDLS** | `ZI_PRODUCT_TP`, `ZI_STOCKMOVEMENT_TP` | CDS Interface Views |
| **DDLS** | `ZC_PRODUCT_TP`, `ZC_STOCKMOVEMENT_TP` | CDS Projection Views |
| **DDLX** | `ZC_PRODUCT_TP`, `ZC_STOCKMOVEMENT_TP` | Metadata Extensions |
| **BDEF** | `ZI_PRODUCT_TP`, `ZC_PRODUCT_TP` | Behavior Definitions |
| **CLAS** | `BP_ZI_PRODUCT_TP` | ABAP Behavior Implementation Class |
| **SRVD** | `ZUI_SMART_INVENTORY` | Service Definition |
| **SRVB** | `ZUI_SMART_INVENTORY_O4` | Service Binding (OData V4 UI) |
| **DCL** | `ZI_PRODUCT_TP_DCL` | Core Data Services Access Control |

---

## 4. OData V4 Service Activation Procedure

### 4.1 System Registration & Activation
In SAP S/4HANA OData V4 services are registered locally in transaction `/IWFND/V4_ADMIN` or `/IWFND/MAINT_SERVICE`:

1. Open transaction `/IWFND/V4_ADMIN`.
2. Select **Publish Service Groups**.
3. System Alias: `LOCAL`.
4. Service Group ID: `ZUI_SMART_INVENTORY_O4`.
5. Click **Publish Service Group**.
6. Verify Service Group status is set to `ACTIVE`.

### 4.2 ICF Node Activation
1. Open Transaction `SICF`.
2. Navigate path: `/sap/opu/odata4/sap/zui_smart_inventory_o4/`.
3. Right-click node `zui_smart_inventory_o4` -> **Activate Service**.

---

## 5. SAP Fiori Launchpad (FLP) Integration

To expose the Fiori Elements application to warehouse personnel on SAP Fiori Launchpad:

### 5.1 Catalog & Group Configuration
* **Technical Catalog**: `ZCAT_INVENTORY_MGMT`
* **Business Group**: `ZGRP_WAREHOUSE_OPERATIONS`
* **Semantic Object**: `SmartInventory`
* **Action**: `manage`

### 5.2 Target Mapping Setup
* **App Type**: SAP Fiori Elements (Generic LROP Component)
* **Component ID**: `sap.fe.templates.ListReport`
* **Service URL**: `/sap/opu/odata4/sap/zui_smart_inventory_o4/srvd/sap/zui_smart_inventory/0001/`
* **Entity Set**: `Product`

### 5.3 Business Roles (PFCG)
* **Role 1**: `Z_SMART_INV_MANAGER` (Full CRUD + Reorder Action permissions)
* **Role 2**: `Z_SMART_INV_OPERATOR` (Read-only + Goods Movement entry permissions)

---

## 6. Post-Deployment Verification & Diagnostics

1. **OData V4 Service Test**:  
   Execute HTTP `GET` in Gateway Client (`/IWFND/GW_CLIENT` or Postman):  
   `/sap/opu/odata4/sap/zui_smart_inventory_o4/srvd/sap/zui_smart_inventory/0001/$metadata`
2. **Draft Cleanup Job**:  
   Schedule standard ABAP background job `R_RAP_DRAFT_GARBAGE_COLLECT` to periodically purge expired draft table records.
3. **ABAP Runtime Error Monitoring**:  
   Monitor transaction `ST22` for short dumps during EML execution.
4. **App Log Diagnostics**:  
   Inspect transaction `SLG1` (Object: `ZSMART_INV`) for custom application logging.
