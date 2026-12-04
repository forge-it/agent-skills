# Agent Skills

A collection of curated skills for AI-assisted software development. Each skill provides focused guidelines that can be loaded into AI coding assistants to ensure consistent, high-quality output.

## What are Skills?

Skills are structured markdown files containing best practices, guidelines, and conventions for specific development tasks. They help AI assistants understand project-specific rules and produce code that matches your team's standards.

Each skill includes:
- **Purpose**: What the skill helps with
- **When to Apply**: Conditions that trigger the skill
- **Core Principles**: Prioritized guidelines (CRITICAL, HIGH)
- **Examples**: Code samples demonstrating correct usage
- **Anti-Patterns**: Common mistakes to avoid

## Available Skills

### Software Engineering

| Skill | Description |
|-------|-------------|
| [general-logging](software-engineering/general-logging/SKILL.md) | Wide events logging pattern for powerful debugging and analytics |
| [code-change-workflow](software-engineering/code-change-workflow/SKILL.md) | Execution discipline for code-changing tasks: inspect, proceed or ask, verify, report |
| [agent-fleet-orchestration](software-engineering/agent-fleet-orchestration/SKILL.md) | Orchestrator role: intake gate that reads standing instructions first, mode selection, routing work to specialized subagents, keeping ready lanes moving past a blocked one, and sorting who decides (standing instruction, technical coordinator, operator) |
| [change-cycle-pipeline](software-engineering/change-cycle-pipeline/SKILL.md) | Delivery pipeline for a code change: cycles, briefs, and the review → verify → fix loop |
| [technical-design-discussions](software-engineering/technical-design-discussions/SKILL.md) | Design conversations: verify sources, weigh trade-offs, recommend, record ADRs |
| [technical-solution-advisor](software-engineering/technical-solution-advisor/SKILL.md) | Advisor's verdict on a ticket or technical issue: frame the problem, judge or replace the alternatives, recommend one with trade-offs and effort ranges; when designated technical coordinator, decide in-scope technical choices and route lanes between sessions |
| [agent-sync](software-engineering/agent-sync/SKILL.md) | Opt-in: orchestrator sessions sharing one checkout take turns landing work on the default branch (merged and pushed directly, or through pull requests the operator reviews) and using the Docker stack, through session-owned locks that free themselves when a session dies and are stolen only when safe |
| [ask-advisor](software-engineering/ask-advisor/SKILL.md) | `/ask-advisor <session>`: this session sends its questions to the named advisor session instead of the operator, after sorting out what a standing instruction already answers; operator-level questions block until answered, while the advisor nags the operator with `nag` |
| [change-briefing](software-engineering/change-briefing/SKILL.md) | One schematic message under 3500 characters before the operator reviews an agent-written change: the plain-words story first (the point, how the system works, the problem, the ask, what was done), then the chosen option, trade-offs and decisions to veto; optional local HTML page |
| [git-workflow](software-engineering/git-workflow/SKILL.md) | Git branch naming, commits, and version control |
| [ci-pipeline-watch](software-engineering/ci-pipeline-watch/SKILL.md) | Watch a GitLab or GitHub Actions pipeline with one Monitor each: a stage board for the operator, blocking failures and the end result for the agent |
| [bash-code-style](software-engineering/bash-code-style/SKILL.md) | Bash code style: naming, `function` form, quoting, tests, banner-divided file layout, doc blocks, shellcheck directives |
| [bash-design-idioms](software-engineering/bash-design-idioms/SKILL.md) | Bash design idioms: function results, fail-fast entry scripts, logging, option parsing, cleanup traps, arrays, safe loops over lines and files |
| [database-management](software-engineering/database-management/SKILL.md) | Database schema management and migration strategies |
| [python-code-style](software-engineering/python-code-style/SKILL.md) | Python code style for clean, maintainable code |
| [python-commands](software-engineering/python-commands/SKILL.md) | Running Python through the project's package manager, inside the right virtualenv |
| [python-project-setup](software-engineering/python-project-setup/SKILL.md) | Python interpreter pinning, `uv` + committed lockfile, and the commit-1 `pyproject.toml` |
| [python-testing](software-engineering/python-testing/SKILL.md) | Python testing best practices using pytest |
| [rust-code-style](software-engineering/rust-code-style/SKILL.md) | Rust code style with hexagonal architecture |
| [rust-design-principles](software-engineering/rust-design-principles/SKILL.md) | SOLID, KISS, and design patterns for Rust |
| [rust-design-idioms](software-engineering/rust-design-idioms/SKILL.md) | Rust design idioms: newtypes, typestate, state enums, RAII guards, capability tokens, sealed/extension traits, actor ownership, error design |
| [rust-project-setup](software-engineering/rust-project-setup/SKILL.md) | Rust toolchain pinning, plus cargo-make for single-crate Rust-only projects (monorepos use `just`) |
| [rust-hexagonal-architecture](software-engineering/rust-hexagonal-architecture/SKILL.md) | Hexagonal architecture (ports and adapters) for Rust |
| [rust-testing](software-engineering/rust-testing/SKILL.md) | Rust testing best practices using cargo test |

