# Frequently Asked Questions

## General Questions

### What is Mimo Code?

Mimo Code is an AI-powered coding assistant that lives in your terminal. It can read, write, edit, and debug code across your entire project, maintaining memory across sessions.

### How is Mimo Code different from ChatGPT?

Mimo Code is an **agentic** tool that can:
- Access and modify your actual files
- Run commands and tests
- Maintain memory across sessions
- Use structured workflows
- Spawn sub-agents for parallel work

ChatGPT is a chatbot that can only provide text responses.

### Is Mimo Code free?

Mimo Code uses AI models that may have costs. Check your model provider's pricing. Mimo Code itself is open source.

### What programming languages does Mimo Code support?

Mimo Code supports all programming languages. It can read, write, and edit any text-based code file.

## Installation Questions

### What are the system requirements?

- Node.js v18 or higher
- macOS, Linux, or Windows (WSL2)
- 4GB+ RAM
- Internet connection for AI models

### How do I install Mimo Code?

```bash
npm install -g mimocode
```

### How do I verify installation?

```bash
mimocode --version
mimocode --health
```

## Usage Questions

### How do I start using Mimo Code?

```bash
cd /path/to/your/project
mimocode
```

Then just type your request naturally.

### How do I ask questions?

Just type naturally:
```
> What does this code do?
> How does the authentication work?
> What's the best way to handle errors here?
```

### How do I request changes?

Be specific about what you want:
```
> Add error handling to the login function in auth.js
> Fix the TypeError in src/user.js line 45
> Create a new function that calculates tax
```

### How do I run commands?

```
> Run npm test
> Execute the build script
> Start the development server
```

## Memory Questions

### What is memory in Mimo Code?

Memory is Mimo Code's way of remembering things about your project across sessions:
- **Project Memory**: Rules, conventions, architecture decisions
- **Session Memory**: Current session context
- **Global Memory**: Your personal preferences

### How do I set memory?

```
> Remember that this project uses TypeScript
> Save this decision: We use PostgreSQL
> Add to project rules: Always use ESLint
```

### How do I view memory?

```
> What do you remember about this project?
> Show me the project rules
```

## Workflow Questions

### What workflows does Mimo Code support?

- **Feature Development**: Brainstorm → Plan → Execute → Verify → Review → Merge
- **Bug Fixing**: Debug → TDD → Verify → Review
- **Code Refactoring**: Plan → Worktree → Execute → Verify → Review
- **Parallel Development**: Plan → Parallel Execute → Integrate → Verify
- **Test-Driven Development**: RED → GREEN → REFACTOR

### How do I choose a workflow?

Use the workflow that matches your task:
- New feature → Feature Development workflow
- Bug fix → Bug Fix workflow
- Code cleanup → Refactoring workflow
- Multiple tasks → Parallel Development workflow

### How do I use Test-Driven Development?

```
> Write a failing test first
> Now implement the code to make it pass
> Refactor while keeping tests green
```

## Model Questions

### What models does Mimo Code support?

Mimo Code supports multiple models including:
- Google Gemini (Pro, Flash)
- xAI Grok (4, 4 Fast)
- OpenAI GPT-4o
- Anthropic Claude 3.5

### How do I choose a model?

Use appropriate models for each task:
- **Cheap models** (Gemini Flash): Simple edits, formatting
- **Standard models** (GPT-4o): Implementation, bug fixes
- **Capable models** (Grok 4): Architecture, review

### How do I check costs?

```
> Show token usage for this session
> What's the cost breakdown?
```

## Sub-agent Questions

### What are sub-agents?

Sub-agents are specialized AI agents that Mimo Code can spawn to handle specific tasks. They operate with isolated context.

### When should I use sub-agents?

Use sub-agents for:
- Complex multi-step tasks
- Independent parallel work
- Code reviews
- Investigations

### How do I spawn sub-agents?

```
> Spawn an explore agent to find all TODO comments
> Create a subagent to implement the feature
> Have a reviewer check my code
```

## Debugging Questions

### How does Mimo Code debug?

Mimo Code uses a systematic 4-phase process:
1. Root cause investigation
2. Pattern analysis
3. Hypothesis testing
4. Implementation

### How do I report a bug?

Provide:
1. Error message
2. Steps to reproduce
3. Expected behavior
4. Actual behavior

Example:
```
> I'm getting this error when running npm test:
> TypeError: Cannot read property 'id' of undefined
> 
> Steps to reproduce:
> 1. Run npm test
> 2. Tests fail with the error above
> 
> Expected: Tests pass
> Actual: TypeError thrown
```

## Integration Questions

### What integrations does Mimo Code support?

- **MCP Servers**: GitHub, Slack, Database, Cloud services
- **LSP Servers**: TypeScript, Python, Go, Rust, Java
- **Git**: Branch management, commits, pull requests

### How do I configure integrations?

Edit configuration files:
- `~/.config/mimocode/mcp.json` for MCP servers
- `~/.config/mimocode/lsp.json` for LSP servers

## Performance Questions

### How do I optimize performance?

1. Use appropriate models for each task
2. Use parallel execution for independent tasks
3. Minimize context size
4. Cache repeated patterns

### How do I reduce costs?

1. Use cheap models for simple tasks
2. Be specific in prompts (fewer tokens)
3. Batch similar operations
4. Set cost limits

## Troubleshooting Questions

### Mimo Code isn't responding

Try:
1. Check internet connection
2. Restart Mimo Code
3. Try a different model
4. Check model availability

### Memory isn't working

Try:
1. Show current memory: `> What do you remember about this project?`
2. Set memory: `> Remember: [your rules]`
3. Check memory files: `ls ~/.local/share/mimocode/memory/`

### Tests are failing

Try:
1. Run tests: `> Run npm test`
2. Check error messages
3. Debug the issue: `> Why is this test failing?`
4. Fix the issue: `> Fix the failing test`

## Advanced Questions

### How do I create custom skills?

1. Create directory: `~/.local/share/mimocode/compose/0.1.0/skills/my-skill/`
2. Write SKILL.md with YAML frontmatter
3. Add supporting files
4. Test with `compose:new-skill`

### How do I customize workflows?

```
> My workflow for this project:
> 1. Plan (always)
> 2. TDD (for all code)
> 3. Verify (after each task)
> 4. Review (before merge)
```

### How do I configure models?

Edit `~/.local/state/mimocode/model.json`:
```json
{
  "favorite": ["google/gemini-2.5-pro"],
  "variant": {
    "mimo/mimo-auto": "default"
  }
}
```

## Still Have Questions?

- Check the [Troubleshooting](./07-troubleshooting.md) guide
- Review [Best Practices](./08-best-practices.md)
- Consult the [Glossary](./09-glossary.md)

---

*Key Takeaway: This FAQ covers the most common questions about Mimo Code. For more detailed information, refer to the specific sections of the documentation.*
