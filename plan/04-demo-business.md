# 04 — Demo business: `examples/newsdesk`

The shipped example is an autonomous **newsletter studio**. Chosen because its pipeline
is isomorphic to the original grant pipeline — research → produce → distribute →
deferred real-world signal — so it exercises every harness feature (three-stage
homeostatic chain, CEO-judged competitions, deferred judging, risk-gated sends) with
**zero real integrations and zero API keys**.

It is simultaneously: the keyless demo, the integration test of the whole harness
(Phase 4 gate), and the template forkers copy (05).

## The company

- **Mission** (SOUL.md): ship a sharp, opinionated tech-trends newsletter twice a day.
- **Pipeline**: find trending topics → draft issues → email subscribers → open-rates
  decide which Outreach Editor lineage survives.

## Roles (3 RoleConfigs, each with a ~10-line fitness fn built from `brain/fitness.py`)

| Role | Tools | Fitness | Judge |
|---|---|---|---|
| **Trend Scout** | `search_trends`, `save_topic_profile`, `list_topics` | topics saved (60%) + efficiency (40%) | ceo |
| **Staff Writer** | `list_topics`, `draft_article`, `save_artifact`, `generate_text` | drafts produced (50%) + quality signal (30%) + efficiency (20%) | ceo |
| **Outreach Editor** | `list_subscribers`, `draft_newsletter_email`, `send_newsletter` | *(unused — deferred)* | **deferred** — promoted by simulated open-rate |

`send_newsletter` is `risk=high` + `track_competition=True` — it exercises the
basal-ganglia daily cap (03 §4) and the deferred-judging hook (03 §6) in one tool.

## Tools

Pure-Python mocks, no network:

- Canned fixtures in `data/`: a trend list (~30 plausible tech topics) and a fake
  subscriber list (~20 entries with fake addresses).
- `random.Random(DARWN_DEMO_SEED)` for determinism — same seed, same demo.
- `asyncio.sleep(0.2–0.5)` per tool call for dashboard pacing (events stream visibly
  rather than all at once).
- Every producing tool returns an `artifact_type`-tagged payload (`topic_profile`,
  `article_draft`, `newsletter_email`) so the default fitness, the custom fitness fns,
  and the narrative feed all light up.
- `generate_text` calls `darwn.core.llm.get_client()` — with a real key the articles
  are genuinely written; under the mock provider they are canned paragraphs. Same code
  path either way.

## Homeostasis chain (`darwn.yaml`)

Three vitals in an upstream chain, demonstrating homeostatic sequencing — the yaml
sketch in 03 §2 **is** the newsdesk config (setpoints: 3 topics, 1 draft, 5 sends;
`pause_after: true` on stage 1 for demo pacing). `Business.metrics()` counts topics,
drafts, and sends from artifacts/events in the store.

## Deferred-outcome simulation

- `on_tick()`: for each `pending_deferred` competition, accrue simulated opens on sent
  newsletters (seeded RNG, weighted so one variant is genuinely better — evolution has
  signal, not noise).
- `deferred_outcomes(competition_id)`: returns `None` until ~2 ticks after the sends,
  then `{agent_id: open_rate}`. The deferred judge promotes the winner — the full
  evolutionary loop closes on the dashboard without any external world.

## SOUL.md

A filled-in, opinionated newsletter-studio persona (name, mission, a distinctive voice
section, constraints like "never fabricate a statistic"). Its purpose is demonstrative:
editing the Voice section visibly changes the tone of CEO board reports, proving to
forkers that SOUL.md is load-bearing.

## Mock LLM provider spec (`darwn/core/llm_providers/mock.py`)

The keyless demo and the test suite both stand on this. Deterministic, zero-cost
(`Usage(0, 0)`), no network:

1. **Generic agent loop**: given tool defs, emit one tool call per `complete()` call,
   cycling through the offered tools with arguments synthesized from each tool's
   `input_schema` (defaults / first enum value / fixture-derived strings), then stop
   (`stop="end"`) after the loop's step budget. One-line canned `text` per step.
2. **CEO script**: when the offered tool set contains the meta-tools
   (`plan_sprint` / `hire_competition` / `judge_competition` / `close_sprint`), follow
   the scripted sequence plan → hire_competition (role from the goal text) → judge →
   report_to_board → close_sprint.
3. **json_mode + "variants" in prompt**: return deterministic variant JSON (N profiles
   with distinct traits/tools) — this replaces the source's `_fallback_variants`.
4. **json_mode otherwise** (hippocampus consolidation): return a minimal valid lesson /
   world-model JSON.

This retires the source's `use_llm=False` flag everywhere: tests and the keyless demo
set `DARWN_LLM_PROVIDER=mock` instead, and exercise the *real* code path.

## What you see (`make dev`, no keys, ~3 minutes)

1. Dashboard shows the company founding itself: charter seeded, vitals red.
2. Homeostasis emits "find topics" goal → CEO plans a sprint → 5-variant Trend Scout
   competition runs live on the org chart → CEO judges → champion promoted, losers fired.
3. Staff Writer stage repeats the pattern; drafts appear in `/output`.
4. Outreach Editor competition sends newsletters (watch the high-risk gate approve under
   cap) → status `pending_deferred` → ~2 ticks later, open-rates arrive and the deferred
   judge promotes the lineage winner.
5. Vitals go green; CEO posts a board report in the SOUL.md voice.

## Assertion script (Phase 4 gate, runs in CI)

`tests/test_newsdesk_e2e.py` — boot the app with `DARWN_LLM_PROVIDER=mock` and a fast
scheduler interval; within N ticks assert via the API:

- ≥ 1 goal generated by homeostasis
- ≥ 1 sprint created and closed
- ≥ 1 competition with 5 competitors
- exactly 1 champion promoted per contested role
- ≥ 1 deferred promotion (Outreach Editor)
- cost ledger total == $0.00
