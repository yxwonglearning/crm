# Development roadmap

| Priority | Work and dependency | Exit evidence |
| --- | --- | --- |
| P0 — Production readiness | Scope safe staging, least privilege, release ownership, monitoring and recovery in parallel with P1 when authorized. | Demonstrated deploy, rollback and restore, identified operator and alert owner, and agreed release gates. |
| P1 — Core platform | Finish the PDF checkpoint. Then validate configure → publish → intake → approve → generate PDF in staging. | Source-to-output parity, role isolation, denied paths and separate PDF and milestone acceptance. |
| P2 — Finance enablement | Use the journey to assess permission parity, maker-checker, effective dates, traceability and decimal correctness. | Agreed segment, jurisdiction, requirements, correctness examples and authoritative ownership. |
| P3 — Stabilization and enhancements | Improve worker recovery, replay and idempotency, provider failure handling, audit correlation and dashboard capacity. | Staged failure and recovery results and measured workload targets. API, technical and operational documentation follow separately gated workstreams D, E and F. |
| P4 — Potential specialized engines | Compare generic extensions, external integration and shared engines when correctness or reuse justifies specialization. | Approved decision record and representative calculation, posting and reconciliation cases. |
| P5 — Reference configurations and expansion | Consider onboarding, LOS, LMS, credit assessment and collections after platform dependencies are accepted. | Separately approved configuration scope and criteria. AI, HCM and payroll are deferred. |
