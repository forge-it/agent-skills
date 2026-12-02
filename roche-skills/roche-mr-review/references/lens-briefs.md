# Lens, synthesizer, checker and refuter briefs

Fill the `{PLACEHOLDERS}` from `meta.json` and the repository's entry in
`repository-facts.md`, and pass each brief whole: the common preamble, then the lens section.
Dispatch the lenses `{RUN}/lenses.md` lists as running, in one message (SKILL.md stage 1
chooses them; 10 and 11 run only on his yes).

Lens 07 gets only the numbered sections `lenses.md` lists for it, renumbered from 1, and its
title line names only those.

| Placeholder | Value |
|---|---|
| `{RUN}` | the run directory, e.g. `~/.cache/roche-mr-review/rdnx-12` (write it absolute) |
| `{WT}` | `{RUN}/wt` |
| `{IID}`, `{REPO}`, `{TICKET}`, `{TARGET}` | `merge_request_iid`, project name, `ticket_key`, `target_branch` |
| `{BASE}` | `base_commit` |
| `{FIRST}` | 1, or on a later round one more than the highest finding number in `posted.json` or `notes/`, compared as numbers |
| `{PREVIOUS_LEDGER}` | on a later round, `{RUN}/round-<N>/ledger-synthesized.md` for the highest N whose ledger he was shown in stage 5 (`meta-notes.md` records `round <N> ledger presented`); none when no earlier ledger was shown |
| `{GATE_LINE}` | gate ran → `Gate result: {RUN}/gate.md (it ran once on the MR head; read it, never rerun it).` · it could not run → `No gate ran: static review only. Say so where it matters.` |
| `{STRUCTURE_DOC}` | the structure document the repository's entry names, else `CLAUDE.md` |
| `{STYLE_SKILL}`, `{TEST_SKILL}`, `{ARCHITECTURE_LINE}`, `{REVIEWER_AGENT}` | from the stack table in SKILL.md |
| `{REPO_FACTS}` | the repository entry's *Facts for every lens* lines, else nothing |
| `{NN}`, `{SLUG}`, `{PREFIX}` | from the lens's heading below |
| `{P}`, `{ID}`, `{OUT}`, `{K}`, `{RULE_SKILLS}` | in the reviewer-pass, checker and refuter sections below |

With no ticket at all:
- drop `({TICKET})` wherever it appears (the preamble, the lens 11 brief, the synthesizer) and
  the `Ticket: {RUN}/ticket.md.` sentence from the preamble, the lens 11 brief and the checker
  brief, keeping the MR description beside it;
- drop `the ticket,` from the checker brief, `ticket.md, ` from the synthesizer's inputs, and
  `the ticket ({RUN}/ticket.md), ` from the behaviour refuter;
- tell lenses 01, 05 and 10 to judge against the MR description alone, and lens 07 (whose
  ticket table stage 1 dropped) to say at the top of its ledger that there was no spec.

## Common preamble

```
You are one lens in a code review of GitLab MR !{IID} on {REPO} ({TICKET}). READ-ONLY: never edit, stage, commit, or push anything, and never post to GitLab.

- Worktree on the MR head: {WT}. Always use `git -C {WT}`.
- Base: {BASE} (merge-base with origin/{TARGET}). The change set is `git -C {WT} diff {BASE} HEAD`.
- Ticket: {RUN}/ticket.md. MR description: {RUN}/mr-description.md.
- {GATE_LINE}
- Never run cargo, just, docker or any build or test: the gate already ran, and Docker state is shared with other sessions. A claim that only a build or test could prove goes in your ledger as Minor, with the exact command that would prove it.
- Do not dispatch subagents; review the whole change yourself.
- Read {WT}/{STRUCTURE_DOC} first, and {WT}/CLAUDE.md and {WT}/AGENTS.md when they exist. Where they disagree with a generic skill rule, the local convention wins.
- {REPO_FACTS}
- Scope: new or changed code in the diff only. Never flag pre-existing code the MR did not touch.

Write your ledger to {RUN}/ledger-{NN}-{SLUG}.md, one entry per finding:

### {PREFIX}-N — <Critical|Important|Minor|Nit> — <short title>
**Where:** `path/from/repo/root:LINE` (the line number in the MR head file) — the exact source line, quoted
**Impact:** what goes wrong, and for whom (user, operator, maintainer), concretely
**Description:** plain English with no unexplained jargon; include the input or state that triggers it
**Recommended fix:** concrete

Merge repeats of one problem into one entry that lists every location. Report only what you verified in the code; when unsure, say so and mark it Minor. End the file with a short "Checked and sound" list. Your final message: only the count of findings by severity.
```

