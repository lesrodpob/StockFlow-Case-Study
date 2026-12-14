# System architecture | Version 1

StockFlow is built on a modular architecture that combines a Google Apps Script web application, Google Sheets for operational data management, and Python-based integration services.

Its integration layer is designed to connect external data sources with shared business modules through configurable interfaces, supporting operational management and business analytics across different business environments.

## Modular architecture

```mermaid
flowchart TD
 UI["Presentation Layer<br/>Google Apps Script · HTML · CSS · JavaScript"]
 CORE["Business Logic Layer<br/>Business modules and rules"]
 STORE["Data Persistence Layer<br/>Google Sheets"]
 INT["Integration Layer<br/>Python integration services"]
 CONFIG["Integration Configuration"]
 MYSQL["MrCloud / MySQL"]
 ACCESS["Microsoft Access"]
 DEMO["Demo Data Source"]
 UI --> CORE
 CORE <--> STORE
 CORE <--> INT
 CONFIG --> INT
 INT --> MYSQL
 INT --> ACCESS
 INT --> DEMO
```

The diagram illustrates the separation between business logic, operational data management and external system integrations. The integration configuration defines the intended data source for each installation, keeping source-specific behavior separate from shared business workflows.

## Architectural principles

- **Modularity:** distinct responsibilities across presentation, business logic, persistence and integration.
- **Maintainability:** shared business workflows and isolated integration-specific components.
- **Interoperability:** configurable connectivity designed to accommodate different external systems.
- **Data integrity:** synchronization and independent operational records preserve the integrity of source systems.
- **Extensibility:** a foundation for additional integrations and product enhancements.

The configurable architecture builds on the existing integration services, with Microsoft Access and the demo data source extending the Version 1 integration scope.
