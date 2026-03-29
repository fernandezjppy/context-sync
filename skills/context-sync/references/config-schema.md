# Context Sync - Configuration Schema

The config file lives at `{vault_path}/context-sync-config.md` (or in a subdirectory like `00-context/context-sync-config.md`) and uses YAML frontmatter + markdown sections.

## Full schema

```yaml
---
vault_path: "/full/path/to/notes/vault"
historiales_dir: "historiales"
status_file: "context/status.md"
language: "en"

tracker:
  type: "notion"
  databases:
    - name: "Task database name"
      id: "database-uuid-or-identifier"
      type: "tasks"
      fields:
        task: "Task"
        owner: "Assignee"
        status: "Status"
        area: "Area"
        notes: "Notes"
      statuses:
        todo: "To Do"
        in_progress: "In Progress"
        done: "Done"
        blocked: "Blocked"

team:
  - name: "Person Name"
    role: "Their role"
    areas: ["area1", "area2"]

projects:
  - name: "Project Name"
    slug: "project-slug"
    status: "active"
    area: "Category"
    owner: "Person Name"
    description: "Brief description"
---
```

## Setup flow

When creating a config for a new user:

1. Detect vault path from filesystem MCP allowed directories
2. Search project tracker for databases that look like task boards
3. Fetch schema to auto-populate field mappings
4. Ask user to confirm team and projects
5. Write config file to the vault