> **Note:** the table above lists the core workflow and language skills. The repository also contains setup skills, structure-and-style guard skills, `parallel-worktrees-general`, Python DDD, and React/Vue skills not yet enumerated here.

### Syneto

Organisation-specific skills. These assume Syneto's repositories, trackers, and Confluence spaces, and are not portable to other projects.

They live in `syneto-skills/`, which is the directory `~/.claude/skills` points to on a Syneto machine. Beside them, `syneto-skills/` holds relative symlinks to the shared `software-engineering/` skills that Syneto work uses (Python, React, git, fleet orchestration, logging), so that one directory is the whole skill set.

| Skill | Description |
|-------|-------------|
| [syneto-rest-api-design](syneto-skills/syneto-rest-api-design/SKILL.md) | Syneto's REST API conventions (RFD0003) for Syneto OS services |
| [syneto-release-notes](syneto-skills/syneto-release-notes/SKILL.md) | Zero-argument Central release notes: discover contributing repos, enrich tickets, publish to Confluence |
| [syneto-release-notes-scoped](syneto-skills/syneto-release-notes-scoped/SKILL.md) | Central release notes restricted to operator-named repositories; fleet-wide discovery still guards the pair and surfaces what the scope omits |
| [syneto-release-promote](syneto-skills/syneto-release-promote/SKILL.md) | Ship an accepted release: merge dev into prod across the fleet, or roll prod onto the dev branch and cut the next one |
| [syneto-ticket-delivery](syneto-skills/syneto-ticket-delivery/SKILL.md) | Take a SYN ticket from hand-over to merged: fleet context, three options, a reviewed plan, fleet implementation and review, with his four gates and the ticket status moves |
| [syneto-ticket-mentoring](syneto-skills/syneto-ticket-mentoring/SKILL.md) | The junior's sibling of ticket delivery: one mentor, one learner, the ticket as syllabus; a git-tracked learner profile decides what is taught, the junior's share grows over four levels, and the MR carries an understanding ledger for Cristian's review |
| [syneto-mr-review](syneto-skills/syneto-mr-review/SKILL.md) | Review a gitlab.syneto.eu merge request with a Sonnet fleet; the operator picks the findings, and only those become review notes and the file sent to the author over Google Chat |

### Roche

