# Xbox-Agentic-Testing

A multi-agent console testing framework. You describe a test in plain English;
a team of agents checks the rig, plans the test, drives the console, watches the
screen, judges the result, and — when something fails — works out why.

Built on **LangGraph** and **LangChain**. Nothing is hardcoded: agents, tools,
prompts, the workflow graph, the LLM provider and every threshold live in YAML.

```bash
python console.py run "Press A on the dashboard and confirm the screen changes"
```

| Document | For |
|---|---|
| [docs/ONBOARDING.md](docs/ONBOARDING.md) | **New to the project? Start here** - setup, how a run works, where to change what |
| [docs/ADDING_SCENARIOS.md](docs/ADDING_SCENARIOS.md) | Adding a test of a console screen/menu (YAML only) |
| [docs/ADDING_GAMEPLAY.md](docs/ADDING_GAMEPLAY.md) | Adding a new game to play, or changing how a game is played |
| [docs/FLOW.md](docs/FLOW.md) | How a run travels through files and functions - order, routing, artifacts |
| [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) | Screen-recording walkthrough script: which file and function to show, and what to say |
| [docs/OPERATIONS.md](docs/OPERATIONS.md) | Running tests on the rig, reading results, troubleshooting |
| [SECURITY.md](SECURITY.md) | Secrets, data sent to the LLM, prompt injection, hardware safety |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [dev/README.md](dev/README.md) | Hand-run probes and calibration scripts |

---

## The problem this exists to solve

From `docs/07-lessons-learned.md`: the earlier scripts once reported **six
consecutive successful runs while the console did absolutely nothing.**

That happens because GIMX accepts every event whether or not the session was
authenticated (a human has to hold the Guide button for 2 seconds). Events are
accepted, they report `ok`, and they reach nothing.

So the central rule of this framework is:

> **"The command was accepted" is never evidence that anything happened.**
> Only observed pixels count.

This is not a guideline in a prompt — a model can ignore those. It is enforced
in `core/schemas.py`: a `PASS` with no observational evidence attached is
automatically downgraded to `INCONCLUSIVE` by a pydantic validator. There is no
path through the code that produces a green result on command acknowledgements
alone.

`_smoke_test.py` test 7 asserts exactly this. If it ever fails, the framework is
unsafe to trust and nothing else matters until it is fixed.

---

## The agents

| Agent | Job | LLM? |
|---|---|---|
| **health** | Is the rig usable at all? GIMX, capture card, adapters | No |
| **scenario_validator** | Turn English or YAML into a testable scenario | Yes |
| **planner** | Scenario → ordered steps, each with an expected observation | Yes |
| **executor** | Drive the console, capture before/after frames | No |
| **verifier** | Judge the evidence. Adversarial by design | Yes |
| **rca** | Why did it fail? Rig fault or product defect? | Yes |
| **reporter** | JSON / Markdown / JUnit with screenshot evidence | No |
| **supervisor** | Dynamic routing (optional, off by default) | Yes |
| **recovery** | Bounded remediation (optional, off by default) | No |

Four agents are deliberately **deterministic**. "Is the capture device present?"
has a factual answer; running a model over it would add latency, cost and a
chance of hallucination to the component whose whole job is trustworthiness.
It also means `python console.py health` works with no API key at all.

### Two separations that matter

**The executor cannot judge.** Its schema has no verdict field. An agent that
grades its own work eventually decides it did well.

**The verifier cannot press buttons.** The tool registry grants it `tag:vision`
and `tag:analysis` only. If it could send input, it could nudge the console and
then declare success. Enforced by construction, not instruction — and asserted
in smoke test 3.

---

## The workflow

```
health ──healthy──> scenario_validator ──> planner ──> executor
  │                                           ↑            │
  └──blocked──> reporter                      │       (evidence)
                   ↑                          │            ↓
                   │                       replan       verifier
                   └───────── passed ─────────┴──failed──> rca
```

Declared entirely in `config/graph.yaml`. There is no hand-written graph in the
codebase — re-wiring the workflow is a YAML edit. Disabled agents are skipped
and their edges healed automatically.

---

## How Execution Actually Works

This is not just a simple `mapper -> planner -> executor` program.

