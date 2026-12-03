# Google Antigravity on VSCode IDE — Complete Setup & Quota Optimization Guide

> **Who this is for:** Anyone starting a new project or adding a feature with Google Antigravity (App, CLI, IDE or IDE extensions).
> **Goal:** Configure Antigravity correctly *before* the first prompt so the agent works precisely, wastes as little quota as possible, and gets it right on the first attempt.
> **Last reviewed:** December 3, 2026, against the official docs at [antigravity.google/docs](https://antigravity.google/docs/overview/) and the Gemini 4 launch posts on the Antigravity blog. Product names, limits and model availability change often — when in doubt, run `/antigravity-guide` inside Antigravity or check the [changelog](https://antigravity.google/docs/changelog/).

---

## Table of Contents

1. [The Antigravity family today](#1-the-antigravity-family-today)
2. [Why quota optimization matters](#2-why-quota-optimization-matters)
3. [Where your quota goes](#3-where-your-quota-goes)
4. [The two scenarios](#4-the-two-scenarios)
5. [Setup — new project](#5-setup--new-project)
6. [Setup — existing project / new task](#6-setup--existing-project--new-task)
7. [Deep dive: each customization tool](#7-deep-dive-each-customization-tool)
8. [Models: Gemini 4 Neon, Carbon, Hydrogen, Argon and Orchestrator](#8-models-gemini-4-neon-carbon-hydrogen-argon-and-orchestrator)
9. [Commands worth knowing](#9-commands-worth-knowing)
10. [Prompt writing guide](#10-prompt-writing-guide)
11. [Cost drivers by activity](#11-cost-drivers-by-activity)
12. [When quota runs out](#12-when-quota-runs-out)
13. [Quick reference cheatsheet](#13-quick-reference-cheatsheet)
14. [Revision notes: what changed and what was removed](#14-revision-notes-what-changed-and-what-was-removed)
15. [Sources](#15-sources)

---

## 1. The Antigravity family today

Antigravity is no longer a single VS Code-style IDE with an "Agent Manager". It is a set of surfaces that share one agent harness:

| Surface | What it is | Typical use |
|---|---|---|
| **Antigravity App** (2.x) | Standalone desktop "command center" (evolved from the Agent Manager) for launching, orchestrating and inspecting agents, with visual plan/diff review | Main way to work with agent teams, swarms, scheduled tasks |
| **Antigravity CLI** (`agy`) | Keyboard-first terminal client; local, SSH and remote sessions; headless mode | Terminal workflows, CI, remote machines |
| **Antigravity IDE** | Standalone VS Code-based editor with agent side panel and Tab completion | If you want an editor and the agent in one window |
| **IDE extensions** | Agent panel inside VS Code, Visual Studio, JetBrains, Android Studio, Zed, Xcode, Eclipse | Keep your current editor |
| **Antigravity SDK** | Python SDK for building custom agents and harnesses | Pipelines, custom tooling |

The App can open the IDE from its Auxiliary Panel, and both can be installed side by side. Customization (rules, skills, MCP, plugins) is shared across surfaces through the same folders (`.agents/` in the workspace, `~/.gemini/config/` globally), so **the setup in this guide works on all of them**. The steps below mention the App's UI where it differs from the IDE's.

> **Plans at a glance** (personal Google accounts): Free and Google AI Plus get a weekly quota and Gemini 4 Hydrogen only. Paid Google AI Pro and Google AI Ultra get quota refreshed every five hours plus a weekly cap, and access to the frontier models. Google Workspace accounts do **not** get Antigravity plans or higher rate limits through Workspace — see [Plans](https://antigravity.google/docs/plans/) and [Google Workspace accounts](https://antigravity.google/docs/workspace/).

---

## 2. Why quota optimization matters

Antigravity usage is limited by **quota**, not by a raw token counter you can see. According to the docs, rate limits correlate with *the amount of work the agent does*: straightforward tasks that finish quickly let you send more prompts, while complex tasks consume more.

| Plan | Quota behavior |
|---|---|
| Free / Google AI Plus | Refreshed **weekly**; Gemini 4 Hydrogen only |
| Google AI Pro (paid) | Refreshed **every five hours** until the weekly limit is reached; Neon, Carbon, Hydrogen, Orchestrator, Claude Sonnet/Opus 5.5 |
| Google AI Pro (trial) | Lower quota and fewer models than paid Pro |
| Google AI Ultra | Highest quota (five-hour refresh) and highest weekly limit; all models |
| Pro / Ultra overage | Optional paid **AI credits** once the baseline quota for a model is exhausted |

Gemini and Claude models have **separate** limit meters (visible via *View Usage* in the model selector and on the Settings page).

What makes a task expensive is rarely the model alone. It is:
- an agent that explores your whole codebase because the prompt was vague;
- retry loops after wrong guesses;
- a long conversation whose history is re-processed every turn;
- running the strongest model with maximum reasoning on routine steps;
- multi-agent features (`/swarm`, `/teamwork`, `/boost`) used when a single agent would do.

Setting up Antigravity properly (this guide) is a one-time investment that reduces all five. The exact savings depend on your project; the older version of this guide quoted specific token counts (for example "300,000 → 60,000") that could not be verified against official sources, so they have been removed.

---

## 3. Where your quota goes

### 3.1 Always-on context (every turn)
Every turn carries your system instructions, tool definitions, active rules, the list of skills (name + description), and MCP tool names.

- **Rules:** `AGENTS.md` / `GEMINI.md` and `always_on` rules are injected in full on every turn. They share a **20,000-token budget**; if exceeded, Antigravity demotes the largest files to on-demand pointers.
- **Skills, subagents, workflows, MCP tools** share a **separate 20,000-token customization budget**. Only each skill's name, path and `description` count upfront; the body loads on demand.
- **MCP tools are lazy-loaded by default:** schemas live on disk and are read only when needed. Mark a tool `"eager": true` only if you use it on nearly every turn.

> ✅ Fix: keep always-on instructions short (a practical target is under ~1,500 tokens for `AGENTS.md` — this is a heuristic, not a hard limit). Put long material in skills or `model_decision` rules.

### 3.2 Context accumulation (every follow-up)
Each turn re-processes the conversation so far. Antigravity compacts older turns automatically near the context limit, but long threads still cost more and accumulate stale assumptions.

> ✅ Fix: one conversation per task. Use `/compact <focus>` at milestones, `/btw` for side questions, **Revert**/**Fork** (App) or `/rewind`/`/fork` (CLI) for dead ends.

### 3.3 Tool-call overhead
A vague prompt such as "review my project" triggers dozens of file reads and searches.

> ✅ Fix: `@`-mention exact files (a mention passes the path, not the contents), name what *not* to touch, define a done condition.

### 3.4 Planning without direction
With no plan to follow, the agent spends reasoning effort figuring out an approach, and wrong guesses cause retries.

> ✅ Fix: use `/plan` (and optionally `/grill-me`) to agree on an approach first, use **skills** for repeatable procedures, and use **Orchestrator** so a strong planner plans and a fast executor executes.

### 3.5 Reasoning level and multi-agent features
Higher thinking levels and multi-agent modes spend more quota. Google itself warns that parallel multi-agent systems consume quota much faster than a standard chat.

> ✅ Fix: default to Medium thinking; use Low for simple edits; reserve High/Extra, `/boost`, `/swarm` and `/teamwork` for problems that need them.

> ℹ️ **Indexing is not a quota issue.** An earlier version of this guide claimed background indexing "burns tokens". The plans documentation lists *unlimited Tab completions* on all plans, so autocomplete indexing does not draw on your agent quota. See [Step 5.6](#step-56-protect-sensitive-files-permissions-not-ignore-files) for what to do about sensitive files instead.

---

## 4. The two scenarios

### Scenario A — Starting a brand new project
Empty folder, no code. → Follow **[Section 5](#5-setup--new-project)** completely.

### Scenario B — Existing project, adding a feature or task
Code already runs. → Follow **[Section 6](#6-setup--existing-project--new-task)** for the lighter process.

---

## 5. Setup — new project

Do these steps **before sending your first prompt**.

### Step 5.1: Create the folder structure

```
your-project/
├── AGENTS.md                      # Project identity (always loaded) — GEMINI.md also works
├── .agents/
│   ├── rules/                     # Flat folder: only top-level .md files are read
│   │   ├── backend.md
│   │   ├── frontend.md
│   │   └── database.md
│   ├── skills/                    # Skills = reusable procedures and domain knowledge
│   │   ├── new-endpoint/
│   │   │   └── SKILL.md
│   │   ├── new-component/
│   │   │   └── SKILL.md
│   │   ├── db-migrate/
│   │   │   └── SKILL.md
│   │   └── feature-name/
│   │       ├── SKILL.md
│   │       └── references/        # optional: loaded on demand
│   └── mcp_config.json            # optional: workspace-level MCP servers
└── docs/                          # your own docs; reference them from AGENTS.md
```

Notes on what changed from older versions:
- **`.agents/`** is the current convention. The legacy `.agent/` folder is still read for backward compatibility. The old `.antigravity/` folder is not mentioned in the current docs.
- **`.agents/workflows/` is deprecated.** Workflows were replaced by skills (see [Step 5.4](#step-54-add-skills-and-turn-old-workflows-into-skills)).
- **`GUIDELINES.md` and `INSTRUCTIONS.md` are not auto-discovered** by Antigravity. If you keep them, reference them from `AGENTS.md`.
- **Rules are discovered only at the workspace folder and its parents up to the repository root** — not in subfolders below it. Open the project root as the workspace (not a parent of the repo, and not a deep subfolder).
- Antigravity picks up rules, skills and MCP config automatically once the workspace is open. If you add a skill while the CLI is running, run `/skills reload` or start a new conversation.

To see what Antigravity actually loaded: App → **Customizations → Installed**; IDE → **…** menu in the agent panel → **Customizations**; CLI → see [Customization discovery](https://antigravity.google/docs/customization-discovery/).

---

### Step 5.2: Write `AGENTS.md` (project identity)

`AGENTS.md` (or `GEMINI.md`) is loaded **on every turn**. It tells the agent what the project is and where to find things. Neither file uses YAML frontmatter; both are always active.

**Rules for writing it:**
- Keep it short (target: under ~1,500 tokens ≈ 1,200 words).
- Reference paths instead of pasting documentation. Use `@path/to/file` to give the agent an unambiguous file reference without inlining it (`@[label](path)` *does* inline the file — avoid it for big files).
- Include only what the agent needs on every prompt.
- Per-file limit is 24 KB; beyond that it is truncated.

**Template:**
```markdown
# Project Name — Identity

## What this project is
One sentence describing the project purpose.

## Tech Stack
- Frontend: React 18, TypeScript, Tailwind CSS, React Query
- Backend: ASP.NET Web API (.NET 8), C#
- Database: SQL Server (via EF Core)
- Architecture: Clean Architecture

## Project Structure
/frontend         → React app
/backend
  /Project.Domain          → Entities, enums, exceptions
  /Project.Application     → Commands, queries, handlers, validators
  /Project.Infrastructure  → EF Core, repositories, migrations
  /Project.API             → Controllers, middleware, DI

## Key File References (read only when needed)
- Domain entities: /backend/Project.Domain/Entities/
- DB context: /backend/Project.Infrastructure/Persistence/AppDbContext.cs
- Controllers: /backend/Project.API/Controllers/
- React components: /frontend/src/components/
- API hooks: /frontend/src/hooks/
- Business rules: @docs/business-rules.md (read when relevant)

## Naming Conventions
- C# classes/methods: PascalCase
- React components: PascalCase
- React hooks: camelCase with `use` prefix
- TypeScript interfaces: prefix with I (ITransaction)
- SQL tables: PascalCase, plural (Transactions)
- API routes: kebab-case (/api/liquidity-transfers)
```

**What NOT to include:** full API documentation, database schema details (let an MCP server provide them), long business-rule lists (rules or skills), code examples (skills).

> **Global file shared with Gemini CLI:** the global `~/.gemini/GEMINI.md` is also read by the Gemini CLI. If you use both tools, instructions written in one can leak into the other (reported in [google-gemini/gemini-cli#16058](https://github.com/google-gemini/gemini-cli/issues/16058)). Prefer project-level `AGENTS.md` for project instructions.

---

### Step 5.3: Add Rules

Rules are persistent constraints — things that must **never** be violated. They prevent the mistakes that cause retry loops. Use a rule for *constraints and invariants*, and a skill for *multi-step procedures*.

#### Where rules live
- Workspace: `AGENTS.md`, `GEMINI.md`, `.agents/rules/*.md` (flat — subfolders are ignored unless registered in `.agents/rules.json`), in the workspace folder and parent folders up to the repo root.
- Global: `~/.gemini/AGENTS.md`, `~/.gemini/GEMINI.md`, or modular files in `~/.gemini/config/rules/*.md`.

#### ⚠️ Every file in `.agents/rules/` MUST start with YAML frontmatter
Without frontmatter, or with an invalid `trigger`, Antigravity **silently discards the rule**. (The sample rule files in older versions of this guide had no frontmatter and would not have loaded.)

```markdown
---
trigger: glob                 # always_on | model_decision | glob | manual   (snake_case only)
description: "Backend architecture and C# conventions"   # required for model_decision
globs: "**/*.cs"              # required for glob; comma-separated; quote patterns starting with *
---
```

#### Activation modes (`trigger`)

| Trigger | Behavior | Use for |
|---|---|---|
| `always_on` | Full content injected every turn (prefer putting these in `AGENTS.md`) | Architecture, security, style that applies to *every* prompt |
| `glob` | Loads when the agent touches files matching `globs` | Language/layer-specific rules (`*.cs`, `*.tsx`) |
| `model_decision` | Only path + `description` injected; agent reads the body when relevant | Detailed domain guides (migrations, API conventions) |
| `manual` | Never automatic; only when you `@`-mention the rule (not supported in the CLI) | Release checklists, audit rubrics |

For token efficiency, **don't make everything `always_on`**: scope backend/frontend rules by `glob`, and use `model_decision` for the long ones.

#### Limits
24 KB per rule file; 20,000-token budget shared by all global and `always_on` rules (largest files get demoted to pointers).

#### Backend rules example — `.agents/rules/backend.md`
```markdown
---
trigger: glob
globs: "**/*.cs"
description: "C# / .NET backend architecture rules"
---

- NEVER put business logic in Controllers
- NEVER reference Infrastructure from Domain or Application
- Use Result<T> for all Application service return types
- Soft delete only — never hard delete (use IsDeleted)
- All money columns: decimal(18,2) — never float
- Always add indexes on foreign keys
- Validate inputs via FluentValidation in Application layer
- Never expose internal exception messages in API responses
```

#### Frontend rules example — `.agents/rules/frontend.md`
```markdown
---
trigger: glob
globs: "*.ts, *.tsx"
description: "React + TypeScript conventions"
---

- NEVER use `any` type — use `unknown` and narrow it
- All components must be functional — no class components
- Named exports only — no default exports
- Never fetch data in useEffect — always use React Query
- All forms use React Hook Form + Zod validation
- ALWAYS format currency using Intl.NumberFormat
- Tailwind CSS only — no inline styles
```

#### Database rules example — `.agents/rules/database.md`
```markdown
---
trigger: model_decision
description: "Apply when writing or reviewing EF Core entities, configurations, migrations or SQL schema changes."
---

- All tables: Id (uniqueidentifier), CreatedAt, UpdatedAt, IsDeleted
- All money columns: decimal(18,2)
- Use Fluent API — never data annotations on domain entities
- Never call SaveChanges() inside a loop
- Use AsNoTracking() for all read-only queries
- Migration name format: Add_Entity_Detail
- Always review migration SQL before applying
```

#### Managing rules in the UI
- **App:** *Customizations → Installed → Skills & Rules* (filter to Rules). Create/edit the files directly in the locations above.
- **IDE / extensions:** **…** menu in the agent panel → **Customizations → Rules → + Global / + Workspace**.
- **CLI:** edit the files; plugin rules load automatically from installed plugins.

Tip: run **`/learn`** after a session to turn corrections you made into proposed rules or skills (you approve them).

---

### Step 5.4: Add Skills (and turn old workflows into skills)

> **Workflows are deprecated.** Antigravity adopted the open [Agent Skills](https://agentskills.io/home) standard in May 2026. Existing workflows still work for now, and where a skill and a workflow share a name, the skill wins. A new workflow system, **Dynamic Workflows** (`/run-workflow`), is a different thing: the agent writes and runs a script that orchestrates many agents in parallel/sequential phases.

A skill is a folder with a `SKILL.md`. On every turn the agent sees only each skill's **name and description**; it reads the full body only when relevant (progressive disclosure). You can also invoke any skill manually with **`/<skill-name>`** (App and CLI).

#### Locations
| Scope | Path |
|---|---|
| Workspace | `<workspace>/.agents/skills/<name>/SKILL.md` (and `.agents/skills/` in parent folders up to the repo root) |
| Global | `~/.gemini/config/skills/<name>/SKILL.md` |
| Plugin-provided | `~/.gemini/config/plugins/<plugin>/skills/` |

#### Skill file format
```markdown
---
name: skill-name                      # optional; defaults to folder name (lowercase, hyphens)
description: >-
  Does X for Y. Use when the user asks about A, B or C.
  Don't use for D or E (use the other-skill skill instead).
---

# Skill Title

Step-by-step instructions, templates, decision points, project-specific edge cases.
Run `scripts/check.sh --help` before reading its source.
```

#### Limits and best practices (from the docs)
- `description` is **required**; write it in third person, say what the skill does *and when* to use it. Recommended ≤ 1,024 characters.
- Add **negative triggers** ("Don't use for…") and name the right alternative skill.
- Recommended body < 500 lines. Hard behaviors: a skill read returns at most 800 lines / 45 KiB; preloaded bodies are truncated at 24 KB.
- Skills, subagents, workflows and MCP tools share a **20,000-token customization budget**; verbose descriptions are the first thing evicted.
- Offload long material to `references/`, repeatable logic to `scripts/`, templates to `resources/` or `examples/`. Keep one skill focused on one job.

#### Migrating your old workflows
- **Automatic:** in Antigravity App 2.12.0+, run `/migrate-workflows`. It converts workflows to skills and renames the originals to `.bak`.
- **Manual:** `mv .agents/workflows/deploy.md .agents/skills/deploy/SKILL.md`, then make sure the frontmatter has `name` and a good `description`.

#### Essential skills for a typical project

**`/new-endpoint` — `.agents/skills/new-endpoint/SKILL.md`**
```markdown
---
name: new-endpoint
description: Creates a complete API endpoint (domain entity, command/query, handler, validator, DTO, EF configuration, controller action, frontend API function and React Query hook). Use when adding or changing a backend endpoint end to end. Don't use for database-only changes (use db-migrate) or UI-only work (use new-component).
---

When invoked:
1. Ask first: entity name, operation, special business rules.
2. Create the Domain entity if it doesn't exist.
3. Create Application Command/Query + Handler + Validator + DTO.
4. Create the Infrastructure EntityTypeConfiguration.
5. Create the API Controller endpoint with ProducesResponseType attributes.
6. Create the frontend API function + React Query hook.
7. Run `dotnet build` and confirm 0 errors.
```

**`/new-component` — `.agents/skills/new-component/SKILL.md`**
```markdown
---
name: new-component
description: Creates a typed React component, with a React Query hook when it fetches data, following the project color system. Use when adding or restructuring a UI component. Don't use for backend work.
---

1. Ask: component name, what it displays, data fetching or props only.
2. Create the component with a TypeScript interface for props.
3. If data fetching: create the React Query hook.
4. Apply the project color system (online=blue, offline=amber, expense=red, income=green).
5. Run `npx tsc --noEmit` and confirm 0 errors.
```

**`/db-migrate` — `.agents/skills/db-migrate/SKILL.md`**
```markdown
---
name: db-migrate
description: Creates, reviews and applies EF Core migrations safely. Use when changing the database schema or adding columns/indexes. Don't use for read-only SQL queries or seed data.
---

1. Ask what schema change is needed.
2. Read the affected entity and configuration files.
3. Run: dotnet ef migrations add {Name} --startup-project ../Project.API
4. Read the generated Up() and Down() methods and verify correctness.
5. Verify money columns are decimal(18,2) and FK columns have indexes.
6. Run: dotnet ef database update --startup-project ../Project.API
7. Confirm the migration appears in __EFMigrationsHistory.
```

**Why skills save quota:**
- Procedure and domain knowledge cost nothing until needed (only the description is always in context).
- The agent asks targeted questions up front instead of exploring.
- Consistent output means fewer corrections and retries.

> **Rule of thumb:** a 500-line procedure kept as an always-on rule is paid for on every turn of every session. As a skill it is paid for only in the sessions that need it.

---

### Step 5.5: Review your permissions preset

Antigravity uses a unified permission engine. Every sensitive action is `action(target)` evaluated against **Deny > Ask > Allow** lists, on top of a **permission preset**:

| Preset | Terminal sandbox | Terminal commands | File access | MCP & web |
|---|---|---|---|---|
| **Request Review** | Off | Always ask | Workspace only | Ask |
| **Default** *(default)* | On | Allowed in sandbox; ask outside | Workspace + temp dirs | Ask |
| **Auto** | On | Allowed in sandbox; auto-checked outside | Workspace + temp dirs | Ask |
| **Turbo** | Off | Allowed (unrestricted) | Full filesystem | Allowed |

Change it under *Settings → General → Global Permissions → Permission Preset*, per project under *Settings → Projects*, or from the permissions picker in the message box (App `v2.23.0+`). *Auto* is not available for business/enterprise accounts. In the CLI the equivalent is execution mode (`auto`, `accept-edits`, `default`; cycle with `Shift+Tab`).

Fewer approval prompts mean fewer interruptions and wasted turns, but **don't use Turbo on a machine holding secrets** you can't afford to leak.

---

### Step 5.6: Protect sensitive files (permissions, not ignore files)

Older versions of this guide recommended a `.antigravityignore` file, claiming Antigravity reads it automatically and that it saves tokens. This could **not be confirmed** in the official documentation:
- the pages I consulted never describe `.antigravityignore`;
- one third-party review reports it only appears in a CLI changelog fix, and that Google's docs do not present it as a security boundary;
- a Google developer forum thread notes the old "Agent Gitignore Access" checkbox was consolidated into **Strict Mode** and the permission engine in Antigravity 2.5+.

So: if you already have a `.antigravityignore`, it is harmless but **do not rely on it** to hide secrets. Instead:

1. Add **Deny** rules for secrets and credentials. In the CLI, in `~/.gemini/antigravity-cli/settings.json`:
```json
{
  "permissions": {
    "deny": [
      "read_file(/absolute/path/to/your-project/.env.local)",
      "read_file(/absolute/path/to/your-project/.env.production)",
      "read_file(/absolute/path/to/your-project/backend/Project.API/appsettings.Production.json)",
      "read_file(/home/you/.aws)",
      "write_file(/home/you/.ssh)",
      "command(sudo)",
      "command(rm -rf)"
    ],
    "ask": ["mcp(sqlserver/*)"]
  }
}
```
   (When the sandbox is enabled, use absolute paths or `*` in allow/deny rules. Denying `read_file` on a path also blocks writing to it.) In the App, add the same rules in the permissions settings.
2. Keep real secrets out of the workspace where possible (environment variables, a secret manager).
3. Make sure `node_modules/`, build output and similar junk are in your `.gitignore` as usual — that keeps them out of folder views, diffs and your commits.

---

### Step 5.7: Connect MCP servers

MCP (Model Context Protocol) lets the agent fetch exactly the data it needs (database schema, build logs, issues) instead of you pasting it into chat.

#### Where MCP is configured now
- **App:** *Customizations → Installed → MCP Servers → Add MCP Server (+)*. Use *More actions (⋮) → Copy Config File Path* to find the file.
- **IDE:** **…** in the agent panel → **MCP Servers** (the MCP Store) → *Manage MCP Servers → View raw config*.
- **CLI:** `/mcp` opens the interactive manager.
- **Config files:** global `~/.gemini/config/mcp_config.json`, workspace `<workspace>/.agents/mcp_config.json`. Plugins can also bundle MCP servers. Browse ready-made integrations in the [Marketplace](https://antigravity.google/docs/marketplace/) (`agy plugin install <name>`).

> The old instructions ("Settings → search MCP → Edit in settings.json", `AppData\Roaming\Antigravity\settings.json`) are **obsolete**: MCP lives in `mcp_config.json`.

#### Configuration structure
Each entry needs one transport: `command` (local stdio) or `serverUrl` (remote **Streamable HTTP** only — legacy SSE and `httpUrl` are not supported).

```json
{
  "mcpServers": {
    "sqlserver": {
      "command": "npx",
      "args": ["-y", "mssql-mcp@latest"],
      "env": {
        "DB_SERVER": "YOUR-SERVER-NAME",
        "DB_DATABASE": "YourDatabase",
        "DB_TRUSTED_CONNECTION": "true",
        "DB_TRUST_SERVER_CERTIFICATE": "true",
        "DB_ENCRYPT": "false"
      },
      "timeoutSeconds": 300
    }
  }
}
```

> ⚠️ **Verify the server itself.** I could confirm Antigravity's `mcp_config.json` format, but I could **not** verify the `mssql-mcp` package name, its environment variable names (Windows-auth vs SQL-auth variants), or the tool names an earlier version of this guide mentioned (such as `mssql_list_schema_objects`). Check the README of the SQL Server MCP server you actually install. For SQL authentication, never commit passwords: inject them from an environment variable or secret store, and connect with a **read-only database account** for exploration work.

Useful properties: `enabledTools` / `disabledTools` (allow/deny list of tools), `tools.<name>.eager`, `disabled`, `headers`, `authProviderType: "google_credentials"`, `oauth`, `timeoutSeconds` (default 300 s to connect, 180 s per tool call).

#### Permissions and token behavior
- Unconfigured MCP tools default to **Ask**. Allow/deny with `mcp(server/tool)`, `mcp(server/*)`, `mcp(*)`.
- Tools are **lazy-loaded** by default (schemas on disk, read on demand). Set `"eager": true` only for tools used nearly every turn.
- Disable servers you don't need for the current task (*Customizations → Installed*, or `/mcp`).

#### After changing the config
Restart/reload the server from the MCP manager (or restart the app) and test with a prompt like *"Connect to the database and list all tables."*

---

### Step 5.8: Pick the model and thinking level

Before the first prompt, choose a model and a **thinking level** (`Low`, `Medium` default, `High`, and `Extra` on models that support it). Both persist for the conversation. Full details in [Section 8](#8-models-gemini-4-neon-carbon-hydrogen-argon-and-orchestrator); the short version:

| Task | Suggested choice* |
|---|---|
| Most day-to-day work: features, bug fixes, refactors, multi-file debugging | **Orchestrator** (planner Neon + executor Hydrogen by default) |
| Project scaffold, new feature across layers | **Orchestrator**, or **Gemini 4 Neon** at High |
| Hard architecture, concurrency bugs, multi-repo migrations | **Neon / Carbon** directly, High or Extra |
| Security audit, adversarial verification | **Gemini 4 Carbon** |
| Single-file refactor, simple component, migration, known bug, unit tests | **Gemini 4 Hydrogen**, Low–Medium |
| You're on the Free / Plus plan | **Gemini 4 Hydrogen** (the only frontier-tier model on those plans) |
| Quota running low | **Hydrogen** at Low; avoid swarms and Extra |

\* These are practical heuristics built on Google's own guidance for [when to use Orchestrator, Neon/Carbon and Hydrogen](https://antigravity.google/docs/models/); they are not official rules.

> **Planning/Fast modes:** older guides described a *Planning vs Fast* toggle. Current docs control reasoning depth through the **thinking level** and plan up front with **`/plan`**. (A "Fast" label still appears as a variant tag on the Flash models in the selector.)

---

### Step 5.9: Plan, then write the first prompt

For anything non-trivial, agree on a plan before any code changes:

```
/plan Set up the project structure for [Project Name]: [stack, folders, what NOT to do yet]
```
`/plan` explores the codebase, clarifies requirements and drafts a reviewable implementation plan before edits. Add `/grill-me` (`/plan /grill-me <task>`) to be interviewed one question at a time, with a recommended answer for each, before the agent starts. Review and approve the plan in the **Implementation plan** artifact.

#### Template for a first project prompt
```
Set up the complete project structure for [Project Name].

Backend ([Tech Stack]):
- [List exactly what to create with exact names]
- [File paths, class names, package names]
- [What NOT to do yet]

Frontend ([Tech Stack]):
- [List exactly what to create]
- [Folder structure, file names]
- [What NOT to do yet]

Do NOT add business logic yet. Structure and boilerplate only.
After completing, run [build command] and confirm 0 errors.
```

#### The golden rule of prompts
Every prompt must answer 3 questions:
1. **What** — exact entity/file/function name
2. **Where** — exact file path
3. **Done when** — what success looks like (0 errors, specific behavior)

| ❌ Bad prompt | ✅ Good prompt |
|---|---|
| "add login" | "Create POST /api/auth/login in AuthController. Use LoginCommand + Handler in Application layer. Return JWT token in LoginResponseDto. Run dotnet build → 0 errors." |
| "make a component" | "Create WalletCard in /src/components/Dashboard/WalletCard.tsx. Props: label (string), balance (number), type ('online'\|'offline'\|'total'). Display balance using formatCurrency(). Run npx tsc --noEmit → 0 errors." |
| "fix the bug" | "In TransactionRepository.cs line 47, the GetByUserId query is missing AsNoTracking(). Add it and run dotnet build." |

---

## 6. Setup — existing project / new task

When your project already runs and you want to add a feature or fix something, you don't need to redo Section 5.

### Step 6.1: Update `AGENTS.md` if needed
- New entity or module? Add its path reference.
- Folder structure changed? Update it.
- New library? Add it to the tech-stack line.

Do **not** paste the feature description into `AGENTS.md` — it loads on every turn.

### Step 6.2: Check that your customizations are actually loaded
Open *Customizations → Installed* (App) or *Customizations* (IDE) and confirm the rules and skills you expect are listed. If a rule is missing, check its frontmatter (`trigger` must be one of `always_on`, `model_decision`, `glob`, `manual`) and that the file sits directly in `.agents/rules/`.

### Step 6.3: Use an existing skill if one fits
Before writing a long custom prompt, check whether a skill covers the task:

| Task | Use |
|---|---|
| New API endpoint | `/new-endpoint` |
| New React component | `/new-component` |
| Database migration | `/db-migrate` |
| Domain-specific feature | `/your-custom-skill` |

No skill for a task you repeat? Create one (5 minutes), or run `/learn` after the task to have the agent propose a skill/rule from what you corrected.

### Step 6.4: Plan complex tasks first
For anything touching 3+ files or non-trivial business logic, run `/plan` (optionally with `/grill-me`) **in a fresh conversation** and approve the plan before implementation. The plan makes the executing agent follow a script instead of exploring and guessing.

**Optional — plan outside Antigravity.** You can still draft a plan in a general chat assistant (for example Claude or ChatGPT) and paste it in as your prompt. This helps most when you're on the Free/Plus plan or have exhausted your Antigravity quota — but note that those assistants have their own usage limits, and on paid Antigravity plans `/plan` plus Orchestrator usually makes it unnecessary. Template:
```
I'm building a [project type] using [tech stack].
Here are my relevant files: [paste files]

I want to add: [describe the feature]

Give me a step-by-step implementation plan with:
- Exact file paths for each file to create or modify
- Exact class/method/component names
- What each file should contain
- Business rules to enforce
- What "done" looks like (build command + expected result)
```

### Step 6.5: Write a scoped prompt

**Name the exact files** (`@`-mentions pass paths, not contents):
```
In @backend/Project.Application/Features/Transactions/Create/CreateTransactionCommandHandler.cs
the handler is missing the UserId filter.
Add .Where(t => t.UserId == request.UserId) to the query on line 23.
Run dotnet build → 0 errors.
```

**Tell the agent what NOT to read:**
```
Do not read any frontend files.
Focus only on: TransactionRepository.cs and ITransactionRepository.cs
```

**Set a done condition:**
```
Done when: dotnet build shows 0 errors and 0 warnings.
```

**Quote exact lines:** in the App, select text in a response, diff or artifact and click **Quote** (`Cmd/Ctrl + L`).

**Start a new conversation for each task** (*New Conversation* in the App, `/clear` or `/new` in the CLI). For long sessions use `/compact <focus>` at milestones and `/btw` for side questions.

---

## 7. Deep dive: each customization tool

### 7.1 `AGENTS.md` / `GEMINI.md`
- **What:** project identity, always on, no frontmatter. Also supported inside `.agents/`.
- **Quota impact:** high — paid every turn.
- **Optimization:** short; paths instead of content; 24 KB per-file cap; shares the 20,000-token rules budget.

### 7.2 Rules (`.agents/rules/*.md`)
- **What:** constraints and invariants, with mandatory YAML frontmatter and a `trigger`.
- **Quota impact:** medium for `always_on`/`glob` (paid when active); low for `model_decision`/`manual`.
- **Optimization:** short imperative statements, split by layer, scope with `glob`, use `model_decision` for long guides, keep each file under 24 KB (and ideally under 100 lines).

### 7.3 Skills (`.agents/skills/<name>/SKILL.md`)
- **What:** reusable procedures and domain knowledge, loaded on demand, invocable with `/<name>`; they replace legacy workflows.
- **Quota impact:** high savings — only name + description are always in context.
- **Optimization:** one job per skill, precise descriptions with negative triggers, body under ~500 lines, details in `references/`, repetitive logic in `scripts/`.

### 7.4 MCP servers
- **What:** connections to databases, trackers, build systems and APIs; configured in `mcp_config.json`.
- **Quota impact:** high savings versus pasting context — tools are lazy-loaded by default.
- **Optimization:** prefer MCP over pasting; disable unused servers; `eager` only for hot tools; restrict with `enabledTools`/`disabledTools`; gate with `mcp(...)` permissions.
- **Where to find them:** Marketplace and MCP Store. Examples of official guidance include the *Google Developer Knowledge* MCP server for up-to-date Google docs (no API key; uses your Google credentials). For other servers (GitHub, filesystem, memory, databases), use the versions listed in the Marketplace or the server's own documentation rather than relying on package names remembered from older guides.

### 7.5 Plugins and Marketplace
- **What:** bundles of skills, rules, MCP servers, subagents and hooks, installed with `/plugin` or `agy plugin install <name>`; Google also publishes curated bundles (Firebase, Android, Chrome DevTools, Flutter, Maps, and more) under [Build with Google](https://antigravity.google/docs/build-with-google/).

### 7.6 Subagents, Swarm, Teamwork, Boost (multi-agent)
- **Subagents:** isolated helper agents, useful when a task splits into independent pieces with their own context.
- **`/swarm`:** a coordinator plus parallel workers in isolated git worktrees plus adversarial verifiers, coordinating on a shared message board; has a Board/Roster/Graph UI. Consumes quota much faster than a single chat.
- **`/teamwork`:** agent team for multi-day projects, migrations and research (paid plans).
- **`/boost`:** multi-agent deep reasoning for hard bugs, race conditions and algorithms (paid plans).
- **`/run-workflow`:** dynamic workflows — the agent writes and runs a script orchestrating many agents.
- See [Choose between Swarm, Teamwork, Boost and subagents](https://antigravity.google/docs/swarm#choose-between-swarm-teamwork-boost-and-subagents). For everyday single-session work, **Orchestrator** is cheaper.

### 7.7 Hooks, sidecars and schedules
- **Lifecycle hooks:** run your scripts at points in the agent loop (for example block shell commands that modify files outside the workspace).
- **`/schedule`** wakes the agent later in the same conversation; **`/automation`** (App) sets up recurring background tasks.

---

## 8. Models: Gemini 4 Neon, Carbon, Hydrogen, Argon and Orchestrator

Antigravity runs on a harness co-trained with Google DeepMind's Gemini models. The Gemini 4 family rolled out in Antigravity between October and November 2026.

### 8.1 The Gemini 4 family at a glance

| Model | Rolled out in Antigravity | Positioning | Thinking levels | Availability (docs, Dec 2026) |
|---|---|---|---|---|
| **Gemini 4 Neon** | Nov 18, 2026 | The "sweet spot": frontier-level intelligence with fast end-to-end completion for demanding daily work. **Default for new conversations** where available | Low, Medium (default), High, **Extra** | Pro (paid, or trial on eligible premium devices), Ultra, Enterprise. Not on Free/Plus |
| **Gemini 4 Carbon** | Nov 10, 2026 | Google's strongest model for long-horizon software engineering, knowledge work, science and cybersecurity; explores thoroughly and spends more tokens | Low, Medium, High | Pro (paid), Ultra, Enterprise. Not on Free/Plus |
| **Gemini 4 Hydrogen** | Nov 12, 2026 | Fast, dependable everyday driver; efficient executor in Orchestrator | Low, Medium (default), High, **Extra** (`xhigh`) | **All plans**; default on Free, Plus and standard Pro trial |
| **Gemini 4 Argon** | Oct 13, 2026 | Earlier flagship for the hardest complex workflows (engineering, legal/finance work, cyber defense) | Low, Medium, High | Listed for **Enterprise only** in the current model table |
| **Orchestrator** | Nov 12, 2026 (Neon pairing Nov 18) | Not a model: a planner model + a faster executor model in one conversation | Set per role in settings / `/model` | Pro (paid/eligible trial), Ultra; Enterprise (fixed Carbon High + Hydrogen High) |

Also present in the current docs: **Claude Sonnet 5.5 (thinking)** and **Claude Opus 5.5 (thinking)** on paid Pro, Ultra and Enterprise (separate Claude quota meter), and legacy **Gemini 3.8 / 3.7 / 3.6 Flash** and **Gemini 3.1 Pro**, listed for Enterprise only. Additionally, **Nano Banana 2** is used internally for generative image tasks (UI mockups, diagrams) and is not selectable.

### 8.2 Peculiarities, model by model

**Gemini 4 Neon**
- Context window up to **512K tokens**; four thinking levels including `Extra` (`xhigh` in the CLI: `--model gemini-4-neon-xhigh` or `--effort xhigh`).
- Google reports: #3 overall on the Artificial Analysis Intelligence Index (score 61) at Extra High; #1 on the Artificial Analysis Coding Agent Index (58.6) and Zapier's AutomationBench (56.3%); at its default High level, 32% lower cost per task than Carbon; and its lowest fabrication rate yet in internal Antigravity testing.
- Best for repo-level edits, debugging, refactoring, secure code generation and grounded analysis.

**Gemini 4 Carbon**
- Built for deep, long-horizon work: explores thoroughly, reasons deeply and runs extended verification loops — **using more tokens**.
- Launched together with `/swarm`; Google recommends it for coordinator, architecture, cybersecurity-audit and adversarial-verifier roles, with lighter, faster models doing the parallel edits.
- Google reports #1 on CursorBench 4.0 and Perplexity's WANDR benchmark.
- Carbon is also the planner in Enterprise's fixed Orchestrator (Carbon High + Hydrogen High). Antigravity's own docs show Carbon on paid Pro as well, although the launch post originally listed it for Ultra only — check your model selector.

**Gemini 4 Hydrogen**
- Available on every plan, so it is the model you'll use most on Free/Plus.
- Google reports an Artificial Analysis Intelligence Index score of 51 (54 at its highest setting), above Argon's 50, and 57% on Terminal-Bench 4.1 versus 18.2% for Gemini 3.8 Flash.
- Ideal for package upgrades, de-duplication, scaffolding boilerplate, unit tests for well-defined functions, documentation updates and quick scripts.

**Gemini 4 Argon**
- Launched Oct 13, 2026 as the model for hardest problems: Google cited internal results such as a 30% decrease in post-submit rollbacks and security audits that found issues earlier frontier models missed. Today it is listed only for Gemini Enterprise; individual Pro/Ultra users should use Neon or Carbon.

**Orchestrator**
- Not a router that picks one model upfront. A **planner** explores the codebase read-only, writes a plan with re-planning triggers, then an **executor** edits, builds and tests. If the executor hits friction (for example a verification failing twice), control returns to the planner, which repairs the plan; on longer tasks the planner reviews progress.
- Default pairing: planner **Gemini 4 Neon**, executor **Gemini 4 Hydrogen**. Supported planners: Neon, Carbon, Claude Opus 5.5. Supported executors: Hydrogen, Neon, Claude Sonnet 5.5.
- Configure in the App under *Settings → Models → Orchestrator Settings* (or hover Orchestrator in the model selector to override the planner for one conversation). CLI: `/model` → Orchestrator row (`Tab` selects the executor in v1.5.14+), or `agy --model "Orchestrator (Carbon)"`. `/effort` doesn't apply to it.
- Google reports that, for Carbon + Hydrogen on Terminal-Bench 4.1, Orchestrator reached near-Carbon success while using on average **24% less quota** and finishing **19% faster**.
- Google's recommendation: **Orchestrator is the default for most day-to-day development**; pick Neon/Carbon alone only when every step needs maximum reasoning on one model; pick Hydrogen alone for quick, well-defined tasks without a planning phase.

> Benchmark figures above are Google's own claims from its launch posts, not independent measurements. Model availability by plan changes — always confirm in the model selector and on the [models page](https://antigravity.google/docs/models/).

### 8.3 Thinking levels
- `Low`: quick interactive edits. `Medium` (default): everyday work. `High`: complex multi-step problems. `Extra`: maximum reasoning budget (Neon, Hydrogen).
- Changing the model while the agent is running takes effect after the current turn.
- CLI: `/effort low|medium|high|xhigh`, or `--effort`; `agy models` lists identifiers available to your account.

---

## 9. Commands worth knowing

| Command | Use it to | Where |
|---|---|---|
| `/plan` | Explore, clarify and draft a reviewable plan before edits | App, CLI, IDE |
| `/grill-me` | Be interviewed one question at a time before work starts | App, CLI, IDE |
| `/goal` | Keep working without pausing until the goal is verified complete | App, CLI, IDE |
| `/compact [focus]` | Summarize history into a checkpoint to free context | App, CLI |
| `/btw <question>` | Ask a side question in a read-only fork (no history impact) | App, CLI, IDE |
| `/context` | See how tokens split across messages, tools, rules, skills, MCP | CLI |
| `/usage`, `/credits` | Check quota and AI credit balance | CLI (and some IDE extensions) |
| `/boost` | Multi-agent deep reasoning on hard problems (paid) | App, CLI, IDE |
| `/swarm`, `/teamwork` | Agent teams for large changes / multi-day projects | App+CLI / App+CLI+IDE |
| `/run-workflow` | Dynamic workflow: script orchestrating many agents | App, CLI |
| `/browser` | Browser subagent for UI checks and screenshots | App, CLI, IDE |
| `/schedule`, `/automation` | Recurring or deferred agent work | App, CLI, IDE / App |
| `/learn` | Turn session corrections into rules or skills | App, CLI, IDE |
| `/migrate-workflows` | Convert legacy workflows to skills | App 2.12.0+ |
| `/antigravity-guide` | Ask how to use/configure Antigravity from the official docs | App, CLI |
| `/rewind`, `/fork`, `/clear` | Roll back, branch, or reset (CLI); App has Revert / Fork / New Conversation | CLI / App |

Full lists: [Slash commands overview](https://antigravity.google/docs/slash-commands/) and [CLI reference](https://antigravity.google/docs/cli/reference/).

---

## 10. Prompt writing guide

### The 3-part formula
```
[WHAT] + [WHERE] + [DONE WHEN]
```
Example:
```
[WHAT]      Create CreateTransactionCommand + Handler + Validator in Application layer.
[WHERE]     File: /backend/Project.Application/Features/Transactions/Create/
[DONE WHEN] Run dotnet build → 0 errors before finishing.
```

### Templates by task type

#### New feature (multi-file)
```
/plan /new-endpoint

Entity: {EntityName}
Operation: {Create/Read/Update/Delete/List}
Business rules:
- {rule 1}
- {rule 2}
Files to create:
- /backend/.../Command.cs
- /backend/.../Handler.cs
- /frontend/src/api/{entity}.api.ts
Done when: dotnet build + npx tsc --noEmit both show 0 errors.
```

#### Bug fix
```
File: {exact file path}
Problem: {describe exactly what is wrong, include line number if known}
Fix: {describe exactly what the correct behavior should be}
Do NOT change any other files.
Done when: {specific behavior or build result}
```

#### Database change
```
/db-migrate

Change: Add {ColumnName} ({type}) to {TableName} table.
Reason: {why this column is needed}
Constraints: {not null / default value / index needed?}
Done when: Migration applied, dotnet build 0 errors.
```

#### React component
```
/new-component

Name: {ComponentName}
Location: /frontend/src/components/{Category}/{ComponentName}.tsx
Displays: {exactly what it shows}
Props: {propName: type, propName: type}
Data fetching: {yes/no — if yes, from which endpoint}
Done when: npx tsc --noEmit 0 errors, component renders without console errors.
```

### Always include
- Exact file paths (`@`-mentions)
- Exact class/function/component names
- A build/typecheck command as the done condition
- What NOT to change

### Never put in prompts
- Vague descriptions ("make it better", "fix the issue")
- Multiple unrelated tasks in one prompt
- Requests to "review the whole project"
- Open-ended exploration ("see what you can find")

---

## 11. Cost drivers by activity

The previous version of this guide listed precise token counts per activity. Those figures were not backed by official sources, and quota is now measured by work done rather than a fixed token price, so they have been replaced with qualitative guidance:

| Activity | Main cost drivers | Cheapest sensible setup |
|---|---|---|
| New feature (3+ files) | Exploration, retries, high reasoning on routine steps | `/plan` → Orchestrator → one skill-guided conversation |
| Single component | Over-broad context | Hydrogen Low/Medium, `@`-mention files, `/new-component` |
| Bug fix | Searching for the bug | Name file + line, Hydrogen, targeted test |
| DB migration | Reviewing generated SQL | `/db-migrate`, Hydrogen |
| Project scaffold | Large output, many files | `/plan` first, Orchestrator or Neon High, boilerplate only |
| Code review / audit | Reading large diffs | Scope to a diff or folder; Carbon only when depth is needed |
| Multi-agent (`/swarm`, `/teamwork`) | Parallel agents all consuming quota | Only for work that is truly parallel; pin cheap models to routine roles |

### Biggest quota wasters (ranked, heuristic)
1. **Vague prompts** — exploration plus retries
2. **Long conversation threads** — history re-processed every turn
3. **Always-on bloat** — oversized `AGENTS.md` and `always_on` rules
4. **Max reasoning / strongest model on every step** — use Orchestrator or Hydrogen for routine work
5. **Multi-agent modes by default**
6. **Pasting content an MCP server could fetch**, and enabled-but-unused MCP servers with eager tools
7. **Noisy command output** — run one test file or use `--bail` so passing logs don't flood context

---

## 12. When quota runs out

### Option A: Wait for the refresh
Free/Plus: weekly. Pro/Ultra: every five hours (until the weekly limit). Check where you stand with *View Usage* in the model selector, the Settings page, or `/usage` in the CLI.

### Option B: Switch model or thinking level
Switch to **Gemini 4 Hydrogen** (the lightest option, and available on every plan) and lower the thinking level. Gemini and Claude have separate meters, so on a paid plan you may still have room on the other family.

### Option C: Use AI credits (Pro/Ultra)
Buy [AI credits](https://one.google.com/ai/credits) and set **AI Credit Overages** to *Always* to keep working above the baseline quota (the default option *Never* waits for the refresh). Credits are billed at standard Gemini Enterprise consumption pricing. In the CLI: `/credits`. See also [Pay As You Go](https://antigravity.google/docs/pay-as-you-go/).

### Option D: Plan outside Antigravity
Draft plans in a general-purpose chat assistant and come back to Antigravity only for execution (see [Step 6.4](#step-64-plan-complex-tasks-first)).

### ❌ No longer an option: bring your own API key
Earlier versions of this guide described pasting an AI Studio API key under *Settings → Models* to use "free daily quota". The current Plans page states that **bring-your-own-key or bring-your-own-endpoint is not supported** for additional rate limits. Enterprises can instead use Gemini Enterprise licenses or pay-as-you-go billing via Google Cloud.

---

## 13. Quick reference cheatsheet

### Before starting ANY session
- [ ] Open the correct project root as the workspace
- [ ] `AGENTS.md` is current and short
- [ ] Rules/skills you expect are listed under *Customizations → Installed*
- [ ] Model and thinking level chosen for the task (default: Orchestrator, Medium)
- [ ] Start a NEW conversation (don't continue old threads)

### Before starting a NEW PROJECT
- [ ] Write `AGENTS.md`
- [ ] Create `.agents/rules/*.md` **with frontmatter** (`trigger`, `description`/`globs`)
- [ ] Create skills for repeatable tasks (`.agents/skills/<name>/SKILL.md`) — not workflows
- [ ] Add deny rules for secrets (permissions), not just an ignore file
- [ ] Configure MCP in `mcp_config.json` (global or `.agents/`), then verify the connection
- [ ] Check your permission preset (Default / Auto / Request Review)
- [ ] Run `/plan` before the first scaffold prompt

### Before starting a NEW TASK on an existing project
- [ ] Does a skill exist for this? → use `/<skill-name>`
- [ ] 3+ files or tricky logic? → `/plan` (optionally `/grill-me`) first
- [ ] New conversation
- [ ] Prompt = What + Where + Done when
- [ ] Right model: Hydrogen for simple, Orchestrator for most, Neon/Carbon for hard

### Prompt quality check
- [ ] Names specific files/classes?
- [ ] Says where things go?
- [ ] Has a build/typecheck done condition?
- [ ] One task only?

### Model quick pick
```
Simple, well-defined task        → Gemini 4 Hydrogen, Low/Medium
Most daily development           → Orchestrator (Neon plans, Hydrogen executes)
Hard reasoning, single model     → Gemini 4 Neon, High/Extra
Deep/long-horizon, audits        → Gemini 4 Carbon
Free or Plus plan                → Gemini 4 Hydrogen
Running low on quota             → Hydrogen, Low; no swarms
```

### Session hygiene
```
/compact <focus>   at milestones      /btw   side questions
/context           (CLI) see usage    Revert/Fork (App), /rewind /fork (CLI)
New Conversation   between tasks      /usage check quota
```

---

## 14. Revision notes: what changed and what was removed

**Updated**
- Product naming and structure: Antigravity App 2.x, CLI (`agy`), IDE, IDE extensions, SDK; Agent Manager evolved into the App.
- Models: replaced Gemini 3 Pro / Flash / "Claude Sonnet" with Gemini 4 Neon, Carbon, Hydrogen, Argon, Orchestrator, Claude Sonnet 5.5 / Opus 5.5, plus legacy Enterprise-only models.
- Reasoning control: thinking levels (`Low`–`Extra`) and `/plan` replace the Planning/Fast framing.
- Instructions file: `AGENTS.md` (or `GEMINI.md`); `gemini.md` is documented as `GEMINI.md`.
- Rules: mandatory YAML frontmatter, snake_case `trigger` values, flat folder, size/token budgets.
- Skills: documented limits, negative triggers, locations, slash invocation.
- MCP: `mcp_config.json` locations, Streamable HTTP, lazy/eager loading, permissions.
- Quota section rewritten around real plan behavior (weekly vs five-hour refresh, AI credits, separate Claude meter).
- Permissions: added presets, deny rules and sandbox.

**Removed or corrected as obsolete or unverifiable**
- **Workflows** (`.agents/workflows/`): deprecated in favor of skills; Dynamic Workflows are a different feature.
- **`.antigravityignore`** as a recommended, auto-read step and "indexing burns tokens": not confirmed by official docs; Tab completions are unlimited.
- **MCP via `settings.json`** and the Windows `AppData` path: obsolete.
- **Bring-your-own API key (AI Studio)**: not supported per the Plans page.
- **`.antigravity/` folder** mention, and `GUIDELINES.md` / `INSTRUCTIONS.md` as auto-read files.
- **Specific token numbers** (e.g. 200–400K → 30–60K, per-activity table, "10,000–50,000 background tokens"): unverifiable, replaced by qualitative guidance.
- **Rule files without frontmatter** in the examples: they would have been silently discarded.
- **SQL Server MCP details**: kept only as an *unverified* example; check the server's own docs.

**Could not verify** (flagged in the text): `mssql-mcp` package/variables/tool names; independent confirmation of Google's benchmark claims; any official statement on `.antigravityignore`.

---

## 15. Sources

Official Antigravity documentation and blog (retrieved Dec 3, 2026):
- Overview — https://antigravity.google/docs/overview/
- Choose a model — https://antigravity.google/docs/models/
- Plans — https://antigravity.google/docs/plans/
- Rules — https://antigravity.google/docs/rules/
- Skills — https://antigravity.google/docs/skills/
- Workflows to skills migration — https://antigravity.google/docs/migration/workflows-to-skills/
- MCP — https://antigravity.google/docs/mcp/
- Permissions — https://antigravity.google/docs/permissions/
- Context windows and tokens — https://antigravity.google/docs/learn/context-and-tokens/
- Slash commands overview — https://antigravity.google/docs/slash-commands/
- Blog: Gemini 4 Argon (Oct 13, 2026) — https://antigravity.google/blog/gemini-4-argon-in-google-antigravity
- Blog: Gemini 4 Carbon and /swarm (Nov 10, 2026) — https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity
- Blog: Gemini 4 Hydrogen and Orchestrator (Nov 12, 2026) — https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity
- Blog: Gemini 4 Neon (Nov 18, 2026) — https://antigravity.google/blog/gemini-4-neon-in-google-antigravity

Community / third-party (used only for the points flagged above):
- Gemini CLI issue on shared `~/.gemini/GEMINI.md` — https://github.com/google-gemini/gemini-cli/issues/16058
- Google AI Developers Forum, "AG IDE - Gitignore Access" — https://discuss.ai.google.dev/t/ag-ide-gitignore-access/179272
- Antigravity auto mode & auto-accept guide (on `.antigravityignore`) — https://agentpedia.codes/blog/antigravity-auto-accept-autopilot-guide

*This guide covers Google Antigravity as of December 2026. Features, plan limits and model availability change frequently; confirm in the app (Customizations, model selector, Settings → usage) and in the official docs.*
