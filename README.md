# Smart Inventory Management System (SAP ABAP RAP)

[![SAP S/4HANA](https://img.shields.io/badge/SAP%20S%2F4HANA-2020%2B-008fd3.svg)](https://www.sap.com)
[![ABAP RAP](https://img.shields.io/badge/ABAP-RAP%20Managed-blue.svg)](https://help.sap.com)
[![OData V4](https://img.shields.io/badge/OData-V4%20REST-orange.svg)](https://www.odata.org)
[![SAP Fiori Elements](https://img.shields.io/badge/UI-Fiori%20Elements-green.svg)](https://experience.sap.com/fiori/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An enterprise-grade SAP inventory management solution engineered using the **ABAP RESTful Application Programming Model (RAP)** on SAP S/4HANA. Designed to demonstrate production-ready SAP S/4HANA development, clean core architecture, OData V4 service design, transactional draft handling, and SAP Fiori Elements integration.

---

## 🚀 Executive Project Overview

In enterprise supply chains, real-time inventory visibility and transactional accuracy are essential for operational health. Traditional ERP systems often suffer from delayed stock status reporting and manual replenishment bottlenecks.

The **Smart Inventory Management System** delivers a modern, cloud-ready solution for managing product master data and transactional stock movements (Goods Receipts, Goods Issues, Stock Transfers, Adjustments). Key capabilities include:

* **Real-time Stock Recalculation**: Automated calculation of product inventory balances driven by child stock movement events via RAP Determinations.
* **Dynamic Stock Health Alerts**: Intelligent status evaluation (`OK`, `WARNING`, `CRITICAL`) based on defined minimum stock thresholds.
* **Transactional Draft Capabilities**: Seamless draft handling (`WITH DRAFT`), enabling multi-step inventory updates without locking active production data prematurely.
* **One-Click Reorder Action**: Instant invocation of stock replenishment actions directly from SAP Fiori List Reports and Object Pages.
* **OData V4 REST API**: Native exposure of business object services for SAP Fiori Elements and external third-party supply chain integrations.

---

## 📐 System Architecture

The project adheres strictly to the **3-Tier SAP RAP Architecture**:

```mermaid
graph TB
    subgraph Presentation_Layer["Presentation Layer (SAP Fiori UX)"]
        UI["SAP Fiori Elements App<br/>(List Report & Object Page)"]
        FLP["SAP Fiori Launchpad"]
    end

    subgraph Service_Exposure_Layer["Service Exposure Layer"]
        SB["Service Binding<br/>(ZUI_SMART_INVENTORY_O4 - OData V4)"]
        SD["Service Definition<br/>(ZUI_SMART_INVENTORY)"]
    end

    subgraph Projection_Layer["Projection / Consumption Layer"]
        ZC_PROD["Consumption View: Product<br/>(ZC_Product_TP)"]
        ZC_STOCK["Consumption View: Stock Movement<br/>(ZC_StockMovement_TP)"]
        MDE["Metadata Extensions<br/>(@UI Annotations)"]
    end

    subgraph Business_Object_Layer["Business Object Layer (RAP Engine)"]
        ZI_PROD["Root Entity: Product<br/>(ZI_Product_TP)"]
        ZI_STOCK["Child Entity: Stock Movement<br/>(ZI_StockMovement_TP)"]
        BDEF["Behavior Definition<br/>(Managed with Draft)"]
        BIMPL["Behavior Implementation Class<br/>(BP_ZI_PRODUCT_TP)"]
    end

    subgraph Database_Layer["Database Layer (SAP S/4HANA / SAP HANA)"]
        TBL_PROD[("ZINT_PRODUCT Table")]
        TBL_STOCK[("ZINT_STOCKMVT Table")]
        DRAFT_PROD[("ZINT_PROD_D Draft Table")]
        DRAFT_STOCK[("ZINT_STKMVT_D Draft Table")]
    end

    UI --> FLP
    UI -->|HTTPS / JSON| SB
    SB --> SD
    SD --> ZC_PROD
    SD --> ZC_STOCK
    ZC_PROD --> MDE
    ZC_PROD --> ZI_PROD
    ZC_STOCK --> ZI_STOCK
    ZI_PROD --> BDEF
    ZI_STOCK --> BDEF
    BDEF --> BIMPL
    ZI_PROD --> TBL_PROD
    ZI_STOCK --> TBL_STOCK
    BDEF --> DRAFT_PROD
    BDEF --> DRAFT_STOCK
```

For detailed architectural decisions, refer to [Architecture Documentation](docs/architecture.md).

---

## ✨ Key Features

1. **Product Master Management**: Complete lifecycle tracking of product catalog items, categories, pricing, currency, and stock safety margins.
2. **Transactional Stock Movements**: Support for Goods Receipt (`GR`), Goods Issue (`GI`), Stock Transfer (`TR`), and Physical Inventory Adjustment (`AD`).
3. **Automated Stock Determinations**: RAP Determinations (`calculateCurrentStock`, `setStatus`) recalculate inventory levels on save.
4. **Strict Business Validations**: RAP Validations (`validateMinimumStock`, `validateQuantity`) prevent negative stock balances and invalid inputs.
5. **Business Object Actions**: Custom instance action `reorderStock` to initiate procurement requests for low-stock materials.
6. **Role-Based Security**: Access Control Language (DCL) and RAP global/instance authorization checks (`Z_INV_AUTH`).

---

## 🗄️ Data Model Summary

The data model uses a 1-to-Many Composition between **Product** (Root Entity) and **Stock Movement** (Child Entity).

```mermaid
erDiagram
    PRODUCT ||--o{ STOCK_MOVEMENT : "has many"

    PRODUCT {
        uuid ProductUUID PK
        string ProductID UK
        string ProductName
        string Category
        decimal UnitPrice
        integer CurrentStock
        integer MinimumStock
        string StockStatus
    }

    STOCK_MOVEMENT {
        uuid MovementUUID PK
        uuid ParentUUID FK
        string MovementID UK
        string MovementType
        integer Quantity
        dats MovementDate
        string Remarks
    }
```

Detailed table specifications and dictionary data elements are documented in [Data Model Specification](docs/data-model.md).

---

## 🔁 RAP Transactional Request Flow

The sequence diagram below illustrates how a user action on the SAP Fiori UI flows through the RAP framework:

```mermaid
sequenceDiagram
    autonumber
    actor User as Warehouse Manager
    participant Fiori as SAP Fiori UI (List Report)
    participant GW as SAP Gateway (OData V4)
    participant RAP as RAP Engine & BDEF
    participant ABAP as ABAP Handler (BP_ZI_PRODUCT_TP)
    participant DB as SAP HANA Database

    User->>Fiori: Click "Create Goods Movement" (Quantity: +50)
    Fiori->>GW: POST /StockMovement (Draft Mode)
    GW->>RAP: Process Entity Manipulation Language (EML)
    RAP->>ABAP: Trigger Validation (validateQuantity)
    ABAP-->>RAP: Validation OK
    RAP->>DB: Save Draft to ZINT_STKMVT_D

    User->>Fiori: Click "Save / Activate Draft"
    Fiori->>GW: POST /Product(UUID)/SAP__self.activate
    GW->>RAP: Execute Draft Activation Sequence
    RAP->>ABAP: Determination (calculateCurrentStock)
    Note over ABAP: Recalculate Product.CurrentStock = CurrentStock + 50
    RAP->>ABAP: Determination (setStatus)
    Note over ABAP: Update StockStatus = 'OK'
    RAP->>ABAP: Validation (validateMinimumStock)
    ABAP-->>RAP: All checks passed successfully
    RAP->>DB: Commit Work to Active Tables (ZINT_PRODUCT & ZINT_STOCKMVT)
    RAP->>DB: Clear Draft Tables
    DB-->>RAP: Transaction Committed
    RAP-->>GW: OData Payload Response
    GW-->>Fiori: Display Success Toast & Updated Balance
```

For full details, see [RAP Design Documentation](docs/rap-design.md).

---

## 📁 Repository Structure

```
sap-smart-inventory-management/
│
├── README.md                 # Master Project Documentation
├── LICENSE                   # Open Source MIT License
│
├── docs/                     # Architectural & Functional Specifications
│   ├── business-requirements.md # Functional/Non-Functional Requirements & User Stories
│   ├── architecture.md       # Layered RAP Architecture & Design Decisions
│   ├── data-model.md         # DDIC Tables, Data Types & Entity Relationships
│   ├── rap-design.md         # BDEF, Determinations, Validations & Actions
│   ├── api-design.md         # OData V4 REST Endpoints, Payloads & Error Codes
│   └── deployment-overview.md# S/4HANA Deployment, Transport & FLP Setup
│
├── diagrams/                 # Source Mermaid Diagrams
│   ├── architecture.mmd      # 3-Tier System Architecture Diagram
│   ├── er-diagram.mmd        # Entity-Relationship Model
│   └── rap-flow.mmd          # Sequence Diagram for RAP Transaction Flow
│
├── mockups/                  # UI Screen Designs & ASCII Wireframes
│   ├── dashboard.md          # Fiori Overview Page / Dashboard Mockup
│   ├── product-list.md       # List Report & Object Page Mockups
│   └── stock-movement.md     # Goods Movement Entry Dialog & Toast Notifications
│
├── samples/                  # Complete ABAP Source Code Implementations
│   ├── cds-views.md          # DDIC Tables, Interface Views, Projections & MDE
│   ├── behavior-definition.md# Interface & Projection BDEF + ABAP Handler Class
│   ├── service-definition.md # Service Definition (ZUI_SMART_INVENTORY)
│   └── service-binding.md    # Service Binding (OData V4 UI XML & Setup)
│
└── .gitignore                # Git Ignore Rules for Eclipse ADT & SAP Artifacts
```

---

## 🛠️ Technologies & Tools

* **Backend Framework**: ABAP RESTful Application Programming Model (RAP)
* **Programming Language**: ABAP OO (Release 7.55 / SAP S/4HANA 2020+)
* **Data Modeling**: Core Data Services (CDS Views & Metadata Extensions)
* **Protocol & Services**: OData V4 Service Binding, EML (Entity Manipulation Language)
* **Frontend Integration**: SAP Fiori Elements (List Report / Object Page)
* **Development Environment**: Eclipse ADT (ABAP Development Tools), SAP GUI, Git

---

## 🔮 Future Enhancements

* **Machine Learning Forecast**: SAP HANA PAL (Predictive Analysis Library) integration for dynamic stock reorder calculation.
* **SAP Event Mesh Integration**: Event-driven notification publishing when product stock transitions to `CRITICAL` status.
* **Mobile Barcode Scanner**: Custom SAPUI5 extension for handheld mobile scanning of goods receipts.

---

## 🎯 Learning Outcomes & Interview Tips

This repository serves as a practical demonstration of modern S/4HANA ABAP skills:

| Interview Domain | Key Talking Points from This Project |
| :--- | :--- |
| **RAP BO Architecture** | Managed RAP scenario choice; composition lifecycle management; transactional draft handling (`WITH DRAFT`). |
| **EML & Business Logic** | Using Entity Manipulation Language (`READ ENTITIES`, `MODIFY ENTITIES`) in ABAP handler classes instead of direct SQL statements. |
| **Determinations vs. Validations** | Determinations modify data fields (`calculateCurrentStock`, `setStatus`), whereas Validations verify state (`validateMinimumStock`, `validateQuantity`) during `PREPARE` and `SAVE`. |
| **OData V4 & Fiori Elements** | Annotation-driven UI generation via Metadata Extensions (`.asddm`); OData V4 draft activation protocol. |
| **Clean Core Compliance** | Zero modification of standard SAP tables; encapsulation within custom package `ZSMART_INVENTORY`. |

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
