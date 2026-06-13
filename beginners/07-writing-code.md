# Writing Code with Mimo Code

## The Code Writing Process

Mimo Code follows a structured approach to writing code:
1. **Understand** your request
2. **Plan** the implementation
3. **Write** the code
4. **Verify** it works
5. **Show** you the result

## Basic Code Writing

### Creating New Functions

**Simple request:**
```
> Create a function that calculates the factorial of a number
```

**With specifications:**
```
> Create a function called calculateFactorial in src/utils/math.js that:
> - Takes a number as input
> - Returns its factorial
> - Handles edge cases (0, negative numbers)
> - Includes JSDoc documentation
```

### Creating New Files

```
> Create a new file src/utils/dateHelpers.js with functions for:
> - formatDate(date, format)
> - parseDate(dateString)
> - isDateInRange(date, start, end)
```

### Modifying Existing Code

```
> Add error handling to the fetchData function in src/api/client.js
> Make the User class immutable by adding proper getters
> Refactor the database connection to use connection pooling
```

## Code Writing Patterns

### Pattern 1: Feature Implementation

```
> Implement a user registration feature with:
> 1. Email validation
> 2. Password hashing
> 3. Database storage
> 4. Welcome email
```

### Pattern 2: Bug Fix

```
> Fix the login bug where users with special characters in their password can't log in. The issue is in the password validation logic.
```

### Pattern 3: Refactoring

```
> Refactor the payment processing code to:
> 1. Extract the validation logic into a separate module
> 2. Add proper error handling
> 3. Improve test coverage
```

### Pattern 4: Test Writing

```
> Write unit tests for the UserService class covering:
> - User creation
> - User authentication
> - Password reset
> - Role-based access control
```

## Best Practices for Requests

### Be Specific About Location

**Good:**
```
> In src/components/UserProfile.jsx, add a delete button that calls the deleteUser function
```

**Bad:**
```
> Add a delete button
```

### Specify the Approach

**Good:**
```
> Refactor this to use async/await instead of callbacks
> Use the Repository pattern for database access
> Implement using the Strategy pattern
```

**Bad:**
```
> Make it better
```

### Include Edge Cases

**Good:**
```
> Create a function that divides two numbers, handling:
> - Division by zero
> - Non-numeric inputs
> - Very large numbers
```

**Bad:**
```
> Create a divide function
```

### Request Tests

```
> Create a function that validates email addresses. Also write unit tests for it.
```

## Code Writing Examples

### Example 1: API Endpoint

```
> Create a REST API endpoint for user registration:
> - POST /api/users/register
> - Validates email format and password strength
> - Hashes password with bcrypt
> - Stores user in database
> - Returns 201 with user data (no password)
> - Returns 400 with validation errors
```

### Example 2: React Component

```
> Create a React component called UserCard that:
> - Displays user avatar, name, and email
> - Has a delete button
> - Shows a confirmation dialog before deletion
> - Uses TypeScript for props
> - Includes proper error handling
```

### Example 3: Database Migration

```
> Create a database migration to add a posts table with:
> - id (primary key)
> - title (string, required)
> - content (text, required)
> - author_id (foreign key to users)
> - created_at, updated_at (timestamps)
```

## Handling Complexity

### Large Features

Break into steps:

```
> Let's implement user authentication step by step:
> 
> Step 1: Create the User model with validation
> Step 2: Add password hashing utilities
> Step 3: Create registration endpoint
> Step 4: Create login endpoint with JWT
> Step 5: Add middleware for protected routes
> 
> Start with Step 1
```

### Multiple Files

Be explicit:

```
> Create a new module for payment processing:
> 1. src/payments/types.ts - TypeScript interfaces
> 2. src/payments/validator.ts - Input validation
> 3. src/payments/processor.ts - Main processing logic
> 4. src/payments/errors.ts - Custom error classes
```

## Reviewing Code Changes

After Mimo Code writes code, always review:

### Ask for Explanation

```
> Can you explain what you just implemented?
```

### Ask About Decisions

```
> Why did you choose to use a class instead of a function?
```

### Ask About Alternatives

```
> Were there other approaches you considered?
```

### Verify It Works

```
> Run the tests to make sure this works
```

## Common Code Writing Tasks

| Task | Prompt Example |
|------|----------------|
| **New function** | Create a function that... |
| **New file** | Create a new file with... |
| **Modify code** | Add/change/remove... in... |
| **Refactor** | Refactor this to use... |
| **Add tests** | Write tests for... |
| **Fix bug** | Fix the bug where... |
| **Add feature** | Implement a feature that... |
| **Documentation** | Add documentation for... |

## Tips for Better Code

### Specify Code Style

```
> Write this function using:
> - ESLint airbnb style
> - 2-space indentation
> - Single quotes
> - Semicolons
```

### Request Documentation

```
> Add JSDoc comments to explain each function
> Include usage examples in the documentation
```

### Ask for Error Handling

```
> Make sure to handle all error cases:
> - Network errors
> - Invalid input
> - Missing required fields
```

### Request Type Safety

```
> Use TypeScript with strict mode
> Define interfaces for all data structures
```

## Practice Exercises

### Exercise 1: Simple Function

Ask Mimo Code to create a function that validates email addresses.

### Exercise 2: Complete Feature

Implement a simple todo list feature with create, read, update, and delete operations.

### Exercise 3: Test Suite

Write comprehensive tests for an existing function in your project.

## Next Steps

Now that you can write code, let's learn how to debug with Mimo Code:

→ [Fixing Bugs](./08-fixing-bugs.md)

---

*Key Takeaway: Be specific about what you want, where it should go, and how it should work. Always review the changes and verify they work.*
