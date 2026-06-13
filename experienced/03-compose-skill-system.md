# Compose Skill System

## What are Compose Skills?

Compose Skills are structured process documents that govern how Mimo Code approaches different coding tasks. Each skill is a SKILL.md file with YAML frontmatter and detailed instructions.

## The 15 Skills

### Core Development Pipeline

| Skill | Purpose | When to Use |
|-------|---------|-------------|
| `compose:brainstorm` | Design exploration | Before writing code |
| `compose:plan` | Implementation planning | Creating detailed plans |
| `compose:execute` | Plan execution | Running plans inline |
| `compose:subagent` | Sub-agent execution | Complex multi-step tasks |
| `compose:parallel` | Parallel execution | Independent tasks |
| `compose:worktree` | Workspace isolation | Isolated development |

### Quality Assurance

| Skill | Purpose | When to Use |
|-------|---------|-------------|
| `compose:tdd` | Test-driven development | Writing tests first |
| `compose:debug` | Systematic debugging | Finding and fixing bugs |
| `compose:verify` | Evidence-based verification | Confirming changes work |
| `compose:review` | Code review | Quality checks |
| `compose:feedback` | Review feedback | Handling review comments |

### Process Management

| Skill | Purpose | When to Use |
|-------|---------|-------------|
| `compose:ask` | User decisions | Structured choices |
| `compose:report` | Documentation | Final state docs |
| `compose:merge` | Branch completion | Merging changes |
| `compose:new-skill` | Skill creation | Creating new skills |

## Skill Structure

### SKILL.md Format

```markdown
---
name: compose:plan
version: 0.1.0
description: Creates detailed implementation plans with bite-sized tasks
triggers:
  - "plan"
  - "implementation plan"
  - "break down"
  - "create a plan"
---

# Plan Skill

## Purpose
Creates detailed, bite-sized implementation plans...

## When to Use
- When you need to plan a complex feature
- When breaking down large tasks
- When creating TDD-based plans

## Process
1. Understand the requirements
2. Break into tasks
3. Add TDD steps
4. Define success criteria

## Anti-Patterns
- Skipping requirements gathering
- Making tasks too large
- Forgetting test steps

## Examples
...
```

### Skill Loading

Skills are loaded from:
```
~/.local/share/mimocode/compose/0.1.0/skills/
├── brainstorm/
│   ├── SKILL.md
│   └── visual-companion.md
├── plan/
│   ├── SKILL.md
│   └── tdd-planning.md
├── execute/
│   └── SKILL.md
└── ...
```

## Detailed Skill Breakdown

### 1. compose:brainstorm

**Purpose:** Turn ideas into designs before coding

**Process:**
1. Understand the idea
2. Ask clarifying questions
3. Propose 2-3 approaches
4. Get design approval
5. Create visual companion (optional)

**Key Features:**
- Question-driven exploration
- Visual companion for mockups
- Design review gate

**Example Usage:**
```
> I want to add a dashboard to my app

Mimo: Let's brainstorm this. What kind of data should the dashboard show?
...
```

### 2. compose:plan

**Purpose:** Create detailed implementation plans

**Process:**
1. Understand requirements
2. Break into bite-sized tasks
3. Add TDD steps to each task
4. Define success criteria
5. Track spec coverage

**Key Features:**
- Bite-sized tasks (1-2 hours each)
- TDD integration (RED-GREEN-REFACTOR)
- Exact file paths and code blocks
- Test commands for each task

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

### 3. compose:execute

**Purpose:** Execute plans in the current session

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

### 4. compose:subagent

**Purpose:** Execute plans with fresh sub-agents

**Process:**
1. Load the plan
2. Dispatch implementer sub-agent per task
3. Two-stage review:
   - Spec compliance review
   - Code quality review
4. Integrate results

**Key Features:**
- Fresh context per task
- Two-stage review
- Parallel execution possible
- Isolated failures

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

### 5. compose:parallel

**Purpose:** Execute independent tasks concurrently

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

### 6. compose:worktree

**Purpose:** Create isolated workspaces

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

### 7. compose:tdd

**Purpose:** Enforce test-driven development

**Process:**
1. Write failing test (RED)
2. Write minimal code (GREEN)
3. Improve code (REFACTOR)
4. Repeat

**Key Features:**
- Iron Law enforcement
- Anti-rationalization defenses
- Red-green-refactor cycle
- Test coverage tracking

**Iron Law:**
> No production code without a failing test first

### 8. compose:debug

**Purpose:** Systematic debugging

**Process:**
1. Root cause investigation
2. Pattern analysis
3. Hypothesis testing
4. Implementation

**Key Features:**
- 4-phase process
- Root cause tracing
- Defense-in-depth
- Condition-based waiting

**Sub-Techniques:**
- `root-cause-tracing.md`: Trace bugs backward
- `defense-in-depth.md`: Four-layer validation
- `condition-based-waiting.md`: Replace timeouts with conditions

### 9. compose:verify

**Purpose:** Evidence-based verification

**Process:**
1. Run verification command
2. Read output
3. Analyze results
4. Claim completion only with evidence

**Key Features:**
- No claims without evidence
- Fresh verification
- Command-based proof
- Output analysis

**Example:**
```
Mimo: I've fixed the bug. Here's the evidence:
- Command: npm test
- Output: 47/47 tests passed
- Conclusion: Fix verified
```

### 10. compose:review

**Purpose:** Code review via sub-agents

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

### 11. compose:feedback

**Purpose:** Handle code review feedback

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

### 12. compose:ask

**Purpose:** Structured user decisions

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

### 13. compose:report

**Purpose:** Final state documentation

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

### 14. compose:merge

**Purpose:** Branch completion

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

### 15. compose:new-skill

**Purpose:** Create new skills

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

## Best Practices

### DO's ✅

- Use appropriate skill for the task
- Follow skill processes
- Provide context to skills
- Review skill outputs

### DON'Ts ❌

- Skip skill steps
- Rush through processes
- Ignore anti-patterns
- Skip verification

## Next Steps

Now that you understand the skill system, let's explore the sub-agent architecture:

→ [Sub-agent System](./04-subagent-system.md)

---

*Key Takeaway: Compose Skills are structured processes that ensure quality and consistency. Each skill has a specific purpose, process, and anti-patterns to avoid.*
