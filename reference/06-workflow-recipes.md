# Workflow Recipes

## Recipe 1: New Feature Development

### Scenario
Adding a user registration feature to a web application.

### Steps

**1. Brainstorm**
```
> I want to add user registration. What should it include?
```

**2. Plan**
```
> Create a detailed plan for user registration with:
> - Email validation
> - Password hashing
> - Database storage
> - Email verification
```

**3. Worktree (if complex)**
```
> Create an isolated workspace for this feature
```

**4. Implement with TDD**
```
> Start with Task 1: Create User model
> Write a failing test first
```

**5. Verify**
```
> Run tests after each task
```

**6. Review**
```
> Review the implementation
```

**7. Merge**
```
> Create a pull request
```

### Expected Time
4-8 hours for a complete feature.

---

## Recipe 2: Bug Fix

### Scenario
Users report login failures with specific error messages.

### Steps

**1. Debug**
```
> Users are getting "Invalid credentials" error when logging in with correct password. Help me investigate.
```

**2. Investigate**
```
> Trace the authentication flow and find where the error occurs
```

**3. TDD**
```
> Write a test that reproduces the bug
```

**4. Fix**
```
> Fix the bug based on your investigation
```

**5. Verify**
```
> Run the test to confirm the fix
> Run the full test suite to ensure no regressions
```

**6. Review**
```
> Review the fix for security and correctness
```

### Expected Time
30-60 minutes for a typical bug fix.

---

## Recipe 3: Code Refactoring

### Scenario
Refactoring the database layer to use the repository pattern.

### Steps

**1. Plan**
```
> Plan the refactoring of the database layer to use repository pattern
```

**2. Worktree**
```
> Create an isolated workspace for this refactoring
```

**3. Implement Incrementally**
```
> Start with the User repository
> Ensure tests pass after each change
```

**4. Verify Behavior Preserved**
```
> Run all tests to ensure behavior is unchanged
```

**5. Review**
```
> Review the refactoring for code quality
```

**6. Merge**
```
> Merge the refactoring
```

### Expected Time
2-5 days for a major refactoring.

---

## Recipe 4: Parallel Development

### Scenario
Adding authentication, payments, and notifications simultaneously.

### Steps

**1. Plan**
```
> Plan three independent features:
> 1. Authentication
> 2. Payments
> 3. Notifications
```

**2. Parallel Execute**
```
> Start all three features in parallel
```

**3. Integrate**
```
> Merge all changes
> Resolve any conflicts
```

**4. Verify Integration**
```
> Run integration tests
```

**5. Review**
```
> Review the integrated changes
```

### Expected Time
1-2 days (instead of 3-6 days sequential).

---

## Recipe 5: Test-Driven Development

### Scenario
Implementing a new function with strict TDD.

### Steps

**1. RED**
```
> Write a failing test for the new function
```

**2. GREEN**
```
> Implement the function to make the test pass
```

**3. REFACTOR**
```
> Improve the code while keeping tests green
```

**4. Repeat**
```
> Add another test case
> Repeat the cycle
```

### Expected Time
Varies by complexity.

---

## Recipe 6: Code Review

### Scenario
Reviewing a pull request.

### Steps

**1. Review**
```
> Review the changes in the pull request
```

**2. Feedback**
```
> Explain any issues found
```

**3. Implement Fixes**
```
> Fix the issues identified
```

**4. Re-review**
```
> Review the fixes
```

### Expected Time
30-60 minutes for a typical PR.

---

## Recipe 7: Documentation

### Scenario
Creating documentation for a new module.

### Steps

**1. Report**
```
> Generate documentation for the auth module
```

**2. Review**
```
> Review the documentation for accuracy
```

**3. Update**
```
> Add examples and edge cases
```

**4. Verify**
```
> Test that all examples work
```

### Expected Time
1-2 hours for comprehensive documentation.

---

## Recipe 8: Quick Fix

### Scenario
Making a small, simple change.

### Steps

**1. Implement**
```
> Fix the typo in the error message
```

**2. Verify**
```
> Run tests to ensure no regressions
```

### Expected Time
5-10 minutes.

---

## Recipe 9: Investigation

### Scenario
Understanding how a feature works.

### Steps

**1. Explore**
```
> Explain how the authentication flow works
```

**2. Trace**
```
> Trace the flow from login to token generation
```

**3. Document**
```
> Document the authentication flow
```

### Expected Time
30-60 minutes.

---

## Recipe 10: Performance Optimization

### Scenario
Optimizing a slow API endpoint.

### Steps

**1. Investigate**
```
> The /api/users endpoint is slow. Help me find the bottleneck.
```

**2. Profile**
```
> Add logging to measure performance
```

**3. Optimize**
```
> Implement the optimization
```

**4. Verify**
```
> Measure performance improvement
```

**5. Review**
```
> Review the optimization
```

### Expected Time
1-2 hours.

---

## Recipe Selection Guide

| Scenario | Recommended Recipe |
|----------|-------------------|
| New feature | Recipe 1: New Feature Development |
| Bug report | Recipe 2: Bug Fix |
| Code cleanup | Recipe 3: Code Refactoring |
| Multiple tasks | Recipe 4: Parallel Development |
| New code | Recipe 5: Test-Driven Development |
| Pull request | Recipe 6: Code Review |
| Documentation | Recipe 7: Documentation |
| Small change | Recipe 8: Quick Fix |
| Learning | Recipe 9: Investigation |
| Slow code | Recipe 10: Performance Optimization |

## Next Steps

For troubleshooting common issues:

→ [Troubleshooting](./07-troubleshooting.md)

---

*Key Takeaway: Choose the right recipe for your scenario. Each recipe provides a structured approach to common development tasks.*
