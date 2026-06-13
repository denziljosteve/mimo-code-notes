# Glossary

## A

### Agent
An AI entity that can perform tasks, use tools, and make decisions. Mimo Code uses multiple agent types for different purposes.

### Anti-Rationalization
Design patterns that prevent AI from taking shortcuts or making excuses for incomplete work.

### API (Application Programming Interface)
A set of rules that allows different software applications to communicate with each other.

## B

### BM25
Best Matching 25 - a ranking function used for search relevance. Mimo Code uses it for memory search.

### Branch
A parallel version of a repository. Used for developing features without affecting the main codebase.

## C

### Checkpoint
A structured state file that captures session progress. Contains 11 sections covering all aspects of current work.

### Compose Skills
Structured process documents that govern how Mimo Code approaches different coding tasks.

### Context
The information available to an AI agent at any given time. Can be fresh, inherited, or state-based.

### Context Isolation
The practice of giving sub-agents only the information they need, preventing context pollution.

## D

### Debug
The process of finding and fixing errors in code. Mimo Code uses a systematic 4-phase debugging process.

### Dependency
A software package that a project relies on. Managed via package managers like npm, yarn, or pnpm.

## E

### Evidence-Based Verification
The practice of proving claims with actual evidence (test results, command output) rather than assumptions.

### Explore Agent
A specialized sub-agent for read-only code discovery and analysis.

## F

### Fallback
A backup option used when the primary option fails. Mimo Code can fall back to alternative models.

### Feature Branch
A branch created to develop a specific feature. Merged into main after completion.

## G

### Git
A distributed version control system for tracking changes in code.

### Git Worktree
A feature that allows multiple working trees from a single repository. Used for isolated development.

### Global Memory
User-level preferences that persist across all projects.

## H

### Hook
A script that runs automatically at specific points in a workflow (e.g., pre-commit, post-merge).

## I

### Implementer Agent
A specialized sub-agent for writing code for specific tasks.

### Inline Execution
Executing tasks directly in the current session, without spawning sub-agents.

## J

### JSDoc
A documentation syntax for JavaScript/TypeScript that generates API documentation from code comments.

## L

### LSP (Language Server Protocol)
A protocol that provides language intelligence features like autocompletion and error checking.

## M

### MCP (Model Context Protocol)
A protocol that allows Mimo Code to connect to external tool servers.

### Memory
Persistent storage for project context, decisions, and preferences across sessions.

### Merge
Combining changes from one branch into another. Part of the git workflow.

### Model
The AI language model used by Mimo Code (e.g., Gemini, GPT-4o, Grok).

## N

### Natural Language
Human-readable text used to communicate with Mimo Code, as opposed to commands.

## P

### Parallel Execution
Running multiple tasks simultaneously using sub-agents.

### Plan
A detailed breakdown of tasks needed to implement a feature or fix.

### Project Memory
Persistent knowledge about a specific project that survives across sessions.

### Pull Request (PR)
A request to merge changes from one branch into another. Includes code review.

## R

### RED-GREEN-REFACTOR
The TDD cycle: Write failing test (RED), write minimal code (GREEN), improve code (REFACTOR).

### Repository
A storage location for software packages, typically managed with git.

### Reviewer Agent
A specialized sub-agent for code review and quality checks.

## S

### Session
A single interaction with Mimo Code, from start to finish.

### Session Memory
Memory specific to a single session, including checkpoint and notes.

### Skill
A structured process document that guides Mimo Code through specific tasks.

### Sub-agent
A specialized AI agent spawned by the main agent to handle specific tasks.

## T

### Task
A unit of work tracked by Mimo Code. Can have parent-child relationships.

### TDD (Test-Driven Development)
A development approach where tests are written before implementation code.

### Token
A unit of text processed by AI models. Used for cost calculation.

## U

### User Input
Text or commands provided by the user to Mimo Code.

## V

### Verification
The process of confirming that changes work correctly, typically through tests.

## W

### Worktree
An isolated workspace created for development. Prevents conflicts with main branch.

### Workflow
A sequence of steps followed to complete a common task.

## Numbers

### 11-Section Checkpoint
The structured state file containing: active intent, next action, directives, task tree, current work, files, learnings, errors, live resources, design decisions, and open notes.

## Acronyms

| Acronym | Full Form |
|---------|-----------|
| **AI** | Artificial Intelligence |
| **API** | Application Programming Interface |
| **CLI** | Command Line Interface |
| **CI/CD** | Continuous Integration/Continuous Deployment |
| **DB** | Database |
| **E2E** | End-to-End |
| **IDE** | Integrated Development Environment |
| **JSON** | JavaScript Object Notation |
| **JS** | JavaScript |
| **LSP** | Language Server Protocol |
| **MCP** | Model Context Protocol |
| **ORM** | Object-Relational Mapping |
| **PR** | Pull Request |
| **REST** | Representational State Transfer |
| **SQL** | Structured Query Language |
| **TS** | TypeScript |
| **TDD** | Test-Driven Development |
| **UI** | User Interface |

## Next Steps

For frequently asked questions:

→ [FAQ](./10-faq.md)

---

*Key Takeaway: This glossary defines key terms used throughout Mimo Code documentation. Refer back to this section when you encounter unfamiliar terms.*