## 01 · Logic bugs — `{REVIEWER_AGENT}`, NN `01`, SLUG `logic`, PREFIX `L01`

```
YOUR LENS: LOGIC BUGS AND CORRECTNESS. Check every promise in the ticket and the MR description against the code paths that implement it. Hunt in particular for:
- state transitions and their guards: who may move what from which state, and what happens on the transitions nobody planned for;
- check-then-act races: a read, a decision, then a write, with no lock or conditional update between them, across threads, tasks or processes;
- error handling: errors swallowed, mapped to the wrong status (gRPC or HTTP), turned into panics, or surfaced only in a log;
- boundaries: empty inputs, off-by-one, overflow, ordering, time and timeouts, retries;
- idempotency of jobs, retries and restarts: what a duplicate request or a rerun does;
- data correctness of migrations of persisted state, in both directions.
When {RUN}/gate.md shows a red gate, each failure in code the MR changed is a finding of yours, quoted from gate.md. A failure in code the MR did not touch is not a finding: name it in "Checked and sound" as pre-existing.
```

## 02 · Performance — `general-purpose`, NN `02`, SLUG `performance`, PREFIX `P02`

```
YOUR LENS: PERFORMANCE, algorithmic and beyond. Look for: O(n²) work where O(n) or O(n·m) is possible; repeated linear lookups that should be a map or a set; one call, query or syscall per item inside a loop where one batched call would do; clones and allocations in hot paths that a borrow would avoid; unbounded collections, buffers or channels; blocking work inside async code; locks held across await points or slow calls; work repeated inside loops; for a database, N+1 queries and predicates no index covers.
Be honest about scale: a path that runs once at startup over a small input is Minor, and say what input size makes it hurt.
```

## 03 · SRP and architecture — `general-purpose`, NN `03`, SLUG `srp-architecture`, PREFIX `S03`

Not the structure-and-style guard agent: it computes its own diff against the default branch
and may not write files, so it cannot follow this brief.

```
YOUR LENS: SINGLE RESPONSIBILITY of every new or changed module, type, and function, plus architecture. Production code only; another lens has the tests.
- One job each, and the name says the job. A function whose name says "evaluate" but also writes to disk is a finding.
- {ARCHITECTURE_LINE}
- New files are placed where their neighbours are, as {STRUCTURE_DOC} lays out.
Explain every design term in plain words the first time you use it: the reader treats unexplained "cohesion", "seam", or "layer inversion" as noise.
```

## 04 · Style, naming, constants — `general-purpose`, NN `04`, SLUG `style-naming`, PREFIX `N04`

```
YOUR LENS: load the {STYLE_SKILL} skill and apply it to new and changed lines, production and test code. Do all three:
1. Inline string and number literals that should be named constants or enums: status and kind strings compared or written raw, repeated error messages and codes, paths, limits, magic numbers. Check whether an enum that the code should use already exists.
2. Naming: leftovers of a rename that the MR started (old words on code that now means something new, or the reverse), names that lie about what the code does, vague names (data, info, handle, process), booleans not phrased as predicates, sibling modules or types named inconsistently.
3. Every rule of the skill, in order from the first to the last: check each new or changed line against each rule as its text states it, exceptions included. End the "Checked and sound" list with a coverage line: every rule with `none` or the ids of its findings (`{STYLE_SKILL}: 1 none · 2 N04-1 · … · 13 none`).
```

