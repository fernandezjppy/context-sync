---
description: Mark this chat as excluded from context-sync. Use for personal, off-topic, or throwaway conversations.
---

# Skip Command

Exclude the current conversation from context-sync. Nothing from this chat will be written to the vault or tracker.

## Instructions

1. Read the context-sync config from the vault
2. Append the current chat identifier to the skip list at {vault_path}/{historiales_dir}/skip-list.md
3. If the file does not exist, create it with a header
4. Confirm to the user that this chat is now excluded

## Skip list format

```markdown
# Context Sync - Skip List
Chats listed here are excluded from /extract and /sync.

- [chat name or identifier] — [reason] — [date added]
```

## Rules

- /extract and /sync must check the skip list BEFORE writing anything
- If the current chat matches an entry in the skip list, abort with a message: "This chat is on the skip list. Run /unskip to remove it."
- The user can also add a reason (e.g., "personal", "testing", "not work related")
- If no reason given, default to "excluded by user"