- `console.py` is the CLI only.
- `graph/runner.py` is the runtime entrypoint. `TestRunner` loads config, builds the hardware bridge, tool registry, prompt library, agents, and compiled workflow, then invokes the run.
- `graph/builder.py` is the workflow constructor. It reads `config/graph.yaml` and `config/agents.yaml`, imports the agent classes by dotted path, and compiles the LangGraph state machine.
- `graph/routing.py` is the branching logic. It decides what comes next after `health`, `planner`, `executor`, `verifier`, and `rca`.
- `core/state.py` is the shared blackboard. Each node gets the same state dict and returns only a partial update; LangGraph merges those updates.

The modules that actually do the work are:

- `agents/health_agent.py` checks whether the rig is usable
- `agents/scenario_agent.py` turns text or YAML into a validated scenario
- `agents/planner_agent.py` creates the step plan
- `agents/executor_agent.py` performs the real hardware actions
- `agents/verifier_agent.py` judges evidence and may request replanning
- `agents/rca_agent.py` explains failures
- `agents/reporter_agent.py` writes the final report

So yes, the project does orchestration, but the orchestration is graph-based
and config-driven. The "orchestrator" is really the combination of
`graph/runner.py`, `graph/builder.py`, `graph/routing.py`, and
`config/graph.yaml`, rather than one single module.

## Verdicts

| Verdict | Exit | Meaning |
|---|---|---|
| `pass` | 0 | Observed evidence supported every criterion |
| `fail` | 1 | We tested the console and it misbehaved |
| `blocked` | 2 | **The rig was broken — we never tested the console** |
| `inconclusive` | 3 | The evidence did not settle it |
| `error` | 4 | The framework itself broke |

`BLOCKED` is first-class and has its own exit code. A dead capture card is not
a product defect, and a CI job that cannot tell the two apart will end up
ignoring both. In JUnit output, blocked runs are `<skipped>`, never `<failure>`.

---

## Setup

Python 3.11, from `Xbox-Agentic-Testing/`:

```powershell
pip install -r requirements.lock     # exact, tested versions
pip install -e . --no-deps           # installs the `xbox-agentic` command
pip install -e ".[dev]"              # optional: lint, type-check, coverage tools
```

`requirements.txt` keeps minimum versions for reference; use the lock file
for a reproducible rig. Other LLM providers are extras (`.[openai]`,
`.[google]`).

Copy `.env.example` to `.env` and set the key for your provider:

```
ANTHROPIC_API_KEY=sk-ant-...
```

Verify the wiring - no hardware or API key needed:

```powershell
python -m pytest
xbox-agentic info                    # same as: python console.py info
```

---

## Usage

```bash
python console.py health          # is the rig usable? (no API key needed)
python console.py info            # adapters, provider, agents
python console.py tools           # every tool, and which touch hardware

python console.py run "Open the guide and confirm the overlay appears"
python console.py run --file scenarios/dashboard-navigation.yaml
python console.py run --file scenarios/entry-point-game-activity.yaml
python console.py run "..." --dry-run      # plan without touching hardware
python console.py interactive              # REPL
```

### Before a real run

1. Start a GIMX session in its own terminal and **hold Guide for 2 seconds**:
   ```bash
   python ../Xbox-Automation-Python/gimx-session/gimx_session.py start
   ```
2. **Close RECentral 4.** Only one application can hold a capture device.
3. Wake the console.

`python console.py health` checks all three and tells you which is wrong.

---

## Failure learning

Every failure is recorded as a lesson in `artifacts/lessons/<scenario-id>.json`
and given to the planner on every later run of that scenario. Lessons from
scenarios tagged `guide`, `dashboard`, `store`, `search` or `settings` are also
shared with other scenarios carrying the same tag. During execution, some
lessons are enforced against the live screen (for example, Guide is not
pressed when the Guide is already open).

A lesson closes when the scenario passes, after it is applied in 3 runs
without recurring (`learning.expire_after_quiet_runs`), or by hand:

```powershell
python console.py lessons                       # open lessons, all scenarios
python console.py lessons list <scenario> --all # include resolved/expired
python console.py lessons resolve <scenario> L002 --reason "fixed in code"
```

Keep a scenario's `id:` stable - lessons are stored under it.

`python console.py trends` writes `artifacts/trends.html`: per-scenario verdict
history, criteria-met and duration trends, and which lessons each run used.
Dry runs are excluded.

---

## Offline tests

No Xbox, GIMX, capture card or LLM key is needed:

```powershell
python -m pytest            # whole suite (~15 s)
python tests\offline\test_lesson_store.py   # one script directly
```

