# Sub-agent System

## What are Sub-agents?

Sub-agents are specialized AI agents that Mimo Code can spawn to handle specific tasks. They operate with isolated context and focused responsibilities.

## Why Sub-agents?

### Problems with Single-Agent Approach

1. **Context pollution**: Too much information confuses the agent
2. **Single point of failure**: One error stops everything
3. **No parallelism**: Sequential execution is slow
4. **Quality issues**: One agent can't do everything well

### Sub-agent Solutions

1. **Context isolation**: Each agent gets only what it needs
2. **Independent failures**: One agent fails, others continue
3. **Parallel execution**: Multiple agents work simultaneously
4. **Specialized roles**: Each agent excels at its task

## Sub-agent Types

### 1. Explore Agent

**Purpose:** Read-only code discovery

**Capabilities:**
- Find files by pattern
- Search code contents
- Understand code structure
- Report findings

**Use Cases:**
- Finding all TODO comments
- Understanding a codebase
- Locating specific functions
- Mapping dependencies

**Example:**
```
> Spawn an explore agent to find all error handling patterns in the codebase
```

### 2. General Agent

**Purpose:** Multi-step task execution

**Capabilities:**
- Read and write files
- Execute commands
- Make decisions
- Report progress

**Use Cases:**
- Complex implementations
- Multi-file refactors
- Research tasks
- Analysis work

**Example:**
```
> Spawn a general agent to implement the payment processing module
```

### 3. Implementer Agent

**Purpose:** Code writing for specific tasks

**Capabilities:**
- Write code following specs
- Follow project conventions
- Handle edge cases
- Self-review

**Use Cases:**
- Implementing planned features
- Writing specific functions
- Creating test files
- Adding documentation

**Prompt Template:**
```markdown
## Intent
[What the user wants to achieve]

## Task Description
[Specific task to implement]

## Context
- Files to modify: [list]
- Conventions to follow: [list]
- Edge cases to handle: [list]

## Self-Review Checklist
- [ ] Follows project conventions
- [ ] Handles edge cases
- [ ] Includes error handling
- [ ] Has appropriate tests
```

### 4. Spec Compliance Reviewer

**Purpose:** Verify implementation matches specification

**Capabilities:**
- Compare diff to spec
- Check claim compliance
- Provide per-claim verdicts
- Request evidence

**Two-Phase Review:**
1. **Phase 1:** Independent judgment (diff only)
2. **Phase 2:** Rationale reconciliation (with implementer report)

**Example Output:**
```markdown
## Spec Compliance Review

### Claim 1: User registration validates email format
- **Verdict:** ✅ COMPLIANT
- **Evidence:** src/auth/validate.ts lines 15-25

### Claim 2: Password must be at least 8 characters
- **Verdict:** ❌ NON-COMPLIANT
- **Evidence:** No length validation found
- **Recommendation:** Add password length check
```

### 5. Code Quality Reviewer

**Purpose:** Standard code review

**Capabilities:**
- Check code style
- Identify potential bugs
- Suggest improvements
- Verify best practices

**Review Areas:**
- Code readability
- Error handling
- Performance
- Security
- Maintainability

## Spawning Sub-agents

### Basic Spawn

```javascript
actor({
  operation: {
    action: "run",
    subagent_type: "explore",
    description: "Find error patterns",
    prompt: "Search for all try-catch blocks in src/ and report patterns found."
  }
})
```

### Spawn with Task Binding

```javascript
actor({
  operation: {
    action: "run",
    subagent_type: "implementer",
    description: "Implement user model",
    prompt: "Implement the User model as specified in the plan.",
    task_id: "T1"  // Bind to task T1
  }
})
```

### Spawn with Context

```javascript
actor({
  operation: {
    action: "run",
    subagent_type: "general",
    description: "Research caching strategies",
    prompt: "Research and recommend a caching strategy for this Node.js application.",
    context: "full"  // Share parent's context
  }
})
```

## Sub-agent Communication

### Reporting Results

Sub-agents return structured results:

```markdown
**Status**: success | partial | failed | blocked

**Summary**: One-line description of what was accomplished

**Deliverable**: [Actual work product]

**Files touched**: src/models/user.ts, tests/models/user.test.ts

**Findings worth promoting**:
- Discovered that user validation was incomplete
- Found duplicate code in auth module
```

### Sending Messages

Controller can send messages to running sub-agents:

