# Customization

## Customizing Mimo Code

Mimo Code is designed to be customized to fit your workflow and preferences.

## Customization Areas

### 1. Project Memory

**Location:** `~/.local/share/mimocode/memory/projects/global/MEMORY.md`

**Customize:**
- Project conventions
- Architecture decisions
- Coding standards
- Workflow preferences

**Example:**
```markdown
# Project Memory

## Rules
- Use TypeScript strict mode
- Follow Airbnb style guide
- Implement error boundaries for all routes
- Use Zod for validation

## Architecture Decisions
- Server-side rendering for product pages
- Client-side rendering for dashboard
- Redis for session storage
- PostgreSQL for primary database
```

### 2. Global Memory

**Location:** `~/.local/share/mimocode/memory/global/MEMORY.md`

**Customize:**
- Personal preferences
- Cross-project conventions
- Workflow habits

**Example:**
```markdown
# Global Memory

## Preferences
- Prefer async/await over callbacks
- Use ES6 modules over CommonJS
- Write tests before implementation
- Keep commits small and focused
```

### 3. Model Configuration

**Location:** `~/.local/state/mimocode/model.json`

**Customize:**
- Default model
- Favorite models
- Cost limits

**Example:**
```json
{
  "favorite": [
    "google/gemini-2.5-pro",
    "xai/grok-4"
  ],
  "variant": {
    "mimo/mimo-auto": "default"
  }
}
```

### 4. Worktree Preferences

**Customize:**
- Auto-create worktrees
- Worktree location
- Cleanup behavior

**Example:**
```
> Set worktree preference: always create worktrees for new features
```

### 5. Execution Style

**Customize:**
- Inline vs sub-agent execution
- Parallel vs sequential
- Review depth

**Example:**
```
> Set execution style: use sub-agents for complex tasks
```

## Custom Skills

### Creating Custom Skills

**Location:** `~/.local/share/mimocode/compose/0.1.0/skills/my-skill/`

**Structure:**
```
my-skill/
├── SKILL.md
└── supporting-files.md
```

**SKILL.md Format:**
```markdown
---
name: my-skill
version: 0.1.0
description: My custom skill
triggers:
  - "my workflow"
  - "custom task"
---

# My Custom Skill

## Purpose
[What this skill does]

## When to Use
[When to trigger this skill]

## Process
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Examples
[Example usage]
```

### Testing Custom Skills

```
> Test my custom skill with this scenario: [description]
```

### Using Custom Skills

```
> Use my custom skill for this task
```

## Workflow Customization

### Custom Workflows

Define your own workflows:

```
> My workflow for this project:
> 1. Brainstorm (if complex)
> 2. Plan (always)
> 3. TDD (for all code)
> 4. Verify (after each task)
> 5. Review (before merge)
```

### Workflow Triggers

Set automatic triggers:

```
> When I say "quick fix", use the minimal workflow:
> 1. Implement
> 2. Test
> 3. Done
```

### Workflow Templates

Create reusable templates:

```
> Save this workflow as a template: [workflow description]
```

## Prompt Customization

### Custom Prompt Patterns

Define your own prompt patterns:

```
> When I say "add feature", use this pattern:
> 1. Understand requirements
> 2. Create plan
> 3. Implement with TDD
> 4. Verify
> 5. Document
```

### Context Templates

Create context templates for common tasks:

```
> When working on authentication, always include:
> - Security considerations
> - Token handling
> - Session management
> - Error handling
```

## UI Customization

### Sidebar Configuration

Customize what appears in the sidebar:

```
> Show only files and tasks in the sidebar
> Hide memory section from sidebar
```

### Response Format

Customize response format:

```
> Always include file paths when making changes
> Show diffs after each change
> Provide summary at end of task
```

## Integration Customization

### MCP Servers

Configure MCP (Model Context Protocol) servers:

```
> Add MCP server: [server configuration]
```

### LSP Servers

Configure LSP (Language Server Protocol) servers:

```
> Add LSP server for TypeScript: typescript-language-server
```

### External Tools

Integrate external tools:

```
> Add integration with GitHub Actions
> Add integration with Slack notifications
```

## Testing Customization

### Custom Test Patterns

Define test patterns:

```
> For this project, always:
> - Write unit tests for functions
> - Write integration tests for API endpoints
> - Write E2E tests for critical flows
```

### Test Configuration

Customize test configuration:

```
> Use Vitest with 80% coverage threshold
> Run tests in watch mode during development
```

## Best Practices for Customization

### DO's ✅

- Start with defaults, customize gradually
- Document your customizations
- Test custom skills thoroughly
- Keep customizations simple

### DON'Ts ❌

- Don't over-customize initially
- Don't break existing workflows
- Don't forget to test changes
- Don't create too many custom skills

## Example: Complete Customization

### Step 1: Project Setup

```
> Set up memory for this project:
> - TypeScript with strict mode
> - Next.js 14 with App Router
> - PostgreSQL with Prisma
> - Vitest for testing
> - Tailwind CSS for styling
```

### Step 2: Workflow Customization

```
> My workflow for this project:
> 1. Plan (always)
> 2. TDD (for all code)
> 3. Verify (after each task)
> 4. Review (before merge)
```

### Step 3: Custom Skill

```
> Create a custom skill for API development:
> 1. Create route handler
> 2. Add validation with Zod
> 3. Write integration tests
> 4. Add error handling
> 5. Document API
```

### Step 4: Model Configuration

```
> Set default model: Gemini Pro
> Set fallback model: GPT-4o
> Set cost limit: $10 per session
```

### Step 5: UI Customization

```
> Show files, tasks, and memory in sidebar
> Always show diffs after changes
> Provide summary at end of each task
```

## Customization Reference

| Area | Location | What to Customize |
|------|----------|-------------------|
| Project Memory | `memory/projects/global/MEMORY.md` | Conventions, decisions |
| Global Memory | `memory/global/MEMORY.md` | Personal preferences |
| Model Config | `state/model.json` | Default model, favorites |
| Custom Skills | `compose/0.1.0/skills/` | Custom workflows |
| Workflows | User preferences | Workflow patterns |
| UI | User preferences | Display options |

## Next Steps

Now that you understand customization, let's explore integration options:

→ [Integration (MCP/LSP)](./09-integration-mcp-lsp.md)

---

*Key Takeaway: Mimo Code is highly customizable through memory, skills, workflows, and configuration. Start with defaults and customize gradually based on your needs.*
