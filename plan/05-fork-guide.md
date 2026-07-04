# 05 — Fork guide (draft of the public `docs/forking.md`)

Written now, before the code exists, so the developer experience is *designed* rather
than described after the fact. If the implementation makes any step below harder than
written here, the implementation is wrong — fix it, not this doc.

---

# Forking darwn: build your own autonomous company

To turn darwn into your company you touch **exactly four things**. You never touch the
`darwn/` package internals.

| # | What | Where | Role |
|---|---|---|---|
| ① | A `Business` subclass | `your_co/business.py` | Your tools (what the company can *do*), your metrics (what it *measures*) |
| ② | `RoleConfig`s | same file, `roles()` | The specialist roles agents compete for, and (optionally) how fitness is scored |
| ③ | `darwn.yaml` | `your_co/darwn.yaml` | Charter, vital setpoints, goal templates, safety caps, LLM provider |
| ④ | `SOUL.md` | `your_co/SOUL.md` | Mission and voice, in prose. The CEO reads it verbatim |

## The 30-minute walkthrough

1. **Fork and clone**, then `make install && make dev` — confirm the newsdesk demo runs
   keyless. You now know what "working" looks like.
2. **Copy the example**: `cp -r examples/newsdesk your_co` and set
   `DARWN_BUSINESS=your_co.business:create` in `.env`.
3. **Replace the tools.** Each tool is a plain async function + a `Tool` declaration
   (name, description, JSON input schema, `risk` level). Start with mocks like
   newsdesk's; swap in real API calls when ready. Mark anything that touches the
   outside world (emails, payments, posts) `risk="high"` — the basal ganglia will cap
   and escalate it automatically.
4. **Define your roles.** One `RoleConfig` per specialist the CEO can run competitions
   for: allowed tools, a `win_goal` sentence, and optionally a fitness function
   (~10 lines using `darwn.brain.fitness` helpers; skip it and the generic
   artifact-based fitness applies).
5. **Write `darwn.yaml`.** Set vital setpoints for the numbers that define health, and
   one goal template per vital ("when this number is low, do this"). Chain stages with
   `upstream:`. Set `safety.budget_cap_usd` before anything else.
6. **Write `SOUL.md`** from `templates/SOUL.md` — name, mission, voice, constraints.
7. `make dev`. Watch your company found itself.

## Environment variables

| Var | Default | Purpose |
|---|---|---|
| `DARWN_BUSINESS` | `examples.newsdesk.business:create` | `module:factory` for your Business |
| `DARWN_LLM_PROVIDER` | `anthropic` | `anthropic` \| `openai` \| `mock` |
| `DARWN_MODEL` | provider default | e.g. `claude-opus-4-8`, `claude-haiku-4-5` (cheap competitions), `gpt-4o-mini` |
| `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` | — | Provider credential |
| `DARWN_CONFIG` / `DARWN_SOUL` | alongside business module | Override yaml / soul paths |
| `GLOBAL_BUDGET_USD` | yaml `safety.budget_cap_usd` | Hard spend ceiling (kill switch) |
| `SCHEDULER_INTERVAL_SECONDS` | 30 | Homeostasis tick rate |
| `MAX_EMPLOYEES` | (source default) | Team size ceiling |
| `DARWN_VAR_DIR` | `var/` | Runtime output (CEO-created tools, artifacts) |
| `DARWN_DEMO_SEED` | fixed | Newsdesk determinism |

## What the harness gives you for free

- **Homeostasis**: vitals drift → goals appear → CEO acts. You never write a scheduler.
- **Darwinian competitions**: `hire_competition` spawns N LLM-hypothesised variants,
  runs them in parallel on the real task, scores them, promotes a champion whose
  persona and toolset evolve across wins, and fires the losers.
- **Memory**: sprint lessons + a world model, auto-injected into every CEO run.
- **Safety**: budget ledger and kill switch checked before every LLM call, risk-gated
  tools, human approval queue, immutable audit log.
- **Dashboard**: org chart, live narrative feed, vitals, oversight controls — reads
  everything from the event stream; new tools/roles appear without frontend work.

## Advanced paths (in rough order of ambition)

1. **Custom fitness** — a pure function over the event stream; see newsdesk's three.
2. **Real-world deferred judging** — set `judge="deferred"` on a role, mark its
   outward tool `track_competition=True`, and implement
   `deferred_outcomes(competition_id)` against a real signal (reply rate, conversion,
   revenue). This is the most powerful idea in the harness: **evolution driven by
   market feedback instead of CEO judgment.**
3. **`on_tick()`** — periodic business work outside the goal loop (refresh a feed,
   reconcile a ledger).
4. **A dashboard page** — copy an existing `web/app/*/page.tsx`; data arrives via the
   same SSE stream and REST routes.

## Rules of the road

- Don't edit `darwn/` internals in a fork — you'll lose the upgrade path. If the
  harness is missing an extension point, open an issue upstream.
- Set a small `budget_cap_usd` and run under `DARWN_LLM_PROVIDER=mock` until your tools
  behave. Mock mode costs $0.00 and exercises the real code paths.
- Everything an agent does is an immutable event. When debugging, read the event
  stream (`/api/events`), not the logs.
