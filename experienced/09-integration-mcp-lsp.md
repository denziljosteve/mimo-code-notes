# Integration (MCP/LSP)

## External Tool Integration

Mimo Code can integrate with external tools through MCP (Model Context Protocol) and LSP (Language Server Protocol).

## MCP (Model Context Protocol)

### What is MCP?

MCP is a protocol that allows Mimo Code to connect to external tool servers, extending its capabilities beyond built-in tools.

### Available MCP Integrations

| Server | Purpose | Capabilities |
|--------|---------|--------------|
| **GitHub** | Repository management | PRs, issues, actions |
| **Slack** | Team communication | Messages, channels |
| **Database** | Data operations | Queries, migrations |
| **Cloud** | Cloud services | AWS, GCP, Azure |
| **Monitoring** | Observability | Logs, metrics, traces |

### Configuring MCP Servers

**Add a server:**
```
> Add MCP server: GitHub
> Configuration: [token, repo settings]
```

**List servers:**
```
> Show configured MCP servers
```

**Test connection:**
```
> Test MCP server connection: GitHub
```

### Using MCP Tools

Once configured, MCP tools appear alongside built-in tools:

```
> Create a pull request for these changes
> (Uses GitHub MCP server)
```

```
> Send a message to the team channel
> (Uses Slack MCP server)
```

```
> Run this query on the production database
> (Uses Database MCP server)
```

### MCP Server Configuration

**Configuration file:** `~/.config/mimocode/mcp.json`

```json
{
  "servers": {
    "github": {
      "command": "mcp-server-github",
      "args": ["--token", "ghp_xxxxx"],
      "env": {
        "GITHUB_TOKEN": "ghp_xxxxx"
      }
    },
    "slack": {
      "command": "mcp-server-slack",
      "args": ["--token", "xoxb-xxxxx"],
      "env": {
        "SLACK_TOKEN": "xoxb-xxxxx"
      }
    }
  }
}
```

## LSP (Language Server Protocol)

### What is LSP?

LSP provides language intelligence features like autocompletion, error checking, and code navigation.

### Available LSP Integrations

| Server | Language | Features |
|--------|----------|----------|
| **TypeScript** | TypeScript/JavaScript | Type checking, autocompletion |
| **Python** | Python | Linting, type checking |
| **Rust** | Rust | Cargo integration, borrow checker |
| **Go** | Go | Go modules, formatting |
| **Java** | Java | Maven/Gradle, debugging |

### Configuring LSP Servers

**Automatic detection:**
```
> Detect available LSP servers
```

**Manual configuration:**
```
> Add LSP server: TypeScript
> Command: typescript-language-server
> Arguments: --stdio
```

### Using LSP Features

Once configured, LSP features enhance code operations:

**Type checking:**
```
> Check types in src/index.ts
> (Uses TypeScript LSP)
```

**Autocompletion:**
```
> What are the available methods on this object?
> (Uses LSP autocompletion data)
```

**Error detection:**
```
> Find all type errors in the project
> (Uses LSP diagnostics)
```

### LSP Configuration

**Configuration file:** `~/.config/mimocode/lsp.json`

```json
{
  "servers": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "filetypes": ["typescript", "typescriptreact"],
      "rootPatterns": ["tsconfig.json", "package.json"]
    },
    "python": {
      "command": "pylsp",
      "args": [],
      "filetypes": ["python"],
      "rootPatterns": ["setup.py", "pyproject.toml"]
    }
  }
}
```

## Integration Examples

### Example 1: GitHub Integration

```
> Create a pull request for the feature/user-auth branch

Mimo: [Uses GitHub MCP server]
1. Creates PR with title and description
2. Adds reviewers
3. Links to related issues
4. Returns PR URL
```

### Example 2: Database Integration

``>
> Run a migration to add the users table

Mimo: [Uses Database MCP server]
1. Connects to database
2. Runs migration
3. Verifies success
4. Reports results
```

### Example 3: TypeScript Integration

``>
> Find all type errors in the project

Mimo: [Uses TypeScript LSP]
1. Scans all TypeScript files
2. Collects diagnostics
3. Reports errors with file locations
4. Suggests fixes
```

## Custom Integrations

### Creating Custom MCP Servers

**Server structure:**
```
my-mcp-server/
├── index.js
├── package.json
└── README.md
```

**Server implementation:**
```javascript
const { McpServer } = require('@modelcontextprotocol/sdk');

const server = new McpServer({
  name: 'my-server',
  version: '1.0.0'
});

server.tool('my-tool', async (params) => {
  // Tool implementation
  return { result: 'success' };
});

server.start();
```

### Registering Custom Servers

```
> Add custom MCP server: my-server
> Command: node /path/to/my-mcp-server/index.js
```

## Security Considerations

### Token Management

- Store tokens in environment variables
- Never hardcode tokens in configuration
- Use token rotation for sensitive operations
- Limit token scopes to minimum required

### Access Control

- Use read-only tokens when possible
- Restrict access to specific repositories
- Implement rate limiting
- Log all external operations

### Data Privacy

- Be careful with sensitive data
- Use encrypted connections
- Audit external tool usage
- Comply with data regulations

## Performance Optimization

### Connection Pooling

Configure connection pooling for database servers:

```json
{
  "servers": {
    "database": {
      "command": "mcp-server-database",
      "args": ["--pool-size", "10"],
      "env": {
        "DB_CONNECTION_STRING": "postgresql://..."
      }
    }
  }
}
```

### Caching

Enable caching for frequently used data:

```json
{
  "servers": {
    "github": {
      "command": "mcp-server-github",
      "args": ["--cache-ttl", "300"]
    }
  }
}
```

### Rate Limiting

Configure rate limiting to avoid API limits:

```json
{
  "servers": {
    "github": {
      "command": "mcp-server-github",
      "args": ["--rate-limit", "1000/hour"]
    }
  }
}
```

## Debugging Integrations

### Test Connections

```
> Test all MCP server connections
```

### View Logs

```
> Show MCP server logs
```

### Debug Issues

```
> Debug MCP server connection issue
```

### Reset Connections

```
> Reset all MCP server connections
```

## Best Practices

### DO's ✅

- Use environment variables for tokens
- Test integrations before relying on them
- Monitor external tool usage
- Keep configurations updated

### DON'Ts ❌

- Don't hardcode sensitive credentials
- Don't ignore rate limits
- Don't skip security audits
- Don't over-rely on external tools

## Integration Reference

| Integration | Protocol | Configuration | Use Case |
|-------------|----------|---------------|----------|
| GitHub | MCP | Token, repo | PRs, issues |
| Slack | MCP | Token, channel | Communication |
| Database | MCP | Connection string | Data operations |
| TypeScript | LSP | Command, args | Type checking |
| Python | LSP | Command, args | Linting |

## Next Steps

Now that you understand integration options, let's explore performance optimization:

→ [Performance Optimization](./10-performance-optimization.md)

---

*Key Takeaway: MCP and LSP integrations extend Mimo Code's capabilities. Configure servers for your tools, manage security carefully, and monitor performance.*
