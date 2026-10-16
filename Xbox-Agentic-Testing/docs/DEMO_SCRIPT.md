# Screen-recording script: Xbox Agentic Testing (core code walkthrough)

A walkthrough of about 20-25 minutes, in 10 scenes. Each scene lists **what is
on screen**, **what to click or open**, and **what to say**. Line numbers are
from commit `61a7b24` and later. If one has moved, press `Ctrl+Shift+O` in
VS Code and type the function name.

**Before recording**
- Open the folder `Xbox-Agentic-Testing` in VS Code. Close every other tab.
- Zoom the editor to about 130% (`Ctrl +`) so the code is readable in the
  video.
- In a browser tab, open the Dungeons report:
  `artifacts/runs/dungeons-20261016-150935/reports/execution-report.html`
- Keep a terminal ready in the project folder with the venv active.
- Optional: run `xbox-agentic run scenarios\entry-point-game-activity.yaml
  --dry-run` once beforehand, so a console-scenario run folder exists to show.

---

## Scene 1 - Introduction (about 1.5 min)

**Screen:** `README.md` (top section), then the Dungeons report in the browser.

> "This is Xbox Agentic Testing: a framework that tests a real Xbox the way a
> human tester would. It looks at the TV through a capture card, presses buttons
> through a hardware controller adapter called GIMX, and uses AI agents to plan,
> act, check and explain the result.
>
> It tests two kinds of things. First, console scenarios: for example, 'open the
> Guide and reach Game Activity'. Second, real gameplay: here it plays Minecraft
> Dungeons by itself. It fights, drinks potions, follows the minimap and opens
> chests.
>
> At the end of every run you get this report, built from evidence."

**Show in the report:**
- the verdict badge
- the scenario table with its "Evidence frames" links (click one, and the
  screenshot opens)
- the Combat speed card
- the Learning card

---

## Scene 2 - The problem it solves (about 1.5 min)

**Screen:** stay on the report, or show a blank slide.

> "Manual console testing is slow and repetitive, and it depends on the person
> doing it. Classic automation scripts are brittle: they press 'Right, Right, A'
> blindly. When a menu moves or a notification pops up, the script carries on
> and reports a PASS it never actually saw.
>
> This framework fixes three things.
> One: **no PASS without evidence.** Every verdict points to a real screenshot,
> or to text read from the screen.
> Two: **it adapts.** It reads the screen after every press, and if the plan
> fails it re-plans from where the console actually is.
> Three: **it learns.** A failure becomes a lesson that the next run must
> respect, both while planning and while executing."

---

## Scene 3 - Entry point: one command (about 1.5 min)

**Open:** `console.py`
- **Line 432, `main`:** "All the commands live here: run, dungeons, health,
  lessons, trends."
- **Line 160, `cmd_run`:** "`run` builds a TestRunner, runs the scenario and
  turns the verdict into an exit code: 0 pass, 1 fail, 2 blocked. That makes
  it usable in CI."
- **Line 350, `cmd_dungeons`:** "`dungeons` starts the gameplay loop directly.
  I'll come back to that."

**Terminal (optional):** `xbox-agentic --help`

---

## Scene 4 - The runner and the agent graph (about 3 min)

**Open:** `graph/runner.py`
- **Line 66, `__init__`:** "It loads the config, the logging, the hardware
  bridge, the LLM factory and the prompts."
- **Line 97, `run`:** read the steps out loud: "It creates a unique run id
  and an artifact folder, registers every tool, builds the workflow, and at
  **line 147** calls `workflow.invoke`. A `finally` block always releases the
  serial port and the capture card."

**Open:** `config/graph.yaml`
- **Line 28, `entry_point: health`**, then scroll through `conditional_edges`.

> "The workflow isn't hard-coded. It is this YAML file: seven agents, and
> the routes between them. Health checks the rig. The scenario validator
> loads the test. The planner writes the steps. The executor presses the
> buttons. The verifier judges. On a failure, RCA explains the root cause.
> The reporter writes the result. Look at the verifier's routes: passed,
> failed, or **replan**, which goes back to the planner."

**Open:** `graph/routing.py`
- **Line 146, `route_after_verification`:** "Here is the decision. A replan
  only happens if the verifier asks for one and we're still under the
  replan limit."
- **Line 170, `route_after_rca`:** "It never retries a hardware fault or a
  real product defect, because retrying those is pointless."

(Optional: show the mermaid diagram in `docs/FLOW.md`, section 3.)

---

## Scene 5 - How every agent works (about 1.5 min)

**Open:** `agents/base.py`
- **Line 191, `__call__`:** "Every agent goes through this wrapper. It prints
  which agent is running, calls `run`, and catches errors, so one crashing
  agent doesn't kill the run."
