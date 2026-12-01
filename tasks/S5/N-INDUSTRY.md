# N-INDUSTRY — Future industry extension design and proof

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-INDUSTRY` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S5 · 5 (1 point = 6 hours) |
| Service · lane | industry · Industry |
| Branch → merge target | `feat/s5/industry/n-industry` → `integration/pi1-s5` |
| Integration gates | — |
| Epic · theme | Role dashboards & product intelligence · Record to report & intelligence |
| Execution order · wave | 96 · S5.01 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `N-INVENTORY` | Inventory, stock movement and COGS foundation | DTS-DEV-AI | S2 | same squad |
| `N-FX` | Multi-entity FX and consolidation | DTS-DEV-Books | S4 | ↗ other squad: use its contract/mock |
| `N-KPI` | Role dashboards and industry KPI catalog | DTS-DEV-Books | S4 | ↗ other squad: use its contract/mock |

## Description and scope

As a Product architect, I want future industry extension design and proof, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1.

DEPENDENCIES: N-INVENTORY;N-FX;N-KPI
THEME: Record to report & intelligence | EPIC: Role dashboards & product intelligence | FLOW: 4 | SPRINT: 5
TASKS: N-INDUSTRY-T01 — Inventory exact existing implementation and approve design for Future industry extension design and proof: Future industry extension design and proof
N-INDUSTRY-T02 — Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/re...
N-INDUSTRY-T03 — Wire the authorized workflow, operator controls and exception handling for Future industry extension design and proof: Future industry extension design ...
N-INDUSTRY-T04 — Run the positive, boundary and denied scenarios for Future industry extension design and proof: Future industry extension design and proof
N-INDUSTRY-T05 — Record evidence, operational handoff and reviewer sign-off for Future industry extension design and proof: Future industry extension design and proof

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s5/reporting/n-industry → integration/pi1-s5
READ: V5 Flow 4; V4 Blueprint Functional UI; Country Compliance; Target Tables.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Acceptance criteria

Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.

V4.1 ACCEPTANCE — Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Handoff / completion boundary

Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Architecture reference

V5 Flow 4; V4 Blueprint Functional UI; Country Compliance; Target Tables.

V4.1 Microservices Interface and Role Privilege Plan, section 7; service ownership, contracts and deployment.

## What to study

R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.

## Learning references

https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/

## Claude implementation prompt

Implement N-INDUSTRY — Future industry extension design and proof only after dependencies pass. Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1. Acceptance: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: N-INVENTORY;N-FX;N-KPI. Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V5 Flow 4; V4 Blueprint Functional UI; Country Compliance; Target Tables. and https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s5/industry/n-industry → integration/pi1-s5
Prerequisites: N-INVENTORY;N-FX;N-KPI
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Acceptance: Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-INDUSTRY-T01` | Spike | Inventory exact existing implementation and approve design for Future industry extension design and proof: Future industry extension design and proof | N-FX;N-INVENTORY;N-KPI |
| `N-INDUSTRY-T02` | Development | Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/re... | N-INDUSTRY-T01 |
| `N-INDUSTRY-T03` | Development | Wire the authorized workflow, operator controls and exception handling for Future industry extension design and proof: Future industry extension design ... | N-INDUSTRY-T02 |
| `N-INDUSTRY-T04` | Test | Run the positive, boundary and denied scenarios for Future industry extension design and proof: Future industry extension design and proof | N-INDUSTRY-T03 |
| `N-INDUSTRY-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for Future industry extension design and proof: Future industry extension design and proof | N-INDUSTRY-T04 |

### N-INDUSTRY-T01 — Inventory exact existing implementation and approve design for Future industry extension design and proof: Future indust

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for Future industry extension design and proof: Future industry extension design and proof
STORY: Future industry extension design and proof
SCOPE: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: N-INVENTORY;N-FX;N-KPI
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
PLANNED PREDECESSOR: N-INVENTORY;N-FX;N-KPI

REVISED STORY GATES: N-INVENTORY;N-FX;N-KPI
HANDOFF: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
REFERENCE URLS:
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/

V4.1 TASK UPDATE — Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Inventory exact existing implementation and approve design for Future industry extension design and proof: Future industry extension design and proof; applicable cases: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
Apply story integration scope: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.

**Cross-module handoff.** Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-INDUSTRY-T01 / Inventory exact existing implementation and approve design for Future industry extension design and proof: Future industry extension design and proof. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1. For this task, demonstrate: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V5 Flow 4; V4 Blueprint Functional UI; Country Compliance; Target Tables.; Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/
Respect updated story dependencies and handoff: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s5/reporting/n-industry; merge via PR into integration/pi1-s5.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s5/industry/n-industry → integration/pi1-s5. Story prerequisites: N-INVENTORY;N-FX;N-KPI.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-INDUSTRY-T02 — Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retain

**Implementation instructions.** OUTCOME: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1: Future industry extension design and proof
STORY: Future industry extension design and proof
SCOPE: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-INVENTORY;N-FX;N-KPI
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
PLANNED PREDECESSOR: N-INDUSTRY-T01

REVISED STORY GATES: N-INVENTORY;N-FX;N-KPI
HANDOFF: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
REFERENCE URLS:
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1: Future industry extension design and proof; applicable cases: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
Apply story integration scope: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.

**Cross-module handoff.** Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-INDUSTRY-T02 / Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1: Future industry extension design and proof. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1. For this task, demonstrate: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V5 Flow 4; V4 Blueprint Functional UI; Country Compliance; Target Tables.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/
Respect updated story dependencies and handoff: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s5/reporting/n-industry; merge via PR into integration/pi1-s5.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s5/industry/n-industry → integration/pi1-s5. Story prerequisites: N-INVENTORY;N-FX;N-KPI.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-INDUSTRY-T03 — Wire the authorized workflow, operator controls and exception handling for Future industry extension design and proof: F

**Implementation instructions.** OUTCOME: Wire the authorized workflow, operator controls and exception handling for Future industry extension design and proof: Future industry extension design and proof
STORY: Future industry extension design and proof
SCOPE: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-INVENTORY;N-FX;N-KPI
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
PLANNED PREDECESSOR: N-INDUSTRY-T02

REVISED STORY GATES: N-INVENTORY;N-FX;N-KPI
HANDOFF: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
REFERENCE URLS:
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Wire the authorized workflow, operator controls and exception handling for Future industry extension design and proof: Future industry extension design and proof; applicable cases: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
Apply story integration scope: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.

**Cross-module handoff.** Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-INDUSTRY-T03 / Wire the authorized workflow, operator controls and exception handling for Future industry extension design and proof: Future industry extension design and proof. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1. For this task, demonstrate: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V5 Flow 4; V4 Blueprint Functional UI; Country Compliance; Target Tables.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/
Respect updated story dependencies and handoff: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s5/reporting/n-industry; merge via PR into integration/pi1-s5.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s5/industry/n-industry → integration/pi1-s5. Story prerequisites: N-INVENTORY;N-FX;N-KPI.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-INDUSTRY-T04 — Run the positive, boundary and denied scenarios for Future industry extension design and proof: Future industry extensio

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for Future industry extension design and proof: Future industry extension design and proof
STORY: Future industry extension design and proof
SCOPE: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: N-INVENTORY;N-FX;N-KPI
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
PLANNED PREDECESSOR: N-INDUSTRY-T03

REVISED STORY GATES: N-INVENTORY;N-FX;N-KPI
HANDOFF: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
REFERENCE URLS:
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro

V4.1 TASK UPDATE — Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for Future industry extension design and proof: Future industry extension design and proof; applicable cases: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
Apply story integration scope: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.

**Cross-module handoff.** Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-INDUSTRY-T04 / Run the positive, boundary and denied scenarios for Future industry extension design and proof: Future industry extension design and proof. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1. For this task, demonstrate: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V5 Flow 4; V4 Blueprint Functional UI; Country Compliance; Target Tables.; Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro
Respect updated story dependencies and handoff: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s5/reporting/n-industry; merge via PR into integration/pi1-s5.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s5/industry/n-industry → integration/pi1-s5. Story prerequisites: N-INVENTORY;N-FX;N-KPI.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-INDUSTRY-T05 — Record evidence, operational handoff and reviewer sign-off for Future industry extension design and proof: Future indust

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for Future industry extension design and proof: Future industry extension design and proof
STORY: Future industry extension design and proof
SCOPE: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: N-INVENTORY;N-FX;N-KPI
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
PLANNED PREDECESSOR: N-INDUSTRY-T04

REVISED STORY GATES: N-INVENTORY;N-FX;N-KPI
HANDOFF: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
REFERENCE URLS:
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/

V4.1 TASK UPDATE — Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for Future industry extension design and proof: Future industry extension design and proof; applicable cases: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.
Apply story integration scope: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.

**Cross-module handoff.** Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-INDUSTRY-T05 / Record evidence, operational handoff and reviewer sign-off for Future industry extension design and proof: Future industry extension design and proof. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Validate common party, entity, ledger, inventory and workflow contracts using manufacturing BOM/WIP, construction retainage/change orders, retail POS/returns sample designs. Full vertical implementation deferred beyond PI1. For this task, demonstrate: Each extension maps to existing/shared vs new resources, posting and KPI contracts; no core schema fork; backlog and estimates approved.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V5 Flow 4; V4 Blueprint Functional UI; Country Compliance; Target Tables.; Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R46 — Inventory, BOM, stock movement, POS and accounting integration; future extension proof only.
R47 — Project commitments, change orders, retainage and job costing; future design only.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
https://www.odoo.com/documentation/
https://support.procore.com/
https://www.zoho.com/us/books/help/home/
Respect updated story dependencies and handoff: Use Reporting ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s5/reporting/n-industry; merge via PR into integration/pi1-s5.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s5/industry/n-industry → integration/pi1-s5. Story prerequisites: N-INVENTORY;N-FX;N-KPI.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.
