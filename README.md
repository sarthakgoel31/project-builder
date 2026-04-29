# Project Builder

**Scaffold a production-ready Claude Code project from a plain-language description.**

## What It Does

Project Builder takes a description of what you want to build and scaffolds the complete Claude Code infrastructure for it -- agents, input directories, environment variables, hosting plan, and CLAUDE.md registration. After running this skill, you have a fully structured project ready for source code development. No boilerplate setup, no forgotten config files, no misaligned agent architecture.

## How It Works

1. You say "let's create a project" or describe what you want to build
2. A 5-round discovery interview gathers requirements:
   - **Round 1:** Outcome and users (what it does, who uses it, app vs SDK vs pipeline)
   - **Round 2:** Tech stack and integrations (language, framework, databases, APIs, auth)
   - **Round 3:** Inputs you will provide (API docs, schemas, SQL files, example data)
   - **Round 4:** Output and hosting (what a successful run produces, where it deploys)
   - **Round 5:** Speed and scale (latency requirements, user count, cost constraints)
3. The skill scans existing shared agents (`.claude/agents/`) and projects (`.claude/projects/`) to reuse what already exists
4. A full project plan is presented: folder structure, agent roster, pipeline flow, required inputs, source code layout, env vars, and hosting plan
5. You review and approve (or revise) the plan
6. The skill scaffolds everything: directories, agent markdown files, `.env.example`, `inputs/README.md`, and CLAUDE.md updates

## Key Features

- **Discovery-driven:** Five focused interview rounds ensure the architecture matches what you actually need -- no assumptions
- **Council pattern by default:** Every project gets a manager agent, plus security and QA agents in the pipeline (reused from shared agents when they exist)
- **Smart agent design:** Only creates specialist agents that are genuinely needed (data, auth, LLM, RAG, voice, ingestion, gateway) -- never more than 6 total
- **Shared vs project-specific routing:** Agents useful across multiple projects go to `.claude/agents/`; domain-specific agents go to the project folder
- **Existing infrastructure reuse:** Scans for shared agents and project patterns to avoid duplicating what already exists
- **Plan-then-build:** Nothing is created until you explicitly approve the full architecture
- **Complete `.env.example`:** Every environment variable listed, grouped by provider, with comments and optional markers
- **CLAUDE.md integration:** New project and any new shared agents are registered in the workspace-level CLAUDE.md

## Usage

```
/project-builder
/project-builder "A webhook receiver that ingests Stripe events into Snowflake"
let's create a project
scaffold a new project
start a new app
I want to build a CLI that...
```

**Trigger phrases:** "let's create a project", "scaffold a new project", "start a new app", "I want to build..."

## What Gets Created

```
.claude/projects/{project-name}/
  agents/
    {project}-manager-agent.md    # Orchestrator
    {specialist}-agent.md         # Domain-specific agents
  inputs/
    README.md                     # What files to drop here and in what format
  .env.example                    # All env vars, grouped by provider

.claude/agents/                   # Shared agents (only if new ones are needed)
CLAUDE.md                         # Updated with new project entry
```

## What It Does NOT Do

- **Does not write source code.** This skill scaffolds Claude Code infrastructure only. Source code is a separate step.
- **Does not guess credentials.** `.env.example` values are always blank.
- **Does not overwrite existing agents.** If an agent file already exists, it skips and tells you.

---

Built with [Claude Code](https://claude.ai/code) as a slash command skill.
