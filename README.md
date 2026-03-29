# Context Sync - Claude Plugin

> Persistent memory across Claude sessions. Every conversation starts where the last one left off.

## The Problem

You use Claude across dozens of conversations. Each one has valuable context - architectural decisions, project updates, task assignments - but none of it persists. The next conversation starts from zero.

## The Solution

Context-sync gives Claude a long-term memory by connecting it to two things you already use:

- **A notes vault** (Obsidian, Logseq, or any markdown folder) - becomes Claude's persistent memory
- **A project tracker** (Notion, Linear, Asana, etc.) - stays current with tasks and statuses

## Installation

Download `context-sync.plugin` from Releases and open it in Claude Desktop or Cowork.

### Requirements

- Filesystem MCP server pointing to your notes vault
- A project tracker MCP server (Notion, Linear, Asana, etc.)

## Commands

| Command | What it does |
|---------|-------------|
| `/setup` | Configure context-sync for your vault and tracker |
| `/extract` | Extract full history from current chat to vault + tracker |
| `/sync` | Save this session's progress to vault + tracker |
| `/report [topic]` | Generate a cross-source report from all stored context |

## License

MIT
# context-sync
