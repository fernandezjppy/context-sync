# Context Sync - Claude Plugin

> Persistent memory across Claude sessions. Every conversation starts where the last one left off.

## The Problem

You use Claude across dozens of conversations. Each one has valuable context - architectural decisions, project updates, task assignments - but none of it persists. The next conversation starts from zero. And the story of how your work evolved over time? Impossible to reconstruct without manually reviewing every chat.

## The Solution

Context-sync gives Claude a long-term memory by connecting it to two things you already use:

- **A notes vault** (Obsidian, Logseq, or any markdown folder) - becomes Claude's persistent memory
- **A project tracker** (Notion, Linear, Asana, etc.) - stays current with tasks and statuses

## What's new in v0.3.0

- **Evolution mode**: `/evolution` analyzes ALL your historiales to show how your work changed over time. Detects phases, calculates shift metrics (what % of your time went to development vs audit vs strategy), identifies turning points, and generates a narrative of your professional evolution through Claude.
- **Category classification**: Every historial is now tagged with a category (development, audit, strategy, operations, infrastructure, research, planning) enabling quantitative analysis over time.

## Commands

| Command | What it does |
|---------|-------------|
| `/setup` | Configure context-sync, create index, and generate auto-load instructions |
| `/extract` | Extract full history from current chat to vault + tracker + index |
| `/sync` | Save this session's progress to vault + tracker + index |
| `/report [topic]` | Generate a cross-source report using smart retrieval |
| `/skip` | Exclude this chat from context-sync |
| `/evolution` | Analyze how your work evolved across all sessions |

## How it works

1. **Setup** creates a config file, an empty index, and Custom Instructions for auto-load
2. **Extract** migrates a full chat history into a structured historial file and updates the index
3. **Sync** appends progress from the current session and detects patterns
4. **Report** reads the index, pulls only relevant historiales, and generates narrative analysis
5. **Skip** excludes personal or off-topic chats from being synced
6. **Evolution** reads every historial to detect phases, role shifts, and turning points over time

## The Evolution Report

The killer feature. After extracting 10+ chats, run `/evolution` to see:

- **Phases**: How your work grouped into distinct periods (e.g., "Product sprint" -> "DBA investigation" -> "Team restructure")
- **Shift metrics**: Quantitative breakdown of time spent per category, person frequency, project lifecycle
- **Turning points**: Exact moments that changed your trajectory
- **Narrative**: A 3-5 paragraph story connecting everything into a coherent arc

This is the report you can't get from any other tool - the story of how your work evolved, told through data spread across dozens of conversations.

## License

MIT
