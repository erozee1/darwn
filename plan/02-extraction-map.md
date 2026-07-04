# 02 — Extraction map

Every source file in `/Users/ethanrozee/Documents/Projects/Cursor-Hands-Off` gets one verdict:

- **COPY** — copy to destination; only import fixes (`darwn.*` absolute imports, delete `sys.path.insert`).
- **REFACTOR** — behavioral change; pointer to the governing section of [01](01-target-architecture.md) or [03](03-genericisation.md).
- **REWRITE** — small enough that rewriting beats adapting.
- **DROP** — does not come across.

Never copied regardless of verdict: `events.db*`, `artifacts/`, `api/artifacts/`, root
`tools/` (runtime output), `.venv/`, `node_modules/`, `.pytest_cache/`, `.benchmarks/`,
`.env` (never read it either).

## Root

| Source | Verdict | Destination / notes |
|---|---|---|
| `README.md` | REWRITE | New positioning + keyless quickstart (Phase 5) |
| `DARWN-UI.md` | DROP | Mine for dashboard copy/design tokens during Phase 4; don't ship |
| `Makefile` | REFACTOR | Single venv, `pip install -e .`; keep `install/dev/api/web/test` targets |
| `docker-compose.yml` | DROP | Recreate minimal later if wanted (post-v0.1) |
| `start.sh` | DROP | `make dev` covers it |
| `.gitignore` | REWRITE | Done (repo seed) |
| `.env.example` | REWRITE | Only harness vars (see [05](05-fork-guide.md)); no business keys |

## `api/`

| Source | Verdict | Destination / notes |
|---|---|---|
| `main.py` | REFACTOR | `darwn/api/main.py` — app factory; `DARWN_BUSINESS` resolution; drop grant/billing/deck router mounts |
| `store.py` | REFACTOR | `darwn/api/store.py` — table triage below |
| `scheduler.py` | REFACTOR | `darwn/api/scheduler.py` — keep `_tick`, `_heartbeat_tick`, `_hippocampus_tick`, `_strategy_tick`; `_outreach_judge_tick` → `_deferred_judge_tick` (03 §6); `_grant_refresh_tick` → generic `business.on_tick()` hook |
| `homeostasis.py` | REFACTOR | 03 §2 — goal templates/ordering from `darwn.yaml`; dedupe/priority machinery copies verbatim |
| `vitals.py` | REFACTOR | 03 §3 — keep 5 harness vitals; domain vitals from `Business.metrics()` |
| `safety.py` | COPY | `darwn/api/safety.py` — fully generic (kill switch, budget, approvals) |
| `accounting.py` | COPY* | Neutral `Usage` type + pricing map instead of OpenAI usage object (01 LLM spec) — otherwise verbatim |
| `state.py` | COPY | |
| `default_charter.py` | DROP | Charter lives in each business's `darwn.yaml` (03 §2) |
| `pipeline.py` | DROP | Grant pipeline stage governor; generic ordering already lives in homeostasis `upstream` |
| `grants_service.py` | DROP | |
| `billing_service.py` | DROP | |
| `requirements.txt` | DROP | Merged into root `pyproject.toml` |
| `routes/events.py` | COPY | SSE stream |
| `routes/control.py` | COPY | pause/kill/start/approvals/audit |
| `routes/memory.py` | COPY | |
| `routes/agents.py` | COPY | |
| `routes/board.py` | COPY | |
| `routes/charter.py` | COPY | |
| `routes/competition.py` | COPY | |
| `routes/output.py` | REFACTOR | Keep — generic artifact listing; strip grant-specific filtering/labels |
| `routes/grants.py` | DROP | |
| `routes/billing.py` | DROP | |
| `routes/decks.py` | DROP | |

### `store.py` table triage (~25 tables → ~15)

**KEEP (generic harness):** `events`, `agents`, `goals`, `sprints`, `sprint_tasks`,
`charter`, `world_model`, `lessons`, `vitals`, `competitions`, `champions`,
`fired_agents`, `safety_state`, `cost_ledger`, `audit_log`, `board_updates`, approvals
table(s).

