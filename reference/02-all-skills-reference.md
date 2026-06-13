# All Skills Reference

## Compose Skills

### compose:brainstorm

**Purpose:** Turn ideas into designs before coding

**When to Use:**
- Starting a new feature
- Exploring design options
- Getting user approval on approach

**Process:**
1. Understand the idea
2. Ask clarifying questions
3. Propose 2-3 approaches
4. Get design approval
5. Create visual companion (optional)

**Example:**
```
> I want to add a dashboard to my app

Mimo: Let's brainstorm this. What kind of data should the dashboard show?
```

**Key Features:**
- Question-driven exploration
- Visual companion for mockups
- Design review gate

---

### compose:plan

**Purpose:** Create detailed implementation plans

**When to Use:**
- Planning complex features
- Breaking down large tasks
- Creating TDD-based plans

**Process:**
1. Understand requirements
2. Break into bite-sized tasks
3. Add TDD steps to each task
4. Define success criteria
5. Track spec coverage

**Example Plan Structure:**
```markdown
## Task 1: Create User Model
- **Files:** src/models/user.ts
- **Test:** tests/models/user.test.ts
- **RED:** Write failing test for user creation
- **GREEN:** Implement User class
- **REFACTOR:** Extract validation logic
- **Success:** All user model tests pass
```

**Key Features:**
- Bite-sized tasks (1-2 hours each)
- TDD integration (RED-GREEN-REFACTOR)
- Exact file paths and code blocks
- Test commands for each task

---

### compose:execute

**Purpose:** Execute plans in the current session

**When to Use:**
- Running plans inline
- Simple implementations
- When sub-agents aren't needed

**Process:**
1. Load the plan
2. Review critically
3. Execute tasks sequentially
4. Report progress
5. Handle blockers

**Key Features:**
- Inline execution
- Progress tracking
- Blocker handling
- Completion reporting

---

### compose:subagent

**Purpose:** Execute plans with fresh sub-agents

**When to Use:**
- Complex multi-step tasks
- When context isolation is needed
- For quality reviews

**Process:**
1. Load the plan
2. Dispatch implementer sub-agent per task
3. Two-stage review:
   - Spec compliance review
   - Code quality review
4. Integrate results

**Sub-Agent Prompt Template:**
```markdown
## Intent
[What the user wants to achieve]

## Task Description
[Specific task to implement]

## Context
[Relevant files, patterns, conventions]

## Self-Review Checklist
- [ ] Follows project conventions
- [ ] Handles edge cases
- [ ] Includes error handling
- [ ] Has appropriate tests
```

**Key Features:**
- Fresh context per task
- Two-stage review
- Parallel execution possible
- Isolated failures

---

### compose:parallel

**Purpose:** Execute independent tasks concurrently

**When to Use:**
- Multiple independent bugs
- Parallel feature development
- Speed up batch operations

**Process:**
1. Identify independent tasks
2. Spawn one agent per task
3. Wait for all to complete
4. Integrate results
5. Verify integration

**Key Features:**
- True parallelism
- Isolated contexts
- Independent failures
- Integration verification

---

### compose:worktree

**Purpose:** Create isolated workspaces

**When to Use:**
- Large refactors
- Experimental features
- Risky changes

**Process:**
1. Detect existing isolation
2. Prefer native git worktree
3. Fallback to manual isolation
4. Track worktree state
5. Clean up on completion

**Key Features:**
- Git worktree integration
- Automatic cleanup
- State tracking
- Conflict prevention

---

### compose:tdd

**Purpose:** Enforce test-driven development

**When to Use:**
- Writing new code
- Fixing bugs
- Any code change

**Process:**
1. Write failing test (RED)
2. Write minimal code (GREEN)
3. Improve code (REFACTOR)
4. Repeat

**Iron Law:**
> No production code without a failing test first

**Key Features:**
- Iron Law enforcement
- Anti-rationalization defenses
- Red-green-refactor cycle
- Test coverage tracking

---

### compose:debug

**Purpose:** Systematic debugging

**When to Use:**
- Investigating bugs
- Finding root causes
- Understanding issues

