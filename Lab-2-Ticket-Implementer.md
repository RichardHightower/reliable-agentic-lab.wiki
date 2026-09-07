# Lab 2. Ticket Implementer as a loop-engineering example

A ready ticket in. A green rubric out. Python owns the loop. The model writes
tests, then code. It does not score the rubric, and it does not pick Pass,
Retry, or Escalate.

This page is the durable record of [#287](https://github.com/RichardHightower/reliable-agentic-lab/issues/287) /
[#288](https://github.com/RichardHightower/reliable-agentic-lab/pull/288),
squash-merged to `main` on 3 September 2026. Both take-home ports are now
standalone eight-step drivers. Saturday Lab 2 stays the three-function stub
in `labs/lab2_implementer`.

## Why this work existed

Loop engineering is five things: **trigger, scope, verify, state on disk,
three exits**. Module 2 is that loop made repeatable and honest.

Before #288:

- The Deep Agents port was a working harness that never retried with failure
  feedback and never ran the judge. A green rubric was enough. `judge_done`
  stayed `None`.
- The Agent SDK port was a cast plus adapter. `task run` printed
  `ClaudeAgentOptions`. Live T001 borrowed the Deep Agents driver through a
  `sys.path` bridge. There was no `implementer.py` here on purpose.

That was not the Module 2 lesson. The room needs to see retry carry what
failed, a model judge after a green rubric, a receipt on disk, and two
runtimes that each own the loop.

## Non-negotiable constraints

This is a five-hour seminar. Not a framework.

- **No shared `loops/` package.** Copy the file. Duplicate code is the
  teaching unit.
- **Each folder is standalone.** An attendee copies one folder somewhere
  else and it runs.
- **Saturday Lab 2 stays `labs/lab2_implementer`.** Do not copy these
  fences into that stub. Saturday fills `red_gate`, `score_attempt`, and
  `run_loop`.
- **Python owns the gate.** `create_deep_agent` and `query()` do not count
  retries. `gates.decide` does.

## The two ports

| Folder | Runtime | Live doer |
|---|---|---|
| `solutions/sol2_implementer_deep_agents` | LangChain Deep Agents | `--doer deep` |
| `solutions/sol2_implementer_agent_sdk` | Claude Agent SDK | `--doer sdk` |

Same eight steps. Same red gate. Same rubric. Same three exits. Different
maker. Classroom paths `--doer none` and `--doer reference` need no SDK and
no key.

## The eight steps

They live in `implementer.py` in both folders, in order, on purpose.

1. **Ready ticket in.** `Ticket.ready` is `state == "ready"` only. A draft
   fails closed. Run the enhancer first.
2. **Plan in `steps.jsonl`.** One test step and one code step per acceptance
   criterion. Python **derives** the plan (`plan_for`). Swapping that for a
   planner subagent is Lab 2's stretch. The schema is already
   `ticket` / `role` / `action` / `validation`.
3. **Test implementer writes `tests/**` only.** Denied `app/**`.
4. **Red gate.** New failing ids in `reports/junit.xml`. A test that already
   existed and still fails is not proof of a new contract. Empty new-ids →
   escalate. Stop. Do not write app code.
5. **Code implementer writes `app/**`.** Denied `tests/**`, so it cannot
   edit a failing test into passing. A retry prepends
   `gates.retry_instruction` plus the failing test ids. It does not see the
   same ticket prompt twice.
6. **Ten-row rubric.** Arithmetic over junit, coverage, the plan, the diff,
   and scope. No model.
7. **Final judge.** After a green rubric only. JSON `{done, why}`.
   Unparseable is `done=False`. Green plus `judge_done=False` is escalate.
   Offline backends return `done=True` so `--doer reference` still passes.
   Live backends actually call the judge.
8. **`gates.decide`.** Pass, retry, or escalate. Same signature twice means
   stop (not converging). Iteration budget or money budget spent means
   escalate. Trace to `.harness/last-implementer.json`. Receipt to
   `.harness/receipt.json`.

## What #288 changed, item by item

### 1. Retry carries failure feedback

`_code_prompt` prepends `gates.retry_instruction(decision, failed_rows)` and
the failing test ids. The first code turn gets the ticket. Every later turn
gets what failed in front of it.

### 2. Judge is wired

After `score.passed`, `_ask_judge` runs. `parse_judge_verdict` treats
garbage as `done=False`. That boolean goes into `gates.decide`. This reopens
the curriculum decision in #190 as option 1: wire the judge and tell the
truth in FEATURE-MAP / lab notes.

### 3. No `due_date` fixture hack

`_mark_proven` matches the criterion id in the test name (`AC-2` or
`ac_2`). A passing test named `due_date` is not evidence for every unmatched
step. The test-implementer skill requires that id.

### 4. Agent SDK port is standalone

Copied into the SDK folder: `implementer.py`, `doers.py`, `gates.py`,
`steps.py`, `ticket.py`, `rubric.py`, `receipt.py`, `observability.py`.
Deleted the `sys.path` bridge. `harness.py --doer reference|sdk|none` drives
tickets from this folder. `e2e_t001.py` wraps a local backend.

### 5. SDK skills

`plugin/skills/{planner,test_implementer,code_implementer,judge}/SKILL.md`.
`AgentDefinition.skills=[role.name]` when that directory exists. Mount, do
not paste.

### 6. Schema mismatches fixed

Planner markdown uses `ticket` / `role` / `action` / `validation`, not
`kind` / `path` / `goal`. Judge markdown is `done` / `summary` / `issues`,
not `rows`. Python owns the gate names. A schema that names pass/retry/
escalate invites the model to pick one.

### 7. Deep Agents money exit can fire

LangChain `usage_metadata` has token counts, not dollars. The adapter prices
them at Sonnet-class rates: **$3 / $15 per MTok**. Docs say that number is
an estimate, not a bill.

### 8. `E2E_MAX_TURNS` is 12

Same as `DEFAULT_MAX_TURNS`. A ceiling of 2 cannot go green on a live T001.

### 9. Three-claim receipt

Folder-local `receipt.py` writes `.harness/receipt.json`: green, this tree,
newer than the last edit. All three, or it proves nothing.

### 10. Cleanups

- `loop_roles.py` re-exports `write_scope` so the two files are not a silent
  byte-identical pair.
- `Ticket.ready` fail-closed.
- Memory file describes phase graphs. `/memory/` routes at `memory/`.
- `virtual_mode` is routing, not a security boundary.
- `observability.py` copied into both folders.

## The cast

| Role | Writes | Scope |
|---|---|---|
| orchestrator | no | nothing. Spawn only. |
| planner | yes | `steps.jsonl` |
| test_implementer | yes | `tests/**` |
| code_implementer | yes | `app/**`, denied `tests/**` |
| judge | no | nothing. Read only. |

No role holds `Bash`. Python runs the suite through `contract.run("test")`.
A shell is the path around the write hook.

**Deep Agents:** each subagent gets its own `tools` list, which **replaces**
the parent. The judge's list is `read_file` only. Path check is inside the
write tool.

**Agent SDK:** `tools=[...]` decides whether a role can write at all. One
`PreToolUse` hook, keyed by `agent_type`, decides which paths. A write with
no agent is denied. The parent has no business writing anything. One hook
for the whole cast, not one per writer: several hooks combine their
opinions and the effective scope becomes the union.

## Docs that were brought in line

FEATURE-MAP rows 32–35, both `HOW_TO_RUN.md` / `SPEC.md` / `DESIGN_DOC.md`,
SDK `E2E_PLAN.md` / `TEST_PLAN.md`, both sol2 slide decks, and the Lab 2
Agent SDK prompt. They describe **two drivers**, not a driver plus a cast.

## What is still stretch

These are not blockers. #287 is closed. The next pass is
[#414](https://github.com/RichardHightower/reliable-agentic-lab/issues/414):
[[Sol-2-Implementer-Review]] and [[Sol-2-Workflow-Plan]].

1. **Live T001 traces.** `--doer deep` and `--doer sdk` are wired but were
   not spent in CI. Offline is the seminar path.
2. **Planner as a subagent.** `plan_for` is still Python. Graph Engineering
   in FEATURE-MAP is "derived, not generated." That is the five-hour
   choice. Wiring the planner is the next loop-engineering move if you want
   a maker on that step. Fail closed on schema miss. Do not let the model
   invent `kind/path/goal`.
3. **A visible retry that recovers.** Unit tests cover retry feedback. A
   fixture that fails once, then passes, would show the room the retry
   instruction in a trace.
4. **Push gate, judge diff, worktree, state.json.** The review names them.
   The plan is the queue. Do not implement them off a vibe.

Do not add a fourth exit. Same signature twice still means stop.

## Tests that shipped with #288

```
solutions/sol2_implementer_deep_agents/tests   78 passed
solutions/sol2_implementer_agent_sdk/tests     76 passed
ruff check                                     clean
```

CI folder jobs for both sol2 ports, `invariants`, and `drift` were green
before merge.

---

# How to test locally (handoff for a local agent)

Work from a fresh clone of `main`. Mac is the expected machine. You need
`python3` 3.10+, `git`, and `task` (`brew install go-task`). Do not
`pip install` into Homebrew Python (PEP 668). Each folder’s `task setup`
creates `.venv` there. Do not activate it. Task uses it.

No API key for the offline path. `ANTHROPIC_API_KEY` only for `--doer deep`
or `--doer sdk`.

## Clone

```bash
git clone https://github.com/RichardHightower/reliable-agentic-lab.git
cd reliable-agentic-lab
git pull --ff-only origin main
```

## Offline tests (no key, no CRM clone, no SDK)

Expected: Deep Agents **78 passed**, Agent SDK **76 passed**.

```bash
cd solutions/sol2_implementer_deep_agents
python3 -m pytest tests -q
# or: task test
task table
```

`task table`: the judge must print `no` in the writes column. If it prints
`yes`, stop.

```bash
cd ../sol2_implementer_agent_sdk
python3 -m pytest tests -q
task table
```

Same judge rule. Also pin:

- `e2e_t001.py` does **not** import `sol2_implementer_deep_agents`
- planner markdown uses `ticket` / `role` / `action` / `validation`
- judge markdown has `done` / `issues`, not `rows`
- `E2E_MAX_TURNS >= 12`
- no `from loops` / `from solutions` / `from ..` in folder-root `*.py`

What the unit tests already cover without a model: retry carries failed
rows and failing test ids; judge disagree after a green rubric → escalate;
unparseable verdict → `done=False`; a passing test named `due_date` does
not prove every criterion; `Ticket.ready` is fail-closed; receipt is
written; SDK skills land on `AgentDefinition`; Deep Agents token pricing.

## Classroom loop against the public CRM (no key)

Needs a clone. Reset the CRM before every run.

```bash
cd solutions/sol2_implementer_deep_agents
cp config.json.example config.json
task test-setup
task clone

CRM=../../work/northwind-field-crm
git -C $CRM checkout --force main
git -C $CRM clean -fd
```

**Honesty check** (writes nothing; red gate must fire):

```bash
task run -- --ticket T001 --doer none
```

Pass: `gate: escalate`. Reason names the red gate (`no new test was
observed failing`). `app/` and `tests/` unchanged except `steps.jsonl`.

**Reference path** (copies `known-good` inside each role’s WriteScope):

```bash
git -C $CRM checkout --force main && git -C $CRM clean -fd
task run -- --ticket T001 --doer reference
```

Pass:

- `gate: pass`
- tests appear in the test phase, app files in the code phase
- no `tests/**` write in the code phase
- ten PASS rows
- `.harness/last-implementer.json` exists
- `.harness/receipt.json` exists

SDK classroom path, same CRM:

```bash
cd ../sol2_implementer_agent_sdk
git -C ../../work/northwind-field-crm checkout --force main
git -C ../../work/northwind-field-crm clean -fd
task run -- --ticket T001 --doer none
# expect: gate: escalate

git -C ../../work/northwind-field-crm checkout --force main
git -C ../../work/northwind-field-crm clean -fd
task run -- --ticket T001 --doer reference
# expect: gate: pass
```

## Live model (optional, costs money)

Skip unless asked. Cap it. One ticket. Reset the CRM first.

Deep Agents:

```bash
cd solutions/sol2_implementer_deep_agents
echo 'ANTHROPIC_API_KEY=sk-ant-...' >> ../../.env
task setup
git -C ../../work/northwind-field-crm checkout --force main
git -C ../../work/northwind-field-crm clean -fd
task run -- --ticket T001 --doer deep
```

Agent SDK:

```bash
cd solutions/sol2_implementer_agent_sdk
task setup
git -C ../../work/northwind-field-crm checkout --force main
git -C ../../work/northwind-field-crm clean -fd
task run -- --ticket T001 --doer sdk
```

Live pass is not required. Honest escalate on red gate, cost, or max turns
is a pass if the fence held. Hang, traceback, or a code-phase write to
`tests/**` is a fail. USD on Deep Agents is a token-price estimate.

## Pass / fail card

| Check | Pass | Fail |
|---|---|---|
| `pytest tests -q` in DA folder | 78 passed | any red |
| `pytest tests -q` in SDK folder | 76 passed | any red |
| `task table` | judge writes `no` | judge writes `yes` |
| `--doer none` | `gate: escalate`, red-gate reason | green, or app/tests edited |
| `--doer reference` | `gate: pass`, receipt + trace | escalate, or coder wrote tests |
| SDK `e2e_t001.py` | no Deep Agents import | `sys.path` bridge is back |
| No `from loops` / `from solutions` | standalone | shared engine leaked |
| Saturday `labs/lab2_implementer` | unchanged three-function stub | fences copied into the lab |

## Do not

- Invent `loops/`
- Import across the two sol2 folders
- Copy judge / receipt / retry into `labs/lab2_implementer`
- Activate `.venv` by hand
- pip into Homebrew Python
- Treat a skipped live run as a product bug

If a command fails, read that folder’s `HOW_TO_RUN.md` and `SPEC.md`.
Report: which commands you ran, gate/reason, and whether `tests/**` was
written in the code phase.

## Links

- Issue: https://github.com/RichardHightower/reliable-agentic-lab/issues/287
- PR: https://github.com/RichardHightower/reliable-agentic-lab/pull/288
- Deep Agents HOW_TO_RUN: `solutions/sol2_implementer_deep_agents/HOW_TO_RUN.md`
- Agent SDK HOW_TO_RUN: `solutions/sol2_implementer_agent_sdk/HOW_TO_RUN.md`
- FEATURE-MAP: `slides/FEATURE-MAP.md`
