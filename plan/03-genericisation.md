# 03 — Genericisation: domain surfaces → extension points

The harness machinery (competition engine, goal loop, safety, memory, event bus) is
already generic. The grant domain leaks into exactly six surfaces. This file specifies,
per surface: the current hardcoding, the target mechanism, and how to know it worked.

**Mechanism philosophy** (applies to every section): *strings and numbers → `darwn.yaml`;
behavior → plain Python on the Business object.* No entry-points, no decorator
registries, no discovery magic. A forker writes one Python module and one yaml file.

**Global acceptance test** (Phase 3 gate):
```bash
grep -riE 'grant|apollo|lead|sme|outreach|invoice|deck|companies.house|paypal|lovable' darwn/
# → zero hits
```

---

## §1 RoleConfig — pluggable roles + fitness

**Current hardcoding** (`orchestrator/brain/darwinian.py`, 753 lines): five surfaces —
`_ROLE_TOOL_ALLOWLIST`, `_role_key()` substring matching, per-role base-step constants,
`_variant_generation_guidance()` prompt text, `_wrap_persona()` win-goal text, and four
grant-role branches in `score_competitor()`. Everything else in the file (variant
hypothesis LLM call, deterministic mutations, parallel run via `asyncio.gather`,
champion slot-0 re-entry, `[WIN — …]` persona enrichment, `proven_tools` convergence,
`max_steps_bonus`, loser archival to `fired_agents`, `_promote_winner`) is generic and
copies verbatim.

**Target mechanism** — `RoleConfig`, defined in `darwn/core/config.py`, supplied by
`Business.roles()`:

```python
FitnessFn = Callable[[AgentSpec, list[dict], int], CompetitorResult]
# (spec, agent_events, effective_max_steps) -> scored result.
# Pure function, no I/O — same contract as today's score_competitor branches.

@dataclass
class RoleConfig:
    name: str                        # exact role string, e.g. "Trend Scout"
    tools: list[str]                 # allowlist (replaces _ROLE_TOOL_ALLOWLIST)
    base_steps: int = 5              # replaces the per-role step constants
    variant_guidance: str = ""       # injected into the generate_variants prompt
    win_goal: str = ""               # injected into _wrap_persona competition framing
    fitness: FitnessFn | None = None # None → generic default fitness
    judge: Literal["ceo", "deferred"] = "ceo"   # see §6
```

- `darwinian.py` builds `{rc.name: rc}` from `business.roles()` once at startup.
  `_role_key()` substring matching → exact lookup, with a **permissive default**
  (all business tools, 5 steps, generic fitness, judge="ceo") for unknown role names so
  the CEO can still improvise roles it wasn't configured for.
- `score_competitor()` keeps only a **generic default fitness**, extracted and
  de-granted from today's final branch:
  `0.5 * min(artifacts/3, 1) + 0.3 * min(distinct_tools_succeeded/3, 1) + 0.2 * efficiency`
  — computed purely from the event stream (action counts, `payload.artifact_type`
  observations, absence of `payload.error`), so any business that emits artifacts
  through its tools scores sensibly with zero fitness code.
- **`darwn/brain/fitness.py`** (NEW): helper toolkit so a forker's custom fitness fn is
  ~10 lines — `count_actions(events, tool=...)`, `count_artifacts(events,
  artifact_type=...)`, `efficiency(steps, max_steps)`, `weighted(**components)`.
  `examples/newsdesk` demonstrates three custom fitness fns built from these.

**Done when**: `test_darwinian.py` passes against fixture RoleConfigs; no role or tool
name appears as a string literal in `darwinian.py`.

---

## §2 Goal templates + vital ordering → `darwn.yaml`

**Current hardcoding** (`api/homeostasis.py`): `_GOAL_TEMPLATES` (grant prose),
`_VITAL_ORDER` / `_UPSTREAM` (grants_found → leads_outreached → applications_drafted),
and `_stage_satisfied()` / `_upstream_healthy()` calling grant-specific store methods
(`get_grant_profiles`, `get_champion("Grant Recon Agent")`). Also
`api/default_charter.py` (grant charter + setpoints). The machinery — discomfort
scoring, ≤1 goal/tick, dedupe by `vital_name`, priority ordering — copies verbatim.

**Target mechanism** — the `charter:` and `homeostasis:` blocks of `darwn.yaml`:

