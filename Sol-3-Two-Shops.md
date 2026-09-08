# Sol 3. Two shops, same job

Operator handoff, 2026-09-05. The repo is the source of truth for code. This
page is the room conversation: why the Agent SDK port and the Deep Agents
port differ, which queue is better, whether both use the second brain, and
a person-by-person walk of Deep Agents.

The loop spec and how to run it still live on [[Sol-3-White-Paper-Loop]].
House style for the prose lives on [[Sol-3-White-Paper-Style]].
Scout-before-outline on a cache miss is [#367](https://github.com/RichardHightower/reliable-agentic-lab/issues/367).
Resume granularity is [#360](https://github.com/RichardHightower/reliable-agentic-lab/issues/360).

Python is the floor manager in both shops. Nobody searches who is supposed
to write. Nobody writes who is supposed to judge. They **copy the floor
plan, they do not share a kitchen.** Duplication is the point.

---

## Why they are different

The workshop says copy the file, do not import. Two harnesses, two shops,
same doctrine. Not two competing research algorithms. If they imported a
shared pipeline, you would only be testing one harness.

They duplicated corpus pack, source policy, RKC claims, maker/checker, the
three exits (done / cost / max turns), librarian, outline judge + editor,
verifier, writer, diagrammer, chartist. Then each shop built the **day's
queue** in the shape that harness likes.

| | Agent SDK | Deep Agents |
| --- | --- | --- |
| Body | Parent asks a **named subagent** one turn at a time | Parent invokes a **compiled role graph** with a locked write drawer |
| After the TOC stamps | Research **and write** section 1, then 2, then 3 | Research **every** question, verify, bind, **draw**, then write the book |
| Numbers | Registry grows as each chapter finds URLs | Shelf numbered from the ledger **before** anyone writes |
| Pictures | After chapters (writer often never saw them) | Before prose |
| Length | Advisory as of [#366](https://github.com/RichardHightower/reliable-agentic-lab/pull/366) | Advisory since [#294](https://github.com/RichardHightower/reliable-agentic-lab/pull/294) |

SDK commits to chapters, then hunts each chapter. DA lists questions, hunts
the field, then writes. That queue, plus soft length and numbers-before-write,
is why DA already has a gist and SDK spent thirteen live runs on section 1.
Not because Sonnet is smarter in LangChain.

---

## Which is better

**For finishing a paper: Deep Agents' queue is better.** Search → number →
draw → write is the order that does not grade a writer on input they were
not handed.

**For resume and spend: SDK's per-section loop is the better idea** (don't
fetch section 5 until section 4 stamps) — except the skip key still glues
findings to prose ([#360](https://github.com/RichardHightower/reliable-agentic-lab/issues/360)),
so a failed draft re-pays Perplexity. DA already keeps accepted sections
and per-question ledger rows.

**For teaching the harness: they are supposed to be different.** If you
merge the queues, you no longer have two ports. You have one port with two
adapters.

Do not pick a winner by "which SDK." Pick by **queue**. The SDK shop should
keep copying DA's *order* (figures and numbers before prose, length as a
note) and keep its own *body* (named subagents). That is parity. It is not
"make them the same binary."

---

## Do they both use the second brain?

Yes. Same copied `corpus.py`. The packer runs first in both. The second
brain is a **local cache**, not the universe the paper has to live in.

- Fat cabinet: use it. Do not call Perplexity for a fact already on the shelf.
- Empty or thin cabinet: thinner briefing, still run. Fetch later.
- Missing brain is a note, not a failed day. Nothing in the pack is treated
  as verified.
- Both can ingest the finished paper's claims back into the cabinet.

`corpus_fit` on the outline judge is a **contradiction** check against the
pack, not a density check. A thin pack is not a fail. Research has not run
yet.

Neither shop scouts before the outline today. Empty pack → the outliner is
told to plan from the topic string. Perplexity runs later. A briefing scout
on a miss is the change in
[#367](https://github.com/RichardHightower/reliable-agentic-lab/issues/367).

The existing `is_scout_candidate` in `source_policy.py` is a different
scout: after a Perplexity pass it may add a `docs.*` / `learn.*` host to
the allowlist. It does not brief the outliner.

---

## The people, side by side

Same badges on the doors. Different bodies and a different queue.

**Agent SDK** is a dispatcher. The manager calls a named person
(`research-outliner`, `research-writer`, …) for one turn, takes the JSON,
puts the file on disk, calls the next person.

**Deep Agents** is a set of compiled teams. Write tools are locked to that
person's drawer (`paper/**` vs `evidence/**`). No general-purpose helper
who can wander the building. The outline **editor** gets Opus; the planner
gets Sonnet.

### Morning — the cache

Both: packer opens the cabinet, writes `corpus/brain-pack.md`. Same person,
copied code.

### Planning

**SDK — plan the book, then go find facts.** Outliner draws the TOC
*before anyone searches*. Outline judge, four rows. Fail → outline editor,
up to 14 rounds. Stamp. Then librarian names hosts from those headings.
Then, one section at a time, the researcher fills it.

**Deep Agents — list the questions, fetch the field, then bind the book.**
Planner writes `plan.json` (questions, draft chapters, figures). Python
turns that into a TOC and the **same four-row judge + editor** stamps it
*before search*, same as SDK. Then librarian, then researcher answers
**every** question, then verifier, then a second "outline" that **binds
claims to sections**. Diagrams happen **before** anyone writes prose.

So DA *does* freeze a TOC before search. The split is what happens after
the stamp: SDK hunts and writes per chapter; DA hunts the whole field,
then writes.

### Who may we quote

Both: librarian proposes, Python admits (`source_policy`, copied).
Vendor-docs seed if the librarian shrugs. Perplexity only on the admitted
list. Cache hit still skips the runner. Wikipedia, Medium, cable news stay
out.

Chicken-and-egg in both: librarian wants headings, outliner wants sources,
neither searches. Scout briefing (#367) is the proposed break.

### Research and writing

**SDK — one section is a mini-paper.** Researcher (cache, then Perplexity)
→ gap pass → verifier → numbering clerk (append-only registry) → writer →
Python's ruler → editor if red → section judge if green → ledger stamp.
Then section 2. Diagrammer waits until all sections are stamped. Length is
a note (#366). Paper still needs 2,000 words.

**Deep Agents — gather, draw, then write the book.** Search fills the
ledger. Verify. Bind. Diagrammer, chartist, then writer. Writer is handed
figures that already exist and numbers already assigned. Length has been a
warning since #294. A section that already passed its gate is kept on
retry.

### Citations

The lie: section A's `[1]` is not section B's `[1]`. Assemble by URL order
and the bibliography lies while every gate stays green.

- **DA:** number once, from the ledger, **before** write.
- **SDK:** sources are discovered per section, so a **registry file**,
  append-only, resume-safe (#355, then #357 so every consumer actually
  reads it). Unreadable file stops the run rather than renumber.

Copy the idea. Do not import the module.

### Resume

Both: skip if the output file exists.

SDK hole (#360): a section that researched but did not stamp still sends
the researcher out again. Run 13 was the first resume-over-clone, by hand.

DA: first stage that is not complete; per-question ledger rows skip search.

---

## Deep Agents, person by person, action by action

Each stage has a **gate** that does not ask a model whether the work is
good. Retry uses the gate's complaint. Stall on a repeated signature.
Dollar cap checked between stages.

### 0. Packer (`stage_corpus`) — no model

Opens the second brain. Writes `corpus/brain-pack.md` / `.json`. Missing
root = a note. Fewer than ten hits sets `corpus_thin`. Then the models may
speak.

### 1. Planner (`stage_plan`) — role `planner`

Writes `plan.json`: title, audience, research questions (what would answer
each), planned sections, planned figures. Python `plan_gate`: enough
questions, not a lookup.

Still in this stage, before anyone searches:

- Python turns the plan into a TOC (`outline_from_plan`).
- **Outline judge** (`outline_judge`): flow, completeness, titles,
  corpus_fit.
- Fail → **outline editor** (`outline_editor`, Opus): fewest edits, don't
  re-plan. Up to 14 rounds. Re-planning is how you hover.
- Stamp `outline.approved.json`. Optional human `--approve`.

### 2. Librarian (`stage_sources`) — names hosts, no search tool

Reads topic + headings + pack. Proposes ≤20 domains. **Python admits.**
Failure keeps the vendor-docs seed. Never a stop.

### 3. Researcher (`stage_search`) — role `researcher`, once per question

For each question in the plan:

- If the ledger already has a finding with claims, **skip**.
- One special question (the three exits in *this* repo) is answered from
  the files, not the web.
- Otherwise: **one** filtered Perplexity call. Returns answer, sources,
  claims.
- Python drops URLs off the list, writes source / claim / finding into the
  **evidence ledger**, **saves after every question**.

`search_gate`: important questions have claims.

### 4. Verifier (`stage_verify`) — role `verifier`

Shakiest claims first, capped. Each gets a second source. They report
`agreed / disagreed / not_found`. They do not decide truth; Python
`corroborate`s. Contradicted claims will not be handed to the writer.

### 5. Binder (`stage_outline`) — role `writer`, but not prose

"Here are the usable claims. Bind each section to the claim ids it may
use." Python `outline_gate`: every body section names claims that exist.
Abstract and references stay unbound on purpose.

### 6. Diagrammer (`stage_diagram`) — role `diagrammer`

One figure at a time, mermaid or plantuml. Python renders (imagen).
Retry redraws only the rejected figure. No figures planned → skip.

### 7. Chartist (`stage_charts`) — role `chartist` specs; Python plots

No rows → skip that chart. Model does not touch pixels. Must not invent a
number.

### 8. Writer (`stage_write`) — role `writer`

Python has already numbered every source in bibliography order, listed
this section's numbered claims, and listed figures that exist. Writer
writes one section. References skipped (generated). A section that already
passed is kept. Length is `hard=False`. Cite by number.

### 9. Reviewer (`stage_review`) — role `reviewer`

Names failing **rows**. Does not say ship/retry. Arithmetic is Python's.
Fail → reviser on the named sections, not a full rewrite.

### 10. Assembler (`stage_assemble`) — no model

Stitch sections, insert figures, build references from the ledger numbers.
`cited` fail → send only the uncited headings back to revise.

### 11. Publisher (`stage_publish`) — no model

Private gist, if you asked.

**Optional packer-in-reverse:** `ingest_brain` writes this run's claims
back into the cabinet so the next paper's morning is richer.

Exits, always Python: rubric green, or dollars gone, or attempts gone.

---

## One line each

| Step | Deep Agents | Agent SDK |
| --- | --- | --- |
| Cache | Packer, same brain | Packer, same brain |
| Job sheet | Planner questions + judged TOC | Outliner judged TOC (no question-plan stage) |
| Hosts | Librarian, then **all** search | Librarian, then search **inside** each section |
| Facts | Ledger, per question, persist | `findings.json` per section |
| Bind | Writer binds claims **after** search | Claims bound by writing the section |
| Pictures | Draw, then write | Write, then draw |
| Numbers | Before the pen | Registry as URLs appear |
| Prose | All sections, keep the good ones | One section loop, then a paper cycle |
| Brain after | May ingest | May ingest |

They both read the second brain in the morning. They both send Perplexity
when the cabinet misses. They differ in **when** they are allowed to hunt
relative to when they are allowed to write. That, not the logo on the
harness, is the whole story.

Folders: `solutions/sol3_research_agent_sdk` and
`solutions/sol3_research_deep_agents`.
