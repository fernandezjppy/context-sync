---
name: context-sync
description: Persistent memory and context synchronization between Claude conversations, local note vaults, and project trackers. Use when the user mentions syncing context, updating their knowledge base, extracting chat history, generating cross-project reports, analyzing work evolution, or needs to combine information from multiple Claude sessions.
---

# Context Sync

A system for persistent memory across Claude sessions. Each Claude conversation is an island. Context-sync turns a local notes vault (like Obsidian) into Claude's long-term memory and a project tracker (like Notion) into the operational dashboard.

## First-time setup

Check for a config file in the vault. Read `references/config-schema.md` for the full specification.

If no config exists, run the setup flow:

1. Detect the notes vault path from filesystem MCP allowed directories
2. Search the project tracker for databases that look like task trackers
3. Fetch each database schema to auto-populate field mappings
4. Ask the user to confirm team members and project list
5. Write the config file to the vault
6. Create the required directory structure (including index.md and skip-list.md)
7. Generate Custom Instructions for auto-load (see Auto-load section below)

See `examples/sample-config.md` for a real-world configuration example.

## The Index

The index is the key to smart memory. It lives at `{historiales_dir}/index.md` and maps every historial to its metadata. Claude reads ONLY the index to decide which historiales are relevant, instead of loading everything.

### Index format

```markdown
# Context Sync Index
Last updated: YYYY-MM-DD

| File | Topic | People | Projects | Systems | Period | Category | Status |
|------|-------|--------|----------|---------|--------|----------|--------|
| historial-auth-rewrite.md | JWT migration | Alice, Bob | auth-rewrite | API, Redis | 2026-01 to 2026-03 | development | active |
| historial-dba-audit.md | SQL Server performance audit | Esteban | migracion-dba | SQL Server, BD | 2026-02 to 2026-03 | audit | active |
```

### Index rules

- Every /extract and /sync MUST update the index after writing the historial
- One row per historial file
- People, Projects, and Systems are comma-separated tags extracted from the historial frontmatter
- Category classifies the dominant activity: development, audit, strategy, operations, infrastructure, research, planning
- Status is "active" if the historial has pending items, "closed" if all items are resolved
- The index is the ONLY file read at session start (not all historiales)

## Skip List

Not every conversation should be synced. Personal chats, testing sessions, random questions, off-topic threads. The skip list lives at `{historiales_dir}/skip-list.md`.

### Skip list rules

- /extract and /sync MUST check the skip list BEFORE writing anything
- If the current chat matches an entry in the skip list, abort with: "This chat is on the skip list. Use /unskip to remove it."
- The /skip command adds the current chat. Users can provide a reason ("personal", "testing", "not work related"). Default reason: "excluded by user"
- The auto-load Custom Instructions should also mention: "If the user says this chat is personal or off-topic, suggest running /skip"

### Skip list format

```markdown
# Context Sync - Skip List
Chats listed here are excluded from /extract and /sync.

- [chat name] -- [reason] -- [date added]
```

## Auto-load

The setup command generates Custom Instructions for Claude Desktop Projects. These instructions make Claude automatically load context at the start of every conversation, without the user having to ask.

### Generated Custom Instructions template

```
At the start of every conversation in this project:
1. Read the file {vault_path}/{status_file} to understand current project state
2. Read the file {vault_path}/{historiales_dir}/index.md to know what context exists
3. Greet the user with a brief summary: active projects, any blockers, and what was last worked on
4. Keep the index in memory. When the user mentions a person, project, or system, search the index and read only the matching historiales.
5. If the user says this conversation is personal or off-topic, suggest running /skip.

At the end of every productive session:
1. Check the skip list. If this chat is listed, do not sync.
2. Append a dated entry to the relevant historial file in {vault_path}/{historiales_dir}/
3. Update {vault_path}/{status_file} if any project state changed
4. Update {vault_path}/{historiales_dir}/index.md with any new or modified entries
5. Create, update, or complete entries in the project tracker
6. Show a brief sync summary
```

The setup command fills in the actual paths from the user's config and writes these instructions to a file in the vault that the user can copy into their Claude Desktop Project settings.

## Smart Retrieval

When the user asks about a topic, person, or project, DO NOT read all historiales. Instead:

