# Spec. Lab 3 take-home. Outline-first white paper

A topic in, an evidence-backed technical paper out. Python holds the loop.
The model outlines, searches, verifies, writes sections, and judges. It does
not assemble `paper.md`, it does not run the checks, and it does not render
figures.

**Artifact: two standalone folders.** `solutions/sol3_research_agent_sdk`
(Claude Agent SDK) and `solutions/sol3_research_deep_agents` (LangChain Deep
Agents). An attendee copies one folder somewhere else and it runs. Duplicate
code is the point. There is no shared `loops/` package.

Saturday Lab 3 (`labs/lab3_research`) stays the short cited brief. This page
is the take-home.

On `main` as of 2026-09-03, tip `c34baf7`. Plan: [#285](https://github.com/RichardHightower/reliable-agentic-lab/issues/285). Charts: [#297](https://github.com/RichardHightower/reliable-agentic-lab/issues/297).

For why the two ports differ, which queue is better, and a person-by-person
walk of Deep Agents, see [[Sol-3-Two-Shops]].

House style the ports must write: [[Sol-3-White-Paper-Style]]. Queue:
[[Sol-3-White-Paper-Style-Plan]] ([#445](https://github.com/RichardHightower/reliable-agentic-lab/issues/445)).
STE-adapted technical English, first-use definitions plus an assembled
glossary, a non-marketing next-step CTA. Tickets cite that page. Do not
implement from chat.

The docs PR that adds this paragraph closes epics #445 and #480. `checks.py` and `paper_check.py` grade the house-style belt on both ports (`ste_language`, `person`, `marketing`, `glossary_complete`, `glossary_exact`, `cta_language`, `next_step`, `front_matter`), `source_policy.py` seeds the field allowlist, bans a host, and tiers a source (`seed_for_field`, `DENYLIST`, `tier_for`), and the check module grades the rest of the evidence contract (`counterweighed`, `guideline_cited`, `evidence_requirements_met`; SDK `checks.py`, Deep Agents `sections.py` and `stages.py`). Both SPEC files, both DESIGN_DOC files, the SDK `HOW_TO_RUN.md`, and the Deep Agents `AGENTS.md` cite [[Sol-3-White-Paper-Style]] directly.

## Why this work existed

The 2026-09-02 review said sol3 fact-checks a paper it never lets itself
write. The 2026-09-03 outline-first design is the shape that replaced that.

[#282](https://github.com/RichardHightower/reliable-agentic-lab/issues/282)
named the length lift. [#283](https://github.com/RichardHightower/reliable-agentic-lab/pull/283)
was a first attempt and was superseded. [#284](https://github.com/RichardHightower/reliable-agentic-lab/pull/284)
landed outline-first on the SDK port plus the 1800-word floor on both ports.
[#285](https://github.com/RichardHightower/reliable-agentic-lab/issues/285)
was the rest of the design, one PR per step.

The rules that did not move:

- No shared libraries. Copy, do not import.
- No generic looping system.
- No role holds `Bash`. The renderer is one subprocess with fixed arguments,
  and Python runs it.
- The writer is the only role that writes the paper. A role that can search
  and write can adjust the evidence to fit the prose.
- Saturday Lab 3 is still a brief.

## What shipped, in order

| PR | What | Folder |
| --- | --- | --- |
| [#284](https://github.com/RichardHightower/reliable-agentic-lab/pull/284) | Outline-first phase 1. Bounded outline schema, `research-outliner`, `research-outline-judge`, `--approve` / `--resume`, stamp `outline.approved.json`. Length lift (then 1800 words) on both ports. | SDK outline; both ports length |
| [#286](https://github.com/RichardHightower/reliable-agentic-lab/pull/286) | Corpus pack. `corpus.py`, 50-claim fixture brain, `corpus_search` MCP, `corpus_refs` on the outline, `corpus_fit` judge row. | SDK |
| [#289](https://github.com/RichardHightower/reliable-agentic-lab/pull/289) | Per-section loop. Forward-only: questions, corpus-first research, gap pass, verify, write, section check, section judge, ledger. Writer still the only `yes`. | SDK |
| [#290](https://github.com/RichardHightower/reliable-agentic-lab/pull/290) | Hard 2000-word floor. Ledger-consistency / corpus-marked / gaps-stated rows. Edit pass that adds no facts (`new_claims` reverts invented specifics). | SDK |
| [#291](https://github.com/RichardHightower/reliable-agentic-lab/pull/291) | RKC flywheel bundle. Opt-in `--ingest-brain`. Refuses `main` / `master`. | SDK |
| [#292](https://github.com/RichardHightower/reliable-agentic-lab/pull/292) | Deep Agents copy of corpus, 2000-word floor, `--ingest-brain`. | DA |
| [#293](https://github.com/RichardHightower/reliable-agentic-lab/pull/293) | Deep Agents outline-first. Planner still writes `plan.json`. Python lifts it, `outline_judge` scores it, stamp writes `outline.approved.json`. | DA |
| [#294](https://github.com/RichardHightower/reliable-agentic-lab/pull/294) | Deep Agents section close: findings, section check, `section_judge`, ledger. Search/verify stay bulk on this port. | DA |

Merged to `main` in that order on 2026-09-03. Charts were logged and skipped
through the whole stack. That skip is now [#297](https://github.com/RichardHightower/reliable-agentic-lab/issues/297).

## The two ports, side by side

They do the same job. They do not share code.

| | Agent SDK | Deep Agents |
| --- | --- | --- |
| Folder | `solutions/sol3_research_agent_sdk` | `solutions/sol3_research_deep_agents` |
| Entry | `loop.py --topic ...` | `loop.py --paper --topic ...` |
| Saturday leftover | not this folder | `loop.py --question ...` still produces the brief |
| Outline | outliner writes JSON via schema; Python validates and stamps | planner writes `plan.json`; Python lifts to the outline schema and stamps |
| Research | per section, corpus first, locate every cabinet finding, then live / fixture | bulk `search`, locate each reply's cabinet sources, then `verify` over the plan questions |
| Write | per-section writer into `sections/<id>.md` | writer per heading into `sections.json`, then `sections/<id>.md` on close |
| Section judge / ledger | yes, readers | yes, readers (after each accepted write) |
| Edit pass | once after first green check; Python diffs new specifics | not copied |
| Hard length | 2000, every profile | 2000 on the paper pipeline |
| Outline target | 2000 (`demo`), 4000 (`paper`), 6000 (`whitepaper`) | 2000 |
| Corpus | `corpus.py` + fixture brain, copied | same files copied, not imported |
| `--approve` | exit 3, `outline.md`, no stamp | same |
| `--resume` | re-judge if `outline.json` changed; stamp `approved_by: operator` | same on the lifted outline |
| `--ingest-brain` | opt-in, never `main` | same |
| Writer writes | `sections/**` only | `brief.md`, `paper/**`, `work/research/**`, `sections/**`; denied `evidence/**` |
| Other writers | none | planner (`plan.json`), verifier (`evidence/**`), diagrammer (`diagrams/*.mmd`, `*.puml`) |
| Tests on `main` | 341 passed, 1 skipped | 346 passed |
| Charts | skipped with a log | skipped (no chart phase) |

The Deep Agents port already had planner / verifier / diagrammer as writers.
That is this runtime's existing contract, not a fence we widened. The SDK
port still has one `yes`.

## SDK phases

Python owns this order. `plugin/skills/research-loop/SKILL.md` is the
readable spec; `tests/test_docs.py` fails when it drifts from `roleplan.py`.

0. **Corpus pack.** Walk configured brains. Write `corpus/brain-pack.md` and
   `.json`. A missing brain is a note. Fewer than ten hits is `corpus_thin`.
1. **Outline.** Two-level outline: sections with objectives, abstracts, key
   questions, claims to support, required evidence, word targets, planned
   figures, `corpus_refs`. Python validates (unique ids, acyclic
   `depends_on`, word targets within 10%, chart `data_needed`). Opus
   outline judge. Stamp `outline.approved.json`. Later phases read that
   file and nothing else.
2. **Sections.** For each approved section, in outline order: questions,
   corpus-first research, one gap pass, independent verify, write, section
   check, section judge, ledger. A finished section is the skip key.
3. **Diagram.** Diagrammer returns source for `kind: diagram`. Python
   renders and runs the fidelity judge. `kind: chart` is logged and skipped.
4. **Assemble.** Stitch sections. Append the reference list.
5. **Check.** Deterministic rows. No model votes. Hard `length` is 2000
   words, whatever the profile commissioned.
6. **Review.** Judge scores what a script cannot. It reads the ledger.
7. **Edit.** Once. Writer rewrites for flow. Python diffs for new
   specifics and reverts any the evidence pack does not contain. Then
   assemble / check / review run again.
8. **Publish.** Secret gist, on request, only after the paper passes.
9. **Bundle.** Always. RKC under `knowledge/research/`. `--ingest-brain`
   copies it onto a brain git worktree and opens a PR.

## SDK role table

`python3 loop.py --table-only` must print this. Writer is the only `yes`.

```
role              writes  scope
orchestrator      no      nothing
outliner          no      nothing   (denied: **)
outline_judge     no      nothing   (denied: **)
outline_editor    no      nothing   (denied: **)
source_librarian  no      nothing   (denied: **)
researcher        no      nothing
verifier          no      nothing
locator           no      nothing
section_judge     no      nothing   (denied: **)
ledger            no      nothing   (denied: **)
diagrammer        no      nothing   (denied: **)
chartist          no      nothing   (denied: **)
writer            yes     sections/**
judge             no      nothing
```

Researcher and verifier hold `corpus_search`, `WebSearch`, and filtered
Perplexity. Neither writes. No role holds `Bash`.

## Deep Agents role table

`python3 loop.py --table-only --paper`:

```
role              writes  scope
orchestrator      no      nothing
planner           yes     plan.json
outline_judge     no      nothing
outline_editor    no      nothing
source_librarian  no      nothing
researcher        no      nothing
verifier          yes     evidence/**   (denied: paper/**)
locator           no      nothing
section_judge     no      nothing
ledger            no      nothing
diagrammer        yes     diagrams/*.mmd, diagrams/*.puml   (denied: paper/**, evidence/**)
chartist          no      nothing
writer            yes     brief.md, paper/**, work/research/**, sections/**   (denied: evidence/**)
reviewer          no      nothing
```

Stage order is still `corpus, plan, search, verify, outline, diagram, write,
review, assemble, publish`. Outline-first lives inside `plan` (lift, judge,
stamp). Section close lives inside `write` (findings, check, judge, ledger).
Search and verify stay bulk.

## The outline contract

Python, not the model, owns the schema. `outline.py` in each folder.

- Unique section ids. `depends_on` is backward and acyclic.
- `word_target` sums to `word_target_total` within ten percent.
- Every body section has at least two `key_questions`.
- `kind: diagram` or `kind: chart`. A chart with empty `data_needed` fails
  validation even though charts are not rendered yet.
- `--approve` writes `outline.md` and exits 3. It does not stamp.
- `--resume` re-judges if `outline.json` changed, then stamps
  `outline.approved.json` with `approved_by: operator`.
- Later phases read only the stamp. Editing the markdown does nothing.

The offline fixture outliner used to echo the topic string into sentences
("how how MCP servers authenticate works"). That was fixed in #284
(`9ba3d3c`). Do not put the topic into generated prose.

## The section loop (SDK)

`sections.py`. Python holds it. Forward only.

For one approved section:

1. Build the question list from `key_questions`.
2. Research. Corpus first. Cap live searches.
3. Locate. Every cabinet finding gets a URL a reader can open, or it leaves
   the section and is recorded in `knowledge/<id>/unresolved.json`. Then one
   gap pass for the questions still unanswered.
4. Verify. Corpus-corroborated claims skip the second look. Cap the rest.
   Contradicted claims never reach the writer.
5. Assemble named context slots with per-slot character budgets. Cut from
   the tail of a slot, never from a higher-priority slot, and log the cut.
   Order: register, outline, ledger, previous, findings, retry.
6. Writer writes `sections/<id>.md`. That is the only Write.
7. `section_check`: length vs `word_target`, stub, coverage, cited,
   grounded, sourced, figures, style.
8. `section_judge` (reader) scores depth, objective_met, evidence_matches,
   no_filler, tradeoff, voice. `passed` wins over score.
9. `ledger` (reader) returns the entry. Python appends
   `paper_ledger.json`.

A finished section (body + findings + ledger entry) is skipped on
`--resume`. A stub failure drops only that section.

Deep Agents does steps 6 to 9 after each accepted writer section, using bound
ledger claims as findings. It does not re-research per section.

## Checks that are arithmetic

`checks.py` (SDK) / `paper_check.py` (DA). No model.

Hard paper rows include sources, hosts, complete, outline_coverage,
grounded, cited, sourced, images, style, ledger_consistency,
corpus_marked, gaps_stated, has_body, length. Doctrine is off by default
and only the E2E lane turns it on.

Length: one floor of 2000 words, for every profile. `checks.MIN_WORDS` is
2000 and nothing scales it. A profile sets `word_target_total`, which is what
the outline commissions: 2000 on `demo`, 4000 on `paper`, 6000 on
`whitepaper`. Reading those three as floors is what made a 2400-word paper
look like a failure on `paper`. The
SDK edit pass runs once after the first green check. `new_claims` diffs
specifics (arxiv / doi / author-year / percents / …) and reverts any the
evidence pack does not contain.

## Corpus

`corpus.py` is copied into both folders. Fifty fixture claims live at
`tests/fixtures/brain/` in RKC shape: flat `seminar-*` plus sharded
`harness-ch03` / `harness-ch14`. They are original seminar/harness
material, not copies of private brain ids.

`--brain` is repeatable. Default, when unset, is sibling
`loop_eng_2nd_brain/knowledge`. `RESEARCH_BRAINS` is the env form.
`--corpus-subjects` filters (example: `seminar-*,harness-ch03`). A
missing brain is a note, never a crash. The pack is never treated as
verified.

`python3 corpus.py --demo` asserts 50 claims and a handful of known hits.

The cabinet is a cache of claims, and a claim in it may be true and still have
no public locator. A cabinet claim needs a URL a reader can open before it may
appear under `## References`. Both ports run a `locator` turn: a
cross-reference from title to URL, not research. The librarian's allowlist does
not apply to it, and it holds neither `corpus_search` nor Context7. A
cross-reference that could read the cabinet would confirm the cabinet with
itself. No URL, or no support on the page, drops the claim. The run records it
in `knowledge/<id>/unresolved.json` (SDK) or `corpus/unresolved.json` (Deep
Agents). Coverage may then gap-research the question. The one write that
reaches the brain is `url:` on an existing SourceDocument; `corpus_search`
stays read only. A run-level cache, `knowledge/located.json` (SDK) or
`corpus/located.json` (Deep Agents), means one source costs one turn. The brain
write means the next run pays nothing.
[#387](https://github.com/RichardHightower/reliable-agentic-lab/issues/387) is
the ticket.
[#384](https://github.com/RichardHightower/reliable-agentic-lab/issues/384) is
the belt at assemble time. It does not replace the locator.

## What is not done

- **Charts.** Outline schema and skip-log exist. Rendering does not.
  [#297](https://github.com/RichardHightower/reliable-agentic-lab/issues/297):
  read-only `chartist`, matplotlib to `charts/<name>.png`, sidecar of every
  plotted value, hard `charted` row. No model on the pixels.
- **Deep Agents per-section live research.** Search/verify stay bulk.
- **Deep Agents edit pass / `new_claims`.** SDK only.
- **PDF list of figures** for charts (review item 20).
- Saturday Lab 3. Untouched.

## Files to read first

SDK:

- `SPEC.md`, `plugin/skills/research-loop/SKILL.md`, `HOW_TO_RUN.md`
- `roleplan.py`, `outline.py`, `corpus.py`, `sections.py`, `paper.py`, `checks.py`
- `tests/test_docs.py` (SPEC lockstep), `tests/test_outline.py`, `tests/test_sections.py`, `tests/test_final_pass.py`

Deep Agents:

- `SPEC.md`, `roleplan.py`, `outline.py`, `corpus.py`, `sections.py`, `paper.py`, `paper_check.py`
- `tests/test_roleplan.py`, `tests/test_outline.py`, `tests/test_sections.py`, `tests/test_paper.py`

Plans that named the work:

- `docs/plans/2026-09-02-sol3-white-paper-review.md`
- `docs/plans/2026-09-03-sol3-outline-first-design.md`
- issue [#285](https://github.com/RichardHightower/reliable-agentic-lab/issues/285) (body plus the first comment; GitHub capped the body)

## How to test this on a laptop

Everything below runs **inside one folder**. The root Taskfile is setup
and clone, not an engine. You need `python3`, `task` ([go-task](https://taskfile.dev)),
and `git`. A live run also needs `ANTHROPIC_API_KEY`. Deep Agents live
runs need the LangChain / Deep Agents extras `task setup` installs.

`task test`, `task table`, `task checks`, and the SDK `task demo` need
**no API key and no network**. That is the load-bearing convention.

### 0. Checkout `main`

```bash
git clone https://github.com/RichardHightower/reliable-agentic-lab.git
cd reliable-agentic-lab
git checkout main
git log -1 --oneline
# expect c34baf7 or a descendant that contains it
```

Confirm the stack is present:

```bash
git merge-base --is-ancestor c34baf7 HEAD && echo "stack is on this checkout"
```

### 1. Agent SDK folder, no key

```bash
cd solutions/sol3_research_agent_sdk
task test
# 341 passed, 1 skipped

task table
# writer is the only "yes". Ten roles. section_judge and ledger print "no".

task checks
# includes corpus.py --demo: 50 claims
```

Offline paper, fixture brain, no renderer required for the unit path.
`task demo` uses the recorded fixture and the fixture brain:

```bash
task demo
```

Expect:

- `corpus_pack` with hits from `tests/fixtures/brain` (thin is allowed: < 10 hits)
- `outline` with sections, questions, `approved_by: judge`
- `sections` with findings; later `write` skipped because the files exist
- `edit` ran, `reverted` empty
- `PASS  length` at or above 2000 words
- `PASS  ledger_consistency`
- `gate: pass`
- files under `work/<slug>/`: `outline.approved.json`, `paper.md`,
  `paper_ledger.json`, `sections/*.md`, `knowledge/*/findings.json`

`--approve` then `--resume` (still fixture, still no key):

```bash
python3 loop.py --topic "how MCP servers authenticate" --backend fixture --profile paper --approve --fresh --brain tests/fixtures/brain
# exit 3. outline.md present. outline.approved.json absent.

python3 loop.py --topic "how MCP servers authenticate" --backend fixture --profile paper --resume --brain tests/fixtures/brain
# stamp approved_by: operator. paper clears 2000. gate pass.
```

### 2. Deep Agents folder, no key

```bash
cd solutions/sol3_research_deep_agents
task test
# 346 passed

task table
# python3 loop.py --table-only --paper
# outline_judge, section_judge, ledger print "no"
# planner / verifier / diagrammer / writer print "yes" (existing contract)

task checks
# includes corpus.py --demo
```

Offline paper. The pipeline stops at `diagram` with exit 2 if
`imagen-diagrams` is not installed. That is this port's existing image
boundary, not a regression. Tests stub the renderer.

```bash
python3 loop.py --paper --topic "Exit conditions in production agent loops" --backend fixture --brain tests/fixtures/brain
```

`--approve` (fixture):

```bash
python3 loop.py --paper --topic "Exit conditions in production agent loops" --backend fixture --approve --brain tests/fixtures/brain
# exit 3, outline.md, no paper
```

After `task setup` (installs the pinned renderer into `.cache/`), `task
paper` can finish figures. Still no model key if `--backend fixture`.

### 3. One-time setup (only for figures or a live run)

From the folder you intend to run:

```bash
task setup
```

Creates `.venv`, installs the vendor SDK plus pytest, clones
`imagen-diagrams` v0.2.0 and `image-gen` v2.1.0 into `.cache/`. Homebrew
Python is not modified.

Put keys in the closest of `.env`, `../.env`, `../../.env`,
`../../../.env`:

```bash
echo 'ANTHROPIC_API_KEY=sk-ant-...' >> ../../.env
# optional
echo 'PERPLEXITY_API_KEY=pplx-...' >> ../../.env
```

### 4. Live SDK run (costs money)

```bash
cd solutions/sol3_research_agent_sdk
task run -- TOPIC="loop engineering exit criteria" PROFILE=demo
```

Or inspect the outline first:

```bash
task run -- TOPIC="how MCP servers authenticate" PROFILE=paper CLI_ARGS="--approve"
# exit 3. edit outline.json, not outline.md
task run -- TOPIC="how MCP servers authenticate" PROFILE=paper CLI_ARGS="--resume"
```

`--ingest-brain` is opt-in and refuses `main` / `master`. Point it at a
brain git worktree, never at the labs repo itself.

### 5. What a passing local agent must report

Copy this checklist. Do not mark the work done without the numbers.

- [ ] `git merge-base --is-ancestor c34baf7 HEAD` succeeds on `main`
- [ ] SDK `task test` → **341 passed, 1 skipped**
- [ ] SDK `task table` → writer is the only `yes`; ten roles
- [ ] SDK `task demo` → `gate: pass`, length ≥ 2000, `paper_ledger.json` exists
- [ ] SDK `--approve` fixture → exit 3, no `outline.approved.json`
- [ ] SDK `--resume` after that → `approved_by: operator`, gate pass
- [ ] DA `task test` → **346 passed**
- [ ] DA `task table` → `outline_judge` / `section_judge` / `ledger` are `no`
- [ ] DA `--approve` fixture → exit 3
- [ ] No new shared `loops/` import. Each folder stays standalone.
- [ ] Charts still skipped (or logged `no data`). Do not implement #297
      unless that issue is the job.

If `task demo` is a one-sentence echo of the topic, the outliner fixture
regressed. If `task table` prints `yes` on researcher or verifier, the
fence regressed. If length is under 2000, the floor regressed.

## Commit-msg rule

Every commit in this repo still references an issue. The hook is
`hooks/commit-msg`. Use `Refs #285` for leftover #285 work, `Refs #297`
for charts. A docs commit with no issue number fails `worklog-invariants`
on pull_request (that is why #284 went red the first time).