```yaml
charter:
  mission: "..."
  values: [...]
  north_star_metric: issues_shipped
  north_star_target: 2.0
  guardrails: [...]
  vital_setpoints:
    topics_found:        {target: 3.0, unit: topics, alert_threshold: 0.2, critical_threshold: 0.6}
    issues_drafted:      {target: 1.0, unit: drafts, alert_threshold: 0.3, critical_threshold: 0.6}
    subscribers_emailed: {target: 5.0, unit: sends,  alert_threshold: 0.3, critical_threshold: 0.6}

homeostasis:
  goals:                       # list order = priority order (replaces _VITAL_ORDER)
    - vital: topics_found
      role: Trend Scout        # ties the goal to a RoleConfig
      template: "Find topics — only {value:.0f} saved, target {setpoint:.0f}. Run a Trend Scout competition."
      pause_after: true        # optional demo pacing (see §5)
    - vital: issues_drafted
      upstream: topics_found   # replaces _UPSTREAM
      role: Staff Writer
      template: "..."
    - vital: subscribers_emailed
      upstream: issues_drafted
      role: Outreach Editor
      template: "..."

safety:
  budget_cap_usd: 5.0
  high_risk_daily_cap: 20      # replaces OUTREACH_DAILY_CAP (see §4)

llm:
  provider: anthropic          # anthropic | openai | mock; DARWN_LLM_PROVIDER overrides
  model: claude-opus-4-8       # DARWN_MODEL overrides
```

- `_stage_satisfied` / `_upstream_healthy` lose their grant-specific queries and become
  **uniform**: a stage is satisfied when a closed sprint exists for its vital **or** a
  champion exists for its configured `role`; upstream is healthy when its stage is
  satisfied or its discomfort < alert threshold. (Both store queries already exist and
  are generic.)
- `default_charter.py` is deleted; the charter is seeded from yaml on first boot and
  remains editable at runtime via the existing charter route/page.
- `darwn/core/config.py` validates on load: every `homeostasis.goals[].vital` must have
  a setpoint; every `role` must exist in `business.roles()` (warn, don't crash — the
  permissive default from §1 covers it); `upstream` must reference an earlier entry.

**Done when**: `test_homeostasis.py` passes against a fixture yaml; `homeostasis.py`
contains no domain strings and no template constants.

---

## §3 Vitals from `Business.metrics()`

**Current hardcoding** (`api/vitals.py`): five harness vitals computed from harness
tables (`value_shipped_rate`, `quality_score`, `cost_per_unit`, `budget_runway_days`,
`pipeline_depth`) — these keep, verbatim. Domain vitals (`grants_found`,
`leads_outreached`, `applications_drafted`) run raw SQL against business tables and
event payloads — these go.

**Target mechanism**: for each `Metric` returned by `business.metrics()` whose name
matches a `charter.vital_setpoints` key, emit a `VitalSign` with discomfort computed
against the setpoint (same discomfort formula as today). `metrics()` becomes async and
receives the store handle (businesses usually need to count their own artifacts/events):

```python
async def metrics(self, store) -> list[Metric]: ...
```

Forkers get domain vitals for free — implementing `metrics()` is already mandatory.

**Done when**: `vitals.py` contains no SQL against non-harness tables and no domain
vital names.

---

## §4 Risk-driven basal ganglia

**Current hardcoding** (`orchestrator/brain/basal_ganglia.py`):
`_CAPPED_TOOLS = {"send_email", "send_invoice", "apollo_send_email"}` and
`_MEDIUM_RISK_TOOLS` — hardcoded tool-name sets, while `Tool.risk: RiskLevel` already
exists on the interface and is ignored.

**Target mechanism**: the gate receives a `risk_of(tool_name) -> RiskLevel` lookup
(from the ToolRegistry) and branches on the field that already exists:

- `low` → pass silently (unchanged).
- `medium` → log + pass (unchanged behavior, now field-driven).
- `high` → auto-approve while under `safety.high_risk_daily_cap` (from yaml); above the
  cap, escalate to human approval via the existing approvals mechanism — today's
  capped-tool behavior, generalized.

Meta-tools defined in `prefrontal.py` (`hire_agent`, `report_to_board`, …) get explicit
risk levels where they are defined. Kill-switch and budget checks copy verbatim.

**Done when**: `_CAPPED_TOOLS` / `_MEDIUM_RISK_TOOLS` are gone; gating tests pass with a
fixture tool marked `risk=high`.

