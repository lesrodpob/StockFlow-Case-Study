# System architecture

StockFlow's current product initiative uses Google Apps Script. Earlier Python/Flask prototypes and integration components form part of its development history. The standardization initiative introduces a shared architecture for retailers using different external systems.

## Target integration architecture

```mermaid
flowchart TD
 UI[StockFlow interface] --> CORE[Shared business workflows]
 CORE --> CONTRACT[Integration interface]
 CONFIG[Business configuration] --> CONTRACT
 CONTRACT --> MYSQL[MrCloud / MySQL]
 CONTRACT --> ACCESS[Microsoft Access]
 CONTRACT --> DEMO[Planned synthetic data source]
```

The diagram represents the target logical architecture, not a verified deployment topology.

A common business layer reduces duplication across installations. Integration-specific components account for differences in data models and supported operations. Business configuration determines which capabilities are available, while access control and environment isolation protect operational data.

The principal trade-off is that a shared architecture requires consistent integration contracts and cross-system validation. Access and MySQL may differ in transaction behavior and supported adjustments.

A future React platform is a separate evolution of the product and is not presented as the current implementation.
