---
description: Analyze how your work evolved over time across all Claude sessions. Detects phases, role shifts, turning points, and patterns.
---

# Evolution Command

Use the context-sync skill in Evolution mode. This is a meta-analysis across all historiales.

## Instructions

1. Read the context-sync config from the vault
2. Read the index at {historiales_dir}/index.md
3. Read ALL historiales (this is the one mode that reads everything, because it needs the full picture)
4. For each historial, extract: date range, dominant category (development, audit, strategy, operations, etc.), people involved, projects touched, problems found
5. Detect phases: cluster consecutive chats by dominant category and topic shifts
6. Calculate shift metrics: percentage of chats per category over time, people frequency, project lifecycle
7. Identify turning points: moments where the dominant category changed, or a new person/problem appeared that altered the trajectory
8. Generate the evolution report with all sections
9. Write the report to the vault

If the user specifies a time range, focus on that period. Otherwise analyze all available history.
