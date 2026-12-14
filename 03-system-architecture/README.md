# System architecture | Version 1

StockFlow combines a Google Apps Script web application, Google Sheets for operational data management, and Python-based integration services. Its modular design separates business functionality from external data technologies.

## Architecture overview

```mermaid
flowchart TB
    UI("Presentation layer<br/>Google Apps Script · HTML · CSS · JavaScript")
    CORE("Business logic layer<br/>Operational workflows · Analytics · Business rules")
    STORE[("Data persistence<br/>Google Sheets")]
    CONFIG("Integration configuration<br/>Data source selection")
    INT("Integration layer<br/>Python services · Configurable data adapters")
    subgraph SOURCES["External and demonstration data sources"]
      direction LR
      SQL[("Relational<br/>databases")]
      FILE[("File-based<br/>databases")]
      DEMO[("Synthetic<br/>data sources")]
      API("External APIs")
    end
    UI --> CORE
    CORE <--> STORE
    CORE <--> INT
    CONFIG -.-> INT
    INT --- SQL
    INT --- FILE
    INT --- DEMO
    INT --- API
    classDef primary fill:#163B46,stroke:#163B46,color:#FFFFFF,stroke-width:2px
    classDef logic fill:#D5F0E9,stroke:#368C80,color:#123E3B,stroke-width:2px
    classDef storage fill:#EAF1F8,stroke:#6487A5,color:#19394F
    classDef config fill:#FFF4D9,stroke:#B99A55,color:#614B20
    classDef source fill:#F0F8F5,stroke:#77A99B,color:#244A42
    class UI primary
    class CORE,INT logic
    class STORE storage
    class CONFIG config
    class SQL,FILE,DEMO,API source
    style SOURCES fill:transparent,stroke:#A0B8B4,stroke-dasharray:4 3
```

**Diagram legend**

| Connection | Meaning |
|---|---|
| Solid line (───) | Component communication or data flow |
| Dashed arrow (┄┄►) | Configuration dependency |

## Architecture layers

| Layer | Responsibility |
|---|---|
| Presentation | User interaction and visualization |
| Business logic | Shared operational workflows, calculations and analytics |
| Data persistence | StockFlow's operational records and history |
| Integration | Data extraction, transformation and synchronization |
| Integration configuration | Selection of the appropriate data source and adapter |

StockFlow’s integration architecture accommodates different categories of data sources: relational databases, file-based databases, synthetic datasets and API-based services. The diagram presents the architectural design rather than a catalog of implemented connectors. Configurable adapters keep external data technologies separate from the application’s shared business logic.

## Architectural principles

- **Modularity:** separation of responsibilities across application layers.
- **Maintainability:** shared business logic and isolated integration-specific components.
- **Interoperability:** connectivity designed around data adapters rather than individual vendors.
- **Data integrity:** synchronization and independent operational records protect source-system information.
- **Extensibility:** additional data sources and business capabilities can be introduced through defined integration boundaries.
