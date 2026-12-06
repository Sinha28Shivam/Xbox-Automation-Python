# Screen-recording script: Xbox Agentic Testing (file-by-file walkthrough)

A walkthrough of about 20 minutes. For each file: **open it**, scroll through it
slowly, and explain **what the file does and why it exists**. You don't
need to read any code line by line.

**Before recording**
- Open the folder `Xbox-Agentic-Testing` in VS Code. Close every other tab.
- Zoom the editor to about 130% (`Ctrl +`). Keep the Explorer panel visible so
  viewers can see the folder structure.
- In a browser tab, open a finished Dungeons report:
  `artifacts/runs/dungeons-20261016-150935/reports/execution-report.html`
- Keep a terminal ready in the project folder.

---

## Part 1 - Introduction (about 2 min)

**Screen:** the Dungeons report in the browser, then `README.md`.

> "This is Xbox Agentic Testing. It is a framework that tests a real Xbox the
> way a human tester would: it watches the TV through a capture card, presses
> buttons through a hardware controller adapter called GIMX, and uses a team
> of AI agents to plan, act, check and explain.
>
> It covers two kinds of testing. Console scenarios, such as 'open the Guide and
> reach Game Activity'. And real gameplay: here it is playing Minecraft
> Dungeons by itself, fighting, healing, following the minimap and looting.
>
> The problem it solves: manual console testing is slow and repetitive, and
> traditional scripts are blind. They press 'Right, Right, A' and report a
> PASS they never saw. This framework has three rules. **No PASS without
> evidence.** **Adapt to what is really on screen.** **Learn from every
> failure.**"

**Show in the report:** the verdict, the scenario table with evidence-frame
links (click one), the Combat speed card and the Learning card.

> "Everything in this report comes from saved screenshots and logs. Let me show
> you the code that produces it."

---

## Part 2 - Folder map (about 1 min)

**Screen:** the Explorer panel. Point at each folder.

| Folder | Say |
|---|---|
| `config/` | "All behaviour settings: the agent graph, the agents, the controls and the AI prompts. Most changes need no code." |
| `scenarios/` | "One YAML file per test. Adding a test means adding a file." |
| `graph/` | "Builds and runs the agent workflow." |
| `agents/` | "The AI team, one file per role." |
| `tools/` | "Everything that touches the Xbox: buttons, screen reading, navigation, gameplay." |
| `core/` | "Shared building blocks: run state, hardware bridge, learning, reports." |
| `tests/` | "Offline tests, including replays of real hardware runs." |
| `docs/` | "Onboarding guides for new team members." |
| `artifacts/` | "Output of every run: screenshots, logs, reports and lessons." |

---

## Part 3 - How a test is started (about 2 min)

**Open `console.py`**
> "This is the front door: the `xbox-agentic` command. It has sub-commands:
> `run` a scenario, `dungeons` to play the game, `health` to check the rig,
> `lessons` to see what the system has learned, and `trends` for history
> across runs. It turns the final verdict into an exit code (0 pass, 1 fail,
> 2 blocked), so it can run in a CI pipeline."

**Open `scenarios/entry-point-game-activity.yaml`**
> "This is a test, written by a tester, not a programmer. It has an id, the
> starting condition, the stages to go through, and the success criteria
> that must be proven on screen. No code."

**Open `scenarios/dungeons-mission-inplay.yaml`**
> "The gameplay test is defined the same way: play the mission and prove
> combat, navigation and looting."

---

## Part 4 - The engine that runs the agents (about 3 min)

**Open `graph/runner.py`**
> "The runner is the orchestrator for a single test run. It loads the
> settings, connects the hardware, creates a unique run folder, registers
> all the tools, builds the agent workflow and starts it. When the run
> ends, it always releases the controller and the capture card, even if
> something crashed. It returns the final report."

**Open `config/graph.yaml`**
> "This file is the workflow itself. It isn't hard-coded in Python. It lists
> the agents and the routes between them. A run starts at Health, then goes
> to the Scenario validator, Planner, Executor and Verifier. If the test
> passes, it goes to the Reporter. If it fails, it goes to Root-Cause
> Analysis. And if the Verifier thinks a better plan could work, it goes
> back to the Planner to **re-plan**."

**Open `graph/builder.py`**
> "This reads that YAML and builds the real LangGraph workflow from it."

**Open `graph/routing.py`**
> "These are the decision points between agents: when to recover a
> disconnected rig, when to re-plan, and when to stop. It never retries a
> hardware fault or a real product bug, because retrying those is pointless."

