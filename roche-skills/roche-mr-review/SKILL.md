---
name: roche-mr-review
description: Use when the operator asks to review a GitLab merge request on code.roche.com — a merge request URL or !number to review, picked findings to post as review notes, or the review file for the merge request's author — and when resuming such a review in a later session. Roche-specific: assumes glab authenticated to code.roche.com, NIFS tickets through the Atlassian MCP, and repositories under ~/Projects.
license: UNLICENSED
metadata:
  author: Cristian
  version: "0.4.1"
---

# Roche MR Review

## Purpose

Review one merge request the way Cristian reviews: a fleet hunts, he decides which findings
are worth the author's time, and only those reach GitLab. He is the reviewer of record —
every note goes out under his name — so nothing leaves the session that he has not picked or
approved.

You orchestrate: set up, run the gate, brief, verify, present, post. Load
**agent-fleet-orchestration** once before the first dispatch. This skill already answers its
intake gate: supervised, the spec is `ticket.md`, the base is `base_commit`, and the briefs
in `references/lens-briefs.md` replace both the pipeline-variant choice and the
code-implementation-review prompts. So the stage 1 question and the two gates below, his
picks and his satisfaction with the notes, are the only planned stops. That question is also
where he asks for the security reviewer, which the fleet skill never lets you select yourself.
The others happen only when their case arises: which of several ticket keys belong to the spec,
the `/add-dir` request, unposted notes before a later round, and a Docker lock another session
holds.

**Models.** His global instructions set them, and they win over any skill or agent
definition. Pass `model` and `effort` explicitly on every dispatch:

| Role | Model and effort |
|---|---|
| The lenses, the reviewer passes (stage 3b), the synthesizer | `sonnet` at `medium` |
| Lens 10, the solution verdict (optional) | `opus` at `medium` |
| Lens 11, the security lens (optional) | `opus` at `medium` |
| Reviewer-pass checkers (stage 3b), refuters (stage 4) | `haiku` at `max`, always |

A model or effort he asks for on this review wins over these. Record it in `meta-notes.md`
in the run directory.

## Stages

| # | Stage | Writes | Gate |
|---|---|---|---|
| 1 | Set up the run, choose the lenses | `~/.cache/roche-mr-review/<repo>-<iid>/`, `lenses.md`, `reviewer-passes.md` | **his lens choice** |
| 2 | Run the repository's gate on the MR head | `gate.md` | — |
| 3 | Review fleet: the lenses chosen at stage 1, in parallel | `ledger-NN-*.md`, `solution-verdict.md` | — |
| 3b | Reviewer passes, when `reviewer-passes.md` says they run: three in a row | `ledger-12-reviewer-pP.md`, `verdict-pP-N.md` | — |
| 4 | Synthesize, refute every Critical and Important, verify the survivors yourself | `ledger-synthesized.md`, `refute-K.md` | — |
| 5 | Present the ledger | — | **his picks** |
| 6 | Post the picked findings as review notes | `notes/`, `posted.json` | — |
| 7 | Refine the notes he asks about | — | **he is satisfied** |
| 8 | Build the developer file; do not send it | `review-mr-<iid>.md` | — |

