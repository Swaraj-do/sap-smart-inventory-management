# OData V4 REST API Specification

## 1. API Overview

The Smart Inventory Management service is exposed as an **OData V4 Web API** and **UI Service**, providing RESTful CRUD capabilities, expand queries, transactional draft management, and custom business actions.

* **Protocol**: OData V4 (JSON format)
* **Base Endpoint URL**:  
  `/sap/opu/odata4/sap/zui_smart_inventory_o4/srvd/sap/zui_smart_inventory/0001`
* **Authentication**: OAuth 2.0 / SAP SAML2 / HTTP Basic Auth

---

## 2. Entity Sets Exposed

| Entity Set Name | CDS Projection Source | Description | Supported Operations |
| :--- | :--- | :--- | :--- |
| `Product` | `ZC_Product_TP` | Master catalog of inventory products | `GET`, `POST`, `PATCH`, `DELETE` |
| `StockMovement` | `ZC_StockMovement_TP` | Child stock movement transactional records | `GET`, `POST`, `PATCH`, `DELETE` |

---

## 3. Endpoints & Sample Requests

### 3.1 Get All Products (Filtered & Expanded)

Retrieves all products with `StockStatus` = `'2'` (Warning / Low Stock), expanding their child stock movements.

* **Method**: `GET`
* **URL**:  
  `/Product?$filter=StockStatus eq '2'&$expand=_StockMovement&$select=ProductID,ProductName,CurrentStock,MinimumStock,StockStatus`

#### Sample HTTP Response (200 OK):
```json
{
  "@odata.context": "$metadata#Product(ProductID,ProductName,CurrentStock,MinimumStock,StockStatus,_StockMovement())",
  "value": [
    {
      "ProductUUID": "42010aee-21bc-1edb-8191-039121a80001",
      "ProductID": "PRD-1002",
      "ProductName": "Industrial Sensor Module X1",
      "Category": "Electronics",
      "CurrentStock": 12,
      "MinimumStock": 25,
      "StockStatus": "2",
      "_StockMovement": [
        {
          "MovementUUID": "42010aee-21bc-1edb-8191-039121a99001",
          "MovementID": "MVT-5001",
          "MovementType": "GI",
          "Quantity": 15,
          "MovementDate": "2026-08-01",
          "Remarks": "Dispatched for Assembly Line A"
        }
      ]
    }
  ]
}
```

---

### 3.2 Create Product (Draft Mode Initial Step)

Creates a new product record in draft state.

* **Method**: `POST`
* **URL**: `/Product`
* **Headers**: `Content-Type: application/json`

#### Sample Request Payload:
```json
{
  "ProductID": "PRD-2005",
  "ProductName": "Heavy Duty Bearing Ring",
  "Category": "Mechanical",
  "UnitPrice": 145.50,
  "CurrencyCode": "EUR",
  "CurrentStock": 100,
  "MinimumStock": 30
}
```

#### Sample HTTP Response (201 Created):
```json
{
  "@odata.context": "$metadata#Product/$entity",
  "ProductUUID": "550e8400-e29b-41d4-a716-446655440000",
  "ProductID": "PRD-2005",
  "ProductName": "Heavy Duty Bearing Ring",
  "Category": "Mechanical",
  "UnitPrice": 145.50,
  "CurrencyCode": "EUR",
  "CurrentStock": 100,
  "MinimumStock": 30,
  "StockStatus": "1",
  "IsActiveEntity": false,
  "HasActiveEntity": false
}
```

---

### 3.3 Add Stock Movement (Child Creation)

Posts a Goods Receipt movement against a specific Product UUID.

* **Method**: `POST`
* **URL**: `/Product(ProductUUID=550e8400-e29b-41d4-a716-446655440000)/_StockMovement`
* **Headers**: `Content-Type: application/json`

#### Sample Request Payload:
```json
{
  "MovementID": "MVT-7042",
  "ProductID": "PRD-2005",
  "MovementType": "GR",
  "Quantity": 50,
  "MovementDate": "2026-08-07",
  "Remarks": "Inbound Shipment PO #45000912"
}
```

#### Sample HTTP Response (201 Created):
```json
{
  "@odata.context": "$metadata#StockMovement/$entity",
  "MovementUUID": "771e8400-e29b-41d4-a716-998877665544",
  "ParentUUID": "550e8400-e29b-41d4-a716-446655440000",
  "MovementID": "MVT-7042",
  "ProductID": "PRD-2005",
  "MovementType": "GR",
  "Quantity": 50,
  "MovementDate": "2026-08-07",
  "Remarks": "Inbound Shipment PO #45000912"
}
```

---

### 3.4 Execute Action: `reorderStock`

Triggers the custom reorder action on a low-stock product instance.

* **Method**: `POST`
* **URL**:  
  `/Product(ProductUUID=42010aee-21bc-1edb-8191-039121a80001)/com.sap.gateway.srvd.zui_smart_inventory.v0001.reorderStock`
* **Headers**: `Content-Type: application/json`

#### Sample Request Payload:
```json
{}
```

#### Sample HTTP Response (200 OK):
```json
{
  "@odata.context": "$metadata#Product/$entity",
  "ProductUUID": "42010aee-21bc-1edb-8191-039121a80001",
  "ProductID": "PRD-1002",
  "ProductName": "Industrial Sensor Module X1",
  "CurrentStock": 12,
  "MinimumStock": 25,
  "StockStatus": "2",
  "Remarks": "Replenishment Requisition Initiated for Qty: 38"
}
```

---

## 4. Error Handling & HTTP Status Codes

| HTTP Code | Description | Root Cause / Context |
| :---: | :--- | :--- |
| **200** | OK | Successful `GET`, `PATCH`, or Action execution |
| **201** | Created | Successful `POST` entity creation |
| **204** | No Content | Successful `DELETE` operation |
| **400** | Bad Request | Business validation error (e.g., negative stock, invalid movement type) |
| **403** | Forbidden | Failed authorization check (`Z_INV_AUTH` missing) |
| **412** | Precondition Failed | Concurrency error; record changed by another session |

#### Sample Error Response (400 Bad Request):
```json
{
  "error": {
    "code": "ZSMART_INV/004",
    "message": "Goods Issue quantity (50) exceeds available current stock (12).",
    "target": "Quantity",
    "details": [
      {
        "code": "ZSMART_INV/004",
        "message": "Goods Issue quantity (50) exceeds available current stock (12).",
        "target": "Quantity",
        "severity": "error"
      }
    ]
  }
}
```
