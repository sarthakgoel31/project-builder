---
name: project-builder
description: Use when someone wants to create a new project, start building a new app or SDK, scaffold a new system, or says "let's create a project" and describes an outcome they want.
argument-hint: "<project description or outcome>"
disable-model-invocation: true
---

# Project Builder

## What This Skill Does

Scaffolds a complete, production-ready Claude Code project from just a description of the outcome you want.

Given a plain-language description, this skill:
1. Runs a structured discovery interview to understand the project fully
2. Proposes the full project architecture: agents, inputs, src structure, .env, hosting
3. Decides which shared agents already exist vs. which need to be created
4. Calls agent-architect to create all agent files
5. Creates all folders, README files, .env.example, and updates CLAUDE.md

After running this skill, you should be able to drop in your input files and start building source code immediately.

---

## Step 1: Get the Project Description

If `$ARGUMENTS` is provided, use it as the starting description. Otherwise ask:

> "What do you want to build? Describe the outcome — what it does, who uses it, and any tech or constraints you already know about."

Wait for their answer.

---

## Step 2: Discovery Interview

Run a focused discovery interview. Ask ONE round at a time using AskUserQuestion. Move to the next round only after the user answers. Skip any round that was already answered in their initial description.

**Round 1 — Outcome & Users**
- What is the end outcome for the user? What do they do, get, or achieve?
- Who uses this? (internal team, end users, developers, etc.)
- Is this a user-facing app, an internal SDK/API, a data pipeline, or something else?

**Round 2 — Tech Stack & Integrations**
- What tech stack do you want? (language, framework, mobile/web/CLI)
- What external services does it connect to? (databases, APIs, AI providers, messaging, etc.)
- Does it need authentication? If yes, what kind? (OTP, OAuth, API key, session, etc.)

**Round 3 — Inputs You Will Provide**
- What API docs, schema files, config files, or reference documents will you provide?
- Are there any SQL queries, example data, or templates I should know about?
- Will you upload these as files or paste them inline?

**Round 4 — Output & Hosting**
- What does a "successful run" produce? (streamed response, a file, a chart, a voice output, etc.)
- Where will this be hosted? (Render, Vercel, Netlify, Railway, self-hosted, etc.)
- Does it need a public-facing UI? API docs page? Internal dashboard?

**Round 5 — Speed & Scale (optional but important)**
- Are there latency requirements? (e.g., "first response in < 2s")
- Approximate number of users? (prototype, 10s, 100s, 1000s)
- Any cost constraints on API usage?

After all rounds, do NOT summarize yet — proceed directly to Step 3.

---

## Step 3: Reason & Plan (Internal Thinking)

Before presenting anything, reason through the full project architecture:

**Folder name:**
- Pick a short, lowercase, hyphenated name (e.g., `flo-analytics-llm`, `myvoicebooks-api`)

**Check existing shared agents:**
- Glob `.claude/agents/` — list every existing shared agent
- For each shared agent: does this project need it? (security reviews, QA, Snowflake access, etc.)
- Only propose creating a new shared agent if NO existing one covers that concern

**Check existing projects for patterns:**
- Glob `.claude/projects/` — see what other projects exist
- Are there patterns to reuse (same hosting, same auth, same DB)?

**Agents needed (follow council pattern by default):**
Always include a manager agent. Always include security-agent and qa-agent from shared — do not recreate them unless they truly don't exist. For every new project, the default agent set is:

| Role | Where | Create? |
|---|---|---|
| `[project]-manager-agent` | project folder | Always — orchestrates the pipeline |
| `security-agent` | shared `.claude/agents/` | Only if missing |
| `qa-agent` | shared `.claude/agents/` | Only if missing |
| Specialist agents | project or shared | Based on concerns below |

