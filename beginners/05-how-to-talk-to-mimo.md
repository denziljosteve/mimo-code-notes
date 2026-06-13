# How to Talk to Mimo

## The Art of Prompting

Effective communication with Mimo Code is a skill. Here's how to master it.

## The Golden Rules

### 1. Be Specific

**Bad:**
```
> Fix the bug
```

**Good:**
```
> The login function in src/auth.js throws a TypeError when the email field is empty. Fix it to validate email before processing.
```

### 2. Provide Context

**Bad:**
```
> Add a function
```

**Good:**
```
> In src/utils/helpers.js, add a function called formatDate that takes a Date object and returns a string in "YYYY-MM-DD" format
```

### 3. State Your Goal

**Bad:**
```
> Change this code
```

**Good:**
```
> Refactor this code to use async/await instead of callbacks for better readability
```

## Prompt Patterns That Work

### Pattern 1: The Task Description

```
I need to [what you want] in [where] so that [why/what it achieves].
```

**Example:**
```
I need to add input validation in the user registration form so that invalid emails are rejected before submission.
```

### Pattern 2: The Problem Statement

```
The [what] is [what's wrong]. I need to [what should happen].
```

**Example:**
```
The password reset endpoint is returning 500 errors. I need it to return a proper error message when the user doesn't exist.
```

### Pattern 3: The Code Request

```
Create a [what] that [does what] using [technologies/approach].
```

**Example:**
```
Create a middleware function that validates JWT tokens and returns 401 if invalid, using jsonwebtoken library.
```

### Pattern 4: The Review Request

```
Review this code for [what to check]: [code or file path]
```

**Example:**
```
Review src/payment/processor.js for security issues and potential bugs.
```

## Common Mistakes and Fixes

### Mistake 1: Too Vague

**❌ Vague:**
```
> Make it better
```

**✅ Specific:**
```
> Refactor the database connection code to use connection pooling for better performance
```

### Mistake 2: No Context

**❌ No Context:**
```
> Fix the error
```

**✅ With Context:**
```
> When I run `npm test`, the test in tests/user.test.js fails with "Cannot read property 'id' of undefined". The test expects a user object but gets null.
```

### Mistake 3: Multiple Unrelated Tasks

**❌ Too Much:**
```
> Fix the login, add a dashboard, update the README, and deploy to production
```

**✅ Focused:**
```
> Fix the login validation bug first. After that's done, we'll add the dashboard.
```

### Mistake 4: Assuming Knowledge

**❌ Assuming:**
```
> Use the same pattern as before
```

**✅ Explicit:**
```
> Use the same error handling pattern we used in src/api/users.js with try-catch and proper error messages
```

## Effective Communication Strategies

### Strategy 1: Break Down Complex Tasks

Instead of:
```
> Build a complete user authentication system with JWT, password hashing, email verification, and role-based access control
```

Do:
```
> Step 1: Add user registration with email and password
> Step 2: Add password hashing with bcrypt
> Step 3: Add JWT token generation
> Step 4: Add email verification
> Step 5: Add role-based access control
```

### Strategy 2: Ask for Explanation First

```
> Before you make changes, can you explain how you plan to fix this?
```

This helps you understand the approach before implementation.

### Strategy 3: Verify Understanding

```
> Before implementing, can you confirm you understand:
> 1. We're fixing the login bug
> 2. The issue is with email validation
> 3. We need to add proper error messages
```

### Strategy 4: Request Examples

```
> Can you show me an example of how this should work before implementing?
```

## Context Providing

### When Working on Existing Code

Always mention:
- **File path**: `src/components/UserProfile.jsx`
- **Function name**: `handleLogin`
- **Line numbers**: `around line 45`
- **Error messages**: `TypeError: Cannot read property 'id' of undefined`

### When Creating New Code

Specify:
- **Location**: `src/utils/dateHelpers.js`
- **Function signature**: `formatDate(date: Date): string`
- **Dependencies**: `using moment.js`
- **Tests**: `with unit tests`

### When Debugging

Include:
- **Steps to reproduce**: `When I click the submit button with empty fields`
- **Expected behavior**: `Should show validation errors`
- **Actual behavior**: `Crashes with TypeError`
- **Error output**: `Full stack trace`

## Asking for Clarification

If you're unsure about something:

```
> Before you implement, can you clarify:
> 1. Should this handle both success and error cases?
> 2. What's the expected return format?
> 3. Are there any edge cases to consider?
```

## Handling Disagreements

If Mimo Code suggests something you don't want:

```
> I understand your approach, but I'd prefer to use [your approach] because [reason]. Can you implement that instead?
```

## Quick Reference: Prompt Templates

```
EXPLAIN:        Explain how [code/functionality] works
FIX:            Fix [specific issue] in [location]
ADD:            Add [feature] to [location] that [does what]
REFACTOR:       Refactor [code] to [improvement]
CREATE:         Create [file/function] that [purpose]
REVIEW:         Review [code/file] for [what to check]
TEST:           Add tests for [functionality] in [location]
DEBUG:          Debug [issue] - [what you've tried]
```

## Practice Exercises

### Exercise 1: Be Specific

Convert this vague request to a specific one:
```
> Fix the payment thing
```

**Better:**
```
> Fix the payment processing in src/payments/charge.js - it's returning a 500 error when the credit card number is invalid. It should return a 400 with a user-friendly error message.
```

### Exercise 2: Provide Context

Add context to this request:
```
> Add validation
```

**Better:**
```
> Add input validation to the registration form in src/components/Register.jsx. Validate that email is valid format, password is at least 8 characters, and name is not empty.
```

### Exercise 3: Break Down

Break this complex request into steps:
```
> Add complete user authentication with JWT, password hashing, email verification, and role-based access control
```

**Better:**
```
> Let's add user authentication step by step:
> 1. First, add password hashing to the registration endpoint
> 2. Then add JWT token generation for login
> 3. Next add middleware to verify tokens
> 4. Finally add role-based access control
> Can we start with step 1?
```

## Next Steps

Now that you know how to communicate effectively, let's learn how to use Mimo Code for reading code:

→ [Reading Code](./06-reading-code.md)

---

*Key Takeaway: Be specific, provide context, state your goal, and break complex tasks into smaller steps. Clear communication leads to better results.*