```javascript
actor({
  operation: {
    action: "send",
    to_actor_id: "implementer-1",
    content: "Please also handle the edge case where email is empty"
  }
})
```

### Checking Status

```javascript
actor({
  operation: {
    action: "status",
    actor_id: "implementer-1"
  }
})
```

## Parallel Execution

### Independent Tasks

```javascript
// Spawn multiple agents in parallel
actor({
  operation: {
    action: "spawn",
    subagent_type: "implementer",
    description: "Fix auth tests",
    prompt: "Fix the failing tests in tests/auth.test.ts"
  }
})

actor({
  operation: {
    action: "spawn",
    subagent_type: "implementer",
    description: "Fix payment tests",
    prompt: "Fix the failing tests in tests/payment.test.ts"
  }
})

actor({
  operation: {
    action: "spawn",
    subagent_type: "implementer",
    description: "Fix user tests",
    prompt: "Fix the failing tests in tests/user.test.ts"
  }
})
```

### Wait for All

```javascript
// Wait for all agents to complete
await Promise.all([
  actor({ operation: { action: "wait", actor_id: "agent-1" } }),
  actor({ operation: { action: "wait", actor_id: "agent-2" } }),
  actor({ operation: { action: "wait", actor_id: "agent-3" } })
])
```

## Context Management

### Fresh Context (Default)

Each sub-agent starts with clean context:
- No session history
- Only the prompt content
- Specific file paths mentioned

**When to use:** Most tasks, especially code writing

### Inherited Context

Sub-agent sees parent's conversation:
- Full context
- Previous decisions
- File contents

**When to use:** Tasks requiring deep understanding

### State Context

Sub-agent gets checkpoint summaries:
- Background knowledge
- No full detail
- Key decisions only

**When to use:** Tasks needing project context without full history

## Error Handling

### Sub-agent Failures

When a sub-agent fails:
1. Controller receives error
2. Can retry with adjusted prompt
3. Can skip and continue
4. Can report to user

### Isolation

Failures are isolated:
- One agent fails, others continue
- No cascading failures
- Independent retry possible

### Recovery

```javascript
// Check if agent failed
const result = await actor({
  operation: { action: "wait", actor_id: "agent-1" }
})

if (result.status === "failed") {
  // Retry with more context
  await actor({
    operation: {
      action: "run",
      subagent_type: "implementer",
      description: "Retry implementation",
      prompt: "The previous attempt failed because [reason]. Please try again with [adjustment].",
      actor_id: "agent-1"  // Resume same session
    }
  })
}
```

## Best Practices

### DO's ✅

- Use appropriate agent type for the task
- Provide clear, specific prompts
- Include file paths and context
- Set realistic expectations
- Handle failures gracefully

### DON'Ts ❌

- Don't overload agents with too much context
- Don't spawn too many agents at once
- Don't ignore failures
- Don't assume agents remember previous work

## Performance Considerations

### Agent Overhead

- Spawn time: ~1-2 seconds
- Context loading: ~0.5-1 second
- Tool initialization: ~0.5 seconds

### Parallelism Benefits

- 3 agents = ~3x speedup for independent tasks
- Diminishing returns beyond 5-7 agents
- Memory usage scales with agent count

### When to Use Sub-agents

| Scenario | Use Sub-agent? |
|----------|----------------|
| Simple file edit | No |
| Multi-file refactor | Yes |
| Independent tasks | Yes (parallel) |
| Sequential dependent tasks | No (use single agent) |
| Complex investigation | Yes (explore agent) |
| Code review | Yes (reviewer agent) |

## Example Workflow

```
1. Controller receives: "Implement user authentication"

2. Controller spawns:
   - Explore agent: Find existing auth patterns
   - Implementer agent: Create auth module
   - Reviewer agent: Review implementation

3. Results:
   - Explore: Found JWT pattern in src/utils/jwt.ts
   - Implementer: Created src/auth/auth.ts
   - Reviewer: Found 2 issues, suggested improvements

4. Controller:
   - Addresses reviewer feedback
   - Runs tests
   - Reports completion
```

## Next Steps

Now that you understand sub-agents, let's explore the memory system in depth:

→ [Memory Deep Dive](./05-memory-deep-dive.md)

---

*Key Takeaway: Sub-agents enable parallel execution, context isolation, and specialized roles. Use them for complex tasks, independent work, and quality reviews.*