**KEEP, RENAME:** the outreach-competition tracking used by deferred judging
(`get_pending_outreach_competitions` and its status column values) →
`pending_deferred` naming (03 §6).

**DROP:** `leads`, `grant_opportunities`, `grant_profiles`, `agreed_pairs`,
`outreach_emails`, `billing_invoices`, and any other grant/billing table plus their
accessor methods. After trimming, grep `store.py` for domain words (03 acceptance test).

## `orchestrator/`

| Source | Verdict | Destination / notes |
|---|---|---|
| `adapter.py` | COPY | `darwn/orchestrator/adapter.py` |
| `local_adapter.py` | REFACTOR | Keep as fallback planner; convert its direct Anthropic call to `core/llm.py` |
| `openclaw_adapter.py` | DROP | Stubbed/TODO WebSocket gateway; doesn't earn its keep |
| `openclaw/SOUL.md` | REWRITE | → `templates/SOUL.md` — blank template with section conventions (03 §5); grant content removed |
| `requirements.txt` | DROP | Merged into `pyproject.toml` |
| `brain/agentic_loop.py` | REFACTOR | Port onto `core/llm.py`; safety-gate checks unchanged; `use_llm` flag removed |
| `brain/prefrontal.py` | REFACTOR | 03 §5 — 3-part prompt assembly; meta-tools copy verbatim; drop `hire_outreach_competition` as a separate tool (folded into `hire_competition` + `RoleConfig.judge`); stage-pause heuristics → `pause_after` yaml flag |
| `brain/brain_orchestrator.py` | REFACTOR | Rewire config/business injection; `_finalize_competition` honors `RoleConfig.judge` |
| `brain/employee.py` | COPY* | Generalize the hardcoded `apollo_send_email` wrapper → wrap tools with `track_competition=True` (03 §6); otherwise verbatim |
| `brain/basal_ganglia.py` | REFACTOR | 03 §4 — risk-driven gating replaces `_CAPPED_TOOLS` |
| `brain/hippocampus.py` | COPY* | LLM calls via `core/llm.py`; otherwise verbatim |
| `brain/cerebellum.py` | COPY* | Same (verify whether it calls the LLM at port time) |
| `brain/darwinian.py` | REFACTOR | 03 §1 — the five role/fitness tables → `RoleConfig`; runner/mutation/promotion half copies verbatim |
| `brain/outreach_competition.py` | REFACTOR | Merged into `darwn/brain/deferred_judge.py` (03 §6) |
| `brain/outreach_judge.py` | REFACTOR | Merged into `deferred_judge.py`; outcome source becomes `Business.deferred_outcomes()` |
| `brain/utils.py` | COPY | `_make_event` factory |
| `brain/__init__.py` | REWRITE | |

## `business/`

| Source | Verdict | Destination / notes |
|---|---|---|
| `interface.py` | REFACTOR | `darwn/business/interface.py` — extend ABC (03 §7): add `roles()`, optional `on_tick()` / `deferred_outcomes()`; drop `goals()`; add `Tool.track_competition`; `Metric` gains whatever vitals need (03 §3) |
| `tool_registry.py` | COPY* | Neutral tool-def format instead of OpenAI-shaped (01 LLM spec) |
| `mock_business.py` | DROP | Superseded by `examples/newsdesk` + mock LLM provider |
| `real_business.py` | DROP | All 1040 lines of grant tools |
| `apollo/` (4 files) | DROP | |
| `outreach/` (5 files) | DROP | |
| `companies_house.py` | DROP | |
| `paypal_invoicing.py` | DROP | |
| `slide_decks.py`, `html_deck.py`, `deck_prompt.py`, `deck_delivery.py` | DROP | |
| `lovable.py`, `lovable_client.py` | DROP | |
| `composio_tools.py` | DROP | Composio integration is grant-era; `create_tool` meta-tool remains the extensibility story |
| `requirements.txt` | DROP | |

## `shared/`

