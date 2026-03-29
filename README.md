# Context Sync - Claude Plugin

> Persistent memory across Claude sessions. Every conversation starts where the last one left off.

## The Problem

You use Claude across dozens of conversations. Each one has valuable context - architectural decisions, project updates, task assignments - but none of it persists. The next conversation starts from zero.

## The Solution

Context-sync gives Claude a long-term memory by connecting it to two things you already use:

- **A notes vault** (Obsidian, Logseq, or any markdown folder) - becomes Claude's persistent memory
- **A project tracker** (Notion, Linear, Asana, etc.) - stays current with tasks and statuses

## What's new in v0.2.0

- **Auto-load**: Setup generates Custom Instructions so Claude loads context automatically at session start
- **Smart index**: An index file tracks all historiales by people, projects, and systems. Claude reads the index first and only loads relevant context instead of everything
- **Proactive insights**: After every sync, Claude detects stale projects, recurring blockers, unresolved threads, and deadline risks
- **Smart retrieval**: Reports and queries only read matching historiales, keeping context windows small

## Installation

Download `context-sync.plugin` from Releases and open it in Claude Desktop or Cowork.

### Requirements

- Filesystem MCP server pointing to your notes vault
- A project tracker MCP server (Notion, Linear, Asana, etc.)

## Commands

| Command | What it does |
|---------|-------------|
| `/setup` | Configure context-sync, create index, and generate auto-load instructions |
| `/extract` | Extract full history from current chat to vault + tracker + index |
| `/sync` | Save this session's progress to vault + tracker + index |
| `/report [topic]` | Generate a cross-source report using smart retrieval |

## How it works

1. **Setup** creates a config file, an empty index, and Custom Instructions for auto-load
2. **Extract** migrates a full chat history into a structured historial file and updates the index
3. **Sync** appends progress from the current session and detects patterns
4. **Report** reads the index, pulls only relevant historiales, and generates narrative analysis

The index is the key innovation: instead of reading every historial file (which doesn't scale), Claude reads a single lightweight index to decide what's relevant. This works even with hundreds of documented conversations.

## License

MIT