**Process:**
1. Root cause investigation
2. Pattern analysis
3. Hypothesis testing
4. Implementation

**Sub-Techniques:**
- `root-cause-tracing.md`: Trace bugs backward through call chains
- `defense-in-depth.md`: Four-layer validation
- `condition-based-waiting.md`: Replace timeouts with conditions

**Key Features:**
- 4-phase process
- Root cause tracing
- Defense-in-depth
- Condition-based waiting

---

### compose:verify

**Purpose:** Evidence-based verification

**When to Use:**
- Confirming changes work
- Verifying fixes
- Validating implementations

**Process:**
1. Run verification command
2. Read output
3. Analyze results
4. Claim completion only with evidence

**Example:**
```
Mimo: I've fixed the bug. Here's the evidence:
- Command: npm test
- Output: 47/47 tests passed
- Conclusion: Fix verified
```

**Key Features:**
- No claims without evidence
- Fresh verification
- Command-based proof
- Output analysis

---

### compose:review

**Purpose:** Code review via sub-agents

**When to Use:**
- Reviewing pull requests
- Checking code quality
- Validating implementations

**Process:**
1. Define review scope (git SHA range)
2. Dispatch reviewer sub-agent
3. Receive structured feedback
4. Address issues
5. Re-review if needed

**Key Features:**
- Structured output
- Per-claim verdicts
- Evidence requirements
- Rationale reconciliation

---

### compose:feedback

**Purpose:** Handle code review feedback

**When to Use:**
- Responding to review comments
- Addressing feedback
- Implementing suggestions

**Process:**
1. Read feedback completely
2. Restate requirements
3. Verify against codebase
4. Evaluate technical soundness
5. Respond with reasoning
6. Implement one item at a time

**Key Features:**
- Technical evaluation
- Not performative agreement
- Evidence-based responses
- Incremental implementation

---

### compose:ask

**Purpose:** Structured user decisions

**When to Use:**
- Presenting options
- Getting user input
- Making decisions

**Process:**
1. Present options via question tool
2. Wait for user response
3. If no user available, pick best option
4. Proceed with decision

**Key Features:**
- Structured options
- Autonomous fallback
- Decision tracking
- Destructive action protection

---

### compose:report

**Purpose:** Final state documentation

**When to Use:**
- After completing work
- Documenting changes
- Creating summaries

**Process:**
1. Consolidate spec history
2. Document changes made
3. List files modified
4. Summarize outcomes
5. Create self-contained report

**Key Features:**
- Final state first
- Self-contained
- Human-readable
- Comprehensive

---

### compose:merge

**Purpose:** Branch completion

**When to Use:**
- Finishing a feature
- Completing a bug fix
- Merging changes

**Process:**
1. Verify tests pass
2. Detect environment (CI/CD)
3. Present options:
   - Merge to main
   - Create PR
   - Keep branch
   - Discard changes
4. Execute chosen option
5. Clean up worktree

**Key Features:**
- Environment detection
- Multiple completion options
- Automatic cleanup
- State tracking

---

### compose:new-skill

**Purpose:** Create new skills

**When to Use:**
- Creating custom workflows
- Documenting processes
- Building team standards

**Process:**
1. RED: Run pressure scenario WITHOUT skill
2. GREEN: Write minimal SKILL.md
3. REFACTOR: Close loopholes
4. Build rationalization table

**Key Features:**
- TDD for documentation
- Pressure testing
- Rationalization resistance
- Meta-testing

## Skill Composition

Skills can be combined:

```
Brainstorm → Plan → Execute → Verify → Review → Merge
     ↓         ↓         ↓          ↓         ↓
  Design    Tasks    Code      Evidence   Quality
```

## Custom Skills

Create your own skills:

1. Create directory: `~/.local/share/mimocode/compose/0.1.0/skills/my-skill/`
2. Write SKILL.md with YAML frontmatter
3. Add supporting files
4. Test with `compose:new-skill`

## Next Steps

For more details on specific skills:

→ [Command Reference](./03-command-reference.md)

---

*Key Takeaway: Mimo Code has 15 specialized skills covering the complete development lifecycle. Each skill has a specific purpose, process, and anti-patterns to avoid.*
