# 01 — Target architecture

## Directory layout

```
darwn/
├── pyproject.toml               # single package, single venv
│                                #   deps: fastapi, uvicorn, aiosqlite, apscheduler,
│                                #   pydantic, anthropic, openai, pyyaml, sse-starlette
├── Makefile                     # install / dev / api / web / test
├── README.md                    # positioning + 3-minute keyless quickstart
├── LICENSE                      # MIT
├── .env.example                 # documented env vars, no secrets
├── docs/
│   └── forking.md               # grown from plan/05-fork-guide.md
├── plan/                        # this planning folder (kept for provenance)
├── darwn/                       # the harness package — zero domain words allowed
│   ├── core/
│   │   ├── schema.py            # from shared/schema.py, trimmed (see 02)
│   │   ├── config.py            # DarwnConfig: loads darwn.yaml + SOUL.md;
│   │   │                        #   RoleConfig, GoalTemplate, VitalSetpoint; validation
│   │   ├── llm.py               # provider abstraction (spec below)
│   │   └── llm_providers/
│   │       ├── anthropic.py     # default backend
│   │       ├── openai.py        # preserves current behavior
│   │       ├── mock.py          # deterministic scripted provider (keyless demo + tests)
│   │       └── pricing.py       # {model: (usd_per_mtok_in, usd_per_mtok_out)}
│   ├── brain/
│   │   ├── prefrontal.py        # CEO: meta-tools + 3-part prompt assembly (03 §5)
│   │   ├── agentic_loop.py      # shared agent engine, via core/llm.py
│   │   ├── employee.py
│   │   ├── basal_ganglia.py     # risk-driven gating (03 §4)
│   │   ├── hippocampus.py       # lessons + world model
│   │   ├── cerebellum.py
│   │   ├── darwinian.py         # competition engine; role tables → RoleConfig (03 §1)
│   │   ├── deferred_judge.py    # generalised outreach_competition + outreach_judge (03 §6)
│   │   ├── fitness.py           # NEW — helper toolkit for forker fitness functions
│   │   └── utils.py
│   ├── api/
│   │   ├── main.py              # app factory; loads business via DARWN_BUSINESS
│   │   ├── store.py             # aiosqlite event store, ~15 generic tables (see 02)
│   │   ├── scheduler.py         # APScheduler ticks (homeostasis/heartbeat/memory/strategy
│   │   │                        #   /deferred-judge/business on_tick)
│   │   ├── homeostasis.py       # metabolic_tick, goal templates from config (03 §2)
│   │   ├── vitals.py            # 5 harness vitals + vitals from Business.metrics() (03 §3)
│   │   ├── safety.py            # kill switch, budget, approvals — copied verbatim
│   │   ├── accounting.py        # cost ledger; takes neutral Usage type
│   │   ├── state.py
│   │   └── routes/              # events (SSE), control, memory, agents, board,
│   │                            #   charter, competition, output
│   ├── business/
│   │   ├── interface.py         # Business ABC (extended), Tool, RiskLevel, Metric
│   │   └── tool_registry.py     # neutral tool-def format (not OpenAI-shaped)
│   └── orchestrator/
│       ├── adapter.py           # OrchestratorAdapter ABC
│       ├── brain_orchestrator.py
│       └── local_adapter.py     # simple fallback planner
├── examples/
│   └── newsdesk/                # the demo business (04)
│       ├── business.py          # NewsdeskBusiness + RoleConfigs + fitness fns
│       ├── darwn.yaml
│       ├── SOUL.md
│       └── data/                # canned trends + fake subscriber fixtures
├── web/                         # Next.js dashboard, rebranded generic
│   ├── app/                     # / /dashboard /memory /output /oversight
│   ├── components/dashboard/    # OrgChart, NarrativeFeed, StatusBar
│   └── lib/                     # api.ts (SSE), types.ts (regenerated), narrative.ts, …
├── templates/
│   └── SOUL.md                  # blank soul template with section conventions
└── tests/                       # generic harness tests + newsdesk integration tests
```

Notes:

- **Keep the brain metaphor.** It is the project's identity and maps cleanly:
  prefrontal = planning, basal ganglia = gating, hippocampus = memory,
  darwinian = selection, homeostasis = drive.
- **CEO-created runtime tools** (the source's root `tools/` dir) move to a git-ignored
  `var/tools/` directory, configurable via `DARWN_VAR_DIR`.

## Module and import rules

1. One installable package: `pip install -e .`. All imports are absolute
   (`from darwn.api import store`). Every `sys.path.insert` hack in the source is deleted
   during the copy — this is part of the Phase 1 definition, not a cleanup afterthought.
2. `darwn.business.interface` imports nothing from `darwn.brain` or `darwn.api` — it is
   the forker's contract surface and must stay dependency-light (`darwn.core.schema` only).
3. `darwn.brain` never imports `darwn.api` directly. The source already dependency-inverts
   this via injected modules (`store_module`, `state_module` passed into the brain at
   construction) — **preserve that pattern**, just with real imports at the composition
   root (`api/main.py`).
4. `darwn.core` imports nothing from the other subpackages.
5. `examples/` imports only `darwn.business.interface`, `darwn.core.llm`, and
   `darwn.brain.fitness`.

## Business selection

One env var, the simplest plugin mechanism that works:

```
DARWN_BUSINESS=examples.newsdesk.business:create   # module:factory string
```

`api/main.py` resolves it with `importlib`, calls the zero-arg factory, and receives a
`Business` instance. Unset → defaults to the newsdesk demo. The factory also tells the
config loader where the business's `darwn.yaml` and `SOUL.md` live (convention: same
directory as the business module, overridable via `DARWN_CONFIG` / `DARWN_SOUL`).