1. Read the index
2. Match the query against People, Projects, Systems, and Topic columns
3. Read ONLY the matching historial files
4. If no match, broaden the search (partial matches, related terms)
5. If still no match, tell the user no context was found for that topic

This keeps context windows small and responses fast, even with dozens of historiales.

## Mode 1: Extract

One-time chat history migration. Run once per chat to capture all context.

1. Read the config file to get vault path, tracker IDs, and team structure
2. Check the skip list. If this chat is listed, abort.
3. Analyze the FULL conversation history (every message)
4. Write a structured historial file to the vault's historiales directory
5. Update the index with the new historial entry (including Category)
6. Update the operational status file if any project state changed
7. Create or update entries in the project tracker for any pending tasks
8. Run insight detection (see Proactive Insights below)

The historial file structure:

```markdown
---
chat: [exact chat name]
project: [Claude project name or none]
period: [first msg date] to [last msg date]
topic: [one line]
people: [csv list]
projects: [csv list of project slugs]
systems: [csv list]
category: [development/audit/strategy/operations/infrastructure/research/planning]
status: [active/closed]
last_updated: [YYYY-MM-DD]
---

# [Chat name]

## Timeline
- **[date]** - [what happened]. [context/impact]

## Key decisions
- **[decision]**: [context] then [impact]

## Problems detected
- **[problem]** ([when]) - Resolution: [resolved/pending + detail]

## Current state
Status, what works, what is missing.

## Pending items
- [ ] [item] - Owner: [who] - Priority: [high/medium/low]

## Context for future sessions
Assumptions, constraints, dependencies.
```

Be exhaustive. The whole point is capturing context that would otherwise be lost.

## Mode 2: Sync

Ongoing updates at the end of a productive session.

1. Read the config file from the vault
2. Check the skip list. If this chat is listed, abort.
3. Append a dated entry to the relevant historial file
4. Update the index row for that historial (period, status, category, last_updated)
5. Update the operational status file if project state changed
6. Create/update/complete entries in the project tracker
7. Run insight detection (see Proactive Insights below)
8. Show a sync summary

Key rules for sync: execute without confirmation, only sync real progress, be specific in descriptions.

## Mode 3: Report

Cross-source analysis using smart retrieval.

1. Read the config file
2. Read the index
3. If the user specified a topic, person, or project: read only matching historiales
4. If general report: read the status file + the 5 most recently updated historiales
5. Query the project tracker for current state
6. Cross-reference all sources into a coherent narrative report
7. Write the report to the vault

Reports answer: what happened, in what order, what decisions led here, what patterns emerge, and what to do next. Always cite which historial file or tracker entry information came from.

## Mode 4: Evolution

Meta-analysis of how work evolved over time across ALL Claude sessions. This is the only mode that reads every historial, because it needs the complete picture to detect patterns.

### When to use

When the user wants to understand how their work, role, or priorities changed over time. Examples: "How did I go from building products to auditing the team?", "Show me the evolution of my Claude usage", "When did I stop working on n8n?", "What percentage of my time went to auditing vs development?"

### Steps

1. Read the config file
2. Read the index (use the Category column for initial classification)
3. Read ALL historiales (evolution requires the full picture)
4. For each historial, extract:
   - Date range (from period field)
   - Dominant category (from category field)
   - People involved (from people field)
   - Projects touched (from projects field)
   - Problems found (count and severity from "Problems detected" section)
   - Decisions made (from "Key decisions" section)
5. Sort everything chronologically
6. Detect phases (see Phase Detection below)
7. Calculate shift metrics (see Shift Metrics below)
8. Identify turning points (see Turning Points below)
9. Generate the evolution report
10. Write the report to the vault

### Phase Detection

Group consecutive time periods by dominant category. A phase changes when:
- The dominant category shifts (e.g., from "development" to "audit")
- A new person or problem appears that significantly alters the trajectory
- There is a gap of 7+ days with no activity

Name each phase descriptively based on what was happening, not just the category. Example: "Product sprint" not just "development", "DBA investigation" not just "audit".

### Shift Metrics

Calculate quantitative data across the full timeline:

- **Category distribution over time**: % of chats per category, per week or month
- **People frequency**: Who appears most, and how their frequency changes over time
- **Project lifecycle**: When each project first appeared, peaked in activity, and went silent
- **Problem density**: How many problems were detected per period, and their resolution rate
- **Role drift score**: How much the user's dominant activity changed from the first period to the last (0% = no change, 100% = completely different role)