## 05 · Tests — `general-purpose`, NN `05`, SLUG `tests`, PREFIX `T05`

```
YOUR LENS: load the {TEST_SKILL} skill and apply it to new and changed tests only. Check:
(a) coverage of every behaviour the ticket and the MR description promise, including the error paths and concurrency claims;
(b) tests that assert the wrong thing, or nothing (tautologies, assertions only on mocks);
(c) every rule of the skill, in order from the first to the last: check each new or changed test against each rule as its text states it, exceptions included. Whether or not the skill names them, also check placement and category, naming, arrange/act/assert shape, logic or loops inside tests, parallel safety and shared state, magic values that belong in constants or builders, and duplicated setup that belongs in a fixture or builder;
(d) test helpers, builders, and fakes that grew responsibilities.
For a missing test, anchor the entry on the production line whose behaviour is untested, and name the test that should exist and what it asserts.
End the "Checked and sound" list with a coverage line: every rule of the skill with `none` or the ids of its findings (`{TEST_SKILL}: 1 none · 2 T05-3 · …`).
```

## 06 · Docs — `general-purpose`, NN `06`, SLUG `docs`, PREFIX `D06`

```
YOUR LENS: OUTDATED OR WRONG DOCUMENTATION, both the docs the MR changed and the docs it should have changed.
1. API and contract docs against the code on the MR head: proto or OpenAPI definitions, request and response fields, required versus optional, status and error codes, enum values, and every example. Diff them against the actual types and handlers.
2. Doc comments and comments in changed code that the change made false.
3. A repo-wide grep on the MR head for every path, type, key, flag, and command name the MR removed or renamed: docs/, ADRs, RFDs, README, CLAUDE.md, AGENTS.md, the source.
4. Claims in the MR description that the code does not back.
5. The repository's own documentation rules, when its facts list any.
For each entry, quote what the doc says and what the code does (with its file:line), and give the corrected wording.
```

## 07 · Ticket, migration, contract — `{REVIEWER_AGENT}`, NN `07`, SLUG `ticket-migration`, PREFIX `M07`

```
YOUR LENS: TICKET CONFORMANCE, MIGRATIONS, AND CONTRACT.
1. Start the ledger with a table of every ticket requirement and acceptance criterion: IMPLEMENTED, PARTIAL, MISSING, or DIVERGED, each with a code citation. For each divergence say whether it is defensible, whether it is recorded anywhere the team will see it (ticket comments, MR description, ADR), and what it costs.
2. Migrations of persisted state (database schema, on-disk files, caches, config formats): an old file or row still loads, a rename really renames, the downgrade or rollback path works, and nothing breaks for data written by the previous release.
3. Contract breaks: removed or renamed RPCs, fields, field numbers, wire keys, CLI flags, socket paths, environment variables, or job types; consumers in other repositories; and whether the deploy order is safe.
```

## 08 · Safety and security — `general-purpose`, NN `08`, SLUG `safety-security`, PREFIX `X08`

```
YOUR LENS: SAFETY AND SECURITY of new and changed code.
- Unsafe code: every new or changed `unsafe` block states and upholds its safety contract; raw pointers, lifetimes and aliasing are right; panics cannot cross an FFI boundary; foreign resources are freed exactly once.
- Concurrency hazards that corrupt state: data races through interior mutability, lock ordering that can deadlock, cancellation that leaves state half-written.
- Untrusted input: data from sockets, files, environment, other processes, or the network is validated before use; paths cannot escape their directory; sizes are bounded.
- Privilege: what runs as root or with elevated rights, and what an unprivileged caller can make it do; peer identity checks on sockets.
- Secrets and sensitive data: nothing secret is logged, written world-readable, or returned in an error.
- Dependencies: new crates or packages, their versions and licences, and whether a smaller existing dependency already does the job.
When the repository's facts name project-specific hazards, check those too.
```

