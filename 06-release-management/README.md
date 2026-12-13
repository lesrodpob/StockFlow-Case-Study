# Release and change management

## Environment strategy

| Environment | Purpose |
|---|---|
| DEV | Development and experimentation |
| QA | Integration and regression testing |
| PROD | Stable client deployments |
| DEMO | Public demonstration with synthetic data |

## Proposed Git workflow

Feature branch → develop → testing → main → version tag → deployment.

Branches track source code; environments are separate runtime installations. Promote the same validated release artifact where practical. Keep credentials and environment-specific settings outside source control.

## Deployment checklist

- Review acceptance criteria and test evidence.
- Back up application data and verify recovery procedures.
- Check migration compatibility and record the current version.
- Deploy the approved build and perform smoke tests.
- Record the installed version and any incidents.

Rollback requires a compatible application version and a verified data recovery plan. This is the proposed release process; execution evidence will be added as releases are validated.