### Turning Points

Identify specific moments that changed the trajectory:

- First time a new category appears (e.g., first audit chat)
- Moment when a category overtakes another (e.g., audit > development)
- Discovery events: when a significant problem was first detected
- Abandonment events: last mention of a project before it went silent
- Escalation events: when a person or problem went from occasional mention to dominant topic

### Evolution Report Format

```markdown
# Evolution Report: [start date] to [end date]
Generated: [today]
Based on: [N] historiales covering [M] days

## Phases

### Phase 1: [Name] ([date range])
- **Duration**: X days, Y chats
- **Dominant activity**: [category]
- **Key focus**: [what was happening]
- **People**: [who was involved]
- **Trigger**: [what started this phase]

### Phase 2: [Name] ([date range])
...

## Shift Metrics

### Category Distribution
| Period | Development | Audit | Strategy | Operations | Other |
|--------|------------|-------|----------|------------|-------|
| [week/month] | X% | Y% | Z% | W% | V% |

### People Frequency
| Person | Total mentions | First seen | Peak period | Trend |
|--------|--------------|------------|-------------|-------|
| [name] | N | [date] | [period] | rising/stable/declining |

### Project Lifecycle
| Project | First mention | Last mention | Total chats | Status |
|---------|-------------|-------------|-------------|--------|
| [name] | [date] | [date] | N | active/abandoned/completed |

### Role Drift
- Starting role: [dominant category in first period]
- Current role: [dominant category in last period]
- Drift score: X%
- Key shift: [one sentence describing the transformation]

## Turning Points

1. **[date]**: [event description] — [impact on trajectory]
2. **[date]**: [event description] — [impact on trajectory]
...

## Narrative

[A 3-5 paragraph narrative that tells the story of how the user's work evolved, connecting the phases, turning points, and metrics into a coherent arc. Written in third person or second person, depending on the config language. This is the most valuable section — it's the story that the user couldn't see because it was spread across dozens of conversations.]

## Raw Data

- Total historiales analyzed: N
- Date range: [start] to [end]
- Categories found: [list]
- Unique people: N
- Unique projects: N
- Problems detected: N (resolved: X, pending: Y)
```

### Evolution and the Index

The Category field in the index is critical for evolution. When running /extract or /sync, always classify the chat into one of these categories:

- **development**: Building new features, writing code, creating products
- **audit**: Reviewing, inspecting, or evaluating existing work or systems
- **strategy**: Planning, roadmapping, business decisions
- **operations**: Day-to-day management, processes, coordination
- **infrastructure**: Servers, deployments, DevOps, system administration
- **research**: Learning, investigating, exploring new tools or approaches
- **planning**: Sprint planning, resource allocation, scheduling

If a chat spans multiple categories, pick the dominant one (>50% of the conversation). If truly split, use the one that appeared later in the conversation (it usually represents the real purpose).

## Proactive Insights

After every /extract and /sync, scan for patterns and surface them in the summary. Check for:

- **Stale projects**: Any project in the index with no updates in 14+ days that has status "active"
- **Recurring blockers**: Same person or system mentioned as a blocker in 3+ historiales
- **Unresolved threads**: Topics discussed in multiple chats without resolution (pending items that appear across historiales)
- **Silent dependencies**: Projects that mention the same systems or people but have never been cross-referenced
- **Deadline risks**: Pending items with high priority that have been open for 7+ days

Format insights as warnings at the end of the sync/extract summary:

```
## Insights
- [warning] Project "auth-rewrite" has no updates in 18 days but has 3 pending items
- [pattern] Ariel appears as a blocker in 4 different historiales (infra, deploy, monitoring, API)
- [risk] High-priority item "migrate database" has been pending for 12 days with no progress
```

Only surface insights that are actionable. Do not repeat insights that were already surfaced in the last sync.

## Environment notes

- **Cowork:** Direct MCP access. Execute all reads and writes directly.
- **Claude Desktop:** Also has MCP access. Extract and Report work directly. For Sync, generate custom instructions.
- **Claude.ai (no MCP):** Generate structured markdown output for manual saving.
