# Complete Feature List

## Mimo Code Features

### Core Features

| Feature | Description | Category |
|---------|-------------|----------|
| **Code Reading** | Read and understand entire codebases | Core |
| **Code Writing** | Create new code files and functions | Core |
| **Code Editing** | Modify existing code with precision | Core |
| **Code Review** | Automated code review with sub-agents | Core |
| **Debugging** | Systematic 4-phase debugging process | Core |
| **Testing** | Test-driven development enforcement | Core |
| **Documentation** | Generate and maintain documentation | Core |

### Memory System

| Feature | Description | Category |
|---------|-------------|----------|
| **Project Memory** | Persistent project context across sessions | Memory |
| **Session Memory** | Current session state and progress | Memory |
| **Global Memory** | User preferences across projects | Memory |
| **Memory Search** | BM25 search over memory contents | Memory |
| **Checkpoint System** | 11-section structured session state | Memory |

### Sub-Agent System

| Feature | Description | Category |
|---------|-------------|----------|
| **Explore Agent** | Read-only code discovery | Sub-Agent |
| **General Agent** | Multi-step task execution | Sub-Agent |
| **Implementer Agent** | Code writing for specific tasks | Sub-Agent |
| **Spec Reviewer** | Specification compliance verification | Sub-Agent |
| **Code Quality Reviewer** | Standard code review | Sub-Agent |
| **Parallel Execution** | Multiple agents working simultaneously | Sub-Agent |

### Compose Skills

| Skill | Description | Category |
|-------|-------------|----------|
| **compose:brainstorm** | Design exploration before coding | Workflow |
| **compose:plan** | Detailed implementation planning | Workflow |
| **compose:execute** | Plan execution in current session | Workflow |
| **compose:subagent** | Sub-agent driven development | Workflow |
| **compose:parallel** | Parallel task execution | Workflow |
| **compose:worktree** | Git worktree isolation | Workflow |
| **compose:tdd** | Test-driven development enforcement | Quality |
| **compose:debug** | Systematic debugging process | Quality |
| **compose:verify** | Evidence-based verification | Quality |
| **compose:review** | Code review automation | Quality |
| **compose:feedback** | Handling review feedback | Quality |
| **compose:ask** | Structured user decisions | Process |
| **compose:report** | Final state documentation | Process |
| **compose:merge** | Branch completion guidance | Process |
| **compose:new-skill** | Creating new skills | Meta |

### Tools

| Tool | Description | Category |
|------|-------------|----------|
| **read** | Read file contents | File |
| **write** | Write file contents | File |
| **edit** | Edit file contents | File |
| **bash** | Execute shell commands | System |
| **glob** | Find files by pattern | Search |
| **grep** | Search file contents | Search |
| **webfetch** | Fetch web content | Web |
| **memory** | Search memory system | Memory |
| **task** | Task management | Process |
| **actor** | Sub-agent management | Process |
| **question** | User interaction | Process |

### Model Support

| Feature | Description | Category |
|---------|-------------|----------|
| **Multi-Model** | Support for multiple AI models | Model |
| **Cost-Aware Routing** | Automatic model selection based on cost | Model |
| **Model Tiers** | Cheap, standard, and capable models | Model |
| **Fallback** | Automatic model fallback on failure | Model |
| **Custom Models** | Support for custom model endpoints | Model |

### Configuration

| Feature | Description | Category |
|---------|-------------|----------|
| **Project Rules** | Project-specific conventions | Config |
| **Architecture Decisions** | Documented design choices | Config |
| **Workflow Preferences** | Custom workflow patterns | Config |
| **UI Customization** | Sidebar and display options | Config |
| **Integration Config** | MCP/LSP server configuration | Config |

### Integration

| Feature | Description | Category |
|---------|-------------|----------|
| **MCP Servers** | Model Context Protocol integration | Integration |
| **LSP Servers** | Language Server Protocol integration | Integration |
| **GitHub** | Repository management | Integration |
| **Database** | Database operations | Integration |
| **Cloud Services** | AWS, GCP, Azure integration | Integration |

### Git Integration

