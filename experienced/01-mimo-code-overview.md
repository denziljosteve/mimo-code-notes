# Mimo Code Overview

## What Makes Mimo Code Different?

Mimo Code isn't just another AI coding tool. It's a **process-driven AI agent** with a unique philosophy.

## Comparison with Other Tools

### Feature Comparison

| Feature | Mimo Code | GitHub Copilot | Cursor | Aider |
|---------|-----------|----------------|--------|-------|
| **Type** | Agentic CLI | Code completion | IDE integration | CLI agent |
| **Memory** | Persistent across sessions | No | Limited | Session only |
| **Workflows** | Structured skills | None | Basic | Basic |
| **Sub-agents** | Yes (parallel) | No | No | No |
| **TDD enforcement** | Yes (strict) | No | No | No |
| **Verification** | Evidence-based | None | None | None |
| **Cost model** | Multi-model | Subscription | Subscription | API costs |

### Architecture Comparison

| Aspect | Mimo Code | Others |
|--------|-----------|--------|
| **Interface** | Terminal | IDE/Browser |
| **Context** | Full project | Current file |
| **State** | Persistent memory | Stateless |
| **Execution** | Agent with tools | Simple completion |
| **Quality** | Structured workflows | Ad-hoc prompting |

## The Mimo Code Philosophy

### 1. Process Over Ad-Hoc

**Traditional approach:**
```
User: "Fix this bug"
AI: *makes random changes*
```

**Mimo Code approach:**
```
User: "Fix this bug"
Mimo: 
1. Investigates root cause
2. Creates failing test
3. Implements minimal fix
4. Verifies fix works
5. Runs full test suite
```

### 2. Evidence Over Assumptions

**Traditional approach:**
```
AI: "I've fixed the bug" (without verifying)
```

**Mimo Code approach:**
```
Mimo: "I've fixed the bug. Here's the evidence:
- Test before fix: FAILED
- Test after fix: PASSED
- Full suite: 47/47 PASSED"
```

### 3. Test-Driven Development

Mimo Code enforces TDD:
```
Iron Law: No production code without a failing test first

RED: Write failing test
GREEN: Write minimal code to pass
REFACTOR: Improve while keeping tests green
```

### 4. Anti-Rationalization

Mimo Code is designed to prevent AI shortcuts:
- Explicit rationalization tables (excuse vs. reality)
- Red flag lists
- Phase-gated processes
- Evidence requirements

## When to Use Mimo Code

### Ideal Use Cases

| Use Case | Why Mimo Code Excels |
|----------|---------------------|
| **Complex features** | Structured planning and execution |
| **Bug fixing** | Systematic debugging workflow |
| **Code quality** | Two-stage review process |
| **Large refactors** | Sub-agent parallelization |
| **TDD adoption** | Enforced red-green-refactor |
| **Team projects** | Memory and conventions |

### Less Ideal Use Cases

| Use Case | Why |
|----------|-----|
| **Quick one-liners** | Overhead not worth it |
| **Real-time interaction** | Terminal-based, not interactive |
| **GUI applications** | Can't render visuals |
| **Creative design** | Needs human judgment |

## Key Differentiators

### 1. The Compose Skill System

15 specialized skills that govern how Mimo Code approaches different tasks:

| Skill | Purpose |
|-------|---------|
| `compose:brainstorm` | Design exploration before coding |
| `compose:plan` | Detailed implementation planning |
| `compose:execute` | Plan execution with review |
| `compose:subagent` | Sub-agent driven development |
| `compose:tdd` | Test-driven development |
| `compose:debug` | Systematic debugging |
| `compose:verify` | Evidence-based verification |
| `compose:review` | Code review automation |
| `compose:feedback` | Handling review feedback |
| `compose:parallel` | Parallel agent execution |
| `compose:worktree` | Git worktree isolation |
| `compose:report` | Final state documentation |
| `compose:merge` | Branch completion |
| `compose:ask` | Structured user decisions |
| `compose:new-skill` | Creating new skills |

### 2. Sub-Agent Architecture

Mimo Code can spawn specialized agents:
- **Explore agents**: Find and understand code
- **Implementer agents**: Write code for specific tasks
- **Reviewer agents**: Check quality and compliance
- **Parallel agents**: Work on independent tasks simultaneously

### 3. Persistent Memory

Unlike other tools, Mimo Code remembers:
- Project conventions
- Architecture decisions
- Previous work
- What worked and what didn't

### 4. Multi-Model Support

Choose the right model for each task:
- **Cheap models**: Mechanical tasks (formatting, simple fixes)
- **Standard models**: Integration and implementation
- **Capable models**: Architecture and review

## Real-World Example

### Traditional AI Tool

```
User: "Add user authentication"

AI: *writes some code*
User: *tests it*
User: *finds bugs*
User: *asks AI to fix bugs*
User: *tests again*
User: *finds more issues*
... (repeats)
```

### Mimo Code

```
User: "Add user authentication"

Mimo: 
1. Plans the implementation
2. Creates isolated workspace
3. Implements with TDD
4. Runs tests (all pass)
5. Code review (finds issues)
6. Fixes issues
7. Final verification
8. Ready to merge
```

## Getting Started with Mimo Code

### Step 1: Understand Your Needs

Ask yourself:
- What tasks do I want help with?
- What's my current workflow?
- What quality standards do I need?

### Step 2: Start Small

Begin with simple tasks:
- Fix a known bug
- Add a small feature
- Write some tests

### Step 3: Learn the Workflows

Explore the Compose skills:
- Start with `compose:plan` and `compose:execute`
- Try `compose:tdd` for test-driven development
- Use `compose:debug` for systematic debugging

### Step 4: Customize

Set up memory for your project:
- Coding conventions
- Architecture decisions
- Team standards

## Key Takeaways

1. **Mimo Code is different** - It's process-driven, not ad-hoc
2. **Quality is built-in** - TDD, verification, code review
3. **Memory persists** - Your project context is remembered
4. **Sub-agents scale** - Parallel execution for complex tasks
5. **Evidence matters** - No claims without proof

## Next Steps

Now that you understand what makes Mimo Code unique, let's dive into the architecture:

→ [Architecture Internals](./02-architecture-internals.md)

---

*Key Takeaway: Mimo Code is a process-driven AI agent that emphasizes structured workflows, evidence-based verification, and test-driven development. It's designed for developers who want quality and reliability, not just code generation.*
