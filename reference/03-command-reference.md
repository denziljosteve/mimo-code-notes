# Command Reference

## Navigation Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/help` | Show all available commands | `> /help` |
| `/clear` | Clear conversation history | `> /clear` |
| `/exit` | Exit Mimo Code | `> /exit` |
| `/status` | Show current session status | `> /status` |
| `/memory` | Show memory system status | `> /memory` |

## File Operations

| Command | Description | Example |
|---------|-------------|---------|
| `/read` | Read a specific file | `> /read src/index.js` |
| `/edit` | Edit a file | `> /edit src/index.js` |
| `/create` | Create a new file | `> /create src/utils.js` |
| `/ls` | List directory contents | `> /ls src/` |

## Code Operations

| Command | Description | Example |
|---------|-------------|---------|
| `/run` | Run a command | `> /run npm test` |
| `/debug` | Start debugging session | `> /debug` |
| `/test` | Run tests | `> /test` |
| `/lint` | Run linter | `> /lint` |

## Task Management

| Command | Description | Example |
|---------|-------------|---------|
| `/task` | Manage tasks | `> /task create "Add tests"` |
| `/tasks` | List all tasks | `> /tasks` |
| `/task-done` | Mark task complete | `> /task-done T1` |

## Git Operations

| Command | Description | Example |
|---------|-------------|---------|
| `/git` | Git operations | `> /git status` |
| `/branch` | Branch management | `> /branch feature/auth` |
| `/commit` | Create commit | `> /commit "Add auth"` |
| `/pr` | Create pull request | `> /pr` |

## Memory Operations

| Command | Description | Example |
|---------|-------------|---------|
| `/remember` | Set memory | `> /remember "Use TypeScript"` |
| `/recall` | Read memory | `> /recall project` |
| `/forget` | Clear memory | `> /forget session` |

## Model Operations

| Command | Description | Example |
|---------|-------------|---------|
| `/model` | Show/select model | `> /model gemini-pro` |
| `/models` | List available models | `> /models` |
| `/cost` | Show cost breakdown | `> /cost` |

## Natural Language Commands

### Asking Questions

```
> What does this code do?
> How does the authentication work?
> What's the best way to handle errors here?
```

### Requesting Changes

```
> Add error handling to this function
> Refactor this code to be more readable
> Create a new file with the same structure as index.js
```

### Debugging

```
> Why is this test failing?
> The server returns 500, can you help?
> Fix the bug in the login function
```

### Code Review

```
> Review my recent changes
> Is there a better way to write this?
> Check for security issues
```

## Command Shortcuts

| Shortcut | Full Command |
|----------|--------------|
| `?` | `/help` |
| `!!` | `/status` |
| `~` | `/clear` |
| `q` | `/exit` |

## Task Management Commands

### Creating Tasks

```
> Create a task: Add unit tests for user.js
> Task: Refactor the database layer
> TODO: Implement rate limiting
```

### Tracking Progress

```
> Show my tasks
> What am I working on?
> Mark task complete: Add unit tests for user.js
```

### Using the Task System

The task system helps track multi-step work:

```
> I need to:
1. Fix the login bug
2. Add tests for the fix
3. Update the documentation

Can you help with these?
```

## Git Commands

### Basic Git Operations

```
> Show me the git status
> What changed in the last commit?
> Create a new branch called feature/auth
> Commit these changes with message "Add login feature"
```

### Pull Request Operations

```
> Create a pull request for these changes
> Show me the diff for the PR
> Review the pull request
```

## Memory Commands

### Setting Memory

```
> Remember that we use TypeScript in this project
> Save this decision: Use PostgreSQL for the database
> Add to memory: Always use ESLint with airbnb config
```

### Reading Memory

```
> What do you remember about this project?
> What are the project rules?
> Show me the architecture decisions
```

## Advanced Commands

### Parallel Execution

```
> Run these tasks in parallel:
1. Fix the auth tests
2. Fix the payment tests
3. Fix the user tests
```

### Sub-agent Commands

```
> Spawn an explore agent to find all TODO comments
> Create a subagent to implement the feature
> Have a reviewer check my code
```

## Command Tips

### Be Specific with File Paths

**Good:**
```
> /read src/components/UserProfile.jsx
```

**Bad:**
```
> /read that file
```

### Use Natural Language When Possible

**Good:**
```
> Add error handling to the login function in auth.js
```

**Less Good:**
```
> /edit auth.js
> /read auth.js
> (then manually describe changes)
```

### Combine Commands

```
> Fix the bug in auth.js, then run the tests to make sure it works
```

## Quick Reference Card

```
NAVIGATION          FILES               CODE
/help               /read <file>        /run <command>
/clear              /edit <file>        /test
/exit               /create <file>      /lint
/status             /ls <dir>           /debug

GIT                 MEMORY              TASKS
git status          remember...         create task: ...
git diff            what do you...      show tasks
git commit          save decision:      mark complete: ...
```

## Next Steps

For more details on specific commands:

→ [Configuration Reference](./04-configuration-reference.md)

---

*Key Takeaway: Mimo Code supports both slash commands for specific operations and natural language for general tasks. Use natural language for most interactions.*