- **Line 115, `call_tool`:** "Agents never touch the hardware directly. They
  call registered tools by name. That is the safety boundary."
- **Line 162, `invoke_structured`:** "Every LLM answer must fit a Pydantic
  schema. If it doesn't, we retry. We never parse free text."

---

## Scene 6 - Plan, act, verify: the evidence rule (about 4 min)

**Open:** `agents/planner_agent.py`
- **Line 95, `run`:** "First it loads the open lessons for this scenario. If
  a previous run passed and there's no lesson, it replays the saved route
  instant, with no LLM call. Otherwise the LLM writes a plan."
- **Line 322, `_sanitise_plan`:** "Any plan is checked: only allowed tools,
  every stage covered."
- **Line 290, `_check_lessons_respected`:** "If a plan repeats a step that
  failed before, and doesn't cite the lesson, it is rejected and the
  planner has to try again."

**Open:** `agents/executor_agent.py`
- **Line 232, `run`:** "Before each step: a deadline check, a check for an
  unexpected game screen, a block on pressing A if the focus is unproven,
  and a runtime lesson check."
- **Line 484, `_execute_step`:** "A screenshot before, dispatch the tool, then
  observe."
- **Line 701, `_observe`:** "It waits for a **stable** screen, checks the
  screen actually changed, and reads the text. A press that changes nothing
  is recorded as dead input, and three in a row abort the run."

**Open:** `tools/navigation_tools.py`
- **Line 77, `_guided_navigate_to_text`:** "This is how it moves through menus.
  It never assumes 'Right three times'. It reads the screen, presses once,
  reads again, and stops when the target is **focused**, not merely visible."

**Open:** `agents/verifier_agent.py`
- **Line 150, `_oracle_evaluate`:** "Deterministic checks first: was the text
  on screen, was there an error dialog, did the screen change. The vision
  LLM is only asked when these can't decide."
- **Line 426, `_emit`:** "On a PASS it saves the route and resolves the lessons.
  On a FAIL it invalidates the route."

**Open:** `agents/rca_agent.py`
- **Line 106, `_apply_guardrails`:** "RCA may only blame the product with
  evidence. Otherwise it says 'rig' or 'automation'. That stops false bug
  reports."

---

## Scene 7 - Learning from failure (about 2.5 min)

**Open:** `core/lesson_store.py`
- **Line 467, `record_failure`:** "After a failure, the root cause, the failed
  step and the screen text are saved as a lesson."
- **Line 291, `open_lessons`:** "The next run gets them in the planner's prompt.
  Lessons about shared screens such as the Guide or the Store are shared
  across scenarios."
- **Line 472, `resolve_all`:** "A pass closes them. A lesson that doesn't recur
  for 3 runs expires."

**Open:** `core/runtime_lessons.py`
- **Line 137, `decide`:** "Lessons are enforced live as well. For example: if
  the Guide is already open, don't press Guide again, because that would
  close it."

**Terminal:** `xbox-agentic lessons list`

> "Each lesson has an id, a cause, how many times it was seen and its
> status. The report shows which lessons were applied and which were
> enforced."

---

## Scene 8 - Gameplay: playing Minecraft Dungeons (about 4 min)

**Open:** `tools/gameplay_engine.py`
- **Line 317, `GameProfile`:** "One engine plays any game. A game is a
  profile: its schema, its prompt, its controls and its reflexes. Adding a
  game means writing a profile, not a new loop."
- **Line 428, `run_gameplay_loop`:** "Every cycle: grab a frame, ask the vision
  model, apply the profile's safety overrides, press the buttons, grab
  again, and measure the change."

**Open:** `tools/game_profiles/dungeons_agents.py`
- **Line 187, `Supervisor`** and **line 255, `forced_moves`:** "In Dungeons,
  the model is only the observer. The supervisor gives the cycle to the
  health, combat, interaction or navigator agent. The priority order is in
  this function: health first, then an attacker we can't see, then
  interaction, then combat, then navigation."

**Open:** `tools/game_profiles/dungeons_profile.py`
- **Line 867, `_annotate`:** "We don't trust the model for numbers. Health is
  read from the **pixels of the heart gauge**. This also detects story
  captions: the HUD is hidden but the model says it is still in the mission."
- **Line 567, `_map_bearing`:** "The direction to the yellow objective icon is
  read from the minimap pixels."
- **Line 760, `_combat_state`:** "Distant enemies don't stop navigation unless
  they hit us. That's what made the hero follow the objective after a fight."
- **Line 938, `_potion_check`:** "It drinks on low health or a sharp drop, and
  then confirms the drink by watching health go back up."