`tests/offline/` holds standalone regression scripts (learning, runtime
lessons, guided navigation, reporting fixes, Dungeons combat). Each is run in
its own process by `tests/test_offline_suite.py`. CI runs the same suite on
every push (`.github/workflows/offline-tests.yml`). Scripts in `dev/` that
drive real hardware are not part of it.

---

## Artifacts

Every run writes to `artifacts/runs/<run-id>/`:

```
frames/    step-000_before-press-a.png, step-000_after-press-a.png, ...
logs/      run.log (timestamped copy of everything shown on screen, plus
           framework warnings), state-digest.json
reports/   execution-report.html, scenario-report.json, plan/execution/
           verification/rca JSON, lessons-applied / runtime-lessons JSON
```

All runs also append to `artifacts/agentic.log` (`logging.log_file`).
Set the detail with `--log-level DEBUG|INFO|WARNING|ERROR` or `LOG_LEVEL`.

Frames are saved **before** the verifier sees them, so you can check the
machine's reasoning against the same pictures it used. A verdict you cannot
audit is a verdict asking to be believed on faith.

---

## Configuration

| File | Controls |
|---|---|
| `config/settings.yaml` | LLM provider, paths, thresholds, runtime limits |
| `config/agents.yaml` | The agent roster: impl, prompt, tools, enabled |
| `config/graph.yaml` | Workflow topology, edges, routing |
| `config/prompts/*.j2` | Agent behaviour |
| `../Xbox-Automation-Python/config/controls.yaml` | Buttons, timings, devices |
| `config/minecraft_controls.yaml` | Minecraft's real in-game button mapping (hardware-read, see gameplay section) |

Values support `${ENV_VAR:default}`, expanded at load time.

### Common changes

```bash
AGENTIC_LLM_PROVIDER=openai python console.py run "..."   # switch provider
DRY_RUN=true python console.py run "..."                  # rehearse a plan
ROUTE_MODE=supervised python console.py run "..."         # dynamic routing
```

Enable the recovery agent: set `enabled: true` under `recovery` in
`agents.yaml`. Nothing else needs editing — the graph heals its own edges.

---

## Autonomous vision-guided gameplay (Max, Minecraft, Minecraft Dungeons)

Separate from the scenario-testing workflow above, this framework also plays
games closed-loop: look at the live frame, decide controller moves with a
vision LLM, dispatch them, look again. This is exploratory/prototype work,
not the hardened test pipeline — it never reports `pass`/`fail`, only
per-cycle evidence (frame paths + measured pixel delta) for a human to judge.

```bash
python console.py play --game minecraft
python console.py play --game max --from-dashboard --route sea-of-sand
python console.py interactive          # then: "engage the nearest hostile mob"

# Minecraft Dungeons - start a mission first; this plays, it does not launch
python console.py dungeons --cycles 60                 # observer + agents, fast mode
python console.py dungeons --single --slow             # one vision decision per cycle
python console.py dungeons --udp-ports 51914,51915     # mirror input to 2 controllers
python console.py run --file scenarios/dungeons-mission-inplay.yaml   # via planner/verifier
```

**Minecraft Dungeons** (`tools/dungeons_gameplay.py`, registered as the
`vision_guided_dungeons_gameplay` tool) — profile in
`tools/game_profiles/dungeons_profile.py`, button map in
`config/dungeons_controls.yaml`. By default each frame goes to an observer
that hands the situation to a health, combat, interaction or navigator agent
(`tools/game_profiles/dungeons_agents.py`); `--single` uses one vision
decision per cycle instead. Fast mode (default) sends smaller frames,
pipelines grabs and overlaps acting with thinking; `--slow` turns that off.
Each multi-agent run writes `reports/dungeons-scenarios.html` (rescue, fight,
loot, navigation, objective) next to `dungeons-cycles.json`. Exit code `2`
means capture or the vision model was unavailable. `run_benchmark` accepts
the `dungeons` and `dungeons_single` profiles. Scenario YAMLs tagged
`dungeons` get the Dungeons loop from the planner's in-gameplay fallback.

### What's implemented and working

**Shared engine** (`tools/gameplay_engine.py`) — the game-agnostic
observe→decide→act→re-observe loop, extracted once Max's and Minecraft's
loops reached ~80% duplication. A game plugs in by building a `GameProfile`
(move vocabulary, frame schema, system prompt, fallback moves, stuck-counter
rule, terminal/success detection). Nothing generic lives in a profile; nothing
game-specific lives in the engine.