The scripts live in `scripts/` beside this file. They need Python 3.11 or later, and the
Mac's `/usr/bin/python3` is 3.9, so run them as
`uv run -q --no-project --python 3.13 python -B ~/src/agent-skills/roche-skills/roche-mr-review/scripts/<name>.py`
(`-B` keeps Python from writing `__pycache__` into the skills repository). Each has `--help`.
A later session resumes from the run directory: `meta.json`, `meta-notes.md`, `lenses.md`,
`reviewer-passes.md`, `gate.md`, the ledgers (with their *Uncertain* lines), `verdict-*.md`,
`solution-verdict.md` and `refute-*.md` carry the review, and `posted.json` says what is live.
In stage 3, dispatch only the lenses `lenses.md` lists as running that have no complete ledger
(for the solution verdict, no `solution-verdict.md`). A ledger is complete when it ends with its
*Checked and sound* list (lens 11's with its `## Verdict` section); anything else is a partial
ledger that a dead agent left, and follows the partial-ledger rule in stage 3. In stage 3b,
resume at the first pass without a complete ledger; for a pass whose ledger is complete,
dispatch only the checkers whose verdict file is missing. With no `lenses.md`, ask the stage 1
question before dispatching anything; with no `reviewer-passes.md`, settle it from the MR's
size and tell him. When `meta-notes.md` does not record `ticket.md` as complete, materialize
the ticket again before any dispatch.

Every repository has an entry in `references/repository-facts.md`: its stack, its gate, its
structure document and its traps. For a repository with no entry, read its CLAUDE.md,
README, justfile and layout, propose an entry to him, and add it once he agrees.

### 1. Set up

Given only `!<iid>`, build the URL from the repository's entry in
`references/repository-facts.md`: `https://code.roche.com/<project path>/-/merge_requests/<iid>`.
Ask him which repository when it is unclear.

`setup_review.py <MR URL>` fetches both branches, puts a detached worktree on the MR head at
`<run>/wt` (the operator's own checkout is never touched), and writes `meta.json` and
`mr-description.md`. It takes the ticket key (`NIFS-<n>`) from the MR title, source branch
or description, in that order, and prints any other keys it saw: ask him which of them
belong to the spec. Pass `--ticket <KEY>` when none carries it.

**A later round.** Rerun `setup_review.py` after the author pushes: it moves the worktree to
the new head and keeps `notes/` and `posted.json`. Reviewing the new head is a new round in
the same run directory. Before its gate, move `gate.md`, `lenses.md`, `reviewer-passes.md`,
`ledger-*.md`, `ledger-*.md.partial`, `verdict-*.md`, `solution-verdict.md`, `refute-*.md` and
`review-mr-<iid>.md` into `<run>/round-<N>/`, where N counts the rounds already done, and choose the lenses again
from the new head's diff (the stage 1 question): the push may have changed what the MR
touches, and the solution verdict graded the old head. Fill
the synthesizer's `{FIRST}` with one more than the highest finding number in `posted.json` or `notes/`, compared as numbers, so no new finding takes a posted
finding's number and `post_notes.py` never updates a live note with a new finding's text.
Materialize the ticket again (the stage-1 steps below), overwriting `ticket.md`: comments
added since the last round often settle what the push changed. Before the new round, ask
him about any `notes/NN.md` with no `posted.json` entry: post it
or delete it. A note already posted is edited or withdrawn only on his word.

The run directory must be shared with the session, because the lenses write their ledgers
there. When `~/.cache/roche-mr-review` is not among the session's working directories, ask
him to run `/add-dir ~/.cache/roche-mr-review`. The directory is under `$HOME`, so Colima
mounts the worktree into Docker.

Materialize the ticket into `<run>/ticket.md`, verbatim, with the Atlassian MCP (cloudId
`3ccaad2c-2e75-4a7c-b9aa-c3eddcd6a020`, as markdown): `getJiraIssue` with view `evidence`
for the summary, description, subtasks, links and parent, then every comment with
`listJiraIssueComments` through `executeRead`, paging until the last page. `getJiraIssue`
reports only how many comments there are, and decisions are often agreed in comments. The
server's name changes between sessions, so find the tools by searching for `getJiraIssue`.
With several keys in the spec, materialize each. When the ticket has a parent, add the parent's
description: open questions and design decisions often live there and nowhere else. With no
ticket key, the stage 1 question asks him for the spec: a key is materialized as above, and
text he pastes goes verbatim into `ticket.md`. With none at all, lens 07 judges contract and
migration only, and the ledger says so. Once `ticket.md` is written in full (every comment
page read), record `ticket.md complete` in `meta-notes.md`.

**Choose the lenses.** Every lens is a full agent, so a lens runs only when this MR gives it
something to read. Recommend the set from the file list (`git -C <run>/wt diff --numstat
<base_commit> HEAD`), with a grep of the diff where a row below needs one; reading the whole
diff for this costs more than the lens it would save. Start from 01 to 08, plus 09 when the
stack row says so, and drop a lens only when its row says so, with one line of reason for each
drop. When the file list does not settle a lens, keep it.

| Lens | Recommend dropping it only when |
|---|---|
| 01 logic | the MR changes no production code. A red gate puts it back (stage 3): its gate failures are lens 01's findings |
| 02 performance | the MR changes no production code that loops over a collection, queries, allocates, takes a lock, does I/O or async work, or migrates persisted state |
| 03 SRP and architecture | the MR changes no production code |
| 04 style, naming, constants | the MR changes no code, production or test |
| 05 tests | the MR changes no code. Never because no test file changed: the missing test is its finding |
| 06 docs | never: the documentation the MR should have changed is its finding |
| 07 ticket, migration, contract | none of its three sections applies; they are chosen one by one. The requirements table (1) runs when there is a spec; with no ticket key, recommend keeping it, because this same question asks for the spec, and drop it only when he answers that there is none; migrations (2) when the diff changes persisted state (database schema, on-disk files, caches, config formats), contract (3) when the diff touches proto files or RPCs, wire keys, CLI flags, socket paths, environment variables, job types, or anything another repository consumes |
| 08 safety and security | the MR changes no production code and no dependency manifest or lock file |
| 09 Rust idioms | the stack row says no, or the MR changes no Rust code |

**The security lens (11) is optional and runs only on his yes.** It is one `opus` dispatch of
`generalistic-security-expert`, a deeper hunt than lens 08's: it traces attacker-controlled
input to the operations it reaches and challenges every candidate before reporting it. Say in
one line what in the diff it would examine (new or changed gRPC handlers or socket endpoints,
peer and privilege checks, input from the network, files or other processes, file paths,
`unsafe` and FFI, signature checks, secrets, deserialization) or that the diff has none of
these, and ask. Your recommendation is not his yes.

**The solution verdict (lens 10) is optional and runs only on his yes.** It judges whether
the MR's approach as a whole is the best way to do what the ticket asks. It files no findings:
it grades the solution 1 to 5 (5 perfect, 4 excellent, 3 good, 2 acceptable, 1 bad) and lists
optional improvements. Ask whether to run it, saying it costs one `opus` dispatch.

**The reviewer passes (stage 3b) follow the MR's size.** Count the added lines with
`git -C <run>/wt diff --numstat <base_commit> HEAD -- . ':!*.lock' ':!docs/'`, summing the
first column (a binary file's `-` counts 0): lock files and documents would inflate it. Under
2000 the review gets no passes, at 2000 or more it gets all three: in his past reviews they
found something worth posting almost only on the largest MRs. This is not a question, and his
word overrules it either way.

Ask once, in one AskUserQuestion call: the recommended lens set with the reason for each drop
(options: the recommended set, and every lens of 01 to 09 that the stack has; the security
lens and the solution verdict are separate questions, so neither option includes them; he may
type his own), the security lens, the solution verdict, and the spec when setup found no
ticket key. The dialog may be all he sees, so state the reviewer passes' outcome, with the
line count, in the lens question's text. The `/add-dir` request is not part of it: make it
before the ticket is written. He may add or drop any lens, and his answer is the set.

Write `<run>/lenses.md` with one line per lens from 01 to 11, in this shape (an excerpt):

```
01 logic: runs
02 performance: does not run — the MR changes only tests
07 ticket-migration: runs — sections 1 3
10 solution-verdict: runs
11 security: does not run — he said no
```

and `<run>/reviewer-passes.md` with the first line exactly `Reviewer passes: run` or
`Reviewer passes: skip`, then one line with the added-line count or his word.

### 2. Gate

Run the gate that the repository's entry in `references/repository-facts.md` names, once,
yourself, from `<run>/wt`, with any preparation the entry lists (fixtures, a build cache of
its own). No lens builds or tests anything: they all read `gate.md`.

When the gate uses Docker, follow the Docker rule in `references/repository-facts.md`: take
the shared lock, note the containers already there, run in the background, and end the
session in the same turn. A cold gate under emulation can outlast the Bash tool's 10-minute
foreground limit.

Write `<run>/gate.md`: the exact command, the head commit it ran on, the exit status of every
step (and which steps never ran, when the entry's gate stops at the first failure), and for
a red gate every failing step with its failing test ids or diagnostics, verbatim. When the
gate cannot run here (no entry, Docker unavailable, the entry says not runnable), write that
in `gate.md`: the review is static, and everything you present says so.

### 3. Review fleet

When `gate.md` shows a red gate and lens 01 does not run, set it to run in `lenses.md` (reason:
red gate): its brief is the one that turns gate failures into findings. Then dispatch the
lenses `lenses.md` lists as running in one message, each with its brief from
`references/lens-briefs.md`. Between them 01 to 08 cover his hunt list, 09 (Rust idioms) is
learning feedback for the author, and their shared preamble carries his scope rule: **new or
changed code only**, never pre-existing code. A finding that breaks that rule is dropped in
stage 4.

Fill the briefs from the repository's entry: its stack row (from the stack table below), its
structure document, and its facts.

The solution verdict writes `<run>/solution-verdict.md` and no ledger, so the reviewer passes,
the checkers, the synthesizer and the refuters never see it, and only the stage 5
presentation waits for it. When it dies or writes no file, re-dispatch it once, then tell him
it is missing. The security lens writes `ledger-11-security.md` in its own format, and the
synthesizer translates it.

When a lens died or wrote no ledger, move any partial ledger it left to
`ledger-NN-<slug>.md.partial` (rust-code-reviewer and the security agent will not write over
an existing file) and re-dispatch that lens once before the reviewer passes and the
synthesizer. When it fails again, the review goes on without it and the headline names the
missing lens.

### 3b. Reviewer passes

Only when `reviewer-passes.md` says they run. Once every dispatched lens has its ledger, run
three passes in a row, P = 1, 2, 3, each with the pass and checker briefs in
`references/lens-briefs.md`. A pass is one `{REVIEWER_AGENT}` hunting only what no earlier
ledger or pass names; then one checker per finding of that pass, all in one message, on
`haiku` at `max`. The next pass starts once every checker of the previous one has written its
verdict. A pass that dies follows the partial-ledger rule above. A checker that writes no
verdict is re-dispatched once; when it fails again, write `verdict-pP-N.md` yourself with the
verdict UNCHECKED and that reason, and the finding reaches the synthesizer unchecked.

### 4. Synthesize, refute, verify

Once every dispatched lens has its ledger, and the three reviewer passes with their verdicts
when they run, dispatch the synthesizer brief.

Then dispatch one refuter per Critical and Important finding numbered `{FIRST}` or above in
`ledger-synthesized.md` (never one under *Posted in earlier rounds*: those are already
decided and live on GitLab, and never a *Security context* entry: it has no number), all in one message, each on `haiku` at `max`, with its own
`<run>/refute-K.md` (K is the finding's ledger number) and the refuter brief from
`references/lens-briefs.md` that fits the finding. A reviewer-pass finding a checker CONFIRMED
gets its refuter too: the checker never judges severity. A refuter that writes no file is
re-dispatched once; when it fails again, the finding stays at its severity with an
*Uncertain* line saying no refuter could check it.

| Finding | Brief |
|---|---|
| SRP, architecture, naming, constants/enums, style; a tests finding about how a test is written (placement, naming, shape, shared state, magic values) | rule-finding brief |
| everything else, including a tests finding that a promised behaviour is untested or that a test asserts the wrong thing | behaviour brief |

The behaviour brief would refute a rule finding for having no wrong behaviour, and the rule
brief would refute a coverage finding for breaking no rule.

Read each REFUTED and LOWER verdict against the cited lines before you act on it. When its
evidence is only that the refuter could not verify the claim (a race, a cancellation path,
an FFI lifetime: things a refuter cannot build or run), keep the finding at its severity,
present it as uncertain, and add the line `**Uncertain:** <why>` to it in
`ledger-synthesized.md`. Otherwise a REFUTED finding moves to the ledger's *Dropped* section
with the refuter's reason, and a LOWER one takes the severity the refuter shows.

A finding only lens 09 found that is still filed as rust-idiom is Minor or Nit, so no
refuter sees it; a real bug it found is filed under logic and gets its refuter like any other. Before presenting, read
every finding whose fix ends `Compiles: unsure`: when the snippet is sound, delete that line;
otherwise fix the snippet, or add an *Uncertain* line saying what the compiler may reject and
delete the `Compiles` line.

Then read the cited lines of every surviving Critical and Important finding yourself, and, on
a later round, the citation in every posted finding's *On the new head* line: the fleet is
cheap, and a false positive posted on a colleague's MR costs him credibility. A
finding you cannot confirm goes to him as uncertain, never as fact, with the same line.

### 5. Present — gate

Present in this order. When the solution verdict ran, `solution-verdict.md` verbatim. On a
later round, then the posted findings, one line each with their *On the new head* status, so
he can say which threads to answer or resolve, and then, one line each, this round's findings
that carry a *Declined earlier* line: he has passed on them once. Then the rest of this
round's findings as below.

Show the Critical and Important findings in full (Finding N — Severity — title, Where, Impact,
Description, Recommended fix), then one table row per Minor and Nit (number, severity,
category, title, anchor), one line per Critical or Important finding the refuters or a
reviewer-pass checker dropped (title and the reason, so he can disagree), the ledger path, the
gate result, the lenses and lens 07 sections that did not run with the reasons, and the
static-review caveat when it applies, and, when lens 09 ran, its *Done well (Rust idioms)*
list (it reaches the author only if he asks for it as a general note; the solution verdict
is the same, posted with `glab api`, because `notes/` and the developer file hold ledger
findings only). Every finding keeps its exact `file:line` and
quoted line, explained in plain words; he rejects unexplained jargon.

When the ledger has a **Security context** section, show it in full under its own heading,
flagged as what it is: weaknesses in code this MR did not introduce, and the security lens's
open questions. Its entries carry no finding number and are never posted, because a note on
the MR would publish a hole in code that is already deployed. When a pick names one, say so
instead of posting it. An entry marked *seen in round R* gets one line, not the full entry.

Flag every finding that carries `**Pre-existing weakness:** yes`: it is a path this MR opens
or widens into a weakness that was already deployed.

Record `round <N> ledger presented, head <short sha>` in `meta-notes.md`, N counting this
round from 1. Then stop.

His picks come as a severity class ("all critical + important"), numbers ("1 3 5 6"),
categories ("all SRP, all docs"), or a mix. Record them in `meta-notes.md`. A category pick
matches the ledger's **Category** field exactly. A finding whose content fits the named class
but whose category differs (test constants filed under tests, a placement issue filed under
architecture when he said SRP) is not posted: name it in the post report as "possibly also
in that class" and let him add it.

A class or category pick never includes a posted, a declined-earlier, an *Uncertain* or a
*Pre-existing weakness* finding: those are posted only when he names their number. A severity-class pick leaves out
rust-idiom findings too; he picks those by category or number. A posted finding is never posted
again: its number in his answer names its thread (stage 7).

### 6. Post

Write one file per picked finding, `<run>/notes/NN.md`, where NN is the ledger number:

```
---
finding: 4
path: core/src/application/plan.rs
line: 185
---
**Important — a plan whose TTL expired is still applied**

**Impact:** …

**Description:** …

**Recommended fix:** …
```

`path` and `line` come from the finding's Anchor; leave both out when the Anchor is `general`.
Notes are English, dev to dev, in plain words, with the severity in the title (and the
category in parentheses when the title does not make it obvious). The ledger's machinery stays
out of GitLab: no lens names, no "found by", no "Finding N". The developer has no ledger, so
point at other places as `path:line`. A note for an *Uncertain* finding says in its
Description, in one plain sentence, what could not be confirmed; add the same sentence to the
finding's Description in `ledger-synthesized.md`, because the developer file drops the
*Uncertain* line. A note for a *Pre-existing weakness* finding describes only what this MR
changes (the path it opens or widens and how to close it there), never how to exploit the
old weakness.

A rust-idiom note, or a note for a merged finding that carries an idiom explanation, is learning feedback: at
most two short paragraphs explaining the idiom (with C++ analogies where they help), then
the before/after snippet. A Nit is a few lines.

Run `post_notes.py <run>`, a dry run that prints where each note will land and preflights
every body against GitLab's markdown endpoint. Read the plan, then run
`post_notes.py <run> --post`. Any line of a file the MR changes lands inline, added or
unchanged alike; a line in a file outside the diff becomes a general note prefixed with its
`path:line`. The script refuses new anchored notes when the MR head moved since setup, and
records what is live in `posted.json`, so a rerun skips unchanged notes and updates edited
ones in place.

The preflight creates nothing. A gateway in front of GitLab can answer a body that looks like
SQL injection with an HTML 403 instead of a GitLab error; the script reports which lines it
blocks, and you reword those lines, never retry the same body.

Report a table of finding → where it landed (inline or general), any "possibly also"
findings, and the MR link.

### 7. Refine — gate

He reads the notes and asks for changes. Edit `notes/NN.md` and rerun `post_notes.py <run>
--post`: it updates those notes in place. When a change alters what a finding says rather than
its wording, make the same change in `ledger-synthesized.md`, so the developer file agrees
with GitLab.

When he withdraws a note, delete it on GitLab (`glab api --hostname code.roche.com --method
DELETE projects/<project_id>/merge_requests/<iid>/notes/<note_id>`, the id from
`posted.json`), then drop its `posted.json` entry and its `notes/NN.md`: the developer file
is built from `notes/`.

When he asks to answer a thread, draft the reply, show it, and post it only on his yes:
`glab api --hostname code.roche.com --method POST projects/<project_id>/merge_requests/<iid>/discussions/<discussion_id>/notes -f body=<reply>`.
To resolve one:
`glab api --hostname code.roche.com --method PUT "projects/<project_id>/merge_requests/<iid>/discussions/<discussion_id>?resolved=true"`.
The `discussion_id` is in `posted.json`. Leave its `notes/NN.md` and `posted.json` entry
alone.

### 8. The developer file — not sent

`build_final_markdown.py <run>` writes `review-mr-<iid>.md`: only the findings that have note
files, taken from the synthesized ledger, renumbered 1..N, with the Anchor, Found by, Declined earlier, Uncertain and Pre-existing
weakness lines dropped. A
warning about an unresolved "Finding N" reference means an edit by hand. On a later round,
pass `--leave-out` with the posted findings whose *On the new head* line says fixed.

Sending it to the developer is **disabled**: never send it, over Teams or anything else.
Give him the file's path; he sends it himself if he wants to. Sending over Microsoft Teams
will be added to this stage later.

When he closes the review, remove the worktree with
`git -C <repository> worktree remove --force <run>/wt` (the review never edits it, and
`--force` also takes any untracked file the gate left that is not gitignored), and any
build cache the repository's entry says the gate created for this run. Tell him of any
shared image the gate rebuilt from the MR's files (the entry names them). Keep the run
directory: its notes and `posted.json` still allow later edits.

## Stack table

| Stack | `{STYLE_SKILL}` | `{TEST_SKILL}` | `{ARCHITECTURE_LINE}` for lens 03 | `{REVIEWER_AGENT}` | Lens 09 |
|---|---|---|---|---|---|
| Rust | rust-code-style | rust-testing | Load rust-design-principles (single responsibility), rust-hexagonal-architecture and rust-project-structure: dependencies point inward, ports hold traits only. Where the repository's structure document says otherwise, it wins. | rust-code-reviewer | yes |

For any other stack, ask him which skills and reviewer agent apply, and add a row once he
agrees, with `yes` or `no` in the Lens 09 column.
