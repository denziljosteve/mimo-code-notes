# Tips & Tricks

## 10 Most Useful Tips for Beginners

### Tip 1: Be Specific

**Bad:**
```
> Fix the code
```

**Good:**
```
> Fix the TypeError in src/auth.js line 45 where it tries to access .email on undefined user object
```

### Tip 2: Provide Context

**Bad:**
```
> Add validation
```

**Good:**
```
> Add email validation to the registration form in src/components/Register.jsx. Validate that the email format is correct before submission.
```

### Tip 3: Break Down Large Tasks

**Bad:**
```
> Build a complete authentication system with JWT, OAuth, email verification, and role-based access control
```

**Good:**
```
> Let's build authentication step by step:
> 1. First, add password hashing
> 2. Then add JWT tokens
> 3. Next add middleware
> 4. Finally add role-based access
> 
> Can we start with step 1?
```

### Tip 4: Always Review Changes

After Mimo Code makes changes:
```
> Show me what you changed
```

Then verify:
```
> Run the tests to make sure this works
```

### Tip 5: Use the Memory System

Set up project memory early:
```
> Remember that this project uses TypeScript with strict mode, ESLint airbnb config, and Vitest for testing
```

### Tip 6: Ask for Explanations

Before implementation:
```
> Before you implement, can you explain your approach?
```

After implementation:
```
> Can you explain what you just did?
```

### Tip 7: Request Tests

When adding features:
```
> Add this feature and write tests for it
```

When fixing bugs:
```
> Fix this bug and add a regression test
```

### Tip 8: Use Natural Language

Don't memorize commands. Just talk naturally:

```
> The login is broken, can you help?
> Add a new function that calculates tax
> What's the best way to handle errors here?
```

### Tip 9: Iterate

If the first attempt isn't perfect:

```
> That's close, but can you also handle the case where the input is null?
```

Or:
```
> I like the approach, but can you use async/await instead of callbacks?
```

### Tip 10: Learn from Each Session

After completing a task:
```
> What did we learn from this implementation? Any patterns we should remember?
```

## Common Mistakes to Avoid

### Mistake 1: Not Providing Enough Context

**Problem:** Mimo Code makes wrong assumptions

**Solution:**
```
> I'm working on the user registration flow. The current code in src/auth/register.js has a bug where...
```

### Mistake 2: Asking for Too Much at Once

**Problem:** Mimo Code gets confused or makes errors

**Solution:** Break into smaller steps:
```
> Let's do this in parts:
> Part 1: Create the database schema
> Part 2: Add the API endpoint
> Part 3: Write the tests
```

### Mistake 3: Not Reviewing Changes

**Problem:** Bugs slip through

**Solution:** Always review:
```
> Show me a diff of what you changed
> Run the tests
> Let me review the code
```

### Mistake 4: Forgetting About Edge Cases

**Problem:** Code works for happy path but fails on edge cases

**Solution:** Be explicit:
```
> Handle edge cases:
> - Empty input
> - Null values
> - Very large numbers
> - Special characters
```

### Mistake 5: Not Using Memory

**Problem:** Mimo Code forgets conventions

**Solution:** Set memory:
```
> Remember: We use 2-space indentation, single quotes, and semicolons
```

## Advanced Tips

### Tip 1: Use the Task System

Track multi-step work:
```
> Create a task: Implement user registration
> Task: Add password validation
> TODO: Write integration tests
```

### Tip 2: Request Code Reviews

```
> Review my recent changes for security issues and code quality
```

### Tip 3: Learn from Errors

When you get an error:
```
> I got this error: [paste error]. Can you explain what went wrong and how to fix it?
```

### Tip 4: Use Parallel Processing

For independent tasks:
```
> Can you work on these in parallel:
> 1. Fix the auth tests
> 2. Fix the payment tests
> 3. Fix the user tests
```

### Tip 5: Create Reusable Patterns

```
> Create a reusable error handling pattern that I can use across the project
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

### Common Tasks

| Task | Example Prompt |
|------|----------------|
| **New function** | "Create a function that validates email addresses" |
| **Bug fix** | "Fix the login bug where users with special characters can't log in" |
| **Add tests** | "Write unit tests for the UserService class" |
| **Refactor** | "Refactor this to use async/await instead of callbacks" |
| **Documentation** | "Add JSDoc comments to explain each function" |

## Learning Resources

### Practice Ideas

1. **Start a new project** and use Mimo Code from the beginning
2. **Fix existing bugs** in your project with Mimo Code's help
3. **Refactor code** you've been meaning to clean up
4. **Write tests** for untested code
5. **Document** your project with Mimo Code's help

### Building Skills

- **Week 1**: Focus on basic commands and simple tasks
- **Week 2**: Try more complex features and debugging
- **Week 3**: Explore advanced workflows and memory
- **Week 4**: Experiment with parallel processing and sub-agents

## When to Ask for Help

### From Mimo Code

```
> I'm stuck on this problem. Can you help me understand what's going wrong?
```

### From the Community

If Mimo Code can't help:
1. Check the [FAQ](../reference/10-faq.md)
2. Look at the [Troubleshooting](../reference/07-troubleshooting.md) guide
3. Ask in the community forums

## Summary

The key to success with Mimo Code:

1. **Be specific** in your requests
2. **Provide context** about what you're working on
3. **Break down** complex tasks
4. **Always review** changes
5. **Use memory** to maintain consistency
6. **Ask questions** when unsure
7. **Practice** regularly

## Congratulations! 🎉

You've completed the beginner's guide! You now know:
- What Mimo Code is and how it works
- How to install and set it up
- Basic commands and navigation
- How to communicate effectively
- How to read, write, and debug code
- How to use the memory system
- Complete development workflows

**Ready for more?** Check out the [Experienced Developer](../experienced/) guide or the [Complete Reference](../reference/) section!

---

*Key Takeaway: Be specific, provide context, review changes, and practice regularly. The more you use Mimo Code, the better you'll get at communicating with it.*
