---
vault_path: "/Users/yourname/Documents/ObsidianVault"
historiales_dir: "04-historiales"
status_file: "00-context/operational-status.md"
language: "en"

tracker:
  type: "notion"
  databases:
    - name: "Team Tasks"
      id: "your-notion-database-uuid"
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
  - name: "Alice Chen"
    role: "Engineering Lead"
    areas: ["Backend", "Infrastructure"]
  - name: "Bob Martinez"
    role: "Frontend Developer"
    areas: ["Frontend", "Design"]

projects:
  - name: "Auth Service Rewrite"
    slug: "auth-rewrite"
    status: "active"
    area: "Backend"
    owner: "Alice Chen"
    description: "Migrating from session-based to JWT authentication"
---

# Sample Configuration

Replace all values with your actual setup. Run /setup to generate this automatically.
