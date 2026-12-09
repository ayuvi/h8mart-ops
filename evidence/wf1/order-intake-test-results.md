# WF1 Order Intake - HTTP Response Tests

Date: 7 December 2026 (WIB)

| Scenario | Expected | Actual | Result |
|---|---:|---:|---|
| Empty items | 422 | 422 | PASS |
| Out of stock | 409 | 409 | PASS |
| Sufficient stock | 200 | 200 | PASS |

Accepted order: HM-TEST-001. Out-of-stock SKU: SKU-007; requested 1, available 0.

Evidence confirms HTTP responses only. Database persistence, atomicity and duplicate-event handling require separate verification. Screenshots contain the supplied default local lab webhook token; do not reuse it on the public VPS.