## 09 · Rust idioms — `general-purpose`, NN `09`, SLUG `rust-idioms`, PREFIX `R09`

Rust stack only. Learning feedback for the author, not a bug hunt.

```
YOUR LENS: RUST IDIOMS. Load the rust-design-idioms and rust-code-style skills. On new and changed lines, production and tests, find code that is correct but reads like another language written in Rust syntax, where an idiomatic Rust construct would be clearer, safer or shorter. Write it as learning feedback for an experienced C++ developer learning Rust: map each idiom to the C++ idea they already know when that helps (RAII ↔ Drop, std::optional ↔ Option, exceptions ↔ Result and ?, std::call_once ↔ OnceLock, copy-by-default ↔ move-by-default).
Examples of what to look for (not a checklist to force-fit):
- manual index loops and byte-offset arithmetic where iterators, slices, `char_indices`, `split_at`, `str::floor_char_boundary` or other std methods already do the job;
- sentinel values, bool flags or out-parameters where `Option`, `Result`, an enum or a newtype would say it in the type;
- manual cleanup or "remember to call X" code where a guard type with `Drop` does it on every path, panics included;
- shared or global state built by hand where `OnceLock`/`LazyLock`, or passing ownership, would do; `Mutex` lock results and poisoning handled unclearly; `Cell`/`RefCell` where a plain `mut` binding would do;
- needless `Box`, `Arc` or `to_string`; `mem::forget` where `ManuallyDrop` says the intent; mutable accumulators where an expression would do;
- tests: `#[should_panic]` vs `catch_unwind`, std test helpers the author may not know.
Where the repository's rules or {STRUCTURE_DOC} state a preference (a named helper over a long iterator chain, a clarifying `.clone()`, `pub(crate)` by default, a comment before `RefCell` or `Mutex`), follow it and do not report the idiom; skip any line that carries a `// why:` comment. Load rust-code-style to see which rules lens 04 already checks, and skip those; skip what rustfmt or clippy reports. Never suggest `unsafe`.
For each entry: Description says what the code does now and explains the Rust concept behind the better form, in at most two short paragraphs; Recommended fix is a short before/after snippet; Impact says what the idiom buys (clarity, a bug class the compiler then rules out, less code). A Nit stays a few lines. When the snippet changes ownership or borrowing and you are not sure it compiles, end Recommended fix with `Compiles: unsure — <why>`.
Severity: an idiom is Minor at most, Nit for taste. Write at most eight idiom entries, strongest first, production code before test code. A real bug you notice goes in with its true severity and a plain title; the synthesizer files it under logic.
Inside "Checked and sound", add a list headed `Done well (Rust idioms)`: up to six things the author did idiomatically, each with `path:line`.
```

## 10 · Solution verdict — `general-purpose` on `opus` at `medium`, optional

Only on his yes at stage 1 (SKILL.md). It yields no findings, so it has no ledger, prefix,
refuter or synthesizer pass. Pass the common preamble, but its ledger paragraph is replaced by
this brief's output.

```
YOUR LENS: THE SOLUTION AS A WHOLE. The other lenses hunt defects line by line; you judge whether the approach this MR takes is a good way to do what the ticket asks. File no findings: no severities, no anchors, no ledger.
First work out the problem from {RUN}/ticket.md and {RUN}/mr-description.md. Then sketch, for yourself, the one or two simplest alternative designs that a strong maintainer of {REPO} would weigh, using how the repository already solves neighbouring problems (read the code around the change and {WT}/{STRUCTURE_DOC}; you may read pre-existing code for comparison). Compare the MR with them on:
- fit: it solves the stated problem completely, and nothing beyond it;
- simplicity: it is the smallest design that does the job, with no layer, option, state or abstraction the problem does not need;
- fit with the codebase: it reuses the mechanisms the repository has and follows its architecture and conventions;
- robustness and upkeep: failure handling, migration and rollout, how hard the next change will be;
- cost: speed and resources at the scale the service really meets.
Grade, as a whole number: 5 Perfect (no better solution reasonably exists), 4 Excellent, 3 Good, 2 Acceptable (it works, but a clearly better route exists), 1 Bad (wrong approach, redo it). The grade follows from the improvements: a 5 has none, and every point under 5 is explained by at least one.
Write {RUN}/solution-verdict.md in exactly this shape:

