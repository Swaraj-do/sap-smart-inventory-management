# ABAP RAP Behavior Definition & ABAP Handler Class Samples

This file contains the complete **Behavior Definition** (`.bdef`) code for both Interface and Projection levels, along with the full ABAP OO **Behavior Implementation Handler Class** (`BP_ZI_PRODUCT_TP`).

---

## 1. Interface Behavior Definition (`ZI_Product_TP.bdef`)

```abap
managed implementation in class bp_i_product_tp unique;
strict ( 2 );
with draft;

define behavior for ZI_Product_TP alias Product
persistent table zint_product
draft table zint_prod_d
lock master
total etag LastChangedAt
etag master LocalLastChangedAt
authorization master ( global )
{
  create;
  update;
  delete;
  association _StockMovement { create; with draft; }

  field ( readonly ) ProductUUID, CurrentStock, StockStatus, CreatedBy, CreatedAt, LastChangedBy, LastChangedAt, LocalLastChangedAt;
  field ( mandatory : create ) ProductID, ProductName, UnitPrice, CurrencyCode, MinimumStock;

  draft action Edit;
  draft action Activate optimized;
  draft action Discard;
  draft action Resume;
  draft determine action Prepare
  {
    validation validateMinimumStock;
    validation validateQuantity;
  }

  // Actions
  action reorderStock result [1] $self;

  // Determinations
  determination setStatus on modify { field CurrentStock, MinimumStock; }
  determination calculateCurrentStock on save { create; update; }

  // Validations
  validation validateMinimumStock on save { field MinimumStock, UnitPrice; create; update; }

  mapping for zint_product
  {
    ProductUUID        = product_uuid;
    ProductID          = product_id;
    ProductName        = product_name;
    Category           = category;
    UnitPrice          = unit_price;
    CurrencyCode       = currency_code;
    CurrentStock       = current_stock;
    MinimumStock       = minimum_stock;
    StockStatus        = stock_status;
    CreatedBy          = created_by;
    CreatedAt          = created_at;
    LastChangedBy      = last_changed_by;
    LastChangedAt      = last_changed_at;
    LocalLastChangedAt = local_last_changed_at;
  }
}

define behavior for ZI_StockMovement_TP alias StockMovement
persistent table zint_stockmvt
draft table zint_stkmvt_d
lock dependent by _Product
etag master LocalLastChangedAt
authorization dependent by _Product
{
  update;
  delete;
  association _Product { with draft; }

  field ( readonly ) MovementUUID, ParentUUID, CreatedBy, CreatedAt, LastChangedBy, LastChangedAt, LocalLastChangedAt;
  field ( mandatory : create ) MovementType, Quantity, MovementDate;

  validation validateQuantity on save { field Quantity, MovementType; create; }

  mapping for zint_stockmvt
  {
    MovementUUID       = movement_uuid;
    ParentUUID         = parent_uuid;
    MovementID         = movement_id;
    ProductID          = product_id;
    MovementType       = movement_type;
    Quantity           = quantity;
    MovementDate       = movement_date;
    Remarks            = remarks;
    CreatedBy          = created_by;
    CreatedAt          = created_at;
    LastChangedBy      = last_changed_by;
    LastChangedAt      = last_changed_at;
    LocalLastChangedAt = local_last_changed_at;
  }
}
```

---

## 2. Projection Behavior Definition (`ZC_Product_TP.bdef`)

```abap
projection;
strict ( 2 );
use draft;

define behavior for ZC_Product_TP alias Product
{
  use create;
  use update;
  use delete;

  use action Edit;
  use action Activate;
  use action Discard;
  use action Resume;
  use action Prepare;
  use action reorderStock;

  use association _StockMovement { create; use draft; }
}

define behavior for ZC_StockMovement_TP alias StockMovement
{
  use update;
  use delete;

  use association _Product { use draft; }
}
```

---

## 3. ABAP Behavior Implementation Class (`BP_ZI_PRODUCT_TP`)

```abap
CLASS bp_i_product_tp DEFINITION PUBLIC ABSTRACT FINAL FOR BEHAVIOR OF zi_product_tp.
ENDCLASS.

CLASS bp_i_product_tp IMPLEMENTATION.
ENDCLASS.
```

### Local Handler Implementation (`BP_ZI_PRODUCT_TP.clas.locals_imp.abap`)