Organisation-specific skills for Roche work (the NIFS project's RDNX board on navify.atlassian.net, code on code.roche.com). They are not portable to other projects.

They live in `roche-skills/`. On a Roche machine, `~/.local/bin/agent-skills-sync` links each skill named in `~/.claude/skills.allow` from `software-engineering/` or `roche-skills/`, whichever holds it.

| Skill | Description |
|-------|-------------|
| [roche-mr-review](roche-skills/roche-mr-review/SKILL.md) | Review a code.roche.com merge request with a lens fleet chosen per MR (plus an optional security lens and solution verdict, and reviewer passes on MRs of 2000+ added lines) against the skills and the NIFS ticket, after one gate run; Haiku refuters check every Critical and Important finding, and only the operator's picks become review notes (sending the developer file is disabled for now) |
| [roche-ticket-creation](roche-skills/roche-ticket-creation/SKILL.md) | Draft NIFS tickets (Enabler, Bug, Story) for the RDNX board from any source in the team's templates, have a Sonnet reviewer check them, and create them on the operator's yes with component, sprint, assignee, estimate and links |
| [roche-ticket-delivery](roche-skills/roche-ticket-delivery/SKILL.md) | Take a NIFS ticket from the RDNX board from hand-over to merged: fleet context, three options, a reviewed plan, fleet implementation and review, with his four gates and the In Progress → In Code Review → post-merge status moves |

### Greenfield Project Setup

Start a new project with [`greenfield-project-setup`](software-engineering/greenfield-project-setup/SKILL.md) — a thin orchestrator that brings up a python+vue, rust+vue, or combination monorepo correctly from commit 1. It detects the stack, walks an ordered phase sequence, delegates each phase to the skill or pattern that owns it, and runs a verification gate after each so a missing invariant fails at setup rather than months later.

It sequences these **one-shot setup skills** (each installs an invariant from commit 1):
[`rust-workspace-setup`](software-engineering/rust-workspace-setup/SKILL.md) ·
[`justfile-setup`](software-engineering/justfile-setup/SKILL.md) ·
[`ci-setup`](software-engineering/ci-setup/SKILL.md) ·
[`agent-hooks-setup`](software-engineering/agent-hooks-setup/SKILL.md) ·
[`python-project-setup`](software-engineering/python-project-setup/SKILL.md) ·
[`rust-conventions-crate-setup`](software-engineering/rust-conventions-crate-setup/SKILL.md)
— alongside the existing `rust-architecture-test-setup`, `python-import-linter-setup`, `frontend-vue-eslint-setup`, and `rust-project-setup`.

## Patterns

Language-agnostic backend / full-stack architecture patterns — each a concrete worked example (drawn from a real codebase) plus a cross-language mapping. Distinct from the language-specific skills above, which state rules; patterns show structures.

| Category | Pattern | What it captures |
|----------|---------|------------------|
| project_structure | [composition_pattern](patterns/project_structure/composition_pattern.md) | Composition Root: one place wires the object graph, pure construction |
| lifecycle | [bootstrap_pattern](patterns/lifecycle/bootstrap_pattern.md) | Startup side effects: idempotent seeding, fail-fast eager init |
| lifecycle | [runtime_pattern](patterns/lifecycle/runtime_pattern.md) | Background worker supervision + bounded graceful drain |
| scalability | [worker_pattern](patterns/scalability/worker_pattern.md) | Broker-backed worker as its own hexagonal app (scalable from day 1) |
| scalability | [worker_fleet_pattern](patterns/scalability/worker_fleet_pattern.md) | Homogeneous worker fleet: replica-count-only scaling + self-enrollment identity (ADRs) |
| testing | [parallel_test_isolation_pattern](patterns/testing/parallel_test_isolation_pattern.md) | Parallel integration tests via per-test isolation |
| testing | [deployment_check_pattern](patterns/testing/deployment_check_pattern.md) | Checks whose subject is the deployed topology: own root, never in the gate, operator-invoked |
| conventions | [rust](patterns/conventions/rust.md) | ArchUnit-style convention enforcement: rules as a dev-only crate, zero-knob constructors, permission ledgers |
| conventions | [python](patterns/conventions/python.md) | The same enforcement ladder in Python: `ast`-based rules as a dev-only uv workspace package |
| decisions | [local_port_allocation_pattern](patterns/decisions/local_port_allocation_pattern.md) | Non-overlapping port ranges (ADR) for parallel envs/worktrees |
| decisions | [frontend_api_type_mirroring_pattern](patterns/decisions/frontend_api_type_mirroring_pattern.md) | Keep frontend types in sync with the API contract (ADR) |
| decisions | [observability_posture_pattern](patterns/decisions/observability_posture_pattern.md) | The app emits, the platform collects — staged observability (ADR) |
| decisions | [configuration_authority_pattern](patterns/decisions/configuration_authority_pattern.md) | Config and secrets as separate typed inputs, TOML plus bootstrap-only env, tiered secret delivery (ADR) |
| documentation | [claude_md_pattern](patterns/documentation/claude_md_pattern.md) | CLAUDE.md navigation hierarchy + templates |
| documentation | [docs_artifact_layout_pattern](patterns/documentation/docs_artifact_layout_pattern.md) | Root + per-component `docs/` layout |
| documentation | [repo_root_files_pattern](patterns/documentation/repo_root_files_pattern.md) | Canonical root + per-component files (README, env, etc.) |
| automation | [dependency_audit_pattern](patterns/automation/dependency_audit_pattern.md) | Cross-stack dependency/security audit command |

## Project Structure

```
agent-skills/
├── README.md
└── software-engineering/
    ├── general-logging/
    │   └── SKILL.md
    ├── code-change-workflow/
    │   └── SKILL.md
    ├── agent-fleet-orchestration/
    │   └── SKILL.md
    ├── change-cycle-pipeline/
    │   └── SKILL.md
    ├── git-workflow/
    │   └── SKILL.md
    ├── bash-code-style/
    │   └── SKILL.md
    ├── bash-design-idioms/
    │   └── SKILL.md
    ├── database-management/
    │   └── SKILL.md
    ├── python-code-style/
    │   └── SKILL.md
    ├── python-commands/
    │   └── SKILL.md
    ├── python-testing/
    │   └── SKILL.md
    ├── rust-code-style/
    │   └── SKILL.md
    ├── rust-design-principles/
    │   └── SKILL.md
    ├── rust-design-idioms/
    │   └── SKILL.md
    ├── rust-project-setup/
    │   └── SKILL.md
    ├── rust-hexagonal-architecture/
    │   └── SKILL.md
    ├── rust-testing/
    │   └── SKILL.md
    └── technical-design-discussions/
        └── SKILL.md
```

## Usage

### With Claude Code

Add skills to your project's `CLAUDE.md` file or reference them directly in conversations:

```markdown
# CLAUDE.md

Please follow the guidelines in:
- software-engineering/general-logging/SKILL.md
- software-engineering/python-testing/SKILL.md
```

### With Other AI Assistants

Copy the relevant SKILL.md content into your assistant's system prompt or project configuration.

## Skill Format

Each skill follows a consistent structure:

```markdown
---
name: skill-name
description: Brief description
license: MIT
metadata:
  author: email@example.com
  version: "0.0.1"
---

# Skill Name

## Purpose
What this skill helps with.

## When to Apply
Conditions that trigger this skill.

## Core Principles
### 1. Principle Name (CRITICAL|HIGH)
Explanation with code examples.

## Anti-Patterns to Avoid
Common mistakes.

## Guidelines
Quick reference rules.
```

## Contributing

1. Create a new directory under the appropriate category
2. Add a `SKILL.md` following the format above
3. Include practical examples and anti-patterns
4. Keep guidelines focused and actionable

## License

MIT
