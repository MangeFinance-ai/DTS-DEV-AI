# Story index — DTS-DEV-AI

11 stories · 57 points (≈ 342 hours) · 42 tasks. Sorted by execution order. Packets are in `tasks/S<sprint>/<KEY>.md`.

Start with the lowest order number whose dependencies are Done. ↗ marks a dependency owned by another squad: build against its contract and mock, never its code.

| Order | Key | Sprint | Pts | Title | Service | Depends on |
|---|---|---|---|---|---|---|
| 13 | `STRY0010028` | S1 | 3 | Search and agent routes into Books | ai | `STRY0020024` ↗ |
| 20 | `STRY0020025` | S1 | 2 | LiteLLM routing and budget configuration | ai | `STRY0020011` ↗ |
| 26 | `STRY0010027` | S1 | 8 | AI asset registry and prompt dictionary | ai | `STRY0020025` |
| 27 | `STRY0020027` | S1 | 1 | Agent harness and evaluation definition of done | ai | `STRY0020025` |
| 36 | `STRY0020002` | S1 | 2 | Prompt dictionary consolidation review | ai | `STRY0010027` |
| 46 | `STRY0020028` | S2 | 9 | RAG retrieval and authorized routing | ai | `STRY0020036` ↗, `STRY0020025` |
| 56 | `STRY0020026` | S2 | 11 | Authorized in-app chatbot and tools | ai | `STRY0020086` ↗, `STRY0020025`, `STRY0020027`, `STRY0020086-S2` ↗, `STRY0020028` |
| 72 | `N-INVENTORY` | S2 | 5 | Inventory, stock movement and COGS foundation | industry | `N-GL` ↗, `N-AP` ↗ |
| 82 | `STRY0020026-S3` | S3 | 6 | Authorized in-app chatbot and tools — Sprint 3 integration & evidence | ai | `STRY0020026`, `N-OUTBOX` ↗ |
| 88 | `N-AGENT` | S4 | 5 | Agent identity, AP assistant and execution governance | ai | `N-SCOPE` ↗, `STRY0020026`, `N-OUTBOX` ↗, `STRY0020026-S3` |
| 96 | `N-INDUSTRY` | S5 | 5 | Future industry extension design and proof | industry | `N-INVENTORY`, `N-FX` ↗, `N-KPI` ↗ |