Specialist agents to consider (create only what's needed):
- **Data / DB agent** — if it queries Snowflake, Postgres, BigQuery, etc.
- **Auth agent** — if it has a non-trivial auth flow
- **LLM/AI agent** — if it calls LLMs with complex prompt management
- **RAG agent** — if it retrieves context before LLM calls
- **Voice agent** — if it does STT/TTS
- **Ingestion agent** — if it pulls data from external sources on a schedule
- **Gateway/proxy agent** — if it bridges two other systems

Shared vs. project-specific:
- **Shared** (`.claude/agents/`): any agent that could be reused across multiple projects (security, QA, DB, voice)
- **Project-specific** (`.claude/projects/[name]/agents/`): any agent tied to this project's domain logic

**Inputs needed from user:**
- What files does the user need to upload to `inputs/`?
- What API docs, schemas, SQL files, etc. are required before building starts?

**Source code structure:**
- What top-level folders does `src/` need? (e.g., `routes/`, `agents/`, `scripts/`, `lib/`)
- What are the 3-5 most critical source files to build? (entry point, core pipeline, DB connector)
- What package manager / build tool? (npm, yarn, pip, cargo, etc.)

**.env variables:**
- List every env var the project will need, grouped by provider
- Mark which ones are required vs. optional

**Hosting:**
- Frontend: Netlify → Vercel if limits hit
- Backend API: Render → Railway if limits hit
- DB / Vector: in-memory → Supabase if scaling needed

---

## Step 4: Present the Full Project Plan

Show the complete plan in one structured response. Do NOT create any files yet.

```
## Project Plan: [Project Name]

**What it is:** [one sentence]
**Folder:** `.claude/projects/[folder-name]/`
**Tech stack:** [language, framework, key libraries]

---

### Agents

**Shared (reused from `.claude/agents/`):**
- security-agent ✓ (already exists)
- qa-agent ✓ (already exists)
- [other-shared-agent] ✓ / ✗ (needs creation)

**New — Shared (will be added to `.claude/agents/`):**
- [agent-name]: [one-line role]

**New — Project-specific (`.claude/projects/[name]/agents/`):**
- [agent-name]: [one-line role]
- [agent-name]: [one-line role]

---

### Pipeline / Flow

[Name each agent in order of execution, show what flows between them]

---

### Inputs Needed From You

| File | Purpose | Where to drop |
|---|---|---|
| [filename] | [what it is] | `inputs/` |

---

### Source Code Structure

```
src/
├── [folder]/    ← [what it holds]
├── [folder]/    ← [what it holds]
scripts/
├── [script].js  ← [what it does]
```

---

### .env Variables

```
# [Provider Name]
VAR_NAME=           # [description]
VAR_NAME=           # [description] (optional)
```

---

### Hosting Plan

- **Frontend:** [platform + fallback]
- **Backend:** [platform + fallback]
- **Data:** [in-memory / DB + fallback]
```

After showing the plan, ask:

> "Does this look right? Any changes before I scaffold it?"

Wait for confirmation. If they request changes, update the plan and show it again. Only proceed once they say yes.

---

## Step 5: Scaffold the Project

Once the plan is approved, create everything in this order:

**1. Create the project folder structure**
```
.claude/projects/[name]/
├── agents/
├── inputs/
│   └── README.md
└── .env.example
```

**2. Write `inputs/README.md`**
Tell the user exactly what files to drop here, what each file should contain, and what format (markdown, SQL, JSON, HTML). Be specific — copy from the inputs table in the plan.

**3. Write `.env.example`**
Group by provider. Include every variable from the plan. Use empty values (`VAR=`). Add a comment for each. Mark optional vars with `# optional`.

**4. Handle shared agents**
- For each shared agent that already exists: note it in the summary, do nothing
- For each shared agent that needs creation: follow agent-architect Step 6 format, create at `.claude/agents/[name].md`

**5. Create project-specific agents**
Follow agent-architect Step 6 format exactly. Create at `.claude/projects/[name]/agents/[name].md`.

For every agent:
- Fill in all sections: Role, Responsibilities, Approach, What It Does NOT Do, Output Format
- Set `model:` correctly (haiku for narrow tasks, sonnet for most, opus only for complex reasoning)
- Set `allowed-tools:` to only what the agent actually needs
- Never leave placeholder text — make it ready to use

**6. Update CLAUDE.md**
Add the new project to the Projects section table:
```markdown
| [project-name] | [one sentence description] |
```
And add any new shared agents to the Shared Agents table.

---

## Step 6: Confirm and Hand Off

After scaffolding, output this summary:

```
## Project Scaffolded: [Name]

**Location:** `.claude/projects/[name]/`

### What was created:
- `inputs/README.md` — drop zone instructions
- `.env.example` — copy to `.env` and fill in values
- `agents/[name].md` — [role]
- (+ any shared agents created or reused)

### What you need to do next:
1. Drop these files into `inputs/`:
   - [file] — [what it is]
2. Copy `.env.example` → `.env` and fill in:
   - [VAR] — where to get it
3. Ready to build source code when you are.

### Shared agents reused from `.claude/agents/`:
- [agent-name] ✓
```

---

## Notes

- **Never create more than 6 total agents** for a single project (shared + project-specific combined). Consolidate if needed.
- **Never overwrite existing agent files.** Skip and tell the user.
- **Always wait for explicit plan approval** before creating any files.
- **Council pattern is non-negotiable** — every project gets a manager agent. Security and QA are always in the pipeline even if they're shared agents.
- **Shared agents are preferred** — if an agent would be useful across projects, place it in `.claude/agents/` not in the project folder.
- **Do not build source code** — this skill scaffolds the Claude Code infrastructure only. Source code is a separate step.
- **Do not guess at API keys or credentials** — `.env.example` values are always blank.
- **Source code structure is a proposal only** — list it in the plan, but don't create any `src/` files. That comes when the user says "let's build the code."
