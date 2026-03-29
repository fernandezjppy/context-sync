---
name: context-sync
description: Persistent memory and context synchronization between Claude conversations, local note vaults, and project trackers. Use when the user mentions syncing context, updating their knowledge base, extracting chat history, generating cross-project reports, or needs to combine information from multiple Claude sessions.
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

See `examples/sample-config.md` for a real-world configuration example.

## Mode 1: Extract

One-time chat history migration. Run once per chat to capture all context.

1. Read the config file to get vault path, tracker IDs, and team structure
2. Analyze the FULL conversation history (every message)
3. Write a structured historial file to the vault's historiales directory
4. Update the operational status file if any project state changed
5. Create or update entries in the project tracker for any pending tasks

The historial file structure:

```markdown
---
chat: [exact chat name]
project: [Claude project name or none]
period: [first msg date] to [last msg date]
topic: [one line]
people: [csv list]
systems: [csv list]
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

Ongoing automatic updates. Generate custom instructions for Claude Desktop Projects that tell Claude to write directly to the vault and tracker via MCP at the end of each productive session.

The generated instructions should cover:
1. Append a dated entry to the historial file
2. Update the operational status file if project state changed
3. Create/update/complete entries in the project tracker

Key rules for sync: execute without confirmation, only sync real progress, be specific in descriptions, show a summary when done.

## Mode 3: Report

Cross-source analysis. Read all historial files, the status file, and query the project tracker to generate narrative reports.

Reports answer: what happened, in what order, what decisions led here, what patterns emerge, and what to do next.

Always cite which historial file or tracker entry information came from.

## Environment notes

- **Cowork:** Direct MCP access. Execute all reads and writes directly.
- **Claude Desktop:** Also has MCP access. Extract and Report work directly. For Sync, generate custom instructions.
- **Claude.ai (no MCP):** Generate structured markdown output for manual saving.