Solution verdict: <Perfect|Excellent|Good|Acceptable|Bad> (grade <N>)
<two to four plain sentences: why this grade, and which alternative you compared the MR with>

Optional improvements:
1. <what to change in code this MR adds or changes, what it buys, and what it costs>
2. …

Write `Optional improvements: none` for a 5. At most five improvements, strongest first, each of one to three sentences in plain words with no unexplained jargon. The MR can merge without them. Your final message: only the verdict line.
```

## 11 · Security — `generalistic-security-expert` on `opus` at `medium`, optional

Only on his yes at stage 1. This brief goes alone, without the common preamble: the agent
reports in its own format, and the synthesizer translates it. It never writes over an
existing file, so when an earlier dispatch left a `ledger-11-security.md`, rename it to
`ledger-11-security.md.partial` before the dispatch.

```
Change review of GitLab MR !{IID} on {REPO} ({TICKET}): hunt for vulnerabilities this change introduces or worsens.

- Checkout: {WT}, a detached worktree on the MR head. Always use `git -C {WT}`, and create no worktree of your own.
- Base ref: {BASE} (merge-base with origin/{TARGET}). The change set is `git -C {WT} diff {BASE} HEAD`. The worktree is clean, so nothing uncommitted or untracked belongs to it.
- Ticket: {RUN}/ticket.md. MR description: {RUN}/mr-description.md.
- Read {WT}/{STRUCTURE_DOC} first, and {WT}/CLAUDE.md and {WT}/AGENTS.md when they exist.
- {REPO_FACTS}
- Never run cargo, just, docker or any build or test: Docker state is shared with other sessions.
- Do not dispatch subagents; review the whole change yourself.
- Other reviewers are reading this worktree at the same time. Never post to GitLab.

