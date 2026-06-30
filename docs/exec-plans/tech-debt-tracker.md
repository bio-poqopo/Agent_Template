# Technical Debt Tracker

Track known risks and deferred work here. Do not use this file as a graveyard; each item should have an owner or a review trigger.

| ID | Area | Debt | Impact | Trigger To Revisit | Status |
| --- | --- | --- | --- | --- | --- |
| TD-001 | Architecture | Runtime orchestrator is not selected yet. | Blocks executable multi-agent runs beyond document contracts. | Before first runnable harness prototype. | Open |
| TD-002 | Source handling | PDF parsing and metadata retrieval cache strategy is unresolved. | May cause repeated expensive parsing and inconsistent source records. | Before batch paper analysis. | Open |
| TD-003 | Product | Topic review scoring is not calibrated with real user examples. | May produce topic candidates that are too broad or too speculative. | Before first user-facing topic review workflow. | Open |
