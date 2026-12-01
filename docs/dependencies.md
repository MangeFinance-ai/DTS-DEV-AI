# Dependencies on other squads — DTS-DEV-AI

Each row is a story outside this squad that one of ours needs. Until it is Done, build against its contract and a mock (contract-first). Core publishes the contracts.

| Upstream story | Title | Owner | Sprint | Needed by (our stories) |
|---|---|---|---|---|
| `STRY0020024` | Admin workflows and access model discovery | DTS-DEV-Platform | S1 | `STRY0010028` |
| `STRY0020036` | Protect employee personal data and export paths | DTS-DEV-People | S1 | `STRY0020028` |
| `STRY0020086` | Registry-driven access management UI and ACLs | DTS-DEV-Platform | S1 | `STRY0020026` |
| `STRY0020011` | Integration registry and API inventory | Core (master repo) | S1 | `STRY0020025` |
| `N-SCOPE` | Assignment-bound entity scope and policy resolver | DTS-DEV-Platform | S1 | `N-AGENT` |
| `STRY0020086-S2` | Registry-driven access management UI and ACLs — Sprint 2 integration & evidence | DTS-DEV-Platform | S2 | `STRY0020026` |
| `N-GL` | Shared accounting engine and posting integrity | DTS-DEV-Books | S2 | `N-INVENTORY` |
| `N-AP` | Procure-to-pay and expense lifecycle | DTS-DEV-Books | S2 | `N-INVENTORY` |
| `N-OUTBOX` | Durable event outbox and n8n runtime | Core (master repo) | S3 | `STRY0020026-S3`, `N-AGENT` |
| `N-FX` | Multi-entity FX and consolidation | DTS-DEV-Books | S4 | `N-INDUSTRY` |
| `N-KPI` | Role dashboards and industry KPI catalog | DTS-DEV-Books | S4 | `N-INDUSTRY` |