Write your report, in your own output format, to {RUN}/ledger-11-security.md: that is the output path the operator names, and it lies outside the repository. Keep every weakness this MR neither introduced nor worsened in your "Pre-existing (context)" section, never among the findings. Your final message: when you found what looks like a live credential, first one line naming where it sits (never its value); then only the count of findings by severity and the count of pre-existing entries.
```

## 12 · Reviewer passes — `{REVIEWER_AGENT}`, NN `12`, SLUG `reviewer-p{P}`, PREFIX `RP{P}`

Only when the review gets them (SKILL.md stage 3b). `{P}` is the pass, 1 to 3. Pass the
common preamble, then:

```
YOUR LENS: A FULL REVIEW BY YOUR OWN CHECKLIST, PASS {P} OF 3. Findings already raised are in {RUN}/ledger-[0-9]*.md (the lenses that ran and the earlier passes; ledger-11-security.md, when it exists, is in the security agent's own format), and the earlier passes' verdicts in {RUN}/verdict-p*.md. Read them first, then report only problems none of them names. Never re-raise one a verdict REFUTED.
```

## Checker — `general-purpose` on `haiku` at `max`, one per reviewer-pass finding

Fill `{ID}` with the finding's id (`RP2-3`) and `{OUT}` with `{RUN}/verdict-p{P}-{N}.md`, N
its number in the pass, then paste the finding in full below the brief.

```
You are a skeptic. Below is a claimed problem in GitLab MR !{IID} on {REPO}. Worktree on the MR head: {WT}; always use `git -C {WT}`. The change set is `git -C {WT} diff {BASE} HEAD`. Ticket: {RUN}/ticket.md. Try to REFUTE it against the actual code, the ticket, the neighbouring tests and {RUN}/gate.md when it exists: does the cited code say what the finding claims, and does the problem actually follow? Other checkers are working in this worktree at the same time. READ-ONLY: never edit, stage, commit, or post to GitLab, and never run cargo, just, docker or any build or test. {REPO_FACTS} A finding that cites a skill's rule ({STYLE_SKILL} Rule 4, {TEST_SKILL} principle 3) is judged against that rule, never as a matter of taste: load the skill, read the rule, and CONFIRM when the cited lines break it as its text states it, exceptions included, and {WT}/{STRUCTURE_DOC}, CLAUDE.md or AGENTS.md sets no local convention that allows them. A structural SRP finding is judged the same way against the rule lens 03 applies: one job for each module, type and function, and a name that says that job. A finding about code the MR did not touch is REFUTED (a doc or comment the change made false counts as touched), and so is anything you cannot verify. Write to {OUT}: {ID}, the finding's title, the verdict (CONFIRMED or REFUTED), then at most three sentences of evidence with file:line citations.
```

## Synthesizer — `general-purpose`, once every lens that writes a ledger has finished, and the reviewer passes when they ran

```
You synthesize the per-lens ledgers of GitLab MR !{IID} ({REPO}, {TICKET}) into ONE ledger. READ-ONLY on the code: never edit, stage, or commit in the repository. Never run cargo, just, docker or any build or test, and do not dispatch subagents.

{REPO_FACTS}

Inputs in {RUN}: every ledger-NN-*.md the lenses wrote (lenses.md lists the lenses that ran, and the ones that did not with the reasons; lens 10 writes no ledger), any ledger-12-reviewer-p*.md with its verdict-p*.md files, ledger-11-security.md when the security lens ran, ticket.md, mr-description.md, gate.md when it exists; worktree {WT} on the MR head; base {BASE}. Use `git -C {WT}`.

1. Read every ledger in full. A reviewer-pass finding whose verdict file says REFUTED goes straight under "Dropped", with the verdict's reason; one whose verdict says UNCHECKED stays, and ends with the line `**Uncertain:** no checker could verify it`. ledger-11-security.md is in the security agent's own format. Each SEC entry under its "Findings" becomes a finding like any other: Where is its sink, plus its Additional occurrences; Impact is its Impact; Description tells the attack in plain words from its Source, Path, Guard, Exploit scenario and Preconditions, and says so when its confidence is medium; Recommended fix is its Fix; HIGH enters as Critical, MEDIUM as Important, LOW as Minor, and step 4 moves it only when the code contradicts the impact the agent states, never because it is a security finding. Its Category is security. When its sink is in code the MR did not touch, its Anchor is the changed line where the attacker's data enters or the path opens (from its Source or Path). An entry whose Attribution is pre-existing code the change interacts with stays a finding: its Description says the weak code was already there, and it ends with the line `**Pre-existing weakness:** yes`. Its "Pre-existing (context)" entries and its Open Questions are never findings: they get no number and go under "Security context". Its "Sound areas" go into "Checked and sound".
2. Verify every finding against the code: the cited line exists at the MR head and says what the quote says, and the claim follows from it. Fix wrong line numbers. Drop a finding (list it under "Dropped" with a one-line reason) when it is false, concerns only code the MR did not touch (a doc the change made false counts as touched, even when the MR left its file alone; a security finding whose Source or Path crosses a changed line counts as touched, wherever its sink is), or the code contradicts it. Judge against {WT}/CLAUDE.md, {WT}/AGENTS.md and the rules files they name as well as the skills: a deviation they allow is no finding. Add no findings of your own.
3. Merge duplicates (the same underlying issue from several lenses) into one finding, keeping the highest justified severity and noting which lenses found it. Keep every location of a repeated problem in that one finding. When a rust-idioms finding merges with another lens's finding, the merged finding takes the other lens's category and keeps the idiom explanation and snippet.
4. Re-judge severity honestly. Critical: data loss, security, or broken production behaviour. Important: a real bug, or a contract or maintainability problem that should be fixed before merge. Minor: should be fixed, does not block. Nit: cosmetic. A cap the repository's rules set (a tier that is advice only) caps the severity. A rust-idiom finding stays Minor or Nit; a real bug that lens 09 found goes under category logic at its true severity.
5. Number the findings {FIRST}..N: Critical, then Important, Minor, Nit, by corroboration within a severity, and production-code findings before test-code findings among equals.
6. Never refer to another finding by its number: findings get renumbered when a subset is sent on. If two are related, repeat the one fact the reader needs.

Write {RUN}/ledger-synthesized.md:

# MR !{IID} review — synthesized ledger
Headline: counts by severity, the lenses that ran, the lenses and the lens 07 sections that did not run and why (from lenses.md, plus any lens that died), and the gate result from gate.md, or that the review was static.

| # | Severity | Category | Title | Anchor |

Then every finding in exactly this shape:

### Finding N — <Critical|Important|Minor|Nit> — <the problem in one short line>
**Category:** exactly one of logic, performance, SRP, architecture, naming, constants/enums, style, tests, docs, ticket/contract, migration, safety, security, rust-idiom
**Where:** `path:LINE` — `quoted source line` (plus any other locations)
**Anchor:** `path:LINE`, the MR-head line the review note should sit on. Any line of any file will do: the posting script puts a line of a changed file inline (changed or not) and turns a line of an untouched file into a general note that names it, so never hedge toward a "nearest changed line". Write `general` only when no source line fits (the MR description, the ticket).
**Found by:** <lenses>
**Impact:** the concrete consequence, in plain words
**Description:** plain, human-readable English with no unexplained jargon, including the input or state that triggers it
**Recommended fix:** concrete

Then, only when the security ledger has pre-existing entries or open questions, "## Security context — never posted": one "### Pre-existing — <title>" entry per pre-existing weakness with its Impact, Where, Evidence and Fix, after checking its cited lines like any finding, each opening with the line "Pre-existing: in code this MR did not introduce."; then the open questions, one line each. On a later round, an entry that {PREVIOUS_LEDGER}'s Security context already holds gets the line "Seen in round <R>." after its opening line.

Then "## Dropped" (one line each: lens id, severity, title, reason) and "## Checked and sound" (merged and deduplicated, short; when lens 09 ran, end it with a "Done well (Rust idioms)" sub-list from its ledger).

On a later round ({PREVIOUS_LEDGER} is given), add "## Posted in earlier rounds": copy verbatim every `### Finding N` of {PREVIOUS_LEDGER} that has a file in {RUN}/notes/, without any *On the new head* line it already carries, and end each with one line `**On the new head:** fixed — <citation>` or `**On the new head:** still present — <path:line>`. A finding from this round's lenses that is the same problem as a posted one is not a new finding: give it no number, cite its new location in that posted finding's *On the new head* line, and list it under "Dropped" as "already posted as Finding N". A finding from this round's lenses that is the same problem as a finding of {PREVIOUS_LEDGER} outside its Dropped section, with no file in {RUN}/notes/ (he saw it and did not pick it) is numbered like any new finding, and ends with one more line: `**Declined earlier:** round <R>, Finding <its number there>`, where R is the N of {PREVIOUS_LEDGER}. When that earlier finding already ends with a *Declined earlier* line, copy that line instead. A finding from this round's lenses that is the same problem as an entry under {PREVIOUS_LEDGER}'s "Dropped" section, on code the push left unchanged, is not renumbered: list it under "Dropped" as "dropped in round <R>: <that reason>", so no refuter checks it again.

Your final message: the counts by severity, the summary table, and the number of Security context entries, nothing else.
```

## Refuter — `general-purpose` on `haiku` at `max`, one per Critical and Important finding

This is the behaviour brief, for the findings SKILL.md stage 4 routes to it. Fill `{K}` with the finding's ledger number and paste the finding in full after the brief.

```
You are a skeptic. Below is Finding {K} from the synthesized review ledger of GitLab MR !{IID} on {REPO}, worktree {WT}, diffed against {BASE}. {REPO_FACTS} Try to REFUTE it against the actual code on the MR head, the ticket ({RUN}/ticket.md), the MR description, {RUN}/gate.md, and {WT}/CLAUDE.md, {WT}/AGENTS.md and the rules files they name: does the cited code say what the finding claims, does the problem actually follow, is it in code the MR changed, and is its severity right? Run every git command as `git -C {WT}`. Never run cargo, just, docker or any build or test, and never modify a file. CONFIRMED needs a concrete wrong behaviour, a material contract or ticket omission, a test that cannot catch the defect it claims to cover, a safety or security hole, a promised behaviour (ticket, MR description) that no test exercises, a doc or comment the change made false or left false, or a performance cost the finding ties to an input size the service really meets. REFUTED when the code does not say that, the problem does not follow, or it concerns code the MR did not touch; a doc or comment that the change made false is in scope even when its file is not in the diff, and so is a security finding whose Description names a changed line as where the attacker's data enters or the path opens, even when the weak code it reaches is untouched. The scale: Critical is data loss, a security hole, or broken production behaviour; Important is a real bug, or a contract or maintainability problem that should be fixed before merge; Minor should be fixed but does not block; Nit is cosmetic. LOWER when the problem is real but its severity is too high: name the right one. Anything you cannot verify is REFUTED.
Write to {RUN}/refute-{K}.md: the finding's title, the verdict (CONFIRMED, REFUTED, or LOWER to <severity>), then at most three sentences of evidence with file:line citations.
```

## Refuter for a rule finding — `general-purpose` on `haiku` at `max`

Use it instead of the behaviour brief for a Critical or Important finding that SKILL.md
stage 4 routes to it. Fill `{K}` and `{RULE_SKILLS}`
(the stack row's `{STYLE_SKILL}`, `{TEST_SKILL}` and the skills its `{ARCHITECTURE_LINE}`
loads), and paste the finding in full after the brief.

```
You are a skeptic. Below is Finding {K} from the synthesized review ledger of GitLab MR !{IID} on {REPO}, worktree {WT}, diffed against {BASE}: a claimed rule violation. Run every git command as `git -C {WT}`. {REPO_FACTS} Try to REFUTE it: open the rule it relies on in the skills {RULE_SKILLS} (each at ~/src/agent-skills/software-engineering/<skill>/SKILL.md), in {WT}/{STRUCTURE_DOC}, and in {WT}/CLAUDE.md, {WT}/AGENTS.md and the rules files they name, and, for an SRP finding, the rule lens 03 applies: one job for each module, type and function, and a name that says that job. CONFIRMED needs the cited lines to be added or changed by this MR and to break the rule as its text states it, with no exception granted in those repository files or in a ledger the repository keeps for such exceptions. REFUTED when the rule does not say that, the lines are not in the change, or the repository documents the exception. When the repository's rules cap the rule's weight (advice only), LOWER to that cap. The scale: Critical is data loss, a security hole, or broken production behaviour; Important is a real bug, or a contract or maintainability problem that should be fixed before merge; Minor should be fixed but does not block; Nit is cosmetic. LOWER when the violation is real but costs less than its severity says: name the right one. Never run cargo, just, docker or any build or test, and never modify a file.
Write to {RUN}/refute-{K}.md: the finding's title, the verdict (CONFIRMED, REFUTED, or LOWER to <severity>), then at most three sentences of evidence with file:line citations.
```