(Optional: the diagram in `docs/FLOW.md`, section 3.)

---

## Part 5 - The AI agent team (about 5 min)

**Open `config/agents.yaml`**
> "Each agent is configured here: which class runs it, which AI model it uses,
> and which tools it is allowed to call."

**Open `config/prompts/` (show `planner.j2`)**
> "The instructions for each AI agent live in template files like this one,
> so they can be tuned without touching code."

**Open `agents/base.py`**
> "The common parent of every agent. It does three important things. It
> catches errors, so one failing agent doesn't crash the run. It lets agents
> touch the Xbox **only** through registered tools, which is our safety
> boundary. And it forces every AI answer into a strict schema, so we never
> parse free text."

Then open each agent file briefly:

| File | Say |
|---|---|
| `agents/health_agent.py` | "First agent. Checks the controller connection and that the capture card shows a real picture. If the rig is broken, the run is BLOCKED, not FAILED, because it isn't a product bug." |
| `agents/recovery_agent.py` | "Tries to reconnect the controller before giving up." |
| `agents/scenario_agent.py` | "Loads the test from YAML, or turns a plain-English requirement into a test, and checks that every button name is valid." |
| `agents/planner_agent.py` | "Writes the step-by-step plan. It reads earlier lessons first, and rejects any plan that repeats a known mistake. If a previous run passed, it replays that saved route instantly." |
| `agents/executor_agent.py` | "Presses the buttons. After every press it waits for a stable screen, checks that the screen really changed, and reads the text. It refuses to press A when it isn't sure what is selected, and stops if inputs aren't reaching the console." |
| `agents/verifier_agent.py` | "The judge. It runs exact checks first (is the text on screen, is there an error dialog), and only then asks the vision AI. Every verdict points to a screenshot." |
| `agents/rca_agent.py` | "Explains the root cause of a failure. It may only blame the product when it has evidence, which stops false bug reports. It also saves the failure as a lesson." |
| `agents/reporter_agent.py` | "Writes the final verdict, the plain-English summary and the HTML report." |

---

## Part 6 - Touching the Xbox: tools and hardware (about 2 min)

| File | Say |
|---|---|
| `core/adapters.py` | "The hardware bridge. It owns the controller and the capture card, so nothing else opens them twice." |
| `tools/registry.py` | "The catalogue of every action an agent can take. If it isn't registered here, an agent can't do it." |
| `tools/input_tools.py` | "Button presses and holds, with button names from a config file." |
| `tools/vision_tools.py` | "Screenshots, text reading (OCR), focus detection and 'did the screen change' checks." |
| `tools/navigation_tools.py` | "Guided menu navigation: press once, read the screen, repeat until the target is **focused**, not just visible. This replaced blind 'press Right three times' scripts." |
| `core/text_match.py` + `config/screen_signatures.yaml` | "Exact text matching for decisions, and fuzzy matching only to recognise which screen we're on." |

---

## Part 7 - Learning from failure (about 2 min)

| File | Say |
|---|---|
| `core/lesson_store.py` | "The memory of failures. After a failed run, it stores the cause, the failed step and what was on screen. The next run's planner must respect it. Lessons on shared screens, like the Guide, help other tests too. A pass closes a lesson, and a lesson that doesn't recur for 3 runs expires." |
| `core/runtime_lessons.py` | "Applies lessons live, during execution. For example: the Guide is already open, so don't press Guide again." |
| `core/route_store.py` | "The memory of success: a passing plan is saved and replayed, so the next run plans in milliseconds." |

**Terminal:** `xbox-agentic lessons list`
> "Here is what the system has learned so far, and which lessons are resolved."

---

## Part 8 - Gameplay: Minecraft Dungeons (about 4 min)

| File | Say |
|---|---|
| `tools/gameplay_engine.py` | "One loop that can play any game: look at the screen, ask the vision AI, apply safety reflexes, press buttons, look again and measure what changed. A game plugs in as a 'profile', so adding a game doesn't mean writing a new engine." |
| `tools/dungeons_gameplay.py` | "Starts a Dungeons run. It loads the speed settings and past lessons, runs the loop, then updates the lessons and writes the report." |
| `tools/game_profiles/dungeons_profile.py` | "Everything specific to Dungeons. Health is read from the **pixels of the heart**, not guessed by the AI. The direction to the yellow objective is read from the minimap. It also has the combat reflexes, the potion logic, wall escapes, and detection of story captions." |
| `tools/game_profiles/dungeons_agents.py` | "A team inside the game. The AI only observes. A supervisor then gives each moment to the Health, Combat, Interaction or Navigator agent, in priority order: survive first, then fight what is close, then loot, then follow the objective." |
| `tools/game_profiles/dungeons_speed.py` | "Makes combat faster. The AI takes a few seconds to decide, and in that time the hero now keeps attacking and checks health between bursts. During a fight the AI answers a much smaller question. The average combat decision went from 5.6 seconds to about 3.4." |
| `config/dungeons_controls.yaml` | "Which controller button does what in this game." |

