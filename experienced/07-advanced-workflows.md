# Advanced Workflows

## The Complete Development Pipeline

Mimo Code's advanced workflows combine multiple skills into coherent development processes.

## Workflow 1: Feature Development

### The Full Pipeline

```
Brainstorm → Plan → Execute → Verify → Review → Report → Merge
```

### Step-by-Step

**1. Brainstorm**
```
> I want to add a real-time chat feature to my app

Mimo: Let's brainstorm this. What kind of messages should it support?
- Text only?
- Images/files?
- Read receipts?
- Typing indicators?
```

**2. Plan**
```
> Text-only chat with typing indicators

Mimo: Here's the plan:
- Task 1: WebSocket server setup
- Task 2: Message schema and database
- Task 3: Client-side chat component
- Task 4: Typing indicator logic
- Task 5: Integration tests
```

**3. Execute**
```
> Start with Task 1

Mimo: [Implements WebSocket server with TDD]
```

**4. Verify**
```
> Run the tests

Mimo: [Runs tests, provides evidence]
- Server tests: 12/12 passed
- Integration tests: 8/8 passed
```

**5. Review**
```
> Review the implementation

Mimo: [Two-stage review]
- Spec compliance: All claims verified
- Code quality: 2 minor improvements suggested
```

**6. Report**
```
> Generate final report

Mimo: [Creates comprehensive report]
```

**7. Merge**
```
> Create a pull request

Mimo: [Creates PR with description]
```

## Workflow 2: Bug Fixing

### The Debug Pipeline

```
Debug → TDD → Verify → Review
```

### Step-by-Step

**1. Debug**
```
> Users are reporting login failures

Mimo: [4-phase debugging]
1. Root cause: JWT token expiration not handled
2. Pattern: Affects users inactive > 24 hours
3. Hypothesis: Missing refresh token logic
4. Fix: Add refresh token implementation
```

**2. TDD**
```
> Write a test for the fix first

Mimo: [Creates failing test]
- Test: "should refresh expired JWT token"
- Status: FAILED (as expected)
```

**3. Implement**
```
> Now fix the bug

Mimo: [Implements fix]
- Test: "should refresh expired JWT token"
- Status: PASSED
```

**4. Verify**
```
> Run the full test suite

Mimo: [Runs tests]
- All tests: 156/156 passed
- No regressions
```

**5. Review**
```
> Review the fix

Mimo: [Reviews implementation]
- Security: Token rotation implemented correctly
- Edge cases: Handles network failures
```

## Workflow 3: Code Refactoring

### The Refactor Pipeline

```
Plan → Worktree → Execute → Verify → Review → Merge
```

### Step-by-Step

**1. Plan**
```
> Refactor the database layer to use repository pattern

Mimo: [Creates refactoring plan]
- Extract repositories from controllers
- Create interfaces for testability
- Update all usages
```

**2. Worktree**
```
> Create an isolated workspace

Mimo: [Creates git worktree]
- Branch: refactor/database-layer
- Isolated from main development
```

**3. Execute**
``>
> Start refactoring

Mimo: [Implements changes incrementally]
- Each change maintains tests passing
```

**4. Verify**
```
> Run tests after each change

Mimo: [Verifies behavior preserved]
- All tests passing
- No regressions
```

**5. Review**
```
> Review the refactoring

Mimo: [Reviews for quality]
- Code cleaner
- Better testability
- No performance regression
```

**6. Merge**
```
> Merge the refactoring

Mimo: [Merges to main]
- All tests pass in main
- Clean merge
```

## Workflow 4: Parallel Development

### The Parallel Pipeline

```
Plan → Parallel Execute → Integrate → Verify → Review
```

### Step-by-Step

**1. Plan**
```
> We need to add auth, payments, and notifications

Mimo: [Creates parallel plan]
- Agent 1: Auth module
- Agent 2: Payment module
- Agent 3: Notification module
```

**2. Parallel Execute**
```
> Start all agents

Mimo: [Spawns 3 agents in parallel]
- Agent 1: Implementing auth...
- Agent 2: Implementing payments...
- Agent 3: Implementing notifications...
```

**3. Integrate**
``>
> All agents finished

Mimo: [Integrates results]
- Merged all changes
- Resolved conflicts
```

**4. Verify**
```
> Run integration tests

Mimo: [Runs full test suite]
- Unit tests: 245/245 passed
- Integration tests: 89/89 passed
```

**5. Review**
``>
> Review the integrated changes

Mimo: [Reviews for coherence]
- APIs consistent
- Error handling unified
- No integration issues
```

## Workflow 5: Test-Driven Development

### The TDD Pipeline

```
RED → GREEN → REFACTOR → Repeat
```

### Step-by-Step

**1. RED**
```
> Write a test for user validation

Mimo: [Creates failing test]
- Test: "should validate email format"
- Status: FAILED (no implementation yet)
```

**2. GREEN**
```
> Now implement the validation

