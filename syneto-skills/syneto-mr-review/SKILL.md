---
name: syneto-mr-review
description: Use when the operator asks to review a GitLab merge request on gitlab.syneto.eu — a merge request URL or !number to review, picked findings to post as review notes, or the review to send to the merge request's author — and when resuming such a review in a later session. Syneto-specific: assumes glab authenticated to gitlab.syneto.eu, the SYN Jira board, repositories under /home/cristi/Projects, and Google Chat in the operator's Chrome.
license: UNLICENSED
metadata:
  author: Cristian
  version: "0.5.0"
---

# Syneto MR Review

## Purpose

Review one merge request the way Cristian reviews: a Sonnet fleet hunts, he decides which
findings are worth the author's time, and only those reach GitLab and the author. He is the
reviewer of record — every note and the Chat message go out under his name — so nothing
leaves the session that he has not picked. His picks are his one consent: once he has picked,
post, build the developer file and send it over Chat without asking again.

You orchestrate: set up, brief, verify, present, post. The fleet reviews, and every dispatch in
this skill runs on `model: "sonnet"` (his standing choice), with two exceptions: the reviewer
passes' checkers run on `model: "haiku"` at effort `max`, and the two optional lenses, security
and the solution verdict, run on `model: "opus"` at effort `medium`. Load **agent-fleet-orchestration**
once before the first dispatch; this skill already answers its intake gate — supervised, the
spec is `ticket.md`, the base is `base_commit`, and the briefs in `references/lens-briefs.md`
replace both the pipeline-variant choice and the code-implementation-review prompts — so the
picks gate below and the stage 1 question are the only stops. That question is also where he
asks for the security reviewer, which the fleet skill never lets you select yourself.

## Stages

| # | Stage | Writes | Gate |
|---|---|---|---|
| 1 | Set up the run, choose the lenses | `~/.cache/mr-review/<repo>-<iid>/`, `lenses.md` | — |
| 2 | Review fleet: the lenses chosen at stage 1, in parallel | `ledger-NN-*.md`, `solution-verdict.md` | — |
| 2b | Reviewer passes, when `reviewer-passes.md` says they run: three in a row | `ledger-09-reviewer-pP.md`, `verdict-pP-N.md` | — |
| 3 | Synthesize, then verify every Critical and Important yourself | `ledger-synthesized.md` | — |
| 4 | Present the ledger | — | **his picks** |
| 5 | Post the picked findings as review notes | `notes/`, `posted.json` | — |
| 6 | Refine the notes he asks about, whenever he asks | — | — |
| 7 | Build the developer file, send it over Google Chat | `review-mr-<iid>.md`, `review-mr-<iid>.sent.md` | — |

The scripts live in `scripts/` beside this file. Run them as `python3 -B` by absolute path,
`python3 -B /home/cristi/Projects/agent-skills/syneto-skills/syneto-mr-review/scripts/<name>.py`
(`-B` keeps Python from writing `__pycache__` into the skills repository); each has `--help`. A later session resumes from the run directory: `meta.json`, `lenses.md`, `reviewer-passes.md`
and the ledgers carry the review, and `posted.json` says what is live. In stage 2, dispatch
only the lenses `lenses.md` lists as running that have no ledger (for the solution verdict, no
`solution-verdict.md`). In stage 2b, resume at the first
pass without a ledger; for a pass whose ledger exists, dispatch only the checkers whose verdict
file is missing. With no `lenses.md`, ask the stage 1 question before dispatching anything;
with no `reviewer-passes.md`, settle it from the MR's size and tell him.

### 1. Set up

