---
description: Sync recent session progress to vault and tracker
---

# Sync Command

Use the context-sync skill in Sync mode. Read the config file from the vault, then capture what was accomplished in this session:

## Instructions

1. Read the context-sync config from the vault
2. Append a dated entry to the relevant historial file
3. Update the index row for this historial (period, status, last_updated)
4. Update the operational status if any project state changed
5. Create, update, or complete entries in the project tracker
6. Run proactive insight detection and surface warnings

Only sync if there was real progress. Be specific. Execute without confirmation. Show a summary including any insights detected.