| Feature | Description | Category |
|---------|-------------|----------|
| **Branch Management** | Create and switch branches | Git |
| **Commit** | Create commits with messages | Git |
| **Pull Requests** | Create and manage PRs | Git |
| **Code Review** | Review changes in PRs | Git |
| **Merge** | Merge branches | Git |
| **Worktree** | Git worktree isolation | Git |

### Quality Assurance

| Feature | Description | Category |
|---------|-------------|----------|
| **TDD Enforcement** | Red-Green-Refactor cycle | Quality |
| **Test Coverage** | Track test coverage | Quality |
| **Code Review** | Two-stage review process | Quality |
| **Verification** | Evidence-based completion claims | Quality |
| **Anti-Rationalization** | Prevent AI shortcuts | Quality |

### Task Management

| Feature | Description | Category |
|---------|-------------|----------|
| **Task Creation** | Create and track tasks | Task |
| **Task Hierarchy** | Parent-child task relationships | Task |
| **Task Status** | Track task progress | Task |
| **Task Binding** | Bind sub-agents to tasks | Task |
| **Task Archive** | Automatic task archival | Task |

### Documentation

| Feature | Description | Category |
|---------|-------------|----------|
| **Report Generation** | Final state documentation | Doc |
| **API Documentation** | Generate API docs | Doc |
| **README Generation** | Create project READMEs | Doc |
| **Changelog** | Generate changelogs | Doc |
| **Architecture Docs** | Document architecture decisions | Doc |

### Performance

| Feature | Description | Category |
|---------|-------------|----------|
| **Parallel Execution** | Multiple agents working simultaneously | Performance |
| **Caching** | Cache frequent operations | Performance |
| **Token Optimization** | Minimize token usage | Performance |
| **Cost Tracking** | Track and limit costs | Performance |
| **Session Metrics** | Monitor session performance | Performance |

### Security

| Feature | Description | Category |
|---------|-------------|----------|
| **Token Management** | Secure token storage | Security |
| **Access Control** | Limit tool access | Security |
| **Data Privacy** | Protect sensitive data | Security |
| **Audit Logging** | Log all operations | Security |
| **Rate Limiting** | Prevent API abuse | Security |

## Feature Count

| Category | Count |
|----------|-------|
| Core Features | 7 |
| Memory System | 5 |
| Sub-Agent System | 6 |
| Compose Skills | 15 |
| Tools | 11 |
| Model Support | 5 |
| Configuration | 5 |
| Integration | 5 |
| Git Integration | 6 |
| Quality Assurance | 5 |
| Task Management | 5 |
| Documentation | 5 |
| Performance | 5 |
| Security | 5 |
| **Total** | **95** |

## Feature Comparison

### vs GitHub Copilot

| Feature | Mimo Code | Copilot |
|---------|-----------|---------|
| Code completion | ✅ | ✅ |
| Code explanation | ✅ | ❌ |
| Multi-file editing | ✅ | ❌ |
| Testing | ✅ | ❌ |
| Debugging | ✅ | ❌ |
| Memory | ✅ | ❌ |
| Sub-agents | ✅ | ❌ |
| Workflows | ✅ | ❌ |

### vs Cursor

| Feature | Mimo Code | Cursor |
|---------|-----------|--------|
| IDE integration | ❌ | ✅ |
| Terminal-based | ✅ | ❌ |
| Persistent memory | ✅ | Limited |
| Sub-agents | ✅ | ❌ |
| Cost control | ✅ | Subscription |
| Custom skills | ✅ | ❌ |

### vs Aider

| Feature | Mimo Code | Aider |
|---------|-----------|-------|
| Agent architecture | ✅ | ✅ |
| Memory | ✅ | Session only |
| Workflows | ✅ | Basic |
| Sub-agents | ✅ | ❌ |
| TDD enforcement | ✅ | ❌ |
| Code review | ✅ | ❌ |

## Next Steps

For detailed documentation of each feature:

→ [All Skills Reference](./02-all-skills-reference.md)

---

*Key Takeaway: Mimo Code has 95 features across 14 categories, covering the complete software development lifecycle from planning to deployment.*
