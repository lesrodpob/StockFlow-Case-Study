# Product evolution and release management

StockFlow is progressing from operational tools toward a standardized, configurable application. The current Apps Script initiative and the future React platform represent different stages of product evolution, rather than interchangeable implementations.

## Environment model

| Environment | Role |
|---|---|
| DEV | Development and experimentation |
| QA | Isolated functional and integration validation |
| PROD | Stable business operation |
| DEMO | Public experience with synthetic data |

The proposed release model separates source-control branches from runtime environments. Git history provides change traceability, while environment-specific configuration isolates credentials and data. Version identification, compatibility checks and recovery planning support controlled deployment.

The environment model is being formalized. Official release numbers, deployment records and validated release evidence are not yet published.