---

## §5 Prompt assembly + SOUL.md

**Current hardcoding** (`orchestrator/brain/prefrontal.py`, 883 lines):
`_build_system_prompt` embeds a grant-agency playbook (~lines 386–410), and
`_is_grant_discovery_goal` / `_is_outreach_goal` heuristics string-sniff goal text to
pause the company between pipeline stages. The meta-tool definitions and sprint
discipline (plan_sprint first, hire → judge → close, report_to_board) are generic.

**Target mechanism** — the system prompt becomes three concatenated parts:

1. **Harness frame** (hardcoded in darwn, fully generic): you are the CEO of an
   autonomous company; the meta-tool contract and sprint discipline; safety rules.
2. **Playbook — generated from config**: for each `homeostasis.goals` entry, render
   "`{vital}` distress → `hire_competition(role="{role}", …)`"; append each RoleConfig's
   `win_goal` one-liner; roles with `judge: deferred` render "do NOT call
   judge_competition — this role is auto-promoted by real-world results."
3. **SOUL.md verbatim** — free-form markdown, the company's voice and mission.

**SOUL.md schema is conventions, not parsing.** Recommended sections: `# <name>`,
`## Mission`, `## Voice`, `## Constraints`. It stays prose; all structured data lives in
`darwn.yaml`. `templates/SOUL.md` ships blank-with-guidance; `examples/newsdesk/SOUL.md`
ships filled in. (The source's `orchestrator/openclaw/SOUL.md` is the ancestor — strip
its grant content and openclaw-specific fields.)

The stage-pause heuristics become generic: `homeostasis.goals[n].pause_after: true` in
yaml, matched by the dispatched goal's `vital_name` — no goal-text sniffing.

**Done when**: `prefrontal.py` contains no domain strings; changing SOUL.md visibly
changes CEO board-report voice in the demo.

---

## §6 Deferred judging, generalized

**Current hardcoding**: `outreach_competition.py` + `outreach_judge.py` — competitions
for outreach roles skip CEO judgment and are auto-promoted later by measured email
response rate; `employee.py` hardcodes a wrapper injecting `competition_id` into
`apollo_send_email` calls; `scheduler.py` has `_outreach_judge_tick`;
`prefrontal.py` exposes a separate `hire_outreach_competition` meta-tool.

**Target mechanism** — merge both files into `darwn/brain/deferred_judge.py`:

- A role with `RoleConfig.judge == "deferred"` runs the identical competition but skips
  CEO judgment; the competition row gets `status=pending_deferred` (mechanism exists —
  rename the outreach-specific accessors, see 02 store triage). The separate
  `hire_outreach_competition` meta-tool is dropped; `hire_competition` reads the role's
  config.
- `Tool(track_competition=True)` (new optional bool) replaces the hardcoded wrapper:
  `employee.py` wraps every allowlisted tool so marked to inject `competition_id` into
  its calls — that's the outcome-tracking hook.
- The judge tick asks the business for results via a new optional hook:

  ```python
  async def deferred_outcomes(self, competition_id) -> dict[str, float] | None:
      """agent_id -> score. None = not ready yet, ask again next tick."""
  ```

  Newsdesk implements it with seeded simulated open-rates; the original grant business
  implemented it with real reply rates. Promotion reuses `darwinian._promote_winner`
  unchanged.

**Done when**: `test_deferred_judge.py` passes with a fixture business returning
scripted outcomes; no `apollo`/`outreach` symbol remains in `darwn/`.

---

## §7 The extended Business ABC (the forker contract)

Consolidates the hooks introduced above (`darwn/business/interface.py`):

```python
class Business(ABC):
    @abstractmethod
    def tools(self) -> list[Tool]: ...            # unchanged; Tool.risk now enforced (§4),
                                                  #   Tool.track_competition added (§6)
    @abstractmethod
    async def metrics(self, store) -> list[Metric]: ...   # now async + store (§3)
    @abstractmethod
    def roles(self) -> list[RoleConfig]: ...      # NEW (§1)
    async def on_tick(self) -> None: ...          # optional; replaces grant_refresh_tick
    async def deferred_outcomes(self, competition_id) -> dict[str, float] | None: ...
                                                  # optional (§6); default: None forever
```

`goals()` is **dropped** from the ABC — goal generation is homeostasis's job, driven by
yaml templates (§2); the old `goals()` list was only used by the mock path.
