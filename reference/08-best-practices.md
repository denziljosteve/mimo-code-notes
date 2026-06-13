# Best Practices

## Prompting Best Practices

### Be Specific

**Good:**
```
> Fix the TypeError in src/auth.js line 45 where it tries to access .email on undefined user object
```

**Bad:**
```
> Fix the bug
```

### Provide Context

**Good:**
```
> I'm working on the user registration flow. The current code in src/auth/register.js has a bug where...
```

**Bad:**
```
> Fix this
```

### Break Down Complex Tasks

**Good:**
```
> Let's build authentication step by step:
> 1. First, add password hashing
> 2. Then add JWT tokens
> 3. Next add middleware
```

**Bad:**
```
> Build a complete authentication system with JWT, OAuth, email verification, and role-based access control
```

### Ask for Explanations

**Good:**
```
> Before you implement, can you explain your approach?
```

**Bad:**
```
> Just do it
```

## Code Quality Best Practices

### Always Review Changes

```
> Show me what you changed
> Run the tests to make sure this works
```

### Use Test-Driven Development

```
> Write a failing test first, then implement the fix
```

### Handle Edge Cases

```
> Make sure to handle:
> - Empty input
> - Null values
> - Very large numbers
> - Special characters
```

### Document Your Code

```
> Add JSDoc comments to explain each function
```

## Memory Best Practices

### Set Up Early

```
> Set up memory for this project:
> - TypeScript with strict mode
> - ESLint airbnb config
> - Vitest for testing
```

### Be Specific

**Good:**
```
> Remember: We use 2-space indentation, single quotes, and semicolons
```

**Bad:**
```
> Remember: We use JavaScript
```

### Update When Things Change

```
> Update memory: We've switched from Jest to Vitest for testing
```

### Review Periodically

```
> Show me the current project memory. Is anything outdated?
```

## Workflow Best Practices

### Choose the Right Workflow

| Task | Recommended Workflow |
|------|---------------------|
| Simple bug fix | Debug → TDD → Verify |
| New feature | Brainstorm → Plan → Execute |
| Large refactor | Plan → Worktree → Execute |
| Multiple tasks | Parallel → Integrate |

### Follow the Process

```
> Let's follow the standard workflow:
> 1. Plan
> 2. Implement with TDD
> 3. Verify
> 4. Review
```

### Verify at Each Stage

```
> Run the tests after each change
> Verify the fix works before moving on
```

## Sub-agent Best Practices

### Use Appropriate Agent Types

| Task | Agent Type |
|------|------------|
| Code discovery | Explore |
| Multi-step tasks | General |
| Code writing | Implementer |
| Code review | Reviewer |

### Provide Clear Prompts

**Good:**
```
> Implement the User model with:
> - Email validation
> - Password hashing
> - Database storage
```

**Bad:**
```
> Do the user stuff
```

### Handle Failures

```
> The sub-agent failed. Can you retry with more context?
```

## Model Selection Best Practices

### Use Appropriate Models

| Task | Model Tier |
|------|------------|
| Simple edits | Cheap (Gemini Flash) |
| Implementation | Standard (GPT-4o) |
| Architecture | Capable (Grok 4) |

### Monitor Costs

```
> Show token usage for this session
> What's the cost breakdown?
```

### Set Limits

```
> Set maximum cost per session to $5
```

## Security Best Practices

### Protect Credentials

```
> Store tokens in environment variables
> Never hardcode credentials
```

### Limit Access

```
> Use read-only tokens when possible
> Restrict access to specific repositories
```

### Audit Changes

```
> Review all changes before committing
> Check for sensitive data in commits
```

## Performance Best Practices

### Optimize Token Usage

**Good:**
```
> Fix error handling in src/auth.js line 45
```

**Bad:**
```
> Can you please help me with this code that's not working properly? I think there might be an issue with the way it handles errors. Could you take a look and see what's wrong?
```

### Use Parallel Execution

```
> Fix these three independent bugs in parallel
```

### Cache Repeated Patterns

```
> Remember: We always use this error handling pattern
```

## Collaboration Best Practices

### Document Decisions

```
> Save this decision: We use PostgreSQL for the database
```

### Share Context

```
> Show me what you remember about this project
```

### Review Together

```
> Review my recent changes
> What do you think about this approach?
```

## Common Anti-Patterns

### DON'T: Skip Testing

**Bad:**
```
> Just fix it, don't worry about tests
```

**Good:**
```
> Fix it and write a test to prevent regression
```

### DON'T: Rush Through Reviews

**Bad:**
```
> It looks fine, let's merge
```

**Good:**
```
> Let me review the changes carefully before merging
```

### DON'T: Ignore Errors

**Bad:**
```
> The tests are failing, but let's move on
```

**Good:**
```
> The tests are failing. Let's fix them before proceeding
```

### DON'T: Over-Engineer

**Bad:**
```
> Add comprehensive error handling, logging, monitoring, and alerting for this simple function
```

**Good:**
```
> Add basic error handling for this function
```

## Quick Reference

### Prompt Starters

| Goal | Prompt Starter |
|------|----------------|
| **Explain** | "Explain how..." |
| **Fix** | "Fix the bug where..." |
| **Add** | "Add a feature that..." |
| **Create** | "Create a function that..." |
| **Refactor** | "Refactor this to..." |
| **Test** | "Write tests for..." |
| **Review** | "Review this code for..." |

### Checklist

- [ ] Be specific in requests
- [ ] Provide context
- [ ] Break down complex tasks
- [ ] Always review changes
- [ ] Use test-driven development
- [ ] Set up memory early
- [ ] Choose appropriate workflows
- [ ] Monitor costs
- [ ] Document decisions
- [ ] Verify at each stage

## Next Steps

For glossary of terms:

→ [Glossary](./09-glossary.md)

---

*Key Takeaway: Follow best practices for prompting, code quality, memory, workflows, and security. Always review changes and verify at each stage.*
