# System architecture | Version 1

StockFlow combines a Google Apps Script web application, Google Sheets operational records and Python integration services. Its MrCloud integration reads MySQL retail data and publishes synchronized information for the application's business workflows.

## Modular integration architecture

```mermaid
flowchart TD
 UI[StockFlow web application] --> CORE[Business modules]
 CORE --> RECORDS[Operational records]
 CORE --> INTEGRATION[Integration layer]
 INTEGRATION --> MYSQL[MrCloud / MySQL]
 INTEGRATION --> ACCESS[Microsoft Access]
 INTEGRATION --> DEMO[Demo Data Source]
```

The diagram illustrates StockFlow's modular architecture, highlighting the separation between business logic and external data integrations.

The existing MrCloud synchronization uses read-only database access. Inventory adjustments are recorded as operational confirmations rather than direct changes to ERP stock.

Version 1 standardization extends this architecture with configurable integration selection. Microsoft Access connectivity and the demo data source are part of that extension.
