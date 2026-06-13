# Configuration Reference

## Configuration Files

### Project Memory

**Location:** `~/.local/share/mimocode/memory/projects/global/MEMORY.md`

**Purpose:** Store project-specific knowledge that persists across all sessions.

**Sections:**
```markdown
# Project Memory

## Project Context
- What the project is
- Main technologies used
- Target audience

## Rules
- Hard constraints every session must respect
- Coding conventions
- Architecture decisions

## Architecture Decisions
- Major design choices with rationale
- Trade-offs considered
- Alternatives rejected

## Discovered Durable Knowledge
- Cross-task facts
- Patterns discovered
- Lessons learned
```

**Example:**
```markdown
# Project Memory

## Project Context
E-commerce platform built with Next.js 14, TypeScript, and PostgreSQL.

## Rules
- Always use TypeScript strict mode
- Follow Airbnb style guide
- Use Vitest for testing
- Implement error boundaries for all routes

## Architecture Decisions
- Use Prisma for ORM (simpler than TypeORM)
- Use Redis for session storage (faster than database sessions)
- Use S3 for file uploads (scalable, cost-effective)

## Discovered Durable Knowledge
- User authentication flow requires JWT + refresh token pattern
- Payment processing must handle webhook retries
- Email sending should use queue for reliability
```

### Session Memory

**Location:** `~/.local/share/mimocode/memory/sessions/<session-id>/`

**Purpose:** Store current session state and progress.

**Files:**
```
sessions/
└── ses_abc123/
    ├── checkpoint.md           # 11-section structured state
    ├── notes.md                # Free-form scratchpad
    └── tasks/
        └── T1/
            └── progress.md     # Per-task progress
```

**Checkpoint Sections:**
1. Active intent
2. Next action
3. Directives
4. Task tree
5. Current work
6. Files
7. Learnings
8. Errors
9. Live resources
10. Design decisions
11. Open notes

### Global Memory

**Location:** `~/.local/share/mimocode/memory/global/MEMORY.md`

**Purpose:** Store user preferences across all projects.

**Content:**
```markdown
# Global Memory

## User Preferences
- Preferred coding style
- Common tools and libraries
- Workflow preferences

## Cross-Project Learnings
- Patterns that work well
- Anti-patterns to avoid
- Performance tips
```

### Model Configuration

**Location:** `~/.local/state/mimocode/model.json`

**Purpose:** Configure model selection and preferences.

**Structure:**
```json
{
  "recent": ["google/gemini-2.5-pro", "xai/grok-4"],
  "favorite": ["google/gemini-2.5-pro", "xai/grok-4"],
  "variant": {
    "mimo/mimo-auto": "default"
  }
}
```

**Options:**
| Option | Description |
|--------|-------------|
| `recent` | Recently used models |
| `favorite` | Favorited models for quick access |
| `variant` | Model variant modes |

### MCP Configuration

**Location:** `~/.config/mimocode/mcp.json`

**Purpose:** Configure MCP (Model Context Protocol) servers.

**Structure:**
```json
{
  "servers": {
    "github": {
      "command": "mcp-server-github",
      "args": ["--token", "ghp_xxxxx"],
      "env": {
        "GITHUB_TOKEN": "ghp_xxxxx"
      }
    },
    "slack": {
      "command": "mcp-server-slack",
      "args": ["--token", "xoxb-xxxxx"],
      "env": {
        "SLACK_TOKEN": "xoxb-xxxxx"
      }
    }
  }
}
```

### LSP Configuration

**Location:** `~/.config/mimocode/lsp.json`

**Purpose:** Configure LSP (Language Server Protocol) servers.

**Structure:**
```json
{
  "servers": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "filetypes": ["typescript", "typescriptreact"],
      "rootPatterns": ["tsconfig.json", "package.json"]
    },
    "python": {
      "command": "pylsp",
      "args": [],
      "filetypes": ["python"],
      "rootPatterns": ["setup.py", "pyproject.toml"]
    }
  }
}
```

## Configuration Options

### Memory Settings

| Setting | Description | Default |
|---------|-------------|---------|
| `memory.project` | Enable project memory | `true` |
| `memory.session` | Enable session memory | `true` |
| `memory.global` | Enable global memory | `true` |
| `memory.search` | Enable memory search | `true` |

### Model Settings

| Setting | Description | Default |
|---------|-------------|---------|
| `model.default` | Default model | `mimo/mimo-auto` |
| `model.fallback` | Fallback model | `google/gemini-2.5-pro` |
| `model.cost_limit` | Cost limit per session | `10.00` |

### Execution Settings

| Setting | Description | Default |
|---------|-------------|---------|
| `execution.style` | Execution style | `subagent` |
| `execution.parallel` | Enable parallel execution | `true` |
| `execution.review` | Enable code review | `true` |

### UI Settings

| Setting | Description | Default |
|---------|-------------|---------|
| `ui.sidebar` | Show sidebar | `true` |
| `ui.diffs` | Show diffs after changes | `true` |
| `ui.summary` | Show summary at end | `true` |

## Configuration Commands

### View Configuration

```
> Show current configuration
```

### Update Configuration

```
> Set default model to Gemini Pro
> Set cost limit to $5
> Enable parallel execution
```

### Reset Configuration

```
> Reset configuration to defaults
```

## Configuration Best Practices

### DO's ✅

- Set up project memory early
- Configure appropriate cost limits
- Enable relevant integrations
- Document configuration changes

### DON'Ts ❌

- Don't hardcode sensitive credentials
- Don't set unrealistic cost limits
- Don't disable important features
- Don't forget to test configuration changes

## Configuration Reference

| File | Location | Purpose |
|------|----------|---------|
| Project Memory | `memory/projects/global/MEMORY.md` | Project conventions |
| Session Memory | `memory/sessions/<id>/` | Session state |
| Global Memory | `memory/global/MEMORY.md` | User preferences |
| Model Config | `state/model.json` | Model selection |
| MCP Config | `config/mcp.json` | MCP servers |
| LSP Config | `config/lsp.json` | LSP servers |

## Next Steps

For more details on specific configurations:

→ [File System Layout](./05-file-system-layout.md)

---

*Key Takeaway: Mimo Code's configuration is spread across multiple files. Set up project memory early, configure appropriate models, and enable relevant integrations.*
