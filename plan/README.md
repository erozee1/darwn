# darwn — extraction plan

**Rails for autonomous orgs: the harness is the framework, your Business is the app.**

darwn is a public, forkable harness for building autonomous AI companies. It provides the
machinery a self-running organisation needs — a homeostatic goal loop, brain-metaphor agent
orchestration (CEO/prefrontal cortex, basal ganglia gating, hippocampus memory), Darwinian
agent competitions with evolving champions, a safety/oversight layer, and a live dashboard.
A forker supplies only the *business*: tools, roles, fitness functions, a charter, and a soul.

This `plan/` folder is the complete blueprint for extracting darwn from the
[Cursor-Hands-Off hackathon project](https://github.com/erozee1/cursor-hands-off) — a fully
autonomous grant-writing agency built on this machinery. The extraction strips the
grant-agency domain and turns every hardcoded domain surface into an extension point.

## What darwn is not

- **Not a grant agency.** All grant/outreach/billing logic stays behind in Cursor-Hands-Off.
- **Not a general agent framework.** It is not LangChain/CrewAI — it is opinionated
  machinery for one shape of thing: an autonomous company with vitals, goals, employees,
  competitions, and a board.
- **Not multi-tenant SaaS.** One repo = one company. You fork it, you own it.

## Decisions log

Decided with the project owner before this plan was written:

1. **Name/location**: `darwn`, at `/Users/ethanrozee/Documents/Projects/darwn`, fresh git
   history (verified: `.env` and `*.db` were never tracked in the source repo).
2. **Ships a runnable mock demo business** (`examples/newsdesk`) so a keyless
   `make dev` shows a full fake company, competitions included, on the dashboard.
3. **Provider-agnostic LLM layer**: Anthropic (default), OpenAI, and a deterministic
   `mock` provider selected by env var. The mock provider replaces every `use_llm=False`
   branch in the source.
4. **One installable package** (`pyproject.toml`, single venv) replacing the source's
   three-venv `sys.path.insert` layout.
5. **Plain-Python extension points** — strings and numbers go in `darwn.yaml`; behavior
   goes on the `Business` object. No plugin entry-points, no decorator registries, no
   dynamic discovery beyond one env var (`DARWN_BUSINESS=module:factory`).

## Plan index

| File | Contents |
|---|---|
| [01-target-architecture.md](01-target-architecture.md) | Target repo layout, module/import rules, LLM provider layer spec, runtime topology |
| [02-extraction-map.md](02-extraction-map.md) | Every source file → COPY / REFACTOR / DROP / REWRITE, with table-by-table store and schema breakdowns |
| [03-genericisation.md](03-genericisation.md) | The six domain-coupled surfaces → extension points (RoleConfig, darwn.yaml, risk gating, prompt assembly, deferred judging) |
| [04-demo-business.md](04-demo-business.md) | `examples/newsdesk` spec — the shipped demo company and the mock LLM provider behavior |
| [05-fork-guide.md](05-fork-guide.md) | Forker developer experience (draft of the eventual public `docs/forking.md`) |
| [06-roadmap.md](06-roadmap.md) | Five execution phases, each mergeable, each with a verification gate |

Reading order = numeric order. 06 is the executable checklist; it references 02 and 03.

## Execution protocol (multi-session)

The extraction will span several working sessions. Conventions:

- Work phase by phase per `06-roadmap.md`. **Do not start a phase until the previous
  phase's verification gate passes.**
- Check items off in `06-roadmap.md` (`- [x]`) as they land, in the same commit as the work.
- When reality forces a deviation from this plan, make the change *and* record one line in
  the `## Log` section below (date, what changed, why). The plan files are living documents.
- Each phase ends in a mergeable, green state on `main`.

## Source of truth

- Source repo: `/Users/ethanrozee/Documents/Projects/Cursor-Hands-Off`
  (github.com/erozee1/cursor-hands-off). Its `README.md` is the best architecture
  narrative; `DARWN-UI.md` is the dashboard design spec (mine for copy, do not ship).
- **Never read `.env`** in the source repo — it contains live API keys.
- **Never copy**: `events.db*`, `artifacts/`, `api/artifacts/`, `tools/` (runtime
  CEO-generated output), `.venv/`, `node_modules/`, `.pytest_cache/`, `.benchmarks/`.

## Log

- 2026-07-04 — Plan seeded (Phase 0).
