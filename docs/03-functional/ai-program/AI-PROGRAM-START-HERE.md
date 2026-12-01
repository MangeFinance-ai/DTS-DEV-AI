# AI program: START HERE (condensed from the project doc `claude/ai-program-start-here.md`, 2026-10-24)

Facts are tagged **[verified]** (checked against the legacy repo or database), **[doc]** (stated in a project doc) or **[assumed]** (must be confirmed). Nothing here has been applied to any system. Identifiers of the production database were removed on purpose. The long checklist (Tracks A–H) is in the Claude project; the story packets in `tasks/` are the working list.

## 1. What we are building
A set of governed AI features: buttons on existing screens and the in-app chatbot call one Python service (`ai-service`, FastAPI + LangChain `create_agent` on LangGraph). The service asks the database what the signed-in user may do, offers the model only those tools, reads data through row-level security with the user's own token, and never sends, posts, pays or approves anything. Writes pause for human approval and call existing database functions. A report builder lets the AI propose a report definition that the app executes with the user's session.

State at 2026-10-24: `ai-service` was built and tested locally with fake data (45 tests), not in the repo, not deployed, not tested against a live model or database. No React work had started.

## 2. Decisions (do not re-open without the owner)
| # | Decision |
|---|---|
| D1 | Vector store = Supabase pgvector (not Pinecone) |
| D2 | Email reminders = V2. V1 = in-app notifications only |
| D3 | LangChain `create_agent` on LangGraph; Gradio only as a dev console; CrewAI not used |
| D4 | Provider account with zero data retention; AI use on a document is opt-in per file; no document stored |
| D5 | AI never computes tax or FX; providers not chosen; Integrations panel comes first |
| D6 | Deploy as a container on GCP (Cloud Run) **[doc]. CONFLICT: the V2 master plan names AWS. Core must settle the deploy target before any deployment story.** |
| D7 | AI starts from buttons (primary) and from the chatbot (same `/ai/chat` API) |
| D8 | GL anomaly rules wait for the accountant session |
| D9 | One foundation repo; industry packs as folders first, separate repo only when a trigger is hit |

## 3. Non-negotiable rules (every task)
1. Identity and permission come from the user's Supabase JWT. The service asks the database which tools the user may use (one interface per check; any error = denied). Reads go through RLS with the user's token. No service-role key in the service.
2. The model never computes money, dates, tax, FX or ids; code and database functions do.
3. Agents read and propose only. No tool sends, posts, pays, voids, deletes, matches or approves. Writes pause for approval.
4. One definition per business concept (outstanding/overdue/ageing = `fn_mfin_list_collections` / `fn_mfin_collections_summary`).
5. Sources shown to the user come from tool results. Document text is untrusted data.
6. Every agent is tested with a second tenant, an unprivileged user, and injection text in a data field.
7. Audit every chat, approval and extraction (hash only for files).
8. Repo rules: no tab/button without an `application_interface` row and a `hasPrivilege(...)` check; never edit an applied migration; new SQL = forward migration + rollback; no applying migrations, deploying or changing secrets without explicit approval; use a Supabase branch; never push schema to a live project.

## 4. Architecture
```
Client (Supabase session)  --Bearer JWT-->  ai-service
  buttons / chatbot / panel                 1 verify JWT -> user, organization
  Approval card <-- needs_approval --       2 ask DB: may this user use tool X?
  Import AI upload                          3 agent gets ONLY allowed tools; reads via PostgREST with the user's token (RLS)
  Report builder (app runs the definition)  4 writes: pause -> approve -> DB function as the user
                                            5 audit row; sources from tool results
```

### Tool -> permission map [verified in the legacy code and database]
| Tool | Interface / privilege |
|---|---|
| find_customer / find_projects / find_service_items | MFIN_MI_CUSTOMER / MFIN_ADM_PROJECT / MFIN_ADM_SERVICE_ITEM, READ |
| create_invoice_draft (approval) | MFIN_MI_INVOICE, CREATE |
| get_invoice_status | MFIN_MI_INVOICE, READ |
| list_overdue_invoices, customer_payment_history | MFIN_MI_COLLECTIONS, READ |
| detect_duplicate_bills | MFIN_MO_INVOICE, READ |
| scan_journal_anomalies | MFIN_ACC_JOURNAL, READ |
| propose_bank_matches | MFIN_ACC_BANK_RECON, READ |
| list_onboarding / list_offboarding / missing_paperwork | WFO_HR_ONBOARDING / WFO_HR_OFFBOARDING / WFO_HR_DOC_COMPLIANCE, READ |
| search_policies | any signed-in member |
| Import AI upload (endpoint) | MFIN_ADM_IMPORT CREATE + MFIN_MO_INVOICE CREATE (+ MFIN_MO_VENDOR READ) |

