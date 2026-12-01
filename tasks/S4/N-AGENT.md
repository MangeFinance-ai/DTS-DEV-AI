# N-AGENT — Agent identity, AP assistant and execution governance

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-AGENT` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S4 · 5 (1 point = 6 hours) |
| Service · lane | ai · Druthi AI |
| Branch → merge target | `feat/s4/ai/n-agent` → `integration/pi1-s4` |
| Integration gates | G8 |
| Epic · theme | AI platform, RAG & governed agents · Automate & deliver |
| Execution order · wave | 88 · S4.01 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `N-SCOPE` | Assignment-bound entity scope and policy resolver | DTS-DEV-Platform | S1 | ↗ other squad: use its contract/mock |
| `STRY0020026` | Authorized in-app chatbot and tools | DTS-DEV-AI | S2 | same squad |
| `N-OUTBOX` | Durable event outbox and n8n runtime | Core (master repo) | S3 | ↗ other squad: use its contract/mock |
| `STRY0020026-S3` | Authorized in-app chatbot and tools — Sprint 3 integration & evidence | DTS-DEV-AI | S3 | same squad |

## Description and scope

As a AI engineer, I want agent identity, ap assistant and execution governance, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default.

DEPENDENCIES: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3
THEME: Automate & deliver | EPIC: AI platform, RAG & governed agents | FLOW: 3/5 | SPRINT: 4
TASKS: N-AGENT-T01 — Inventory exact existing implementation and approve design for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and e...
N-AGENT-T02 — Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval ...
N-AGENT-T03 — AP agent extracts and drafts, cannot approve/post/pay by default: Agent identity, AP assistant and execution governance
N-AGENT-T04 — Run the positive, boundary and denied scenarios for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution go...
N-AGENT-T05 — Record evidence, operational handoff and reviewer sign-off for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and e...

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s4/automation/n-agent → integration/pi1-s4
READ: V4 Functional Specification: Security and AI enforcement; AI gateway and automation; V4 Blueprint RLS Security.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

## Acceptance criteria

Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.

V4.1 ACCEPTANCE — Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

## Handoff / completion boundary

Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Druthi AI. AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

## Architecture reference

V4 Functional Specification: Security and AI enforcement; AI gateway and automation; V4 Blueprint RLS Security.

V4.1 Microservices Interface and Role Privilege Plan, section 7; service ownership, contracts and deployment.

## What to study

R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

## Learning references

https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

## Claude implementation prompt

Implement N-AGENT — Agent identity, AP assistant and execution governance only after dependencies pass. Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default. Acceptance: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3. Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Functional Specification: Security and AI enforcement; AI gateway and automation; V4 Blueprint RLS Security. and https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s4/ai/n-agent → integration/pi1-s4
Prerequisites: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.
Acceptance: Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-AGENT-T01` | Spike | Inventory exact existing implementation and approve design for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and e... | N-OUTBOX;N-SCOPE;STRY0020026;STRY0020026-S3 |
| `N-AGENT-T02` | Development | Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval ... | N-AGENT-T01 |
| `N-AGENT-T03` | Development | AP agent extracts and drafts, cannot approve/post/pay by default: Agent identity, AP assistant and execution governance | N-AGENT-T02 |
| `N-AGENT-T04` | Test | Run the positive, boundary and denied scenarios for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution go... | N-AGENT-T03 |
| `N-AGENT-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and e... | N-AGENT-T04 |

### N-AGENT-T01 — Inventory exact existing implementation and approve design for Agent identity, AP assistant and execution governance: Ag

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance
STORY: Agent identity, AP assistant and execution governance
SCOPE: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: STRY0020026;N-OUTBOX;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
PLANNED PREDECESSOR: STRY0020026;N-OUTBOX;N-SCOPE

REVISED STORY GATES: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3
HANDOFF: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Done when.** Evidence for Inventory exact existing implementation and approve design for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance; applicable cases: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
Apply story integration scope: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Druthi AI. AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Claude prompt.** Claude Code — N-AGENT-T01 / Inventory exact existing implementation and approve design for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default. For this task, demonstrate: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Security and AI enforcement; AI gateway and automation; V4 Blueprint RLS Security.; Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s4/automation/n-agent; merge via PR into integration/pi1-s4.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s4/ai/n-agent → integration/pi1-s4. Story prerequisites: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.
Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

### N-AGENT-T02 — Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets,

**Implementation instructions.** OUTCOME: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest: Agent identity, AP assistant and execution governance
STORY: Agent identity, AP assistant and execution governance
SCOPE: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0020026;N-OUTBOX;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
PLANNED PREDECESSOR: N-AGENT-T01

REVISED STORY GATES: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3
HANDOFF: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Done when.** Evidence for Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest: Agent identity, AP assistant and execution governance; applicable cases: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
Apply story integration scope: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Druthi AI. AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Claude prompt.** Claude Code — N-AGENT-T02 / Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest: Agent identity, AP assistant and execution governance. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default. For this task, demonstrate: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Security and AI enforcement; AI gateway and automation; V4 Blueprint RLS Security.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s4/automation/n-agent; merge via PR into integration/pi1-s4.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s4/ai/n-agent → integration/pi1-s4. Story prerequisites: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.
Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

### N-AGENT-T03 — AP agent extracts and drafts, cannot approve/post/pay by default: Agent identity, AP assistant and execution governance

**Implementation instructions.** OUTCOME: AP agent extracts and drafts, cannot approve/post/pay by default: Agent identity, AP assistant and execution governance
STORY: Agent identity, AP assistant and execution governance
SCOPE: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0020026;N-OUTBOX;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
PLANNED PREDECESSOR: N-AGENT-T02

REVISED STORY GATES: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3
HANDOFF: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Done when.** Evidence for AP agent extracts and drafts, cannot approve/post/pay by default: Agent identity, AP assistant and execution governance; applicable cases: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
Apply story integration scope: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Druthi AI. AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Claude prompt.** Claude Code — N-AGENT-T03 / AP agent extracts and drafts, cannot approve/post/pay by default: Agent identity, AP assistant and execution governance. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default. For this task, demonstrate: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Security and AI enforcement; AI gateway and automation; V4 Blueprint RLS Security.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s4/automation/n-agent; merge via PR into integration/pi1-s4.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s4/ai/n-agent → integration/pi1-s4. Story prerequisites: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.
Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

### N-AGENT-T04 — Run the positive, boundary and denied scenarios for Agent identity, AP assistant and execution governance: Agent identit

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance
STORY: Agent identity, AP assistant and execution governance
SCOPE: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: STRY0020026;N-OUTBOX;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
PLANNED PREDECESSOR: N-AGENT-T03

REVISED STORY GATES: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3
HANDOFF: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
REFERENCE URLS:
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro

V4.1 TASK UPDATE — Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance; applicable cases: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
Apply story integration scope: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.

**Cross-module handoff.** Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Druthi AI. AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Claude prompt.** Claude Code — N-AGENT-T04 / Run the positive, boundary and denied scenarios for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default. For this task, demonstrate: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Security and AI enforcement; AI gateway and automation; V4 Blueprint RLS Security.; Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro
Respect updated story dependencies and handoff: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s4/automation/n-agent; merge via PR into integration/pi1-s4.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s4/ai/n-agent → integration/pi1-s4. Story prerequisites: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.
Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

### N-AGENT-T05 — Record evidence, operational handoff and reviewer sign-off for Agent identity, AP assistant and execution governance: Ag

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance
STORY: Agent identity, AP assistant and execution governance
SCOPE: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: STRY0020026;N-OUTBOX;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
PLANNED PREDECESSOR: N-AGENT-T04

REVISED STORY GATES: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3
HANDOFF: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance; applicable cases: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.
Apply story integration scope: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Druthi AI. AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.

**Claude prompt.** Claude Code — N-AGENT-T05 / Record evidence, operational handoff and reviewer sign-off for Agent identity, AP assistant and execution governance: Agent identity, AP assistant and execution governance. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Dedicated agent identity, user∩agent scope, tool schema/allowlist, autonomous jobs with explicit service grant, budgets, kill switch, model/prompt/eval manifest; AP agent extracts and drafts, cannot approve/post/pay by default. For this task, demonstrate: Controller cannot lend forbidden agent action; autonomous job uses scoped identity; injection tests deny exfiltration; token budget blocks; complete audit trace.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Functional Specification: Security and AI enforcement; AI gateway and automation; V4 Blueprint RLS Security.; Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R33 — Model routing, keys, budgets and rate limits; gateway does not grant business privileges.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://docs.litellm.ai/
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use AI & automation ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s4/automation/n-agent; merge via PR into integration/pi1-s4.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s4/ai/n-agent → integration/pi1-s4. Story prerequisites: N-SCOPE;STRY0020026;N-OUTBOX;STRY0020026-S3.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Druthi AI. Data boundary: AI registry, agent runs, RAG, evaluation; private stores. Candidate API: /v1/chat; /v1/agent-runs; /v1/tools.
Specific work: AI agent workload identity and delegated actor scope, approved tools through owner service APIs only; deterministic authorization and payment gates.
Task-specific evidence for the following parent acceptance (where applicable): Prompt injection and unauthorized tool calls blocked; service token cannot write business tables; audit actor/agent/correlation; budget/kill switch verified.
