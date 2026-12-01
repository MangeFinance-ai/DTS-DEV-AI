# AI tooling — getting help without breaking things

Read this when you are stuck, about to search broadly, about to touch something risky, or
about to start work that spans more than one session. It says which installed tool answers
which question, in what order, and which repository rules no tool may override.

Installed 2026-09-25. Everything below was read from each tool's own `--help` / README on
that date. Nothing has been benchmarked in this repo yet; where a saving is claimed, it is the
tool's claim, and is marked so.

---

## Status

| Tool | What it is for here | State |
|---|---|---|
| **codegraph** 1.6.0 | Symbol/call-graph lookup and change-impact, instead of grep-and-read sweeps | MCP registered (user scope). **Repo not indexed** — run `codegraph init` |
| **claude-mem** 13.25.3 | Cross-session memory: "did we already solve this?" | Plugin enabled. Needs a restart to load. Records prompts + tool output to `~/.claude-mem/` |
| **beads** (`bd`) 1.3.0 | Dependency-aware task graph that replaces pasted handoffs | CLI installed. **Not initialised** in this repo |
| **archon** 0.11.1 | Repeatable YAML workflows in isolated git worktrees (build → test → review gates) | CLI installed. Needs `CLAUDE_BIN_PATH`. **No workflows written** |
| **codex plugin** 1.0.6 | Independent second-model review and delegation (`/codex:*`) | Enabled, ChatGPT login present. Review gate **off** |
| **wshobson/agents** marketplace | 94 optional plugins | Marketplace `claude-code-workflows` added. **No plugin installed** |

Already present before this: `ponytail` (minimal-diff discipline), the `engineering:*` skills,
and the Supabase MCP.

---

## The loop

Every non-trivial change follows the same six steps. Each step names the cheapest tool that
does it.

1. **Orient** — `bd prime` (open work + decisions), then `mem-search` for prior sessions.
   Do not re-derive what is already recorded.
2. **Impact** — `codegraph impact <symbol>`, `codegraph callers <symbol>`. Know what a change
   reaches *before* editing, not after the build fails.
3. **Change** — the root cause, once, where every caller routes through. No quick fixes:
   a guard in one caller leaves the sibling callers broken.
4. **Verify** — `codegraph affected <files>` to pick the tests, run those while iterating;
   then the full gate before calling it done: `npm run build && npm test && npm run lint`.
   `npm run build` includes the strict typecheck and is mandatory.
5. **Review** — for RBAC, migrations, auth, RLS or Edge Functions: `/codex:adversarial-review`.
   A different model catches different mistakes. Everything else: the normal review.
6. **Record** — `bd` issue for what remains; `bd remember` for a decision that must survive.
   claude-mem records the session by itself; do not duplicate it by hand.

---

## Which tool for which question

| I need to… | Use | Notes |
|---|---|---|
| Find where something is defined / who calls it | `codegraph query`, `callers`, `callees`, `node <name>` | Prefer over `grep` + reading whole files |
| Understand an area in one shot | `codegraph explore "<query>"` or `context "<task>"` | Same output as the `codegraph_explore` MCP tool |
| Know what breaks if I change X | `codegraph impact <symbol>` | Run before editing shared services, `product-catalog.ts`, `AuthContext` |
| Know which tests to run | `codegraph affected <changed files>` | Then the full suite once, at the end |
| Recall a past decision or fix | `mem-search` (search → filter → fetch) | Never fetch full details unfiltered; the skill says this is ~10× cheaper |
| Track multi-step / multi-session work | `bd create`, `bd link`/`bd dep`, `bd graph`, `bd list`, `bd query` | Dependencies make order explicit (e.g. migration → rollback → tests) |
| Run the same gate the same way every time | `archon workflow run <name>`, `archon workflow test` | Write the workflow once; steps that are deterministic are not model calls |
| Experiment without touching my tree | Archon isolation (`archon isolation list/cleanup`) | Each run gets its own worktree |
| Get a second opinion on risky code | `/codex:adversarial-review`, `/codex:review` | Sends code to OpenAI — see Data below |
| Hand a contained task to another agent | `/codex:rescue`, then `/codex:status`, `/codex:result` | Runs in the background |
| A specialist checklist (DB design, API security, TS) | Install **one** plugin from `claude-code-workflows` | See the shortlist below; check cost first |

---

## Guardrails — no tool overrides these

These are the `CLAUDE.md` rules, restated as constraints on the tools. A tool that suggests
otherwise is wrong, however confident.

