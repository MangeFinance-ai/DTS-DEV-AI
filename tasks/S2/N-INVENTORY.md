# N-INVENTORY — Inventory, stock movement and COGS foundation

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-INVENTORY` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S2 · 5 (1 point = 6 hours) |
| Service · lane | industry · Industry |
| Branch → merge target | `feat/s2/industry/n-inventory` → `integration/pi1-s2` |
| Integration gates | — |
| Epic · theme | Procure to pay, inventory & expenses · Quote to cash, procure to pay |
| Execution order · wave | 72 · S2.09 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `N-GL` | Shared accounting engine and posting integrity | DTS-DEV-Books | S2 | ↗ other squad: use its contract/mock |
| `N-AP` | Procure-to-pay and expense lifecycle | DTS-DEV-Books | S2 | ↗ other squad: use its contract/mock |

## Description and scope

As a Inventory operator, I want inventory, stock movement and cogs foundation, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning.

DEPENDENCIES: N-GL;N-AP
THEME: Quote to cash, procure to pay | EPIC: Procure to pay, inventory & expenses | FLOW: 2 | SPRINT: 2
TASKS: N-INVENTORY-T01 — Inventory exact existing implementation and approve design for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation
N-INVENTORY-T02 — Item/UOM/location, goods receipt, issues, transfers, adjustments, counts: Inventory, stock movement and COGS foundation
N-INVENTORY-T03 — select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning: Inventory, stock movement an...
N-INVENTORY-T04 — Run the positive, boundary and denied scenarios for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation
N-INVENTORY-T05 — Record evidence, operational handoff and reviewer sign-off for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s2/books/n-inventory → integration/pi1-s2
READ: V4 Functional Specification: Books — finance functional scope; AP example; V4 Blueprint Function Contracts.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

## Acceptance criteria

Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.

V4.1 ACCEPTANCE — Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

## Handoff / completion boundary

Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

## Architecture reference

V4 Functional Specification: Books — finance functional scope; AP example; V4 Blueprint Function Contracts.

V4.1 Microservices Interface and Role Privilege Plan, section 7; service ownership, contracts and deployment.

## What to study

R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.

## Learning references

https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US

## Claude implementation prompt

Implement N-INVENTORY — Inventory, stock movement and COGS foundation only after dependencies pass. Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning. Acceptance: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: N-GL;N-AP. Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Functional Specification: Books — finance functional scope; AP example; V4 Blueprint Function Contracts. and https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s2/industry/n-inventory → integration/pi1-s2
Prerequisites: N-GL;N-AP
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.
Acceptance: Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-INVENTORY-T01` | Spike | Inventory exact existing implementation and approve design for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation | N-AP;N-GL |
| `N-INVENTORY-T02` | Development | Item/UOM/location, goods receipt, issues, transfers, adjustments, counts: Inventory, stock movement and COGS foundation | N-INVENTORY-T01 |
| `N-INVENTORY-T03` | Development | select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning: Inventory, stock movement an... | N-INVENTORY-T02 |
| `N-INVENTORY-T04` | Test | Run the positive, boundary and denied scenarios for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation | N-INVENTORY-T03 |
| `N-INVENTORY-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation | N-INVENTORY-T04 |

### N-INVENTORY-T01 — Inventory exact existing implementation and approve design for Inventory, stock movement and COGS foundation: Inventory,

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation
STORY: Inventory, stock movement and COGS foundation
SCOPE: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: N-GL;N-AP
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
PLANNED PREDECESSOR: N-GL;N-AP

REVISED STORY GATES: N-GL;N-AP
HANDOFF: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
REFERENCE URLS:
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US

V4.1 TASK UPDATE — Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Done when.** Evidence for Inventory exact existing implementation and approve design for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation; applicable cases: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
Apply story integration scope: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.

**Cross-module handoff.** Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Claude prompt.** Claude Code — N-INVENTORY-T01 / Inventory exact existing implementation and approve design for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning. For this task, demonstrate: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Books — finance functional scope; AP example; V4 Blueprint Function Contracts.; Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US
Respect updated story dependencies and handoff: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/books/n-inventory; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/industry/n-inventory → integration/pi1-s2. Story prerequisites: N-GL;N-AP.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.
Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

### N-INVENTORY-T02 — Item/UOM/location, goods receipt, issues, transfers, adjustments, counts: Inventory, stock movement and COGS foundation

**Implementation instructions.** OUTCOME: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts: Inventory, stock movement and COGS foundation
STORY: Inventory, stock movement and COGS foundation
SCOPE: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-GL;N-AP
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
PLANNED PREDECESSOR: N-INVENTORY-T01

REVISED STORY GATES: N-GL;N-AP
HANDOFF: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
REFERENCE URLS:
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Done when.** Evidence for Item/UOM/location, goods receipt, issues, transfers, adjustments, counts: Inventory, stock movement and COGS foundation; applicable cases: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
Apply story integration scope: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.

**Cross-module handoff.** Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Claude prompt.** Claude Code — N-INVENTORY-T02 / Item/UOM/location, goods receipt, issues, transfers, adjustments, counts: Inventory, stock movement and COGS foundation. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning. For this task, demonstrate: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Books — finance functional scope; AP example; V4 Blueprint Function Contracts.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US
Respect updated story dependencies and handoff: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/books/n-inventory; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/industry/n-inventory → integration/pi1-s2. Story prerequisites: N-GL;N-AP.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.
Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

### N-INVENTORY-T03 — select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planni

**Implementation instructions.** OUTCOME: select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning: Inventory, stock movement and COGS foundation
STORY: Inventory, stock movement and COGS foundation
SCOPE: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-GL;N-AP
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
PLANNED PREDECESSOR: N-INVENTORY-T02

REVISED STORY GATES: N-GL;N-AP
HANDOFF: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
REFERENCE URLS:
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Done when.** Evidence for select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning: Inventory, stock movement and COGS foundation; applicable cases: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
Apply story integration scope: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.

**Cross-module handoff.** Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Claude prompt.** Claude Code — N-INVENTORY-T03 / select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning: Inventory, stock movement and COGS foundation. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning. For this task, demonstrate: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Books — finance functional scope; AP example; V4 Blueprint Function Contracts.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US
Respect updated story dependencies and handoff: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/books/n-inventory; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/industry/n-inventory → integration/pi1-s2. Story prerequisites: N-GL;N-AP.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.
Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

### N-INVENTORY-T04 — Run the positive, boundary and denied scenarios for Inventory, stock movement and COGS foundation: Inventory, stock move

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation
STORY: Inventory, stock movement and COGS foundation
SCOPE: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: N-GL;N-AP
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
PLANNED PREDECESSOR: N-INVENTORY-T03

REVISED STORY GATES: N-GL;N-AP
HANDOFF: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
REFERENCE URLS:
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro

V4.1 TASK UPDATE — Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation; applicable cases: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
Apply story integration scope: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.

**Cross-module handoff.** Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Claude prompt.** Claude Code — N-INVENTORY-T04 / Run the positive, boundary and denied scenarios for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning. For this task, demonstrate: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Books — finance functional scope; AP example; V4 Blueprint Function Contracts.; Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro
Respect updated story dependencies and handoff: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/books/n-inventory; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/industry/n-inventory → integration/pi1-s2. Story prerequisites: N-GL;N-AP.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.
Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

### N-INVENTORY-T05 — Record evidence, operational handoff and reviewer sign-off for Inventory, stock movement and COGS foundation: Inventory,

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation
STORY: Inventory, stock movement and COGS foundation
SCOPE: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: N-GL;N-AP
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
PLANNED PREDECESSOR: N-INVENTORY-T04

REVISED STORY GATES: N-GL;N-AP
HANDOFF: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
REFERENCE URLS:
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US

V4.1 TASK UPDATE — Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation; applicable cases: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.
Apply story integration scope: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.

**Cross-module handoff.** Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Industry. Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.

**Claude prompt.** Claude Code — N-INVENTORY-T05 / Record evidence, operational handoff and reviewer sign-off for Inventory, stock movement and COGS foundation: Inventory, stock movement and COGS foundation. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Item/UOM/location, goods receipt, issues, transfers, adjustments, counts; select approved valuation and GR/IR treatment; post COGS for sample retail/manufacturing sale; no full production planning. For this task, demonstrate: Stock rollforward reconciles; repeated receipt no duplicate stock; transfer balances; sale posts COGS once; negative inventory policy enforced.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Books — finance functional scope; AP example; V4 Blueprint Function Contracts.; Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R09 — Navigate invoices, bills, payments, credit notes, chart of accounts, journals and financial reports; extract states and controls, not code.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R10 — Existing transaction match versus new record, splits, transfers and duplicate prevention.
https://www.zoho.com/us/books/help/home/
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US
Respect updated story dependencies and handoff: Use Books ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/books/n-inventory; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/industry/n-inventory → integration/pi1-s2. Story prerequisites: N-GL;N-AP.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Industry. Data boundary: inventory/procurement and future industry-owned aggregates. Candidate API: /v1/stock-movements.
Specific work: Industry owns stock aggregate and valuation events; send immutable accounting event to Ledger; no direct journal writes.
Task-specific evidence for the following parent acceptance (where applicable): Stock movement replay safe; balanced COGS at Ledger; failure leaves explicit pending accounting state and reconciles.
