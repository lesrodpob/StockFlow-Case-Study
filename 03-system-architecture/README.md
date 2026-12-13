# System architecture

StockFlow is a Python/Flask retail application with SQL-based integrations. The following diagram describes the target standard architecture; implementation and compatibility are subject to code review and testing.

```mermaid
flowchart TD
 UI[Web interface] --> CORE[Shared business modules]
 CORE --> CONTRACT[Integration interface]
 CONFIG[Client configuration] --> CONTRACT
 CONTRACT --> MYSQL[MrCloud / MySQL adapter]
 CONTRACT --> ACCESS[Microsoft Access adapter]
 CONTRACT --> DEMO[Synthetic data adapter - planned]
```

## Design decisions
- Maintain one shared application rather than a code fork per customer.
- Encapsulate external database access behind adapters with explicit capabilities.
- Keep module availability and environment settings separate from integration selection.
- Enforce module permissions on the server, not only in navigation.
- Isolate demo data and disable access to production systems.

## Trade-offs
A shared core reduces duplication but requires adapter contracts and regression tests. Access and MySQL may differ in supported operations, transaction behavior and data semantics; unsupported operations must fail safely.
