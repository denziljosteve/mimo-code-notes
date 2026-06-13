# Memory Basics

## What is Mimo Code's Memory?

Mimo Code remembers things about your project across sessions. This is different from chatbots that forget everything when you close the window.

## How Memory Works

### Three Types of Memory

| Type | What It Stores | Persists |
|------|----------------|----------|
| **Project Memory** | Project rules, architecture decisions | Forever (in project) |
| **Session Memory** | Current session context | Until session ends |
| **Global Memory** | Your preferences across projects | Forever (across all projects) |

### Where Memory Lives

```
~/.local/share/mimocode/memory/
├── projects/
│   └── global/
│       └── MEMORY.md          # Project-level memory
├── sessions/
│   └── <session-id>/
│       ├── checkpoint.md      # Session state
│       └── notes.md           # Session notes
└── global/
    └── MEMORY.md              # Your global preferences
```

## Setting Project Memory

### Why Set Project Memory?

Project memory helps Mimo Code understand your project's conventions:
- Coding style (tabs vs spaces, semicolons, etc.)
- Architecture decisions (database choice, framework, etc.)
- Team conventions (branch naming, commit messages, etc.)

### How to Set Project Memory

**Direct method:**
```
> Remember that this project uses TypeScript with strict mode
```

**Architecture decision:**
```
> Save this decision: We use PostgreSQL for the database and Redis for caching
```

**Project rules:**
```
> Add to project rules: Always use ESLint with airbnb config, never use var
```

### Viewing Project Memory

```
> What do you remember about this project?
```

## Setting Global Memory

### Why Set Global Memory?

Global memory stores your personal preferences that apply across all projects:
- Preferred coding style
- Common tools and libraries
- Workflow preferences

### How to Set Global Memory

```
> Remember globally: I prefer using ES6 modules over CommonJS
```

```
> Save to global memory: Always use async/await instead of .then() chains
```

## Session Memory

### What Sessions Remember

Each session automatically remembers:
- Files you've worked on
- Changes you've made
- Errors you've encountered
- Decisions you've made

### Viewing Session Context

```
> What files have we worked on?
> What changes did we make?
> What errors did we encounter?
```

## Practical Examples

### Example 1: Setting Up a New Project

```
> I'm starting a new project. Remember:
> - It's a React + TypeScript project
> - Uses Vite for building
> - Uses Tailwind CSS for styling
> - Follows the Airbnb style guide
```

### Example 2: Team Conventions

```
> Our team conventions:
> - Branch names: feature/, bugfix/, chore/
> - Commit messages: Conventional Commits format
> - PR reviews: At least 2 approvals required
```

### Example 3: Architecture Decisions

```
> Architecture decisions for this project:
> - Monorepo with Turborepo
> - PostgreSQL for primary database
> - Redis for session storage and caching
> - Docker for development environment
```

## Memory Management Tips

### Be Specific

**Good:**
```
> Remember: This project uses React 18 with TypeScript 5.0, Vite for building, and Tailwind CSS v3 for styling
```

**Bad:**
```
> Remember: We use React
```

### Update When Things Change

```
> Update memory: We've switched from Jest to Vitest for testing
```

### Review Periodically

```
> Show me the current project memory. Is anything outdated?
```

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

## Memory and Context

### How Memory Helps

When you set project memory, Mimo Code will:
1. Follow your conventions automatically
2. Make consistent decisions
3. Remember your architecture
4. Apply your coding style

### Example Without Memory

```
> Add error handling to this function

Result: Adds error handling using try-catch (might not match your style)
```

### Example With Memory

After setting "Use custom error classes with Result pattern":

```
> Add error handling to this function

Result: Adds error handling using your custom Result pattern
```

## Troubleshooting Memory

### Memory Not Working

If Mimo Code seems to forget things:

```
> Check if project memory is set correctly
> Show me what you remember about this project
```

### Too Much Memory

If Mimo Code is confused by conflicting memories:

```
> Show me the project memory. Let's clean it up.
```

### Resetting Memory

```
> Clear the project memory and let's start fresh
```

## Best Practices

### Do's ✅

- Set up memory early in a project
- Be specific about conventions
- Update memory when decisions change
- Review memory periodically

### Don'ts ❌

- Don't set too many rules at once
- Don't contradict yourself
- Don't forget to update outdated decisions
- Don't rely on memory for everything (still provide context)

## Practice Exercises

### Exercise 1: Set Up Memory

Set up memory for your current project with:
- Language and framework
- Database choice
- Testing approach
- Code style rules

### Exercise 2: Test Memory

After setting memory, ask Mimo Code to:
- Explain what it remembers
- Create code following your conventions
- Verify it uses your preferred style

### Exercise 3: Update Memory

Make a change to your project (e.g., switch testing frameworks) and update the memory accordingly.

## Next Steps

Now that you understand memory, let's put everything together in a complete workflow:

→ [Basic Workflow](./10-basic-workflow.md)

---

*Key Takeaway: Project memory helps Mimo Code understand your conventions and make consistent decisions. Set it up early, be specific, and update it when things change.*
