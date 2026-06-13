# Basic Workflow

## The Complete Development Workflow

This guide walks you through a complete development workflow using Mimo Code, from idea to working code.

## Workflow Overview

```
1. Plan → 2. Implement → 3. Test → 4. Review → 5. Refine
```

Let's walk through each step with a practical example.

## Example: Adding a User Registration Feature

### Step 1: Plan

Start by describing what you want:

```
> I want to add a user registration feature. Users should be able to:
> - Sign up with email and password
> - Receive a confirmation email
> - Activate their account via email link
> 
> Can you help me plan this out?
```

Mimo Code will:
1. Ask clarifying questions
2. Suggest an implementation approach
3. Break it into manageable tasks

**Example response:**
```
I'll help you plan this. Let me ask a few questions:

1. What framework are you using? (Express, Fastify, etc.)
2. Do you have a database set up? Which one?
3. How do you want to send emails? (SendGrid, SMTP, etc.)

Here's my suggested approach:
- Task 1: Create User model with email/password fields
- Task 2: Add password hashing with bcrypt
- Task 3: Create registration endpoint with validation
- Task 4: Set up email service for confirmation
- Task 5: Add account activation endpoint
```

### Step 2: Implement

Once you agree on the plan, implement step by step:

```
> Let's start with Task 1: Create the User model
```

Mimo Code will:
1. Create the necessary files
2. Write the code
3. Show you the changes

**Review the changes:**
```
> Show me what you created for the User model
```

**Continue to next task:**
```
> Looks good. Let's move to Task 2: Add password hashing
```

### Step 3: Test

After implementing a feature, test it:

```
> Write tests for the registration endpoint
```

Mimo Code will:
1. Create test files
2. Write test cases
3. Run the tests

**Run the tests:**
```
> Run the registration tests
```

**Fix any failures:**
```
> The tests are failing with [error]. Can you fix this?
```

### Step 4: Review

Review the implementation:

```
> Review the registration feature for:
> - Security issues
> - Error handling
> - Code quality
> - Best practices
```

Mimo Code will:
1. Analyze the code
2. Identify potential issues
3. Suggest improvements

**Address issues:**
```
> You mentioned SQL injection risks. Can you fix that?
```

### Step 5: Refine

Improve the implementation:

```
> Can you refactor the registration code to:
> - Extract validation into a separate module
> - Improve error messages
> - Add logging
```

## Complete Workflow Example

Here's the full conversation for adding user registration:

```
You: I want to add user registration with email confirmation.

Mimo: Let me help plan this. What framework and database are you using?

You: Express.js with PostgreSQL

Mimo: Great! Here's the plan:
1. Create User model with Prisma
2. Add password hashing
3. Create registration endpoint
4. Set up email service
5. Add activation endpoint

Shall we start with the User model?

You: Yes, let's start with the User model.

Mimo: [Creates User model with Prisma schema]

You: Show me the schema.

Mimo: [Shows the Prisma schema with User model]

You: Looks good. Let's add password hashing.

Mimo: [Adds bcrypt hashing to the registration flow]

You: Now write tests for registration.

Mimo: [Creates test file with test cases]

You: Run the tests.

Mimo: [Runs tests - they pass]

You: Review the implementation.

Mimo: [Reviews and suggests improvements]

You: Fix the security issues you mentioned.

Mimo: [Implements fixes]

You: Great! Let's move to the email service.
```

## Workflow Tips

### Start Small

Don't try to implement everything at once:
```
> Let's add registration first, then we'll add email confirmation
```

### Verify Often

After each change:
```
> Run the tests to make sure this works
```

### Ask Questions

If you're unsure:
```
> Before implementing, can you explain your approach?
```

### Review Changes

Always check what changed:
```
> Show me a diff of what you just did
```

## Common Workflow Patterns

### Pattern 1: Bug Fix Workflow

```
1. Describe the bug
2. Let Mimo investigate
3. Implement the fix
4. Write a regression test
5. Verify the fix
```

### Pattern 2: Feature Workflow

```
1. Describe the feature
2. Plan the implementation
3. Implement step by step
4. Write tests
5. Review and refine
```

### Pattern 3: Refactoring Workflow

```
1. Identify what to refactor
2. Understand current implementation
3. Plan the refactoring
4. Implement changes
5. Verify behavior is preserved
```

## Working with Git

### Creating Branches

```
> Create a new branch called feature/user-registration
```

### Committing Changes

```
> Commit these changes with message "Add user registration endpoint"
```

### Creating Pull Requests

```
> Create a pull request for these changes
```

## Time Estimates

| Task Type | Typical Time |
|-----------|--------------|
| Simple bug fix | 10-30 minutes |
| Small feature | 1-2 hours |
| Medium feature | 2-4 hours |
| Large feature | 1-2 days |
| Major refactoring | 2-5 days |

*Note: Times include review and testing, not just implementation.*

## Practice Exercise

Try this complete workflow:

1. **Plan**: Ask Mimo Code to help you plan a simple feature
2. **Implement**: Work through the implementation step by step
3. **Test**: Write and run tests
4. **Review**: Have Mimo Code review the code
5. **Refine**: Make improvements based on feedback

## Next Steps

You've learned the complete workflow! For more tips and tricks:

→ [Tips & Tricks](./11-tips-tricks.md)

---

*Key Takeaway: Follow the Plan → Implement → Test → Review → Refine cycle. Start small, verify often, and don't hesitate to ask questions.*