## 5. Database facts [verified in the legacy database unless noted]
- Privilege codes (9): READ, CREATE, UPDATE, DELETE, APPROVE, DOWNLOAD, PUBLISH, IMPORT, FULL_ACCESS. No EXPORT/SHARE. FULL_ACCESS never includes DOWNLOAD.
- Checks: `mfin.fn_mfin_has_privilege(p_organization_id, p_interface_codes text[], p_privilege_code text)`, `admin.fn_has_interface_privilege_in_org(...)`, `admin.fn_can_access_organization(...)`. Legacy ids were bigint; V2 uses uuid: **re-verify every signature against the V2 baseline.**
- Writes/reads to reuse: `fn_mfin_create_ar_invoice(p_header, p_lines)` (DRAFT, idempotent on `requestId`), `fn_mfin_create_ap_invoice`, `fn_mfin_import_run`, `fn_mfin_import_open_documents`, `fn_mfin_list_collections`, `fn_mfin_collections_summary` (buckets current, 1-30, 31-60, 61-90, 90+; days <= 0 = current), `fn_mfin_run_report(p_report_key, p_query)` (keys trial-balance, balance-sheet, income-statement, ar-aging, ap-aging, project-margin), `fn_mfin_report_export` (DOWNLOAD + audit `REPORT_EXPORTED`), `fn_mfin_dashboard_summary`, `fn_mfin_document_register`.
- Tables used by agents: `mfin.ar_invoice`, `receipt`, `receipt_allocation`, `ap_invoice`, `vendor` (never select tax identifier or bank columns), `bank_statement_line`, `journal_entry(_line)`; `wfo` schema: `wfo_employee`, `wfo_employee_process`, `wfo_lifecycle_task`, `wfo_lifecycle_requirement`, `wfo_employee_document`, `wfo_task`, `wfo_knowledge_article`. **Never read compensation, payslip or document file tables.**
- Books use six different fiscal calendars; a period must come from the book's own calendar.
- Did not exist in the legacy database: integrations/connection tables, notification tables, email outbox, scheduler, saved reports/dashboards, `ai_kb` schema, AI audit table (`app_audit.ai_action_log`). pgvector was available but not installed.

## 6. The ai-service
Endpoints: `GET /health`, `GET /ai/agents`, `POST /ai/chat`, `POST /ai/chat/{id}/decision`, `POST /ai/import/ap-bill/extract`. Agents: assistant, invoice_assistant, ar_assistant, ap_assistant, recon_assistant, gl_assistant, hr_assistant, policy_assistant. The code (`ai-service.zip`) is **not** in this repository; the owner decides where it is imported (see README Known gaps).

## 7. Unverified assumptions (confirm first)
1. JWT claims `app_metadata.organization_id` / `role_code` were guesses. Safer: call the identity RPC with the user's token.
2. The `mfin`, `admin` and `ai_kb` schemas must be exposed API schemas.
3. Read filters were built from verified column names but never executed.
4. Whether DRAFT invoices can have outstanding > 0 in the collections summary.
5. Whether `ar-aging` rows are per customer.
6. Vision file blocks work with the chosen model through the chosen client library.

## 8. Not copied here (in the Claude project, add before the squad starts if needed)
`ai-stories-acceptance-v2.md` (S01–S23 acceptance), `ai-agents-implementation-prompt-v2.md` (73 tasks T-01…T-73), `ai-report-builder-mfin-v1.md` (report builder spec R-0…R-13), `IMPORT-AI-UPLOAD-STEPS.md`. The workbook has 11 AI-lane stories; reconcile them with S01–S23 / T-01…T-73 before assigning work.
