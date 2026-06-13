# First Steps

## Your First Session

Let's walk through your first experience with Mimo Code step by step.

### Step 1: Choose a Project

Start with a small, familiar project. If you don't have one, create a simple test project:

```bash
# Create a test project
mkdir my-first-mimo-project
cd my-first-mimo-project

# Initialize a simple project
npm init -y

# Create a basic file
echo 'function greet(name) { return `Hello, ${name}!`; }' > index.js
```

### Step 2: Launch Mimo Code

```bash
mimocode
```

### Step 3: Understand the Interface

You'll see a terminal interface with:

```
┌─────────────────────────────────────────────────────┐
│ Mimo Code                                            │
├─────────────────────────────────────────────────────┤
│ 📁 my-first-mimo-project                            │
│ 📄 index.js                                         │
├─────────────────────────────────────────────────────┤
│ > _                                                  │
│ (Type your message here)                             │
└─────────────────────────────────────────────────────┘
```

**Key areas:**
- **Header**: Shows Mimo Code version and status
- **Sidebar**: Shows current context (files, tasks, memory)
- **Input area**: Where you type your messages
- **Output area**: Where responses appear

### Step 4: Say Hello

Type your first message:

```
> Hello! What can you help me with?
```

Mimo Code will respond with a friendly greeting and explanation of its capabilities.

### Step 5: Explore Your Project

Try asking about your project:

```
> What files are in this project?
```

Mimo Code will read the directory and list all files.

### Step 6: Ask About Code

Ask it to explain your code:

```
> Explain what the greet function does in index.js
```

Mimo Code will read the file and explain the function.

### Step 7: Make a Simple Change

Ask for a small modification:

```
> Add a function that adds two numbers
```

Mimo Code will:
1. Understand what you want
2. Write the function
3. Add it to your file
4. Show you the changes

### Step 8: Review the Changes

Ask to see what changed:

```
> What did you change?
```

Mimo Code will show you a diff of the modifications.

## Basic Navigation

### Moving Around

| Action | How |
|--------|-----|
| **Start new line** | Shift+Enter |
| **Send message** | Enter |
| **Clear screen** | Ctrl+L |
| **Exit session** | Ctrl+C or type `exit` |

### Quick Commands

| Command | Description |
|---------|-------------|
| `/help` | Show available commands |
| `/clear` | Clear conversation history |
| `/exit` | Exit Mimo Code |
| `/status` | Show current status |

## Your First Real Task

Let's do something practical. Assume you have a Node.js project with Express:

### Task: Add a Health Check Endpoint

1. **Describe what you want:**
```
> Add a health check endpoint to my Express app that returns { status: 'ok' }
```

2. **Mimo Code will:**
- Read your existing Express app
- Understand the structure
- Add the endpoint
- Show you the changes

3. **Verify the change:**
```
> Show me the health check endpoint
```

4. **Test it (if you have the server running):**
```
> Run curl http://localhost:3000/health
```

## Tips for Your First Session

### Do's ✅

- **Be specific**: "Add a function that calculates factorial" (not "make it better")
- **Provide context**: "In the auth.js file, fix the login validation"
- **Ask questions**: "What does this code do?"
- **Review changes**: Always check what Mimo Code modified

### Don'ts ❌

- **Don't rush**: Take time to understand each change
- **Don't skip reviews**: Always verify modifications
- **Don't give up**: If something doesn't work, explain the error

## Common First-Time Experiences

### "It's slower than I expected"

AI inference takes time. Mimo Code is thinking through your request, reading your code, and planning the best approach. This is normal!

### "It misunderstood my request"

Try being more specific or providing examples. Instead of:
```
> Make the code better
```

Try:
```
> Add error handling to the readFile function
```

### "It changed too much"

You can always ask to revert:
```
> Undo that change
```

Or be more specific about what you want changed.

## What's Next?

You've completed your first steps! Now let's learn about the basic commands you'll use daily:

→ [Basic Commands](./04-basic-commands.md)

---

*Key Takeaway: Start small, be specific in your requests, always review changes, and don't hesitate to ask questions. Mimo Code is here to help, not to replace your judgment.*