| Source | Verdict | Destination / notes |
|---|---|---|
| `schema.py` | REFACTOR | `darwn/core/schema.py` — drop `BillingInvoice*`, `SendGrantInvoiceRequest`, and any grant/lead/outreach models; everything else (Event, Agent, Goal, Sprint, Charter, VitalSign, Competition, ChampionRecord, Lesson, WorldModel, BoardUpdate, safety models) is generic and keeps |
| `types.ts` | REWRITE | `web/lib/types.ts` regenerated by hand to mirror trimmed schema.py (Phase 4) |

## `web/`

| Source | Verdict | Destination / notes |
|---|---|---|
| `app/page.tsx` | REFACTOR | Landing — full copy rebrand (harness positioning, no grant claims) |
| `app/dashboard/page.tsx` | COPY* | Copy-string sweep only |
| `app/memory/page.tsx` | COPY* | Copy-string sweep only |
| `app/output/page.tsx` | REFACTOR | Generic artifact viewer; strip grant labels |
| `app/oversight/page.tsx` | COPY* | Copy-string sweep only |
| `app/delivered/page.tsx` | DROP | Grant-delivery specific |
| `app/layout.tsx`, `app/globals.css` | COPY | |
| `components/dashboard/OrgChart.tsx` | COPY | Brain-region colors are harness identity |
| `components/dashboard/NarrativeFeed.tsx` | COPY* | Copy-string sweep |
| `components/dashboard/StatusBar.tsx` | COPY* | Vital labels come from charter config, not hardcode — verify at port time |
| `lib/api.ts` | COPY | SSE + fetch plumbing |
| `lib/types.ts` | REWRITE | See `shared/` above |
| `lib/narrative.ts`, `lib/condense.ts` | REFACTOR | Event→prose rendering; contains grant-domain phrasings — sweep and genericise |
| `lib/utils.ts` | COPY | |
| `package.json`, `package-lock.json`, `tsconfig.json`, `next.config.ts`, `postcss.config.mjs`, `eslint.config.mjs`, `next-env.d.ts` | COPY | Rename package to `darwn-web` |
| `README.md`, `CLAUDE.md`, `AGENTS.md` | REWRITE | Regenerate for the new repo (Phase 5) |

## `tests/`

| Source | Verdict | Notes |
|---|---|---|
| `conftest.py` | REFACTOR | Fixtures point at a minimal inline test business + `DARWN_LLM_PROVIDER=mock` |
| `test_store.py` | COPY* | Drop tests of dropped tables |
| `test_runtime_control.py` | COPY | |
| `test_accounting_and_pause.py` | COPY* | Neutral Usage type |
| `test_unit.py` | COPY* | Triage per-test |
| `test_darwinian.py` | REFACTOR | Against fixture RoleConfigs |
| `test_homeostasis.py` | REFACTOR | Against fixture yaml goal templates |
| `test_goal_loop.py` | REFACTOR | Mock provider instead of `use_llm=False` |
| `test_competition_integration.py` | REFACTOR | Fixture config |
| `test_outreach_judge.py` | REFACTOR | → `test_deferred_judge.py` with simulated outcomes |
| `test_mock_positive_response.py` | DROP | Mock-business specific |
| `test_pipeline.py`, `test_output_pipeline.py` | DROP | `pipeline.py` is dropped |
| `test_grant_profiles.py`, `test_grants_mirror.py`, `test_apollo_contacts.py`, `test_contact_finder.py`, `test_outreach_text.py`, `test_companies_house.py`, `test_paypal_invoicing.py`, `test_billing_api.py`, `test_html_deck.py`, `test_lovable_client.py` | DROP | Business-specific |
| `bug_report.py` | DROP | Hackathon scratch |

**NEW tests:** LLM backend conversion unit tests (message/tool-def round-trips per
provider), mock-provider behavior tests, `examples/newsdesk` end-to-end assertion script
(04), config loader validation tests.

## NEW files (no source counterpart)

`pyproject.toml`, `darwn/core/config.py`, `darwn/core/llm.py`,
`darwn/core/llm_providers/*` (4 files), `darwn/brain/fitness.py`,
`darwn/brain/deferred_judge.py` (from the two outreach files), `examples/newsdesk/*`,
`templates/SOUL.md`, `docs/forking.md`, `LICENSE`, CI workflow.