**Simultaneous multi-control dispatch** (`tools/combo_dispatch.py`) — the
real fix for "playing like a human, not a robot pressing one button at a
time." Each `gimx.exe` launch costs ~250ms; dispatching move, then look, then
attack as three separate calls means the first hold has already lapsed
before the last one lands. `dispatch_combo()` resolves several
sticks/buttons/triggers into ONE combined `gimx.exe` call (holds them
together, releases them together) — game-agnostic, reused by both profiles.
Minecraft's `execute_minecraft_moves()` uses it for move+look+attack+jump+
sprint combinations (e.g. sprint+jump+look in one call); Max's Magic Marker
macro used the same underlying `_send_events` primitive independently before
this was generalized. Hardware-verified: a combined jump+look dispatch
produced a real, measured camera pan + jump in one subprocess call.

**Minecraft profile** (`tools/game_profiles/minecraft_profile.py`,
`tools/minecraft_gameplay.py`) — move vocabulary (move, look, mine, attack,
jump, sprint, interact, press_button, navigate_recipe, craft_all, wait)
dispatched against **hardware-verified real button bindings** read directly
from the game's own Settings → Controller → Button Mapping screen (see
`config/minecraft_controls.yaml`), not guessed. Default goal: find a tree,
mine logs, craft planks.

**Survival HUD reading** (`tools/health_tools.py`) — hearts/hunger read via
color-mask + contour counting (NOT OCR — icon rows are not text and OCR
engines read them unreliably). Hardware-verified 10/10 on both rows,
including at night. Feeds a hard **critical-health retreat override** (≤4
hearts forces a retreat move regardless of what the model decides) wired
into both `combat_tools.py` and `exploration_tools.py`, added after the
player died twice in early testing (once mid-combat, once while exploring)
with zero health awareness in the loop.

**Coordinate + location memory** (`tools/coordinate_tools.py`,
`tools/location_memory.py`) — OCR reads the `Position: X, Y, Z` HUD (direct
`pytesseract` call, not the multi-variant `vision_tools.py` pipeline, which
measured worse on this clean HUD text). Guarded against OCR sign/digit
misreads via a persistent last-known-good anchor + implausible-jump
threshold. Sightings persist across runs to `artifacts/world_memory.json`,
keyed by coordinate rather than screenshot (day/night lighting makes visual
matching unreliable).

**Exploration** (`tools/exploration_tools.py`) — bounded outward exploration
using coordinate-delta stuck detection (pixel-delta is too noisy over open
terrain). Hardware-verified including a real critical-health-stop trigger.

**Combat prototype** (`tools/combat_tools.py`) — approach/attack/retreat
against ONE mob, with target-lock (`same_target_as_before`) so the loop
doesn't re-classify the threat every cycle, plus the critical-health
override above. Explicitly a prototype: no health-bar reading for mobs
(Bedrock has none), no multi-mob or ranged combat.

**Entity awareness** (`NearbyEntity` on `MinecraftFrameDecision`) — a
generic mob/structure/resource list (category, kind, direction, distance,
is_threat), hardware-verified against a real frame with two pigs correctly
read as non-threats.

**Max profile** (`tools/game_profiles/max_profile.py`) — platforming macros
(running_jump, edge_jump_grab, climb_or_pull_up, swing_and_jump) and the
Magic Marker (aim → anchor → stroke → commit), including an ink-gauge reader
so a stroke runs until the ink actually empties rather than for a fixed
timer. The marker macro was the original proof that RT+A+stick must be sent
as one atomic combo or the hold drops mid-gesture.

### How it actually works, end to end

1. Grab a frame, downscale to 1280px wide, JPEG-encode.
2. Send it + recent-cycle history to a vision LLM (Claude by default —
   `supports_vision: true` in `settings.yaml`), which returns a structured
   `FrameDecision`: scene classification, reasoning (deliberately kept to
   ONE sentence to cut output-token latency), and 1-3 moves.
3. Dispatch the moves — simultaneously via `combo_dispatch` when they're all
   move/look/attack-family actions, sequentially otherwise (menu navigation,
   crafting — actions that make no sense combined).