**Open:** `tools/game_profiles/dungeons_speed.py`
- **Line 157, `sustain`:** "The model takes about 4-5 seconds to decide. Before,
  the hero stood still during that time. Now it keeps attacking, checks
  health from the pixels between bursts, and breaks off to drink or roll."
- **Line 88, `DungeonsCombatDecision`:** "During a fight the model fills 9 fields
  instead of about 30, which brought the average combat decision down from
  5.6 to about 3.4 seconds."

**Browser:** report → **Combat speed** card → **Cycle timeline** (scroll: the
agent, the decision mode, and "kept attacking …s" per cycle).

---

## Scene 9 - Gameplay learning (about 1.5 min)

**Open:** `tools/game_profiles/dungeons_learning.py`
- **Line 136, `detect`:** "After each run it reads the cycle log: a death, a
  chest seen but never opened, an action with no visible result."
- **Line 161, `adjustments`:** "The next run turns these into bounded changes.
  After a death, the hero drinks earlier. After a skipped chest, interaction
  gets priority. Every change is tagged `[learned]` in the report."

**Open:** `core/gameplay_lessons.py`, **line 181, `update`:** "Record, bump,
resolve and expire. It's the same life cycle as the console lessons."

**Browser:** report → **Learning** card.

---

## Scene 10 - Report, quality, and close (about 2 min)

**Open:** `core/professional_report.py`, **line 413, `render_dashboard`:**
"One dashboard for every run type. It only presents the results; it never
changes a verdict."

**Terminal:**
```powershell
ruff check . ; mypy ; python -m pytest -q
```
> "Lint, type checks and 80+ offline tests run on every push in CI. Several
> of these tests replay real hardware runs, so the bugs we fixed stay fixed."

**Open:** `docs/` folder. Point at `ONBOARDING.md`, `ADDING_SCENARIOS.md`,
`ADDING_GAMEPLAY.md`, `FLOW.md` and `OPERATIONS.md`.

> "To add a console test, you write one YAML file. To add a game, you write
> one profile. In summary: evidence-based verdicts, adaptive execution,
> learning from failure, and a report anyone can check frame by frame. Thank
> you."

---

## Cheat sheet (keep next to the screen)

| # | File | Show |
|---|------|------|
| 3 | `console.py` | `main` 432, `cmd_run` 160, `cmd_dungeons` 350 |
| 4 | `graph/runner.py` | `__init__` 66, `run` 97, `workflow.invoke` 147 |
| 4 | `config/graph.yaml` | `entry_point` 28, conditional edges |
| 4 | `graph/routing.py` | `route_after_verification` 146, `route_after_rca` 170 |
| 5 | `agents/base.py` | `__call__` 191, `call_tool` 115, `invoke_structured` 162 |
| 6 | `agents/planner_agent.py` | `run` 95, `_sanitise_plan` 322, `_check_lessons_respected` 290 |
| 6 | `agents/executor_agent.py` | `run` 232, `_execute_step` 484, `_observe` 701 |
| 6 | `tools/navigation_tools.py` | `_guided_navigate_to_text` 77 |
| 6 | `agents/verifier_agent.py` | `_oracle_evaluate` 150, `_emit` 426 |
| 6 | `agents/rca_agent.py` | `_apply_guardrails` 106 |
| 7 | `core/lesson_store.py` | `record_failure` 467, `open_lessons` 291, `resolve_all` 472 |
| 7 | `core/runtime_lessons.py` | `decide` 137 |
| 8 | `tools/gameplay_engine.py` | `GameProfile` 317, `run_gameplay_loop` 428 |
| 8 | `tools/game_profiles/dungeons_agents.py` | `Supervisor` 187, `forced_moves` 255 |
| 8 | `tools/game_profiles/dungeons_profile.py` | `_annotate` 867, `_map_bearing` 567, `_combat_state` 760, `_potion_check` 938 |
| 8 | `tools/game_profiles/dungeons_speed.py` | `sustain` 157, `DungeonsCombatDecision` 88 |
| 9 | `tools/game_profiles/dungeons_learning.py` | `detect` 136, `adjustments` 161 |
| 9 | `core/gameplay_lessons.py` | `update` 181 |
| 10 | `core/professional_report.py` | `render_dashboard` 413 |

**Numbers to quote (from real runs):**
- Combat decision time went from 5.56 s to 3.36 s, and attacks per combat
  cycle from 0.94 to 2.75 (runs `…-114012` → `…-150935`).
- After the navigation fix, cycles 16-60 of the same run went from 0
  navigator cycles to 35 in the replay (run `…-130821`).
- Latest run `…-150935`: 60 cycles, 0 deaths, and Fighting mobs, Following
  the minimap, Exploring villages, Escaping walls and Objective reached all
  PASS with evidence frames.
