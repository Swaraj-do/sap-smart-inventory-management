# SAP RAP Business Object Design & Implementation

## 1. Business Object Architecture

The **Smart Inventory Management** Business Object (BO) is constructed using the RAP Managed Business Object design pattern with Draft capabilities.

```
       +-------------------------------------------------------+
       |             Root Entity: ZI_Product_TP                |
       |  Behavior: create, update, delete, draft, actions     |
       +-------------------------------------------------------+
                                  |
                                  | Composition (1 : N)
                                  v
       +-------------------------------------------------------+
       |           Child Entity: ZI_StockMovement_TP           |
       |  Behavior: create, update, delete, draft              |
       +-------------------------------------------------------+
```

---

## 2. Key Components of RAP Business Object

### 2.1 Managed Implementation Rationale
* **Standard Persistence**: The RAP framework automatically handles raw SQL `INSERT`, `UPDATE`, and `DELETE` operations on active tables (`ZINT_PRODUCT`, `ZINT_STOCKMVT`).
* **Custom ABAP Handler (`BP_ZI_PRODUCT_TP`)**: Invoked specifically during key execution phases:
  * `FOR DETERMINATION`: Executed during draft modification or save sequence to re-evaluate calculated fields.
  * `FOR VALIDATION`: Executed during `PREPARE` and `SAVE` to enforce business constraints.
  * `FOR ACTION`: Executed upon explicit user action trigger (e.g., `reorderStock`).

### 2.2 Draft Handling Capabilities (`WITH DRAFT`)
Draft handling permits users to initiate complex inventory adjustments without committing raw state instantly to active HANA storage:
* **Draft Tables**: `ZINT_PROD_D` (Header Draft), `ZINT_STKMVT_D` (Item Draft).
* **Draft Lifecycle**:
  1. `EDIT`: Copies active entity record into draft table.
  2. `MODIFY`: Saves field inputs incrementally to draft table.
  3. `PREPARE`: Triggers validations against draft state.
  4. `ACTIVATE`: Copies validated draft state into active table and deletes draft records.
  5. `DISCARD`: Purges draft state without altering active tables.

---

## 3. Detailed Behavior Specifications

### 3.1 Determinations

#### Determination 1: `calculateCurrentStock`
* **Trigger**: `on save` when a child `StockMovement` entity is created or modified.
* **Execution Logic**:
  1. Read all associated `_StockMovement` records for the target `ProductUUID`.
  2. Aggregate stock values based on `MovementType`:
     * If `GR` (Goods Receipt) or `AD` (+): Add `Quantity`.
     * If `GI` (Goods Issue) or `AD` (-): Subtract `Quantity`.
  3. Update `CurrentStock` on parent root `ZI_Product_TP` entity using EML (`MODIFY ENTITIES`).

#### Determination 2: `setStatus`
* **Trigger**: `on modify` when `CurrentStock` or `MinimumStock` changes.
* **Execution Logic**:
  * If `CurrentStock == 0`: Set `StockStatus = 3` (Critical / Out of Stock).
  * Else If `CurrentStock < MinimumStock`: Set `StockStatus = 2` (Warning / Low Stock).
  * Else: Set `StockStatus = 1` (OK / Healthy Stock).

---

### 3.2 Validations

#### Validation 1: `validateMinimumStock`
* **Trigger**: `on save` during `PREPARE` phase.
* **Checks**:
  * `MinimumStock` must be `>= 0`.
  * `UnitPrice` must be `> 0`.
* **Error Handling**: If validation fails, append error message to `reported-product` and mark entity key in `failed-product`.

#### Validation 2: `validateQuantity`
* **Trigger**: `on save` on child entity `ZI_StockMovement_TP`.
* **Checks**:
  * `Quantity` must be strictly positive (`Quantity > 0`).
  * If `MovementType == 'GI'`, verify `Quantity <= Parent.CurrentStock`.
* **Error Handling**: Raise target message *"Insufficient stock for Goods Issue movement."*

---

### 3.3 Actions

#### Action: `reorderStock`
* **Type**: Instance Action (`action reorderStock result [1] $self;`)
* **Behavior**:
  * Triggered by user from Fiori UI Object Page header.
  * Evaluates current stock deficit: `ReorderQty = ( MinimumStock * 2 ) - CurrentStock`.
  * Generates an internal purchase requisition log message and updates product replenishment flag.
  * Returns updated Product instance to refresh UI state immediately.

---

## 4. Authorization & Security Concept

Security is enforced at two distinct architectural levels:

### 4.1 RAP Behavior Authorization
* **Global Authorization (`authorization master ( global )`)**: Evaluates user activity authorizations (e.g. Create/Update permissions) before starting a transaction.
* **Instance Authorization**: Dynamically checks individual record permissions (e.g., restricts editing products assigned to restricted Warehouses/Plants).

```abap
CLASS lcl_authorizations DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS get_global_authorizations FOR GLOBAL AUTHORIZATION
      IMPORTING REQUEST requested_authorizations FOR Product RESULT result.
ENDCLASS.

CLASS lcl_authorizations IMPLEMENTATION.
  METHOD get_global_authorizations.
    IF requested_authorizations-%create = if_abap_behv=>mk-on.
      AUTHORITY-CHECK OBJECT 'Z_INV_AUTH'
        ID 'ACTVT' FIELD '01'. " 01 = Create
      IF sy-subrc <> 0.
        result-%create = if_abap_behv=>auth-unauthorized.
      ENDIF.
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

### 4.2 Core Data Services Data Control Language (DCL)
Data-level row security is applied automatically at database execution using CDS DCL:

```abap
@EndUserText.label: 'Access Control for ZI_Product_TP'
@MappingRole: true
define role ZI_PRODUCT_TP_DCL {
    grant select on ZI_Product_TP
    where ( ) = aspect pfcg_auth( Z_INV_AUTH, ACTVT = '03' );
}
```