4. Re-grab a frame, measure the pixel delta, log it as evidence.
5. Repeat until a success state is seen, a stuck-streak limit trips, health
   goes critical, or `max_cycles` is reached.

The loop **never returns `success`** — same honesty rule as the scenario
tester. It hands back per-cycle frame paths and deltas; a human or a
separate verifier decides what that evidence proves.

### Known gaps / not yet done

- The combat prototype's `attack` action has been dispatched successfully
  but a confirmed real melee **hit** (mob health/knockback reacting) is
  still not directly observed — Bedrock draws no mob health bar, so "did it
  land" can currently only be inferred from the mob disappearing.
- No multi-mob combat, ranged combat, or armor tracking.
- `max_profile.py`'s Magic Marker gesture still uses its own raw
  `_send_events` calls rather than `combo_dispatch` — it does continuous
  cursor-position aiming, not named-direction combos, so folding it into the
  shared engine needs a different abstraction, not attempted yet.
- Adding a third game means writing a new move vocabulary + a small
  `_thatgame_move_to_component()` mapping function (see
  `_minecraft_move_to_component` as the template) — no game has been added
  this way yet, only Minecraft and Max exist.
- Latency reduction so far is dispatch-side only (combined GIMX calls,
  shorter required reasoning). The LLM round-trip itself (network + model
  inference) is not yet cached, streamed, or run against a faster/smaller
  model variant.

---

## Relationship to Xbox-Automation-Python

This project contains **no hardware code**. It imports the existing modules at
runtime, by path, from the location in `settings.yaml`:

| Module | Provides |
|---|---|
| `gimx-session/gimx_session.py` | Session lifecycle, serial port, auth |
| `test-controller/test_controller.py` | `ConsolePad`, config-driven input |
| `capture/capture.py` | Capture card, frame stats, blank detection |

Those modules encode hardware measurements that took real time to establish —
the card's ~1s HDMI lock, which GIMX control names are actually accepted, that
a flat frame means no signal rather than a dark scene. Copying them here would
fork that knowledge and guarantee drift. Adapters fail soft: a missing module
becomes a `BLOCKED` verdict with a readable explanation, not a stack trace.

---

## Multi-console

Nothing here is Xbox-specific. Console profiles live in `controls.yaml`
(`xbox_one`, `ps4`, `ps3`, `xbox_360`), and agents discover the control surface
at runtime rather than being told about buttons. Set `console:` in a scenario
and reflash the adapter to test a different platform.

> Only `xbox_one` is hardware-verified. The other profiles come from GIMX's
> documented types and are unproven here.

---

## Honest limitations

- **OCR on game UIs is unreliable.** Stylised fonts over animated, transparent
  backgrounds. A missed string is weak evidence of absence, and the tools say
  so in their own results.
- **A frame delta proves *something* changed, not that the *right* thing did.**
  Vision judgement is stronger but costs an API call per check.
- **`game_launch_wait: 30.0` in controls.yaml is a placeholder, not a
  measurement.** Real launch times vary enormously by title and install state.
- **HDCP-protected content captures black.** Streaming apps cannot be verified
  at all; the scenario validator rejects such tests rather than failing them.
- **Authentication cannot be automated.** Holding Guide for 2 seconds needs a
  thumb. The recovery agent stops GIMX but never silently restarts it — an
  unauthenticated session passes every probe and delivers nothing, which is
  strictly worse than no session at all.
- **Each button press spawns a `gimx.exe` process (~250ms).** Fine for menus,
  too slow for frame-accurate input.

---

## Extending

**Add a tool** — write `provide() -> list[ToolSpec]` in a module under `tools/`,
add its package path (e.g. `"tools.my_tools"`) to the default module list in
`tools/registry.py::build_default_registry`, then grant it to an agent by name
or tag in `agents.yaml`.

**Imports** — `core/`, `tools/`, `agents/`, `graph/` and `gameplay/` are
packages rooted at this folder. Always import package-qualified
(`from core.config import Config`, `from tools.registry import ToolContext`).
Entry points (`console.py`, `scripts/*.py`) put only this folder on `sys.path`;
dotted paths in `agents.yaml`/`graph.yaml` use the same form
(`agents.health_agent.HealthAgent`, `graph.routing.route_after_health`).

**Add an agent** — subclass `BaseAgent`, implement `run(state) -> dict`, add an
entry to `agents.yaml` and a node to `graph.yaml`.

