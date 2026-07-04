# 06 — Roadmap

Five phases. Each ends in a **mergeable, green state** with an explicit verification
gate — do not start a phase until the previous gate passes. Check items off here as
they land; log deviations in [README.md](README.md#log).

Sequencing rationale: the LLM layer (Phase 2) comes before genericisation (Phase 3)
because the mock provider is what makes Phase 3's tests clean; the demo business
(Phase 4) comes last because it is the integration test of everything before it.

---

## Phase 0 — Seed ✅

- [x] `git init` fresh repo at `/Users/ethanrozee/Documents/Projects/darwn`
- [x] Write `plan/` (this folder) + `.gitignore`
- [x] Commit

**Gate**: plan committed on `main`.

---

## Phase 1 — Skeleton + verbatim copy

Reference: [02-extraction-map.md](02-extraction-map.md) COPY column + store/schema triage.

- [ ] `pyproject.toml` (package `darwn`, deps per [01](01-target-architecture.md)) + package skeleton
- [ ] Copy all COPY-verdict files into `darwn/*`, fixing imports to absolute `darwn.*` and deleting every `sys.path.insert`
- [ ] Copy `store.py` with dropped tables/accessors removed (02 triage)
- [ ] Copy `schema.py` with dropped models removed
- [ ] Copy REFACTOR-verdict files **as-is** (imports fixed only) so the app boots; their behavioral changes land in Phases 2–3. Temporary exception to the domain-word rule — grant strings may survive until Phase 3
- [ ] Port `Makefile` to single venv (`install` / `dev` / `api` / `web` / `test`)
- [ ] Copy `web/` minus `/delivered`; leave copy strings for Phase 4
- [ ] Copy generic tests (`test_store`, `test_runtime_control`, `test_accounting_and_pause`, `test_unit` triaged)

**Gate:**
```
pip install -e . && pytest tests/test_store.py tests/test_runtime_control.py tests/test_accounting_and_pause.py   # green
uvicorn darwn.api.main:app        # boots; /api/state responds; SSE heartbeat flows
cd web && npm install && npm run build   # builds
```

---

## Phase 2 — LLM provider layer

Reference: [01](01-target-architecture.md) LLM spec; mock behavior in [04](04-demo-business.md).

- [ ] `darwn/core/llm.py` (types + protocol + `get_client()`)
- [ ] `llm_providers/openai.py` (preserves current behavior), `anthropic.py`, `mock.py`, `pricing.py`
- [ ] Convert call sites: `agentic_loop.py`, `darwinian.generate_variants`, `hippocampus.py`, `cerebellum.py` (verify it calls out), `local_adapter.py`
- [ ] Retire `use_llm` flags everywhere; tests set `DARWN_LLM_PROVIDER=mock`
- [ ] `accounting.record_usage` takes neutral `Usage` + model, costs via pricing map
- [ ] NEW: per-backend message/tool-def conversion unit tests; mock-provider behavior tests

**Gate:**
- Conversion unit tests green for both real backends.
- Full agentic loop under `DARWN_LLM_PROVIDER=mock` executes scripted tool calls; cost ledger records $0.00.
- Manual smoke: a one-step loop against a real Anthropic key and a real OpenAI key each returns a tool call and records nonzero cost.

---

## Phase 3 — Genericise

Reference: [03-genericisation.md](03-genericisation.md), all sections.

- [ ] `darwn/core/config.py` — darwn.yaml loader + `RoleConfig`/`GoalTemplate`/`VitalSetpoint` + validation (03 §2)
- [ ] Extended `Business` ABC (03 §7); minimal inline fixture business for tests
- [ ] `darwinian.py` → RoleConfig lookups + generic default fitness; `brain/fitness.py` helpers (03 §1)
- [ ] `homeostasis.py` from yaml; delete `default_charter.py` (03 §2)
- [ ] `vitals.py` from `Business.metrics()` (03 §3)
- [ ] `basal_ganglia.py` risk-driven gating (03 §4)
- [ ] `prefrontal.py` 3-part prompt assembly + `pause_after`; drop `hire_outreach_competition`; `templates/SOUL.md` (03 §5)
- [ ] `deferred_judge.py` from the two outreach files; `Tool.track_competition`; employee wrapper generalized; scheduler tick renamed (03 §6)
- [ ] `DARWN_BUSINESS` resolution in `main.py`; `business.on_tick()` scheduler hook
- [ ] Rewrite tests: `test_darwinian`, `test_homeostasis`, `test_goal_loop`, `test_competition_integration`, `test_outreach_judge` → `test_deferred_judge` — all against the fixture business/config

**Gate:**
```
pytest                                    # entire suite green under mock provider
grep -riE 'grant|apollo|lead|sme|outreach|invoice|deck|companies.house|paypal|lovable' darwn/
                                          # zero hits
```

---

## Phase 4 — Demo business + dashboard rebrand

Reference: [04-demo-business.md](04-demo-business.md).

- [ ] `examples/newsdesk/` complete: `business.py` (tools, 3 RoleConfigs, 3 fitness fns, `on_tick`, `deferred_outcomes`), `darwn.yaml`, `SOUL.md`, `data/` fixtures
- [ ] Default `DARWN_BUSINESS` → newsdesk when unset
- [ ] Web rebrand: landing page copy, dashboard/feed/output string sweep, `narrative.ts`/`condense.ts` genericised, `types.ts` regenerated from trimmed schema
- [ ] Demo pacing verified (`pause_after`, tool sleeps)
- [ ] `tests/test_newsdesk_e2e.py` assertion script (04)

**Gate:**
- `make dev` with **zero API keys** → dashboard shows founding → goal → sprint →
  5-variant competition → champion → deferred promotion within ~3 minutes.
- `test_newsdesk_e2e.py` passes (and joins CI in Phase 5).
- No grant-era copy anywhere in `web/`.

---

## Phase 5 — DX polish + v0.1

- [ ] Root `README.md`: positioning + 3-minute keyless quickstart + screenshots of the newsdesk demo
- [ ] `docs/forking.md` finalized from [05-fork-guide.md](05-fork-guide.md) against the real code
- [ ] `.env.example` (harness vars only)
- [ ] `LICENSE` (MIT)
- [ ] GitHub Actions: pytest + web build + newsdesk e2e under mock provider
- [ ] Create GitHub repo, push, tag `v0.1.0`

**Gate — definition of done for the whole extraction:**
A fresh clone on a clean machine, following **only the README**:
`make install && make dev` with zero API keys → the dashboard shows a company founding
itself, running a Darwinian competition, and promoting a champion. CI green.