- **`src/features/mfin/vendor/**` is not edited** to satisfy an index, a review, or a refactor
  suggestion. 38 of its files are byte-identical to the source product. Read `docs/mfin/MFIN-PORT.md`.
- **Never widen access to make a screen look complete.** A tool's "missing menu entry" or
  "unused privilege" finding is not a reason to hardcode one. `docs/AUTH-AND-RBAC.md`.
- **Applied migrations are immutable.** New migration + matching rollback, never an edit.
  Any workflow that touches `supabase/migrations/` must also produce the rollback.
- **`mfin.css` utilities stay unlayered.** Do not "fix" the import to `layer(utilities)`.
- **`component_key` is data.** No dynamic `import()`. The frozen registry stays.
- **Preserve the comments.** They name real defects. A refactor or auto-fix that deletes them
  is rejected.
- **Live database is read-only from here.** Reads and `pg_proc` md5 checks are fine; no
  apply, deploy or restore without an explicit go-ahead in that message. Rehearse on a
  scratch copy, never production. The `supabase` CLI migration ledger is unreliable — verify
  live state directly.
- **Errors surface, they are not swallowed.** A failed read must never look like an empty
  result. A "simplification" that collapses the two is a regression.

---

## Keeping credit use low

Ordered by how much they are likely to save. None of it is measured yet — see Follow-ups.

1. **Look up, don't sweep.** One `codegraph explore` replaces many file reads. The tool's
   README claims fewer tokens and tool calls; we have not confirmed the size of the saving here.
2. **Don't re-derive.** `mem-search` and `bd prime` before reading a doc or asking again.
3. **Run only the affected tests while iterating.** Full suite once, before "done".
4. **Push review and delegation to Codex.** Its usage counts against the ChatGPT/Codex limits,
   not Claude credits.
5. **Make repeats deterministic.** A gate you run every time (build, lint, test, rollback
   check) belongs in an Archon workflow, not in a prompt re-explained each session.
6. **Keep the always-on set small.** Projected by `claude plugin details <name>`:
   claude-mem ≈ 2,000 tokens per session, codex ≈ 450. Check a plugin's cost *before*
   installing it. Do not install the whole `claude-code-workflows` marketplace.
7. **Match the model to the job.** Exploration and lookups do not need the largest model;
   RBAC, migrations and design do.

---

## One-time setup still pending

Nothing here has been run. Each touches the repo or your config, so each is a decision.

```sh
# codegraph — creates .codegraph/ (SQLite). Add it to .gitignore.
codegraph init && echo ".codegraph/" >> .gitignore

# beads — start invisible (excluded from git, no hooks, no AGENTS.md edit), promote later.
bd init --stealth
bd setup claude --stealth

# archon — required for the compiled binary
export CLAUDE_BIN_PATH="$(which claude)"
archon setup
```

Privacy switches, for a repo holding auth and schema detail:

```sh
export ARCHON_TELEMETRY_DISABLED=1
codegraph telemetry off
# claude-mem: wrap secrets in <private>…</private>; do not sign in to cloud sync
```

---

## Plugin shortlist (none installed)

From `claude-code-workflows`, chosen for a Supabase / Postgres / React / TypeScript stack:
`database-design`, `database-migrations`, `javascript-typescript`, `backend-api-security`,
`security-scanning`, `comprehensive-review`, `debugging-toolkit`, `tdd-workflows`,
`unit-testing`. Install one at a time:

```sh
claude plugin details <name>@claude-code-workflows   # read the token cost first
claude plugin install <name>@claude-code-workflows
```

Skip `protect-mcp` and `hol-guard` unless you want tool-call policy enforcement.

---

## Data — what leaves the machine

| Tool | Leaves the machine? |
|---|---|
| codegraph | No. Index is local; telemetry is a separate opt-out |
| beads | No, unless you configure a Dolt remote |
| claude-mem | Local by default; cloud sync only if you sign in |
| archon | Telemetry on by default; workflows call your own Claude Code |
| codex plugin | **Yes.** Reviews and delegated tasks send code and context to OpenAI |

Before `/codex:*` on migrations, RLS policies or Edge Functions, decide whether that code may
go to OpenAI. The review gate (`/codex:setup --enable-review-gate`) sends every response — keep
it off.

---

## Follow-ups

- Measure: one real task with and without codegraph, and record the token difference here.
- Write a first Archon workflow: `build → lint → test → (migration ? rollback present : skip)`.
- Confirm claude-mem is actually recording after the first restart (`mem-search` returns
  something from the previous session).
- Revisit this file when a tool is added or removed; a stale status table is worse than none.