**Replace an agent** — point its `impl` at your class. A stricter verifier or a
console-specific planner needs no changes to the framework.

**Add a scenario** — drop a YAML file in `scenarios/`, or just type a sentence.

---

## Troubleshooting: black / blank capture

Run the diagnostic. It probes every video device and saves a frame from each,
so you can look rather than guess:

```powershell
xbox-agentic health                 # reports device, resolution, std/tones
python dev\probes\peek_small.py     # save one frame to scratch/ and look at it
```

Reading the numbers (measured on this rig):

| std | tones | size | Meaning |
|---|---|---|---|
| ~35-49 | 255 | 1920x1080 | Real console content |
| 0.00 | 1-2 | any | True no-signal: console asleep, wrong HDMI port, or HDCP |
| 1-4 | 10-30 | 1280x720 | **A webcam in a dim room** — the wrong device |

That last row is the trap, and it has already bitten this project. A laptop
webcam is a *plausible* capture device: it opens, it returns frames, and in a
dim room those frames are dark — so every naive check agrees the console must
be off. OpenCV indices are positional and shift when USB devices change, so the
card moved from index 1 to index 0 and the framework quietly read the webcam.

**The fix, already applied:** `capture.py` now resolves the device by NAME via
ffmpeg (`auto_detect_device: true` in controls.yaml) and only falls back to
`opencv_index` if the name cannot be matched. The health agent additionally
treats a frame whose resolution does not match the configured size as
**blocking** — the wrong camera produces confident nonsense, which is worse
than an obvious failure. Smoke test 10 guards the mechanism.

---

## OCR

Text criteria (`text_present`, `no_error_dialog`) need OCR. Check what is
usable on this machine:

```powershell
python dev\probes\check_ocr.py     # which configured engines load and run
```

Two engines are tried in the order set by `verification.ocr.engines`:

| Engine | Install | Notes |
|---|---|---|
| `pytesseract` | `winget install UB-Mannheim.TesseractOCR` + `pip install pytesseract pillow` | Fast. Needs the separate **binary** — the pip package alone silently fails. |
| `paddleocr` | `pip install paddleocr paddlepaddle` | No binary, better on stylised fonts, ~200MB model on first use. |

An engine that imports but reads **nothing** counts as a failure and the next
is tried — otherwise "no text found" would be reported as a successful read of
an empty screen.

The executor OCRs the after-frame of **every** verified step, not only when a
plan asks for it. The verifier often needs to answer "was an error dialog
showing?" about a step nobody thought to OCR at planning time, and the frame is
already on disk.

Verified on this rig: tesseract reads the Xbox game-details page cleanly
(title, publisher, achievements, ESRB rating).

---

## Development

```powershell
python -m pytest                        # offline suite: no hardware, no API key
ruff check . ; mypy                     # lint + type check (also run in CI)
pre-commit install                      # run the same gates on every commit
xbox-agentic health                     # probe GIMX + capture on the real rig
python dev\probes\peek_small.py         # save one small frame to scratch/
```

Hardware probes and calibration scripts are in `dev/` (see `dev/README.md`).
Older diagnostics (`diagnose_capture.py`, `inspect_run.py`, `smoke_test.py`)
exist only in a local, git-ignored `../temp_code_test/agentic/` folder on the
original rig; they are not part of this repository.

The historical regression list below is now covered by `tests/`:

1. **A wrong argument name aborted the run.** The planner wrote
   `wait_for_stable_screen(stability_duration=...)`; the real parameter is
   `settle`. A 6-step plan died at step 2 over a synonym. Tools are now
   argument-tolerant (aliases repaired, unknowns reported, missing-required
   still fails), tool signatures are exposed to the planner, and only
   hardware-level errors abort a run.

2. **Report screenshots were invisible.** Links were relative to the run
   directory, but `report.md` lives in `reports/`, so `frames/x.png` resolved
   to `reports/frames/x.png`. Every image was broken.

3. **PaddleOCR silently produced nothing.** It rejected `show_log`, a keyword
   removed upstream. Several constructor spellings are now tried in turn.

The routers in `graph/routing.py` are pure functions of the state, so the entire
control flow is testable with plain dictionaries — worth having, given how
expensive reproducing a hardware state is.

### One run at a time

The capture card can only be held by one process. Two overlapping runs will
both report missing frames, and the RCA agent will (correctly) call it a rig
fault. Let a run finish before starting the next.
