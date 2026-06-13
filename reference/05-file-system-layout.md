# File System Layout

## Directory Structure

```
~/.config/mimocode/              # User configuration
├── .gitignore                   # Ignores node_modules, etc.

~/.local/share/mimocode/         # Core data
├── compose/0.1.0/skills/        # Skill definitions
├── memory/                      # Persistent memory
│   ├── projects/global/         # Project-level memory
│   ├── sessions/<id>/           # Session-specific memory
│   └── global/                  # User-level memory
├── log/                         # Session logs
├── storage/                     # Session diffs, migrations
├── plans/                       # Implementation plans
└── mimocode.db                  # SQLite database

~/.local/state/mimocode/         # Runtime state
├── model.json                   # Model selection
├── prompt-history.jsonl         # User input history
└── locks/                       # Session locks

~/.cache/mimocode/               # Cache
├── models.json                  # Model catalog
├── version                      # Current version
└── bin/rg                       # Bundled ripgrep
```

## Detailed Directory Breakdown

### ~/.config/mimocode/

**Purpose:** User configuration

**Files:**
- `.gitignore`: Ignores node_modules, package.json, etc.

**What to edit:**
- `mcp.json`: MCP server configuration
- `lsp.json`: LSP server configuration

**What NOT to edit:**
- `.gitignore`: Managed by Mimo Code

### ~/.local/share/mimocode/

**Purpose:** Core data storage

**Subdirectories:**

#### compose/0.1.0/skills/

**Purpose:** Skill definitions

**Structure:**
```
skills/
├── brainstorm/
│   ├── SKILL.md
│   └── visual-companion.md
├── plan/
│   ├── SKILL.md
│   └── tdd-planning.md
├── execute/
│   └── SKILL.md
├── subagent/
│   ├── SKILL.md
│   ├── implementer-prompt.md
│   ├── spec-reviewer-prompt.md
│   └── code-quality-reviewer-prompt.md
├── parallel/
│   └── SKILL.md
├── worktree/
│   └── SKILL.md
├── tdd/
│   └── SKILL.md
├── debug/
│   ├── SKILL.md
│   ├── root-cause-tracing.md
│   ├── defense-in-depth.md
│   └── condition-based-waiting.md
├── verify/
│   └── SKILL.md
├── review/
│   └── SKILL.md
├── feedback/
│   └── SKILL.md
├── ask/
│   └── SKILL.md
├── report/
│   └── SKILL.md
├── merge/
│   └── SKILL.md
└── new-skill/
    └── SKILL.md
```

**What to edit:**
- Add custom skills in new directories
- Modify existing skills (if you know what you're doing)

**What NOT to edit:**
- Skill YAML frontmatter (unless creating new skills)

#### memory/

**Purpose:** Persistent memory

**Subdirectories:**

##### projects/global/

**Purpose:** Project-level memory

**File:** `MEMORY.md`

**Content:**
```markdown
# Project Memory

## Project Context
[What the project is]

## Rules
[Hard constraints]

## Architecture Decisions
[Major design choices]

## Discovered Durable Knowledge
[Cross-task facts]
```

**When to edit:**
- Setting up a new project
- Documenting architecture decisions
- Adding project rules

##### sessions/<id>/

**Purpose:** Session-specific memory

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

**What to edit:**
- `notes.md`: Add free-form notes

**What NOT to edit:**
- `checkpoint.md`: Managed by checkpoint writer
- `tasks/*/progress.md`: Managed by writer subagent

##### global/

**Purpose:** User-level memory

**File:** `MEMORY.md`

**Content:**
```markdown
# Global Memory

## User Preferences
[Personal preferences]

## Cross-Project Learnings
[Patterns that work well]
```

**When to edit:**
- Setting personal preferences
- Documenting cross-project learnings

#### log/

**Purpose:** Session logs

**Files:** Various log files

**What to edit:**
- Nothing (managed by Mimo Code)

#### storage/

**Purpose:** Session diffs and migrations

**Files:**
- `session_diff/`: JSON files tracking file changes
- `migration`: Current migration version

**What to edit:**
- Nothing (managed by Mimo Code)

#### plans/

**Purpose:** Implementation plans

**Files:** Plan files created during planning

**What to edit:**
- Nothing (managed by Mimo Code)

#### mimocode.db

**Purpose:** SQLite database

**Tables:**
- `sessions`: Session information
- `tasks`: Task tracking
- `memory`: Memory storage

**What to edit:**
- Nothing (managed by Mimo Code)

### ~/.local/state/mimocode/

**Purpose:** Runtime state

**Files:**

#### model.json

**Purpose:** Model selection

**Content:**
```json
{
  "recent": ["google/gemini-2.5-pro"],
  "favorite": ["google/gemini-2.5-pro"],
  "variant": {
    "mimo/mimo-auto": "default"
  }
}
```

**When to edit:**
- Changing default model
- Adding favorite models

#### prompt-history.jsonl

**Purpose:** User input history

**Content:** JSONL file with user inputs

**What to edit:**
- Nothing (managed by Mimo Code)

#### locks/

**Purpose:** Session locks

**Files:** Lock files for concurrent access

**What to edit:**
- Nothing (managed by Mimo Code)

### ~/.cache/mimocode/

**Purpose:** Cache

**Files:**

#### models.json

**Purpose:** Model catalog

**Content:** Available models with capabilities and costs

**What to edit:**
- Nothing (managed by Mimo Code)

#### version

**Purpose:** Current version

**Content:** Version number

**What to edit:**
- Nothing (managed by Mimo Code)

#### bin/rg

**Purpose:** Bundled ripgrep binary

**What to edit:**
- Nothing (managed by Mimo Code)

## File Editing Guidelines

### Safe to Edit

| File | Purpose |
|------|---------|
| `projects/global/MEMORY.md` | Project rules and decisions |
| `global/MEMORY.md` | Personal preferences |
| `sessions/<id>/notes.md` | Session notes |
| `state/model.json` | Model configuration |
| `config/mcp.json` | MCP server configuration |
| `config/lsp.json` | LSP server configuration |

### Do NOT Edit

| File | Reason |
|------|--------|
| `checkpoint.md` | Managed by checkpoint writer |
| `tasks/*/progress.md` | Managed by writer subagent |
| `prompt-history.jsonl` | Managed by Mimo Code |
| `mimocode.db` | Managed by Mimo Code |
| `models.json` | Managed by Mimo Code |
| `version` | Managed by Mimo Code |

## Backup Recommendations

### Regular Backups

```
# Backup project memory
cp ~/.local/share/mimocode/memory/projects/global/MEMORY.md ~/backups/

# Backup global memory
cp ~/.local/share/mimocode/memory/global/MEMORY.md ~/backups/
```

### Before Major Changes

```
# Backup before modifying configuration
cp ~/.config/mimocode/mcp.json ~/backups/
cp ~/.config/mimocode/lsp.json ~/backups/
```

## Disk Usage

| Directory | Typical Size | Max Recommended |
|-----------|--------------|-----------------|
| `~/.config/mimocode/` | 1-10 KB | 100 KB |
| `~/.local/share/mimocode/` | 10-100 MB | 1 GB |
| `~/.local/state/mimocode/` | 1-10 MB | 100 MB |
| `~/.cache/mimocode/` | 50-200 MB | 500 MB |

## Next Steps

For more details on specific files:

→ [Workflow Recipes](./06-workflow-recipes.md)

---

*Key Takeaway: Mimo Code's file system is organized by purpose. Edit memory files for customization, but leave system files alone.*