`setup_review.py <MR URL>` fetches both branches, puts a detached worktree on the MR head at
`<run>/wt` (the operator's own checkout is never touched), and writes `meta.json` and
`mr-description.md`. Rerun it after the author pushes: it moves the worktree to the new head
and keeps the notes.

The run directory must be shared with the session: the lenses write their ledgers there and
Chrome uploads the developer file from there. When `~/.cache/mr-review` is not among the
session's working directories, ask him to run `/add-dir ~/.cache/mr-review`.

**Choose the lenses.** Every lens is a full agent, so a lens runs only when this MR gives it
something to read. Recommend the set from the file list (`git -C <run>/wt diff --stat
<base_commit> HEAD`), with a grep of the diff where a row below needs one; reading the whole
diff for this costs more than the lens it would save. Start from all eight and drop a lens
only when its row says so, with one line of reason for each drop. When the file list does not
settle a lens, keep it.

| Lens | Recommend dropping it only when |
|---|---|
| 01 logic | the MR changes no production code |
| 02 performance | the MR changes no production code that queries, loops over a collection, or migrates a table |
| 03 SRP and architecture | the MR changes no production code |
| 04 style, nesting, constants | the MR changes no code, production or test |
| 05 tests | the MR changes no code. Never because no test file changed: the missing test is its finding |
| 06 docs | never: the documentation the MR should have changed is its finding |
| 07 ticket, migration, contract | none of its three sections applies; they are chosen one by one. The requirements table (1) runs unless there is no spec at all, migrations (2) when the diff has migration files, contract (3) when the diff touches routes, wire schemas, command or job names, or messages another repository consumes |
| 08 naming | the MR changes no code |

**The security lens (10) is optional and runs only on his yes.** It is one `opus` dispatch of
`generalistic-security-expert`. Say in one line what in the diff it would examine (new or
changed endpoints, authorization checks, queries built from input, file paths, secrets,
deserialization) or that the diff has none of these, and ask. Your recommendation is not his
yes.

**The solution verdict (lens 11) is optional and runs only on his yes.** It judges whether the
MR's approach as a whole is a good way to do what the ticket asks. It files no findings: it
grades the solution 1 to 5 (5 perfect, 4 excellent, 3 good, 2 acceptable, 1 bad) and lists
optional improvements. Ask whether to run it, saying it costs one `opus` dispatch.

**The reviewer passes (stage 2b) follow the MR's size.** The last line of that `--stat` gives
the added lines: under 2000 the review gets no passes, at 2000 or more it gets all three. In
his past reviews they found something worth posting almost only on the largest MRs. This is
not a question, and his word overrules it either way.

Ask once, in one message: the recommended lens set with the reason for each drop, the
security lens, the solution verdict, the spec when setup found no ticket key, and the
`/add-dir` request when there is one, and state the reviewer passes' outcome there, with the
line count. He may add or drop any lens, and his
answer is the set. Write it to `<run>/lenses.md`, one line per lens (runs, or does not run
and why), with lens 07's sections and his answers on lenses 10 and 11, and write the passes outcome,
with the line count or his word, to `<run>/reviewer-passes.md`.

Materialize the ticket into `<run>/ticket.md`, verbatim, with the Atlassian MCP's
`getJiraIssue` (summary, description, comments, subtasks, links, as markdown). The server's
name changes between sessions, so find the tool by searching for `getJiraIssue`. When the
story has a parent, add the parent's description: open questions and design decisions often
live there and nowhere else. With no ticket key, ask him for the spec; with none at all, lens
07 judges migration and contract only, and the ledger says so.

### 2. Review fleet

Dispatch the lenses `lenses.md` lists as running in one message, each with its brief from
`references/lens-briefs.md`. Between them the eight Sonnet lenses cover his hunt list, and
their shared preamble carries his scope rule: **new or changed code only**, never
pre-existing code. A finding that breaks that rule is dropped in stage 3.

The solution verdict writes `<run>/solution-verdict.md` and no ledger, so the reviewer
passes, the checkers and the synthesizer never see it, and only the stage 4 presentation
waits for it.
When the lens dies or writes no file, re-dispatch it once, then tell him it is missing. After
`setup_review.py` moves the worktree to a new head, delete the old `solution-verdict.md`,
which graded the old head, and ask him again before running the lens on the new one.

Which skills apply depends on the repository: fill the briefs from its row of the stack table.
For a repository not in the table, read its CLAUDE.md and layout, and ask him when it is
unclear.

No virtualenv in the repository (common after a machine migration) makes it a static review:
the briefs say so, and so does everything you present.

### 2b. Reviewer passes

Only when `reviewer-passes.md` says they run. Once every dispatched lens has its ledger, run three passes in a row, P = 1,
2, 3, each with the pass and checker briefs in `references/lens-briefs.md`. A pass is one
`{REVIEWER_AGENT}` hunting only what no earlier ledger or pass names; then one checker per
finding of that pass, all in one message, `model: "haiku"`, effort `max`. The next pass starts
once every checker of the previous one has written its verdict.

### 3. Synthesize and verify

Once every dispatched lens has its ledger, and the three reviewer passes with their verdicts
when they run, dispatch the synthesizer brief. Then read the cited lines of
every Critical and Important finding yourself: the fleet is cheap, and a false positive posted
on a colleague's MR costs him credibility.

### 4. Present — gate

When the solution verdict ran, show `solution-verdict.md` verbatim first, ahead of the
findings. It is for him: it reaches the author only when he asks, and then as a general note
posted with `glab api`, because `notes/` and the developer file hold ledger findings only.

Show the Critical and Important findings in full (Finding N — Severity — title, Where, Impact,
Description, Recommended fix), then one table row per Minor and Nit (number, severity,
category, title, anchor), the ledger path, the lenses and lens 07 sections that did not run
with the reasons, and
the static-review caveat when it applies. Every
finding keeps its exact `file:line` and quoted line, explained in plain words; he rejects
unexplained jargon.

When the ledger has a **Security context** section, show it in full under its own heading,
flagged as what it is: weaknesses in code this MR did not introduce, and the security lens's
open questions. Its entries carry no finding number and are never posted, because a note on
the MR would publish a hole in code that is already deployed. When a pick names one, say so
instead of posting it.

Then stop.

His picks come as a severity class ("all critical + important"), numbers ("1 3 5 6"),
categories ("all SRP, all docs"), or a mix. A category pick matches the ledger's **Category**
field exactly. A finding whose content fits the named class but whose category differs (test
constants filed under tests, a placement issue filed under DDD when he said SRP) is not
posted: name it in the post report as "possibly also in that class" and let him add it.

### 5. Post

Write one file per picked finding, `<run>/notes/NN.md`, where NN is the ledger number:

```
---
finding: 4
path: src/central_rest_api/api/hardware.py
line: 285
---
**Important — pagination links drop the `serialNumber` / `status` filters**

**Impact:** …

**Description:** …

**Recommended fix:** …
```

`path` and `line` come from the finding's Anchor; leave both out when the Anchor is `general`.
Notes are English, dev to dev, in plain words, with the severity in the title (and the
category in parentheses when the title does not make it obvious). The ledger's machinery stays
out of GitLab: no lens names, no "found by", no "Finding N" — the developer has no ledger, so
point at other places as `path:line`.

Run `post_notes.py <run>` — a dry run that prints where each note will land and preflights
every body against the GitLab firewall — read the plan, then `post_notes.py <run> --post`. Any
line of a file the MR changes lands inline, added or unchanged alike; a line in a file outside
the diff becomes a general note prefixed with its `path:line`. The script refuses new anchored
notes when the MR head moved since setup, and records what is live in `posted.json`, so a
rerun skips unchanged notes and updates edited ones in place.

The gateway in front of gitlab.syneto.eu answers bodies that look like SQL injection with an
HTML 403 instead of a GitLab error, for the preflight and for any manual `glab api` call alike.
Known trigger: `time (`.

Then go straight on to stage 7: do not stop to ask whether the notes are right or whether to
send. The final report covers both: a table of finding → where it landed (inline or general),
any "possibly also" findings, the MR link, and what was sent to whom.

### 6. Refine — on request

Not a stop: run it only when he asks for changes, before or after the developer file went out. Edit `notes/NN.md` and rerun `post_notes.py <run>
--post`; it updates those notes in place. When a change alters what a finding says rather than
its wording, make the same change in `ledger-synthesized.md`, so the developer file agrees
with GitLab.

When the file was already sent, rebuild it and send the developer the new file with a one-line
"updated" message, the same way. When he withdraws a note, delete it on GitLab (`glab api --hostname <hostname> --method DELETE
projects/<project_id>/merge_requests/<iid>/notes/<note_id>`, the id from `posted.json`), then
drop its `posted.json` entry and its `notes/NN.md`: the developer file is built from `notes/`.

### 7. Send the developer the review

`build_final_markdown.py <run>` writes `review-mr-<iid>.md`: only the findings that have note
files, taken from the synthesized ledger, renumbered 1..N, with Anchor and Found-by dropped. A
warning about an unresolved "Finding N" reference means an edit by hand before sending.

The Chat message is one line, in the language he uses in that conversation (read the thread;
with most of the team it is Romanian), and carries no finding details — the file does. Its
shape: greeting, "reviewed !<iid> (<ticket>)", the attached markdown with the N points to fix,
also posted as notes on the MR, the link.

```
Salut <Prenume>, am făcut review la !<iid> (<SYN-key>). Ți-am atașat markdown-ul cu cele <N> puncte de rezolvat, le găsești și ca note pe MR: <MR link>
```

Send it without asking: his picks at stage 4 cover the notes, this file, and this message.
Follow the shape above exactly; the recipient is the MR author.

With the claude-in-chrome tools:

1. `tabs_context_mcp`. He runs Chrome on more than one machine: when the browser in use is not
   the one he expects, `list_connected_browsers` and let him choose.
2. chat.google.com → search `<author_username>@syneto.eu` → open the conversation whose result
   shows that address. Chat display names can differ from GitLab names, so trust only the
   email, and ask him when nothing matches.
3. `find` the composer's "Upload file" input and `file_upload` the review file. A refusal
   about files the session may read means the run directory is not shared (stage 1).
4. Click the composer and type the message in a single `type` action. Never press Enter (it
   sends) or Shift+Enter (Chat jumps the cursor to the start and the lines come out reversed),
   which is why the message is one line.
5. Verify with `javascript_tool`: `[...document.querySelectorAll('div[contenteditable="true"]')].map(element => element.innerText.trim()).filter(Boolean)`
   must equal the text you typed, and the attachment chip must show the file name.
6. Click Send, take a screenshot, and confirm the message and the file appear in the thread.
   When he would rather send it himself, stop after step 5 and tell him it is ready.

Once it is sent, copy the file to `review-mr-<iid>.sent.md`: a later rebuild overwrites
`review-mr-<iid>.md`, and the copy keeps what the developer actually received.

In auto mode the permission classifier may refuse to open the conversation, and the Chrome
extension may not be connected at all. Either way the send cannot happen from here: tell him
what blocked it and wait for him to allow it or reconnect, then send.

When he closes the review, remove the worktree with `git -C <repository> worktree remove --force
<run>/wt`: the review never edits it, and `--force` also takes any untracked file the gate left
that is not gitignored. Keep the run directory: its notes and `posted.json` still allow later
edits.

## Stack table

| Repository | `{STYLE_SKILL}` | `{TEST_SKILL}` | `{ARCHITECTURE_LINE}` for lens 03 | `{REVIEWER_AGENT}` |
|---|---|---|---|---|
| Python, layered DDD (rest-api) | python-code-style | python-testing | Load python-ddd. Business rules (state transitions, invariants, which record is current) live in the domain, not in SQL, the application layer, or routers; repository ports sit in the domain and adapters implement them; the Unit of Work commits explicitly; presentation schemas, application DTOs, and domain models stay apart. | python-code-reviewer |
| Python, other (central-backend, …) | python-code-style | python-testing | python-ddd does not apply. Judge placement against the repository's own layout and CLAUDE.md. | python-code-reviewer |
| Vue | frontend-vue-code-style | frontend-vue-testing | Load frontend-vue-development: feature layout, container and presenter split, the typed API boundary. | vue-code-reviewer |
| React | frontend-react-code-style | frontend-react-testing | Load frontend-react-development: feature layout, state ownership, the typed API boundary. | react-code-reviewer |
| Rust | rust-code-style | rust-testing | Load rust-hexagonal-architecture and rust-project-structure: dependencies point inward, ports hold traits only. | rust-code-reviewer |