```abap
CLASS lhc_Product DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.

    METHODS get_global_authorizations FOR GLOBAL AUTHORIZATION
      IMPORTING REQUEST requested_authorizations FOR Product RESULT result.

    METHODS reorderStock FOR MODIFY
      IMPORTING keys FOR ACTION Product~reorderStock RESULT result.

    METHODS setStatus FOR DETERMINE ON MODIFY
      IMPORTING keys FOR Product~setStatus.

    METHODS calculateCurrentStock FOR DETERMINE ON SAVE
      IMPORTING keys FOR Product~calculateCurrentStock.

    METHODS validateMinimumStock FOR VALIDATE ON SAVE
      IMPORTING keys FOR Product~validateMinimumStock.

ENDCLASS.

CLASS lhc_Product IMPLEMENTATION.

  METHOD get_global_authorizations.
    IF requested_authorizations-%create = if_abap_behv=>mk-on.
      AUTHORITY-CHECK OBJECT 'Z_INV_AUTH'
        ID 'ACTVT' FIELD '01'.
      IF sy-subrc <> 0.
        result-%create = if_abap_behv=>auth-unauthorized.
      ENDIF.
    ENDIF.
  ENDMETHOD.

  METHOD setStatus.
    " Read Product records
    READ ENTITIES OF zi_product_tp IN LOCAL MODE
      ENTITY Product
        FIELDS ( CurrentStock MinimumStock ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_products).

    DATA: lt_update TYPE TABLE FOR UPDATE zi_product_tp.

    LOOP AT lt_products ASSIGNING FIELD-SYMBOL(<fs_product>).
      DATA(lv_status) = VALUE zint_status( ).
      
      IF <fs_product>-CurrentStock IS INITIAL OR <fs_product>-CurrentStock = 0.
        lv_status = '3'. " Critical / Out of stock
      ELSEIF <fs_product>-CurrentStock < <fs_product>-MinimumStock.
        lv_status = '2'. " Warning / Low stock
      ELSE.
        lv_status = '1'. " Healthy / OK
      ENDIF.

      APPEND VALUE #( %tky        = <fs_product>-%tky
                      StockStatus = lv_status ) TO lt_update.
    ENDLOOP.

    IF lt_update IS NOT INITIAL.
      MODIFY ENTITIES OF zi_product_tp IN LOCAL MODE
        ENTITY Product
          UPDATE FIELDS ( StockStatus ) WITH lt_update.
    ENDIF.
  ENDMETHOD.

  METHOD calculateCurrentStock.
    " Read associated stock movements via EML
    READ ENTITIES OF zi_product_tp IN LOCAL MODE
      ENTITY Product BY \_StockMovement
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(lt_movements).

    READ ENTITIES OF zi_product_tp IN LOCAL MODE
      ENTITY Product
        FIELDS ( CurrentStock ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_products).

    DATA: lt_product_update TYPE TABLE FOR UPDATE zi_product_tp.

    LOOP AT lt_products ASSIGNING FIELD-SYMBOL(<fs_prod>).
      DATA(lv_total_stock) = 0.
      
      LOOP AT lt_movements ASSIGNING FIELD-SYMBOL(<fs_mvt>) WHERE ParentUUID = <fs_prod>-ProductUUID.
        CASE <fs_mvt>-MovementType.
          WHEN 'GR' OR 'AD'. " Goods Receipt or Positive Adjustment
            lv_total_stock = lv_total_stock + <fs_mvt>-Quantity.
          WHEN 'GI'.        " Goods Issue
            lv_total_stock = lv_total_stock - <fs_mvt>-Quantity.
        ENDCASE.
      ENDLOOP.

      APPEND VALUE #( %tky         = <fs_prod>-%tky
                      CurrentStock = lv_total_stock ) TO lt_product_update.
    ENDLOOP.

    IF lt_product_update IS NOT INITIAL.
      MODIFY ENTITIES OF zi_product_tp IN LOCAL MODE
        ENTITY Product
          UPDATE FIELDS ( CurrentStock ) WITH lt_product_update.
    ENDIF.
  ENDMETHOD.

  METHOD validateMinimumStock.
    READ ENTITIES OF zi_product_tp IN LOCAL MODE
      ENTITY Product
        FIELDS ( MinimumStock UnitPrice ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_products).

    LOOP AT lt_products ASSIGNING FIELD-SYMBOL(<fs_prod>).
      IF <fs_prod>-MinimumStock < 0.
        APPEND VALUE #( %tky = <fs_prod>-%tky ) TO failed-product.
        APPEND VALUE #( %tky = <fs_prod>-%tky
                        %msg = new_message_with_text(
                                 severity = if_abap_behv_message=>severity-error
                                 text     = 'Minimum stock threshold cannot be negative.' )
                        %element-MinimumStock = if_abap_behv=>mk-on ) TO reported-product.
      ENDIF.

      IF <fs_prod>-UnitPrice <= 0.
        APPEND VALUE #( %tky = <fs_prod>-%tky ) TO failed-product.
        APPEND VALUE #( %tky = <fs_prod>-%tky
                        %msg = new_message_with_text(
                                 severity = if_abap_behv_message=>severity-error
                                 text     = 'Unit price must be strictly greater than zero.' )
                        %element-UnitPrice = if_abap_behv=>mk-on ) TO reported-product.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

  METHOD reorderStock.
    READ ENTITIES OF zi_product_tp IN LOCAL MODE
      ENTITY Product
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(lt_products).

    LOOP AT lt_products ASSIGNING FIELD-SYMBOL(<fs_prod>).
      " Reorder Logic trigger: Create replenishment log entry
      DATA(lv_reorder_qty) = ( <fs_prod>-MinimumStock * 2 ) - <fs_prod>-CurrentStock.

      APPEND VALUE #( %tky = <fs_prod>-%tky
                      %param = <fs_prod> ) TO result.
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.

CLASS lhc_StockMovement DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS validateQuantity FOR VALIDATE ON SAVE
      IMPORTING keys FOR StockMovement~validateQuantity.
ENDCLASS.

CLASS lhc_StockMovement IMPLEMENTATION.
  METHOD validateQuantity.
    READ ENTITIES OF zi_product_tp IN LOCAL MODE
      ENTITY StockMovement
        FIELDS ( Quantity MovementType ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_movements).

    LOOP AT lt_movements ASSIGNING FIELD-SYMBOL(<fs_mvt>).
      IF <fs_mvt>-Quantity <= 0.
        APPEND VALUE #( %tky = <fs_mvt>-%tky ) TO failed-stockmovement.
        APPEND VALUE #( %tky = <fs_mvt>-%tky
                        %msg = new_message_with_text(
                                 severity = if_abap_behv_message=>severity-error
                                 text     = 'Movement quantity must be greater than zero.' )
                        %element-Quantity = if_abap_behv=>mk-on ) TO reported-stockmovement.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```
