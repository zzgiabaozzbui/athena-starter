# Athena Starter

### A memory that outlives the chat, a process the agent can't skip, and a work history any coding agent can pick up.

Close the session, hit a context compaction, switch from Claude Code to Codex, come back next week: the agent still knows **which project goal it is on, which plan it is running, which task is next, and why earlier decisions were made**. Every request goes through the same disciplined path: route → scope → plan → red test → independent review → commit.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757.svg)](#quick-start)
[![APM package](https://img.shields.io/badge/APM-package-6f42c1.svg)](#install-with-apm-any-harness)
[![Latest release](https://img.shields.io/github/v/release/zzgiabaozzbui/athena-starter?label=desktop%20app)](https://github.com/zzgiabaozzbui/athena-starter/releases/latest)
[![check](https://github.com/zzgiabaozzbui/athena-starter/actions/workflows/check.yml/badge.svg)](https://github.com/zzgiabaozzbui/athena-starter/actions/workflows/check.yml)

English · [Vietnamese](README.vi.md)

```
/plugin install athena-starter --marketplace zzgiabaozzbui/athena-starter
```

![Agent Observatory showing the full plan of a 14-task mission](docs/images/observatory-full-plan.png)

*Not a mockup: this is the real 14-task plan that built this kit, rendered by Agent Observatory. Each card is a task with its status, agents and token use; edges are dependencies.*

## Why

Coding agents are brilliant for twenty minutes and then forget everything. The plan lived in the chat, the chat got compacted, and now the agent is "starting fresh" on a job that was 60% done. Switch to another agent and it knows even less. Meanwhile the first one edited twelve files before anyone agreed on scope, "fixed" a bug without proving it, and reviewed its own work.

Athena Starter fixes all three:

| | **🧠 Long-term memory** | **⚙️ A process that holds** | **🔁 Any harness, same memory** |
|---|---|---|---|
| **What** | Project, plan and task state plus the work history, written to plain Markdown and JSON in your repo | 30 workflows, 18 skills, 6 agents and safety hooks | One package installed through APM; memory files any coding agent can read |
| **Survives** | Context compaction, new sessions, a different machine, a teammate | Tired prompts, "just quickly fix this", the agent's own optimism | Switching from Claude Code to Codex, Antigravity, Copilot or Cursor mid-plan |
| **You get** | "Where are we? What's left? What needs me? Why did we do it this way?" answered from files, not guesses | Scope before edits, red test before fixes, a fresh-eyed reviewer before "done" | Start a plan in one harness, continue it in another, review it in a third |
| **You see it** | Agent Observatory: graph, Kanban board, timeline, roadmap | One flow question per request, recommended option first | The same `progress.md` table, whoever wrote the last row |

## Why Athena Starter and not another plugin

Most agent plugins solve one piece: a skill library, a memory store, a task list or a spec template. Athena Starter wires those pieces into one loop and keeps the loop's state in your repo.

| If you use… | It focuses on | What Athena Starter adds |
|---|---|---|
| [Superpowers](https://github.com/obra/superpowers) | Skills for brainstorming, planning, TDD and subagent work | Several of those skills are adapted here (see [`NOTICE`](NOTICE)). On top: a router that picks the skill for each request, risk levels, a status table per plan and a dashboard. |
| Session-memory plugins (e.g. claude-mem) | Recording past conversations automatically and searching them later | Memory is **curated, not captured**: intent, plan, progress and decisions are written on purpose, reviewed by you and committed with the code. No database or background service; a teammate or another agent reads the same files. |
| Task managers (e.g. Task Master) | Turning a PRD into a task list the agent works through | Each task carries its scope, risk level, red test and independent review, and the commit gate checks them. |
| [Spec Kit](https://github.com/github/spec-kit) | Spec → plan → tasks for new features | The same idea scales down: a typo gets no plan, a permissions change gets the full process. Status and review live in the same folder as the spec. |
| Large collections (e.g. [ECC](https://github.com/affaan-m/ecc)) | Hundreds of agents, skills and hooks to pick from | One opinionated set that works together out of the box. You do not choose the skill; the router does, and you can override it with `Flow: #N`. |

**Choose Athena Starter when you want:**

1. **Memory you can read, diff and commit.** No embeddings and no cloud. The agent's memory is the same set of files your reviewer reads.
2. **A process with risk levels.** Small jobs stay fast; risky jobs cannot skip the plan, the red test or the reviewer.
3. **One kit for every harness.** APM installs the same rules and skills for each agent you use; you maintain one source.
4. **Hand-offs between agents.** Plan in Claude Code, let Codex implement a task, come back to Claude Code to review: each one picks up from `progress.md`.
5. **Visibility.** Agent Observatory shows what is running, what waits for you and what each task cost.
6. **Nothing leaves your machine.** No telemetry; the dashboard listens on 127.0.0.1 only.

**Look elsewhere when** you want every conversation recorded automatically with no writing step, or you need the dashboard on macOS or Linux today (Observatory is Windows-only for now).

## 🧠 Memory: the work history is the agent's memory

No database, no embeddings, no cloud. Every task that edits files gets its own folder, `docs/artifact/<YYYY-MM-DD-HHMM-name>/`. Together these folders are the history of the project: what was asked, what was decided, what was done and what is still open. The agent reads that history instead of guessing.

| Ask in plain words | Level | Remembered in |
|---|---|---|
| "How far is the project? What is still missing?" | **Project** | `docs/du-an/lo-trinh.json`: goals, then items per goal with status, owner, deadline and acceptance criteria |
| "Why did we choose this?" | **Project** | `docs/adr/` (architecture decisions) and `GLOSSARY.md` (business terms) |
| "What exactly was asked, and which files may change?" | **Task** | `intent.md`: the request, the confirmed scope, the risk level |
| "Where are we in the plan?" | **Plan** | `plan.md`: tasks and the dependencies between them |
| "What is left? What is blocked? What needs me?" | **Task** | `progress.md`: one row per task, `TODO` · `DOING` · `CHỜ-USER` (waiting for you) · `BLOCKED` · `DONE` · `SKIP` |
| "What should happen next?" | **Task** | Ready tasks ranked by how many others wait behind them |

- **Picks up where it left off.** After a compaction the session hook tells the agent to resume the running plan from `intent.md` and `progress.md` instead of starting over. A new session reads the same files.
- **Written down before it starts.** Multi-step work gets `plan.md` and `progress.md`, approved by you, before task 1; the table is updated after every task.
- **Scope is memory too.** `intent.md` lists the files the agent may touch. Anything outside needs your OK by name, even three sessions later.
- **History is versioned.** The folders are committed with the code, so `git log docs/artifact/` is the timeline of the project and every diff has its intent next to it.

## 🔁 One kit, many harnesses: continue a session anywhere

The memory is plain files, so it does not belong to one agent. Any harness that can read the repo can continue the work:

```
Claude Code:  writes intent.md, plan.md, progress.md; you approve; T1–T3 DONE
Codex:        "Continue the plan in docs/artifact/2026-11-20-0930-export-report/"
              reads progress.md → T4 is ready → implements it → marks T4 DONE
Claude Code:  new session → sees T4 DONE → sends the diff to the reviewer → T5
```

Each step leaves its result in `progress.md`, so the next agent, person or session starts from facts, not from a chat summary.

The kit itself is an [APM](https://github.com/microsoft/apm) package, so one source serves every harness. What works where today:

| Part | Claude Code | Other harnesses through APM (Codex, Antigravity, Copilot, Cursor…) |
|---|---|---|
| Memory files (`intent.md`, `plan.md`, `progress.md`, roadmap, ADRs) | ✅ | ✅ plain files; any agent reads and updates them |
| Core rules, skills and agents | ✅ | ✅ rendered by APM for the targets in your `apm.yml` |
| Hooks (session start, block `--no-verify`, protect lint config) | ✅ | 🚧 in progress; Claude Code only for now |
| Agent Observatory | ✅ | ✅ reads the same `progress.md`; also reads other agents' transcripts when present |

To add a harness, ask your agent: *"configure apm.yml to also target Codex, then run apm install"*. It adds the target and re-installs; the same rules and skills then appear in that harness's format.

## ⚙️ Process: every request takes the right path

Before the agent reads or edits anything, it restates what you asked and routes it to one of **30 workflows**. A misread request costs one click, not ten edited files.

```
You:    Users can see other departments' records on the report screen.
Agent:  Flow: you want users to see only their own department's records. Which flow?
          > Auth / permissions · #12 (Recommended): CRITICAL, you approve the proposal before any edit, live test with an ordinary account
            Bug fix · #6: red test first
            UI change · #15: frontend only
```

Each flow carries its own risk level: a one-line permissions change gets the full process; a one-line typo fix does not.

```mermaid
flowchart LR
  R[Request] --> F{Flow question}
  F -->|Q&A, research| A[Answer]
  F -->|small job| S[intent.md]
  F -->|multi-step or risky| P[intent.md + plan.md + progress.md]
  P -->|you approve| B[Build task by task]
  S --> B
  B --> V[Independent review + re-run checks]
  V -->|you approve| C[Commit]
  B -. updates .-> T[(progress.md)]
  T -. read by .-> O[Observatory]
```

1. **Route.** Restate the request, recommend a flow, list the runners-up.
2. **Scope.** Write `intent.md` with the files it may touch.
3. **Plan.** Multi-step or risky work gets `plan.md` + `progress.md` for your approval.
4. **Build.** Tasks go to the right agent (`developer`, `quick-fix`...). Fixes start with a test that fails for the right reason.
5. **Review and verify.** A reviewer with fresh context checks the diff; the main agent re-runs the checks itself instead of trusting the report.
6. **Commit.** Named files only, a sensitive-data scan first, and no push without your OK.

| Group | Flows |
|---|---|
| **Idea to delivery** | Vague request (clarify scope first) · Large one-sided feature · Feature across backend + frontend · Code review · Commit / push / release |
| **High-risk work** | Production incident · Bug fix · New CRUD module · Schema / migrations · Writing database data · Auth / permissions · Public endpoint · Shared config |
| **Small jobs, no plan** | Typo / format / rename · Routine backend code · Write tests · UI change |
| **Standalone** | Q&A · Multi-file research · Mockup / prototype · Docs · Merge conflicts · Large migration · Plan progress · Glossary and ADRs · Architecture (C4) · Security testing · Project roadmap |

Already know the flow? Say `Flow: #6` or name the skill and the agent skips the question.

### Guardrails that hold

| Without it | With Athena Starter |
|---|---|
| The agent starts editing before anyone agreed on scope. | Every new request gets a flow question; scope goes into `intent.md` before any file changes. |
| Bugs get "fixed" without proof. | Bug fixes and behavior changes start with a red test. |
| The agent reviews its own work and calls it done. | Risky changes go to a separate reviewer; "done" needs check output from this turn. |
| Plans and notes scatter across chats. | One folder per task, `docs/artifact/<date>-<name>/`, that a dashboard can read. |
| `git commit --no-verify` quietly skips your hooks. | Hooks block hook bypasses and edits that loosen lint config. |

## 👀 Watch it live: Agent Observatory

The memory files feed a local dashboard: overview, Kanban board, mission list, full plan graph, timeline, roadmap, and agent and skill usage.

- **"Needs you" counter** in the tab title for tasks waiting on you or blocked, with optional browser notifications.
- **Token and cost per task**, with alerts for token spikes, budget overruns and stalled agents.
- **Process alerts**: a task marked done with no check after the last edit, one file edited over and over, a failed command retried unchanged.
- **Export Summary** writes a mission report into its folder.

**[Download the Windows installer](https://github.com/zzgiabaozzbui/athena-starter/releases/latest)** (`Agent-Observatory-Setup-*.exe`), or stay inside Claude Code:

```
/plugin install athena-observatory@athena
```

Read-only and local: it listens on 127.0.0.1 only and sends nothing out. Windows only for now; the interface is in Vietnamese. Besides Claude Code sessions it also reads transcripts of other coding agents and route logs when they exist.

## Quick start

### Claude Code plugin

```
/plugin install athena-starter --marketplace zzgiabaozzbui/athena-starter
```

Start a new session and ask for anything. The agent answers with a flow question, then works through the matching skill.

Claude Code before 2.1.275 needs two steps (the marketplace is named `athena`):

```
/plugin marketplace add zzgiabaozzbui/athena-starter
/plugin install athena-starter@athena
```

### Install with APM (any harness)

```
apm install zzgiabaozzbui/athena-starter
```

Then list the harnesses you use under `targets:` in your project's `apm.yml` (or ask your agent to do it) and run `apm install` again.

### Requirements

The hooks run with `node`: Node 18 or later must be on your PATH. A native Claude Code install may not include Node; without it the hooks stay silent and do nothing.

## What's inside

<details>
<summary>18 skills</summary>

| Skill | When to use |
|---|---|
| `routing` | First message of a session and every new request: picks the flow. |
| `brainstorming` | New request with no intent or spec yet. |
| `grilling` | Stress-test a plan or design before building. |
| `architecture` | Vague request, or adding / changing / connecting systems: C4 pictures before the plan. |
| `writing-plans` | Intent is settled: write plan.md and progress.md for approval. |
| `executing-plans` | Run an approved plan inline. |
| `subagent-driven-development` | Run an approved plan by delegating tasks to agents. |
| `test-driven-development` | Bug fix or behavior change: red test first. |
| `systematic-debugging` | Bug, red test or stack trace: find the root cause before fixing. |
| `commit-push` | Before every commit, push, tag or release. |
| `using-git-worktrees` | Wide refactor, parallel agents, or a dirty working tree. |
| `resolving-merge-conflicts` | A merge or rebase reports CONFLICT. |
| `docs-standards` | Writing or editing Markdown docs; sensitive-data check before commit. |
| `domain-modeling` | Business terms (GLOSSARY.md) and architecture decisions (ADRs). |
| `e2e-playwright` | Write, run or fix Playwright e2e tests for a web UI. |
| `security-testing` | Role x endpoint authorization tests and dependency audit. |
| `migrating-legacy-code` | Large upgrade, rewrite or modernization. |
| `prototype` | Throwaway code that answers one design question. |

</details>

<details>
<summary>6 agents</summary>

| Agent | Role |
|---|---|
| `developer` | Implements non-trivial changes from a spec or plan; returns diff and test output. |
| `researcher` | Read-only investigation and codebase analysis. |
| `quick-fix` | Small mechanical changes (typos, formatting, one-line fixes). |
| `code-reviewer` | Read-only review of code, rule, skill, agent and hook changes. |
| `verifier` | Independent build, typecheck, lint and test run; reports only. |
| `ux-tester` | Tries the real UI as a newcomer (needs the Playwright MCP server); reports only. |

</details>

<details>
<summary>3 hooks</summary>

- **SessionStart**: injects the core rules (`rules/core.md`) and reminds the agent to invoke `routing` first (after a context compaction it reminds the agent to resume the running plan instead).
- **Block `--no-verify`**: stops Bash commands that skip git hooks.
- **Protect lint config**: stops edits to existing lint / format config files (eslint, prettier, biome, commitlint); the agent must fix the code, not loosen the config.

</details>

## Safety and privacy

- No telemetry: the hooks only print to the session; they write no files and make no network calls.
- Before every commit the `commit-push` skill scans staged lines for credentials, long numbers, IPs, emails, machine paths and key files; it prints locations, never values.
- Pushes, tags and releases always wait for your OK.

## Customize

- Your project's `CLAUDE.md` and `.claude/rules/` win over these defaults. Declare your stack and verify commands there; the `developer` agent reads them.
- Each task keeps its documents in `docs/artifact/<YYYY-MM-DD-HHMM-name>/`. The progress table uses the columns `ID | Task | Deps | Status` with the statuses above. Details are in the `docs-standards` skill.
- To turn the hooks off, disable the plugin with `/plugin` (select `athena-starter`, then Disable).

## Credits and license

MIT. Several skills are adapted from [obra/superpowers](https://github.com/obra/superpowers), [mattpocock/skills](https://github.com/mattpocock/skills) and others; every source is credited in [`NOTICE`](NOTICE).

This repository also holds the official releases of Agent Observatory Desktop.
