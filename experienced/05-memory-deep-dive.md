# Memory Deep Dive

## Memory Architecture

Mimo Code's memory system is a three-tier architecture designed for persistence and context management.

## Memory Tiers

### 1. Project Memory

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

### 2. Session Memory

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

### 3. Global Memory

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

## Memory Operations

### Setting Memory

**Direct Method:**
```
> Remember that this project uses TypeScript with strict mode
```

**Architecture Decision:**
```
> Save this decision: We use PostgreSQL for the database and Redis for caching
```

**Project Rules:**
```
> Add to project rules: Always use ESLint with airbnb config, never use var
```

**Global Preference:**
```
> Remember globally: I prefer using ES6 modules over CommonJS
```

### Reading Memory

**Project Memory:**
```
> What do you remember about this project?
```

**Specific Section:**
```
> Show me the project rules
```

**Architecture Decisions:**
```
> What architecture decisions have we made?
```

### Updating Memory

**Update Rules:**
```
> Update project rules: We've switched from Jest to Vitest for testing
```

**Update Decisions:**
```
> Update architecture decisions: We're now using GraphQL instead of REST
```

### Clearing Memory

**Clear Session:**
```
> Clear session memory
```

**Clear Project:**
```
> Clear project memory and start fresh
```

## Memory Search

### BM25 Search

Mimo Code uses BM25 (Best Matching 25) algorithm for memory search:

```javascript
memory({
  operation: "search",
  query: "authentication JWT",
  scope: "projects",
  limit: 10
})
```

**Search Features:**
- OR-joined queries
- BM25 ranking
- Relevance scoring
- Partial matching

### Search Tips

**Good Queries:**
```
authentication JWT
payment webhook retry
user registration email
```

**Bad Queries:**
```
authentication and authorization and security
(complex queries reduce relevance)
```

**Rare Terms Work Best:**
```
T5.3 closure
permission deadlock
postgres://host:5433
```

## Memory Persistence

### What Persists

| Memory Type | Persists Across |
|-------------|-----------------|
| Project Memory | All sessions in project |
| Session Memory | Until session ends |
| Global Memory | All projects |
| Task Progress | Until task archived |

### What Doesn't Persist

- Current conversation context
- Temporary file contents
- Tool output history
- Intermediate calculations

## Memory and Context

### How Memory Helps

1. **Consistency**: Follows project conventions automatically
2. **Continuity**: Remembers previous decisions
3. **Efficiency**: Doesn't re-ask known information
4. **Quality**: Applies learned patterns

### Example: Without Memory

```
User: Add error handling to this function
Mimo: [Adds error handling using try-catch]
User: We use custom error classes in this project
Mimo: [Revises to use custom error classes]
```

### Example: With Memory

```
User: Add error handling to this function
Mimo: [Adds error handling using custom error classes (from memory)]
```

## Memory Management Best Practices

### DO's ✅

- Set up project memory early
- Be specific about conventions
- Update memory when decisions change
- Review memory periodically
- Use specific search terms

### DON'Ts ❌

- Don't set too many rules at once
- Don't contradict yourself
- Don't forget to update outdated decisions
- Don't rely on memory for everything
- Don't use generic search terms

## Common Memory Patterns

### Pattern 1: Project Setup

```
> Set up memory for this project:
> 1. Language: TypeScript
> 2. Framework: Next.js 14
> 3. Database: Prisma with PostgreSQL
> 4. Testing: Vitest + React Testing Library
> 5. Styling: Tailwind CSS
```

### Pattern 2: Workflow Preferences

```
> My workflow preferences:
> - Use TDD when possible
> - Write tests before implementation
> - Keep commits small and focused
> - Use conventional commits
```

### Pattern 3: Code Style

```
> Code style rules:
> - 2-space indentation
> - Single quotes
> - Semicolons
> - Trailing commas
> - Max line length: 100 characters
```

### Pattern 4: Architecture Decisions

```
> Architecture decisions:
> - Monorepo with Turborepo
> - PostgreSQL for primary database
> - Redis for session storage and caching
> - Docker for development environment
```

## Memory and Sub-agents

### Context Inheritance

Sub-agents can receive memory context:

```javascript
actor({
  operation: {
    action: "run",
    subagent_type: "implementer",
    prompt: "Implement the user registration feature",
    context: "state"  // Gets checkpoint summaries
  }
})
```

**Context Types:**
- `none`: Clean context (default)
- `state`: Checkpoint summaries
- `full`: Full conversation history

### Memory Isolation

Each sub-agent has its own context:
- No memory pollution
- Independent decisions
- Clean slate for each task

## Debugging Memory

### Memory Not Working

```
> Check if project memory is set correctly
> Show me what you remember about this project
```

### Too Much Memory

```
> Show me the project memory. Let's clean it up.
```

### Conflicting Memory

```
> I see conflicting rules in memory. Can you help reconcile them?
```

### Resetting Memory

```
> Clear the project memory and let's start fresh
```

## Memory and Performance

### Memory Size

| Memory Type | Typical Size | Max Recommended |
|-------------|--------------|-----------------|
| Project Memory | 1-5 KB | 20 KB |
| Session Memory | 5-20 KB | 50 KB |
| Global Memory | 1-3 KB | 10 KB |

### Search Performance

- BM25 search: O(k log k) where k = entries
- Memory load: O(1) for file read
- Memory write: O(1) for file write

## Advanced Memory Features

### Memory Versioning

Memory files are versioned:
```
memory/
├── projects/global/
│   ├── MEMORY.md
│   └── MEMORY.md.bak
└── sessions/
    └── ses_abc123/
        ├── checkpoint.md
        └── checkpoint.md.bak
```

### Memory Backup

Automatic backups:
- Session checkpoints backed up on write
- Project memory backed up on significant changes
- Global memory backed up periodically

### Memory Migration

When memory format changes:
```
~/.local/share/mimocode/storage/migration
```

Tracks migration version and applies updates.

## Example: Complete Memory Workflow

### Step 1: Project Setup

```
> I'm starting a new e-commerce project. Set up memory:
> - Next.js 14 with TypeScript
> - PostgreSQL with Prisma
> - Redis for caching
> - Stripe for payments
> - SendGrid for emails
```

### Step 2: Architecture Decisions

```
> Architecture decisions:
> - Use server-side rendering for product pages
> - Use client-side rendering for dashboard
> - Implement optimistic UI for cart updates
> - Use webhooks for payment notifications
```

### Step 3: Code Conventions

```
> Code conventions:
> - Component-based architecture
> - Custom hooks for shared logic
> - Zod for validation
> - React Query for data fetching
```

### Step 4: Working Session

```
> Let's implement the product listing page

Mimo: [Uses memory to follow conventions]
- Uses server-side rendering (from architecture decisions)
- Uses Prisma for database queries (from setup)
- Uses Zod for validation (from conventions)
- Implements error boundaries (from rules)
```

### Step 5: Update Memory

```
> Update memory: We've decided to use ISR instead of SSR for product pages
```

## Next Steps

Now that you understand the memory system, let's explore model configuration:

→ [Model Configuration](./06-model-configuration.md)

---

*Key Takeaway: Mimo Code's memory system provides persistence across sessions with three tiers: project, session, and global. Use it to maintain consistency, continuity, and efficiency.*
