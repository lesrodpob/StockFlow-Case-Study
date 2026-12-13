# Quality assurance strategy

## Proposed test matrix
| ID | Scenario | Expected result | Status |
|---|---|---|---|
| TC-01 | Physical count equals system stock | Zero discrepancy | Not run |
| TC-02 | Physical count differs from system stock | Correct signed discrepancy | Not run |
| TC-03 | System stock is negative | Display source value without silently coercing it | Not run |
| TC-04 | Adapter connection fails | Clear error; no false success | Not run |
| TC-05 | Unauthorized adjustment | Request rejected | Not run |
| TC-06 | Adjustment repeated after failure | No unintended duplicate adjustment | Not run |
| TC-07 | Disabled module requested directly | Server denies access | Not run |
| TC-08 | Replenishment with missing inputs | Explicit validation or documented fallback | Not run |

Run applicable cases against both integration types in isolated test environments. Record build identifier, fixture, actual result, evidence and defect reference. Add automated unit and adapter contract tests using pytest where practical. This document is a plan, not evidence of executed tests.