## LLM provider layer (`darwn/core/llm.py`)

The source instantiates `AsyncOpenAI()` directly in `agentic_loop.py`,
`darwinian.generate_variants()`, `hippocampus.py`, `cerebellum.py` (verify at port time),
and the business `generate_text` tool. All of these convert to one interface:

```python
@dataclass
class ToolCall:
    id: str
    name: str
    arguments: dict

@dataclass
class Usage:
    input_tokens: int
    output_tokens: int

@dataclass
class LLMResponse:
    text: str | None
    tool_calls: list[ToolCall]
    usage: Usage
    stop: Literal["end", "tool_use", "max_tokens", "error"]

class LLMClient(Protocol):
    async def complete(
        self, *, system: str, messages: list[dict],
        tools: list[dict] | None = None,
        max_tokens: int = 1024,
        json_mode: bool = False,
    ) -> LLMResponse: ...

def get_client() -> LLMClient: ...   # cached singleton, selected by env/config
```

- **Selection**: `DARWN_LLM_PROVIDER` = `anthropic` (default) | `openai` | `mock`;
  `DARWN_MODEL` overrides the per-provider default (`claude-opus-4-8` / `gpt-4o-mini`).
  `darwn.yaml`'s `llm:` block provides defaults; env vars win.
- **Canonical message format** maintained by `agentic_loop`: a list of
  `{"role": "user"|"assistant", "content": str|None, "tool_calls": [...],
  "tool_result": {"call_id", "content"}}` dicts. Each backend converts to its wire format:
  OpenAI → system message + `tool_calls` / `role:"tool"`; Anthropic → `system=` param +
  `tool_use` / `tool_result` content blocks, with consecutive tool results grouped into a
  single user message.
- **Neutral tool defs**: `tool_registry` produces `{name, description, input_schema}`.
  The OpenAI backend wraps in `{"type": "function", "function": {...}}`; the Anthropic
  backend passes `input_schema` through unchanged.
- **json_mode** (used by `darwinian.generate_variants` and hippocampus consolidation):
  OpenAI → `response_format={"type": "json_object"}`; Anthropic → append "Respond with
  only a JSON object, no prose" to the system prompt plus a fence-stripping
  `parse_json()` helper in `llm.py`. Simplest that works; if reliability demands, the
  upgrade path is a forced single-tool call — note it in code, don't build it now.
- **Anthropic specifics**: `client.messages.create(model, max_tokens, system=...,
  messages=..., tools=...)`; branch on `stop_reason` (`"end_turn"` / `"tool_use"` /
  `"max_tokens"`); read `usage.input_tokens` / `usage.output_tokens`. Document
  `DARWN_MODEL=claude-haiku-4-5` as the budget knob for high-volume competitions.
- **Pricing**: `llm_providers/pricing.py` maps model → (USD per MTok in, out) for the
  handful of supported models. `accounting.record_usage(usage: Usage, model: str, ...)`
  computes cost from it — the only change accounting needs. Unknown model → cost 0 with
  a logged warning (mock provider reports zero usage anyway).
- **Mock provider** — the keystone for the keyless demo *and* the test suite; full
  behavior spec in [04-demo-business.md](04-demo-business.md). It retires every
  `use_llm=False` branch in the source: the flag disappears entirely, and tests set
  `DARWN_LLM_PROVIDER=mock` instead.

## Runtime topology (unchanged from source)

- FastAPI on :8000 — event store, SSE stream (`/api/events/stream`), control/oversight
  routes, APScheduler running in-process.
- Next.js on :3000 — dashboard consuming SSE + REST.
- SQLite (`events.db` via aiosqlite) — immutable append-only `events` table is the
  agent-communication bus; agents never talk directly.
- `make dev` boots both; `make test` runs pytest with the mock provider.

## Web dashboard

Kept structurally as-is: pages `/` (landing), `/dashboard` (org chart + narrative feed +
status bar), `/memory`, `/output`, `/oversight`. The `/delivered` page is dropped
(grant-delivery specific). Rebrand scope is copy strings and the landing page; the
components (`OrgChart.tsx` with brain-region colors, `NarrativeFeed.tsx`,
`StatusBar.tsx`) and SSE plumbing (`lib/api.ts`) copy with minimal edits.
`web/lib/types.ts` is regenerated to mirror the trimmed `darwn/core/schema.py`.