**Browser:** report → **Cycle timeline**
> "For every cycle you can see which agent acted, why, how long the AI took,
> the buttons it pressed, and the screenshot it saw."

---

## Part 9 - Gameplay learning (about 1 min)

| File | Say |
|---|---|
| `tools/game_profiles/dungeons_learning.py` | "After each run it reads the cycle log and records what went wrong: a death, a chest seen but never opened, an action with no visible result. The next run applies these as small, safe changes, such as drinking a potion earlier or giving looting priority. Each change is tagged 'learned' in the report." |
| `core/gameplay_lessons.py` | "Stores those gameplay lessons. It has the same life cycle as the console lessons: record, apply, resolve, expire." |

**Browser:** report → **Learning** card.

---

## Part 10 - Reports and quality (about 2 min)

| File | Say |
|---|---|
| `core/artifacts.py` | "Gives every run its own folder of screenshots, logs and reports, so any result can be checked later." |
| `core/scenario_report.py` / `tools/dungeons_scenario_report.py` | "Turn a run's evidence into results: what was proven, on which frame." |
| `core/professional_report.py` | "The dashboard you saw. It only presents results; it never changes a verdict." |
| `core/trends_report.py` | "History across runs: pass rate and duration over time." |
| `tests/` | "Offline tests, many of them replaying real hardware runs, so fixed bugs stay fixed." |

**Terminal:**
```powershell
ruff check . ; mypy ; python -m pytest -q
```
> "Lint, type checks and 80+ tests run automatically on every push."

---

## Part 11 - Closing (about 1 min)

**Screen:** the `docs/` folder.

> "New team members start with `ONBOARDING.md`. To add a console test, follow
> `ADDING_SCENARIOS.md`; it's one YAML file. To add a game, follow
> `ADDING_GAMEPLAY.md`; it's one profile. `FLOW.md` maps how a run travels
> through the code.
>
> To summarise: verdicts based on evidence, execution that adapts to the real
> screen, learning from every failure, and a report anyone can check frame
> by frame. Thank you."

---

## Cheat sheet: file order to open

1. Browser report → `README.md`
2. `console.py`
3. `scenarios/entry-point-game-activity.yaml`
4. `scenarios/dungeons-mission-inplay.yaml`
5. `graph/runner.py`
6. `config/graph.yaml`
7. `graph/builder.py`
8. `graph/routing.py`
9. `config/agents.yaml`
10. `config/prompts/planner.j2`
11. `agents/base.py`
12. `agents/health_agent.py`, `agents/recovery_agent.py`, `agents/scenario_agent.py`, `agents/planner_agent.py`, `agents/executor_agent.py`, `agents/verifier_agent.py`, `agents/rca_agent.py`, `agents/reporter_agent.py`
13. `core/adapters.py`, `tools/registry.py`, `tools/input_tools.py`, `tools/vision_tools.py`, `tools/navigation_tools.py`, `core/text_match.py`
14. `core/lesson_store.py`, `core/runtime_lessons.py`, `core/route_store.py` → terminal `xbox-agentic lessons list`
15. `tools/gameplay_engine.py`, `tools/dungeons_gameplay.py`, `tools/game_profiles/dungeons_profile.py`, `tools/game_profiles/dungeons_agents.py`, `tools/game_profiles/dungeons_speed.py`, `config/dungeons_controls.yaml` → report Cycle timeline
16. `tools/game_profiles/dungeons_learning.py`, `core/gameplay_lessons.py` → report Learning card
17. `core/artifacts.py`, `core/scenario_report.py`, `core/professional_report.py`, `core/trends_report.py`, `tests/` → terminal checks
18. `docs/` folder

**Numbers to quote (from real runs)**
- Combat decision time went from 5.56 s to 3.36 s, and attacks per combat
  cycle from 0.94 to 2.75.
- After the navigation fix, the hero follows the minimap after fights. In the
  replay of the earlier run, navigator cycles went from 0 to 35.
- Latest run: 60 cycles, 0 deaths, and 5 gameplay checks passed with
  screenshot evidence.