Mimo: [Writes minimal code]
- Test: "should validate email format"
- Status: PASSED
```

**3. REFACTOR**
``>
> Can you improve the code?

Mimo: [Refactors while keeping tests green]
- Extracted regex to constant
- Added JSDoc
- Tests still pass
```

**4. Repeat**
```
> Add test for password validation

Mimo: [Repeat cycle]
```

## Workflow 6: Code Review

### The Review Pipeline

```
Review → Feedback → Implement → Re-review
```

### Step-by-Step

**1. Review**
```
> Review my recent changes

Mimo: [Dispatches reviewer sub-agent]
- Found 3 issues
- 2 suggestions
```

**2. Feedback**
```
> Explain the security issue

Mimo: [Provides detailed explanation]
- SQL injection vulnerability
- How to fix
```

**3. Implement**
``>
> Fix the issues

Mimo: [Implements fixes]
- Fixed SQL injection
- Added input validation
```

**4. Re-review**
```
> Review again

Mimo: [Re-reviews]
- All issues resolved
- Code quality improved
```

## Workflow 7: Documentation

### The Doc Pipeline

```
Report → Review → Update → Verify
```

### Step-by-Step

**1. Report**
```
> Generate documentation for the auth module

Mimo: [Creates documentation]
- README.md
- API.md
- Examples
```

**2. Review**
``>
> Review the documentation

Mimo: [Reviews for accuracy]
- All APIs documented
- Examples work
```

**3. Update**
``>
> Add more examples

Mimo: [Adds examples]
- Login flow
- Registration flow
- Password reset
```

**4. Verify**
``>
> Verify documentation is accurate

Mimo: [Runs code examples]
- All examples work
- No outdated information
```

## Workflow Composition

### Combining Workflows

Workflows can be combined:

```
Feature Development + TDD:
Brainstorm → Plan → (TDD for each task) → Verify → Review → Merge

Bug Fix + Code Review:
Debug → TDD → Fix → Review → Feedback → Re-review
```

### Custom Workflows

Create your own workflows:

```
> My workflow for this project:
> 1. Brainstorm (if complex)
> 2. Plan (always)
> 3. TDD (for all code)
> 4. Verify (after each task)
> 5. Review (before merge)
```

## Workflow Automation

### Automatic Triggers

Mimo Code can automatically select workflows:

```
> Fix this bug
→ Automatically uses Debug → TDD → Verify workflow

> Add this feature
→ Automatically uses Brainstorm → Plan → Execute workflow

> Review my code
→ Automatically uses Review → Feedback workflow
```

### Custom Triggers

Define your own triggers:

```
> When I say "quick fix", use the minimal workflow:
> 1. Implement
> 2. Test
> 3. Done
```

## Performance Optimization

### Workflow Selection

Choose the right workflow for the task:

| Task | Recommended Workflow |
|------|---------------------|
| Simple bug fix | Debug → TDD → Verify |
| New feature | Brainstorm → Plan → Execute |
| Large refactor | Plan → Worktree → Execute |
| Multiple tasks | Parallel → Integrate |
| Code review | Review → Feedback → Implement |

### Time Estimates

| Workflow | Typical Duration |
|----------|------------------|
| Simple bug fix | 30-60 minutes |
| Small feature | 2-4 hours |
| Medium feature | 4-8 hours |
| Large feature | 1-3 days |
| Major refactor | 2-5 days |

## Best Practices

### DO's ✅

- Choose appropriate workflow for the task
- Follow workflow steps in order
- Verify at each stage
- Document decisions

### DON'Ts ❌

- Don't skip verification steps
- Don't rush through reviews
- Don't skip testing
- Don't merge without approval

## Example: Complete Feature Workflow

```
User: Add user authentication with OAuth

Mimo: 
1. BRAINSTORM
   - Which OAuth providers? (Google, GitHub, both?)
   - What user data to store?
   - How to handle token refresh?

2. PLAN
   - Task 1: OAuth provider setup
   - Task 2: User model updates
   - Task 3: Authentication middleware
   - Task 4: Frontend integration
   - Task 5: Tests

3. EXECUTE (with TDD for each task)
   - Task 1: [Implements OAuth] ✅
   - Task 2: [Updates user model] ✅
   - Task 3: [Adds middleware] ✅
   - Task 4: [Integrates frontend] ✅
   - Task 5: [Writes tests] ✅

4. VERIFY
   - All tests pass ✅
   - Integration tests pass ✅

5. REVIEW
   - Security review passed ✅
   - Code quality approved ✅

6. REPORT
   - Documentation generated ✅

7. MERGE
   - PR created ✅
```

## Next Steps

Now that you understand advanced workflows, let's explore customization:

→ [Customization](./08-customization.md)

---

*Key Takeaway: Mimo Code's advanced workflows combine multiple skills into coherent processes. Choose the right workflow for each task and follow the steps systematically.*
