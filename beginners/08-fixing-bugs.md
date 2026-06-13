# Fixing Bugs with Mimo Code

## The Debugging Process

Mimo Code follows a systematic debugging approach:
1. **Reproduce** the issue
2. **Investigate** the root cause
3. **Hypothesize** solutions
4. **Implement** the fix
5. **Verify** the fix works

## Basic Bug Reporting

### Providing Error Messages

**Include the full error:**
```
> I'm getting this error when running `npm test`:
> 
> TypeError: Cannot read property 'id' of undefined
>     at User.findById (src/models/user.js:45:23)
>     at async TestSuite.testUserLookup (tests/user.test.js:12:5)
```

### Describing the Problem

**Good description:**
```
> The login endpoint returns 500 when a user with a non-existent email tries to log in. It should return 401 with "Invalid credentials" instead.
```

### Providing Context

```
> This started happening after I merged the feature/user-auth branch. The issue is in the authentication flow.
```

## Debugging Patterns

### Pattern 1: Error Investigation

```
> I'm getting a 500 error on the /api/users endpoint. Can you:
> 1. Check the server logs
> 2. Find the error source
> 3. Explain why it's happening
> 4. Suggest a fix
```

### Pattern 2: Test Failure

```
> This test is failing:
> 
> FAIL tests/user.test.js
>   ✕ should create a new user (25 ms)
> 
>   Expected: { id: 1, name: "John" }
>   Received: null
> 
> Can you find why the user creation is returning null?
```

### Pattern 3: Behavior Bug

```
> When I submit the form with an empty email field, it crashes instead of showing a validation error. The form is in src/components/RegistrationForm.jsx.
```

### Pattern 4: Performance Issue

```
> The dashboard is loading very slowly (5+ seconds). Can you investigate what's causing the performance bottleneck?
```

## The Debugging Workflow

### Step 1: Reproduce the Issue

```
> Help me reproduce this bug. What steps should I follow?
```

### Step 2: Understand the Code

```
> Can you explain the code path that leads to this error?
```

### Step 3: Find the Root Cause

```
> What's the root cause of this issue? Is it:
> - A logic error?
> - Missing validation?
> - Race condition?
> - Configuration issue?
```

### Step 4: Implement the Fix

```
> Based on the root cause, implement a fix that:
> - Solves the immediate issue
> - Doesn't break other functionality
> - Includes proper error handling
```

### Step 5: Verify the Fix

```
> Run the tests to make sure the fix works and doesn't introduce new issues.
```

## Common Bug Types and Solutions

### Type Errors

**Problem:**
```
TypeError: Cannot read property 'x' of undefined
```

**Solution approach:**
```
> This error means we're trying to access a property on undefined. Can you find where the variable should be defined and why it might be undefined?
```

### Logic Errors

**Problem:**
```
The function returns the wrong value
```

**Solution approach:**
```
> The calculateDiscount function should return 10% off for orders over $100, but it's returning the wrong amount. Can you trace through the logic and find the issue?
```

### Async Issues

**Problem:**
```
The operation completes before the data is loaded
```

**Solution approach:**
```
> The fetchData function isn't waiting for the database query to complete. Can you check if we're properly awaiting all async operations?
```

### Configuration Issues

**Problem:**
```
Works in development but not in production
```

**Solution approach:**
```
> This works locally but fails in production. Can you compare the environment variables and configuration between environments?
```

## Advanced Debugging

### Systematic Investigation

```
> Let's systematically debug this:
> 1. What's the expected behavior?
> 2. What's the actual behavior?
> 3. When did this start happening?
> 4. What changed recently?
> 5. Can we isolate the issue?
```

### Logging Strategy

```
> Add strategic logging to help debug this:
> - Log the input parameters
> - Log key decision points
> - Log the output
> - Use appropriate log levels
```

### Testing the Fix

```
> Before we consider this fixed, let's:
> 1. Write a test that reproduces the bug
> 2. Verify the test fails
> 3. Apply the fix
> 4. Verify the test passes
> 5. Run the full test suite
```

## Debugging Checklist

Use this checklist when reporting bugs:

- [ ] **Error message** included
- [ ] **Steps to reproduce** described
- [ ] **Expected behavior** stated
- [ ] **Actual behavior** described
- [ ] **Relevant code** identified
- [ ] **Recent changes** mentioned
- [ ] **Environment** specified (OS, Node version, etc.)

## Practical Examples

### Example 1: API Bug

```
> The user registration endpoint is returning 500. Here's the error:
> 
> Error: ER_DUP_ENTRY: Duplicate entry 'user@example.com' for key 'users.email'
>     at Query.run (node_modules/mysql2/packets.js:123:45)
> 
> Steps to reproduce:
> 1. POST to /api/users with email "user@example.com"
> 2. POST again with the same email
> 3. Second request returns 500 instead of 409 Conflict
> 
> Expected: 409 with "Email already exists"
> Actual: 500 with database error
```

### Example 2: Frontend Bug

```
> The login form crashes when I click submit. Here's the console error:
> 
> Uncaught TypeError: this.props.onSubmit is not a function
>     at LoginForm.handleSubmit (LoginForm.jsx:23:15)
> 
> The LoginForm component receives onSubmit as a prop, but it seems to be undefined. Can you check the parent component that renders LoginForm?
```

### Example 3: Test Failure

```
> This test is failing:
> 
> FAIL tests/payment.test.js
>   ✕ should process payment successfully (100 ms)
> 
>   expect(received).toEqual(expected)
> 
>   Expected: { status: "success", transactionId: "abc123" }
>   Received: { status: "failed", error: "Invalid card number" }
> 
> The test provides a valid card number, but the validation is rejecting it. Can you check the card validation logic?
```

## Tips for Effective Debugging

### Don't Assume

```
> I think the issue is in the authentication middleware, but I'm not sure. Can you investigate?
```

### Provide Evidence

```
> I added console.log statements and found that the user object is null at line 45. Here's the output: [paste logs]
```

### Check Recent Changes

``>
> This started happening after the latest commit. Can you check what changed?
```

### Isolate the Issue

```
> I've narrowed it down to the validateEmail function. Can you test it with different inputs?
```

## Practice Exercises

### Exercise 1: Error Message

Find an error in your project and provide it to Mimo Code with full context.

### Exercise 2: Test Failure

Run your tests and have Mimo Code help fix any failures.

### Exercise 3: Behavior Bug

Find a feature that's not working as expected and debug it with Mimo Code.

## Next Steps

Now that you can debug effectively, let's learn about Mimo Code's memory system:

→ [Memory Basics](./09-memory-basics.md)

---

*Key Takeaway: Always provide the full error message, steps to reproduce, expected vs actual behavior, and relevant context. Systematic debugging leads to faster fixes.*
