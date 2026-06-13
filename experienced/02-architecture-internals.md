# Architecture Internals

## System Architecture Overview

Mimo Code is built as a modular, agent-based system with clear separation of concerns.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    User Interface                        │
│              (Terminal UI / CLI)                          │
├─────────────────────────────────────────────────────────┤
│                    Agent Layer                           │
│         (Controller, Sub-agents, Skills)                 │
├─────────────────────────────────────────────────────────┤
│                    Memory Layer                          │
│      (Project, Session, Global Memory)                   │
├─────────────────────────────────────────────────────────┤
│                    Tool Layer                            │
│    (File I/O, Git, Shell, Search, Edit)                  │
├─────────────────────────────────────────────────────────┤
│                    Model Layer                           │
│      (Multi-provider, Cost-aware routing)                │
├─────────────────────────────────────────────────────────┤
│                    Storage Layer                         │
│         (SQLite, File system, Cache)                     │
└─────────────────────────────────────────────────────────┘
```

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

## Core Components

### 1. Agent Controller

The main orchestrator that:
- Receives user input
- Determines which skill to use
- Manages context and memory
- Coordinates sub-agents
- Handles tool execution

```typescript
// Simplified agent flow
async function processUserInput(input: string) {
  const context = await loadContext();
  const skill = determineSkill(input, context);
  const result = await executeSkill(skill, input, context);
  await updateMemory(result);
  return result;
}
```

### 2. Skill System

Skills are structured process documents that govern how Mimo Code approaches tasks.

**Skill Structure:**
```
skills/
├── brainstorm/
│   ├── SKILL.md                 # Main skill definition
│   └── *.md                     # Supporting files
├── plan/
│   ├── SKILL.md
│   └── *.md
├── execute/
│   ├── SKILL.md
│   └── *.md
└── ...
```

**Skill YAML Frontmatter:**
```yaml
---
name: compose:plan
version: 0.1.0
description: Creates detailed implementation plans
triggers:
  - "plan"
  - "implementation plan"
  - "break down"
---
```

### 3. Memory System

Three-tier memory architecture:

**Project Memory:**
```
~/.local/share/mimocode/memory/projects/global/MEMORY.md
```
- Project rules and conventions
- Architecture decisions
- Durable cross-task knowledge

**Session Memory:**
```
~/.local/share/mimocode/memory/sessions/<id>/
├── checkpoint.md                # 11-section structured state
├── notes.md                     # Free-form scratchpad
└── tasks/<task-id>/progress.md  # Per-task progress
```

**Global Memory:**
```
~/.local/share/mimocode/memory/global/MEMORY.md
```
- User preferences across projects
- Cross-project learnings

### 4. Tool Layer

Built-in tools that Mimo Code can use:

| Tool | Purpose |
|------|---------|
| `read` | Read files |
| `write` | Write files |
| `edit` | Edit files |
| `bash` | Execute shell commands |
| `glob` | Find files by pattern |
| `grep` | Search file contents |
| `webfetch` | Fetch web content |
| `memory` | Search memory system |

### 5. Sub-Agent System

Specialized agents for different tasks:

```
Controller Agent
├── Explore Agent (read-only code discovery)
├── General Agent (multi-step tasks)
├── Implementer Agent (code writing)
├── Spec Reviewer (spec compliance)
└── Code Quality Reviewer (code review)
```

**Context Isolation:**
Each sub-agent gets only the context it needs:
- Fresh context (no session history)
- Specific task description
- Relevant file paths
- Clear success criteria

### 6. Model Layer

Multi-model support with cost-aware routing:

```json
{
  "models": {
    "mimo/mimo-auto": {
      "provider": "requesty",
      "cost": { "input": 0.000003, "output": 0.000015 },
      "context": 200000,
      "capabilities": ["text", "code", "reasoning"]
    }
  }
}
```

**Model Selection Strategy:**
- **Cheap models**: Mechanical tasks (formatting, simple fixes)
- **Standard models**: Integration and implementation
- **Capable models**: Architecture and review

## Data Flow

### User Input Flow

```
User Input → Agent Controller → Skill Selection → Tool Execution → Response
     ↓              ↓                ↓                ↓            ↓
  Prompt      Context Load    Skill Match     File/Shell    Output
  History     Memory Read     Trigger Check   Operations    Display
```

### Memory Flow

```
Session Start → Load Memory → Process Input → Update Memory → Session End
      ↓              ↓              ↓              ↓             ↓
  Checkpoint    Project/     Task/Work/      Save New       Write
  Recovery      Global       Learning        Decisions      Checkpoint
```

### Sub-Agent Flow

```
Controller → Spawn Agent → Agent Works → Agent Reports → Controller Integrates
    ↓            ↓              ↓              ↓              ↓
  Context     Fresh          Execute        Structured     Merge
  Prepare     Context        Task           Report         Results
```

## Session Lifecycle

### 1. Session Start

```
1. Load checkpoint (if resuming)
2. Initialize memory
3. Load available skills
4. Present interface
5. Wait for user input
```

### 2. Processing

```
1. Receive user input
2. Load relevant context
3. Determine skill/ approach
4. Execute tools
5. Generate response
6. Update memory
```

### 3. Session End

```
1. Write checkpoint
2. Save session memory
3. Update project memory (if needed)
4. Clean up temporary files
```

## Database Schema

SQLite database stores persistent state:

```sql
-- Sessions
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  status TEXT
);

-- Tasks
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  session_id TEXT,
  parent_id TEXT,
  summary TEXT,
  status TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

-- Memory
CREATE TABLE memory (
  id TEXT PRIMARY KEY,
  scope TEXT,
  key TEXT,
  content TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

## Performance Characteristics

### Time Complexity

| Operation | Complexity |
|-----------|------------|
| File read | O(1) |
| File search (glob) | O(n) where n = files |
| Content search (grep) | O(n*m) where n = files, m = lines |
| Memory search | O(k log k) where k = entries |
| Skill loading | O(s) where s = skills |

### Space Complexity

| Component | Typical Size |
|-----------|--------------|
| Memory files | 1-10 KB |
| Session checkpoint | 5-20 KB |
| Database | 1-100 MB |
| Cache | 50-200 MB |

## Security Model

### File Access

- Mimo Code has full file system access in the working directory
- No sandboxing (by design - needs to edit files)
- User controls what Mimo Code can access

### Command Execution

- Shell commands run with user permissions
- No elevated privileges
- User approves sensitive operations

### Memory Isolation

- Project memory is isolated per project
- Session memory is isolated per session
- Global memory is shared across projects

## Extensibility

### Adding New Skills

1. Create skill directory
2. Write SKILL.md with YAML frontmatter
3. Add supporting files
4. Register with skill system

### Custom Tools

1. Implement tool interface
2. Register with tool layer
3. Add to agent's tool list

### Model Integration

1. Add model to catalog
2. Configure provider
3. Set cost/capability metadata

## Debugging the System

### Enable Verbose Logging

```bash
mimocode --verbose
```

### Check System Health

```bash
mimocode --health
```

### View Session Logs

```
~/.local/share/mimocode/log/
```

### Inspect Database

```bash
sqlite3 ~/.local/share/mimocode/mimocode.db
```

## Next Steps

Now that you understand the architecture, let's explore the skill system in detail:

→ [Compose Skill System](./03-compose-skill-system.md)

---

*Key Takeaway: Mimo Code is a modular, agent-based system with clear separation of concerns. The architecture enables structured workflows, persistent memory, and scalable sub-agent execution.*
