---
description: Set up context-sync for your vault and tracker
---

# Setup Command

Use the context-sync skill to run the first-time setup flow.

## Instructions

1. Detect the notes vault path from filesystem MCP allowed directories
2. Search the project tracker for databases and boards
3. Auto-populate field mappings from the database schemas
4. Ask the user to confirm team members and project list
5. Write the config file to the vault
6. Create the required directory structure (historiales dir, context dir)
7. Create an empty index.md in the historiales directory
8. Generate Custom Instructions for auto-load and save them to the vault as `auto-load-instructions.md`
9. Tell the user to copy those instructions into their Claude Desktop Project settings

Walk the user through each step. Confirm before writing. The auto-load instructions are the most important output - they make Claude load context automatically at the start of every future conversation.
