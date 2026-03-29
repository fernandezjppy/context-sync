---
description: Extract full context from this chat to vault and tracker
---

# Extract Command

Use the context-sync skill in Extract mode. Read the config file from the user's vault, then analyze the ENTIRE conversation history and persist it:

## Instructions

1. Read the context-sync config from the vault
2. Analyze all messages in this conversation
3. Write the historial file to the vault
4. Update the index at {historiales_dir}/index.md with a new row for this historial
5. Update the operational status file
6. Sync pending items to the project tracker
7. Run proactive insight detection and surface warnings

Execute without asking for confirmation. Be exhaustive. Show a summary when done, including any insights detected.
