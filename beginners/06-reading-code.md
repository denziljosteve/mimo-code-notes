# Reading Code with Mimo Code

## Why Read Code with AI?

Understanding existing code is crucial before making changes. Mimo Code can help you:
- Quickly understand unfamiliar codebases
- Trace code execution paths
- Find bugs and issues
- Learn programming patterns
- Document code

## Basic Code Reading

### Asking for Explanations

**Simple request:**
```
> Explain what this code does
```

**Specific request:**
```
> Explain the authentication middleware in src/middleware/auth.js
```

**Line-specific:**
```
> What does line 45 in src/utils/parser.js do?
```

### Understanding Functions

```
> What does the calculateDiscount function do?
> How does the parseJSON function handle errors?
> What are the parameters of the connectDatabase function?
```

### Understanding Classes

```
> Explain the User class in src/models/user.js
> What methods does the Database class have?
> How is the PaymentProcessor class structured?
```

## Advanced Code Reading

### Tracing Execution Flow

```
> Trace the flow of a request from the API endpoint to the database
> What happens when a user clicks the submit button?
> Follow the authentication flow from login to token verification
```

### Finding Dependencies

```
> What does this file import?
> Where is the parseJSON function used?
> What other files depend on the User model?
```

### Understanding Patterns

```
> What design patterns are used in this codebase?
> How is error handling implemented across the project?
> What's the data flow pattern here?
```

## Reading Specific Code Types

### JavaScript/TypeScript

```
> Explain this async function
> What's the purpose of this Promise chain?
> How does this React hook work?
```

### Python

```
> Explain this decorator
> What does this context manager do?
> How is this class using inheritance?
```

### SQL

```
> What does this query return?
> Explain this JOIN operation
> What's the purpose of this index?
```

### Configuration Files

```
> What does this webpack config do?
> Explain the tsconfig.json settings
> What's the purpose of this docker-compose file?
```

## Practical Examples

### Example 1: Understanding a Complex Function

```
> The function processOrder in src/orders/handler.js is 100 lines long. Can you:
> 1. Explain what it does at a high level
> 2. Break down each section
> 3. Identify potential issues
```

### Example 2: Tracing a Bug

```
> The error "Cannot read property 'name' of undefined" happens in src/components/UserProfile.jsx. Can you trace where the user object should come from and why it might be undefined?
```

### Example 3: Learning a Codebase

```
> I'm new to this project. Can you:
> 1. Give me an overview of the architecture
> 2. Explain the main entry points
> 3. Identify the key files I should understand first
```

## Code Reading Patterns

### Pattern 1: Top-Down

Start with the big picture, then drill down:

```
> Give me an overview of the src/ directory
> Now explain the api/ subdirectory
> Finally, explain the authentication module in detail
```

### Pattern 2: Bottom-Up

Start with specific code, then understand context:

```
> What does this line do: const result = await this.db.query(sql)
> What function is this in?
> What's the overall flow that leads to this query?
```

### Pattern 3: Problem-Focused

Start with the problem, then find the code:

```
> Users are reporting that login sometimes fails. Can you find the relevant code and explain what might be going wrong?
```

## Reading for Different Purposes

### Reading to Understand

```
> Help me understand how the caching system works in this project
```

### Reading to Debug

```
> This test is failing. Can you read the test and the implementation to find why?
```

### Reading to Refactor

```
> I want to refactor the database layer. Can you explain the current implementation so I know what to change?
```

### Reading to Document

```
> Can you write documentation for the PaymentProcessor class explaining each method?
```

## Tips for Effective Code Reading

### Be Specific About What You Want

**Good:**
```
> Explain the error handling strategy in the API layer
```

**Bad:**
```
> Explain the code
```

### Provide Context

**Good:**
```
> I'm trying to understand the authentication flow to add a new feature. Can you trace how a login request is processed?
```

**Bad:**
```
> Explain auth
```

### Ask Follow-Up Questions

```
> You mentioned this uses a singleton pattern. Can you explain why that's appropriate here?
```

### Request Visualizations

```
> Can you create a diagram showing the data flow from the API to the database?
```

## Common Code Reading Tasks

| Task | Prompt Example |
|------|----------------|
| **Understand a function** | Explain what this function does and how |
| **Trace execution** | Follow the path of a request from start to finish |
| **Find bugs** | Look for potential issues in this code |
| **Understand architecture** | Give me an overview of how this project is structured |
| **Learn patterns** | What design patterns are used here? |
| **Document code** | Write documentation for this module |

## Practice Exercises

### Exercise 1: Basic Explanation

Ask Mimo Code to explain a simple function in your project.

### Exercise 2: Trace a Flow

Trace the flow of data through your application from input to output.

### Exercise 3: Find Issues

Ask Mimo Code to review a file and identify potential problems.

## Next Steps

Now that you can read code effectively, let's learn how to write code with Mimo Code:

→ [Writing Code](./07-writing-code.md)

---

*Key Takeaway: Be specific about what you want to understand, provide context about why you're reading, and don't hesitate to ask follow-up questions.*
