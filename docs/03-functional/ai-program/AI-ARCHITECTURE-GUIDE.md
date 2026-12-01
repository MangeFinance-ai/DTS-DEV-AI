# AI architecture: which framework, and where each agent plugs into DruthionOne

Source: project doc `AI-ARCHITECTURE-GUIDE.md` (written 2026-10-23 against the legacy DruthionOne repo: React + TanStack + Supabase). Read-only inspection; nothing was changed in either system.

## 1. LangChain, LangGraph or CrewAI?
**Use LangChain's `create_agent` on top of LangGraph. Do not use CrewAI.**

| | What it really is | Fit |
|---|---|---|
| LangChain | Model/tool/message building blocks and the `create_agent` helper. In v1 it runs on LangGraph underneath. | Yes: fastest way to a tool-using agent with middleware (approval pause, call limits). |
| LangGraph | The runtime: state, checkpoints, pause/resume (human approval), streaming. Write it directly when the flow is a fixed graph. | Yes: checkpointer and approval resume. Raw graphs only for multi-step workflows with branches. |
| CrewAI | Role-playing "crews" of agents handing work to each other. | No: you need deterministic steps, per-user permissions, approval gates and audit. Harder to make provable. |

Decision rule:
- Question answering over tools (AR status, duplicates, GL scan, paperwork, policy): `create_agent`.
- Fixed pipeline (read a bill: validate, check, look up, dry-run): plain code, or a small LangGraph graph if it grows branches. The bill reader is deliberately NOT an agent: the model reads, code decides.
- Writes (invoice draft): `create_agent` + `HumanInTheLoopMiddleware`, and the database function does the real check.
- Multi-agent "supervisor" only later (e.g. month-end close); start with single agents.

Rules that hold whatever the framework: the model never supplies identity or ids it did not get from a tool; money is computed in code; the database enforces permission; tools are offered only if the user's privileges allow; nothing sends, posts or pays.

## 2. Where each story plugs in
One shared assistant panel in the product shell, plus targeted buttons on the screens that hold the data. All call the same service; the service decides what the user may use (`GET /ai/agents`).

| Story | Where in the app | Data / database objects |
|---|---|---|
| Invoice assistant | Assistant panel; "Create with AI" beside New Invoice | `fn_mfin_create_ar_invoice`, customer/project/service-item reads |
| AR "why unpaid" | "Explain status" in the invoice detail drawer | `ar_invoice`, `receipt`, `receipt_allocation` |
| Collections drafter | "Draft reminder" per customer row (text to copy) | same + payment history |
| Duplicate bill detector | "Check duplicates" on the Money Out list; also inside AP intake | `ap_invoice` |
| GL anomaly | "Scan period" on Journal Entries | `journal_entry(_line)` |
| Bank reconciliation | The reconciliation screen must be built first; then "Suggest matches" | `bank_statement_line`, receipts, invoices |
| AP invoice intake | Import > Open Vendor Bills now; later Money Out > New bill | `fn_mfin_create_ap_invoice` |
| Onboarding paperwork chaser | Build the HR journey screen first, then "What is missing?" per employee | `wfo_employee_process`, `wfo_lifecycle_requirement`, `wfo_employee_document`, `wfo_lifecycle_task` |
| Policy answerer | Assistant panel (all users) + a Knowledge screen for HR | `ai_kb.policy_chunk` (migration not applied) |

A new screen or tab appears only through an `application_interface` row and `hasPrivilege(...)`. AI buttons are gated the same way; the service additionally refuses without the matching database privilege.

## 3. Request path (every agent)
```
Client (session token) -> ai-service -> 1 verify JWT, organization, user
                                        2 ask DB which tools this user may use (fn_mfin_has_privilege / fn_has_interface_privilege_in_org)
                                        3 agent with ONLY those tools; reads via PostgREST with the user's token (RLS)
                                        4 writes: pause for approval -> DB function as the user
                                        5 audit record; sources returned from tool results
```

## 4. Suggested order
1. Run the service locally with fake data; confirm the tests pass.
2. Connect to a Supabase **branch**; try AR "why unpaid" and duplicate bills (read-only, safest).
3. Import AI bill upload (dry-run only).
4. Shared assistant panel + approval card; then the invoice assistant.
5. Build the reconciliation and HR journey screens, then their agents.
6. Policy RAG after policies exist.

## 5. Decisions only the owner can make
- Which model provider/account (data retention) may see vendor bills. AI upload is opt-in per file.
- Where the service is hosted and who holds the model key.
- Whether JWT claims `app_metadata.organization_id` / `role_code` are correct for real tokens (assumed).
