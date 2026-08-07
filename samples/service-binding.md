# ABAP Service Binding Configuration (`ZUI_SMART_INVENTORY_O4.srvb`)

The **Service Binding** connects the protocol-agnostic Service Definition (`ZUI_SMART_INVENTORY`) to a specific communication scenario—in this case, **OData V4 - UI**.

---

## 1. Service Binding Properties

* **Binding Name**: `ZUI_SMART_INVENTORY_O4`
* **Service Definition**: `ZUI_SMART_INVENTORY`
* **Binding Type**: `OData V4 - UI`
* **Package**: `ZSMART_INVENTORY`
* **Published Service Group**: `ZUI_SMART_INVENTORY_O4`

---

## 2. ABAP ADT XML Representation

```xml
<?xml version="1.0" encoding="utf-8"?>
<abapGit version="v1.0.0" serializer="LCL_OBJECT_SRVB" serializer_version="v1.0.0">
 <asx:abap xmlns:asx="http://www.sap.com/abapxml" version="1.0">
  <asx:values>
   <SRVB>
    <HEADER>
     <BINDING_NAME>ZUI_SMART_INVENTORY_O4</BINDING_NAME>
     <SERVICE_DEFINITION>ZUI_SMART_INVENTORY</SERVICE_DEFINITION>
     <BINDING_TYPE>ODATA_V4_UI</BINDING_TYPE>
     <DESCRIPTION>Smart Inventory OData V4 UI Binding</DESCRIPTION>
     <STATE>ACTIVE</STATE>
    </HEADER>
    <ENTITIES>
     <ENTITY>
      <ENTITY_NAME>Product</ENTITY_NAME>
      <CDS_ENTITY>ZC_PRODUCT_TP</CDS_ENTITY>
     </ENTITY>
     <ENTITY>
      <ENTITY_NAME>StockMovement</ENTITY_NAME>
      <CDS_ENTITY>ZC_STOCKMOVEMENT_TP</CDS_ENTITY>
     </ENTITY>
    </ENTITIES>
   </SRVB>
  </asx:values>
 </asx:abap>
</abapGit>
```

---

## 3. ADT Service Preview & Local Verification

Upon activating the Service Binding in Eclipse ADT:
1. Select entity `Product` in the ADT Service Binding editor.
2. Click **Preview** to launch the auto-generated SAP Fiori Elements Preview sandbox.
3. Test CRUD transactions, Draft activation sequence, and `reorderStock` action execution locally before FLP deployment.
