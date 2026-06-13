# Performance Optimization

## Optimizing Mimo Code

Performance optimization focuses on speed, cost, and resource usage.

## Speed Optimization

### 1. Model Selection

**Use appropriate models for each task:**

| Task Type | Recommended Model | Why |
|-----------|-------------------|-----|
| Simple edits | Gemini Flash | Fast, cheap |
| Implementation | GPT-4o | Balanced |
| Architecture | Grok 4 | Deep reasoning |
| Review | Claude 3.5 | Thorough analysis |

**Example:**
```
> Format this code
> (Uses Gemini Flash - fast and cheap)

> Review this architecture
> (Uses Grok 4 - thorough analysis)
```

### 2. Parallel Execution

**Use sub-agents for independent tasks:**

```
> Fix these three modules in parallel:
> 1. Auth module
> 2. Payment module
> 3. User module
```

**Benefits:**
- 3x faster for 3 independent tasks
- Isolated failures
- Better resource utilization

### 3. Context Management

**Minimize context size:**

```
> Only read the relevant files, not the entire project
```

**Use focused queries:**
```
> Find error handling in src/auth/ (not entire codebase)
```

### 4. Caching

**Cache frequent operations:**

```
> Cache the project structure for this session
```

**Use memory for repeated patterns:**
```
> Remember: We always use this error handling pattern
```

## Cost Optimization

### 1. Model Cost Tiers

**Use the cheapest model that can handle the task:**

| Task | Cost Tier | Estimated Cost |
|------|-----------|----------------|
| Format code | $ | $0.01 |
| Fix bug | $$ | $0.10 |
| Add feature | $$ | $0.25 |
| Review code | $$$ | $0.50 |
| Architecture | $$$ | $1.00 |

### 2. Token Optimization

**Be specific in prompts:**

**Bad (wastes tokens):**
```
> Can you please help me with this code that's not working properly? I think there might be an issue with the way it handles errors. Could you take a look and see what's wrong?
```

**Good (saves tokens):**
```
> Fix error handling in src/auth.js line 45
```

### 3. Batch Operations

**Group similar tasks:**

```
> Make these three changes:
> 1. Add validation to endpoint A
> 2. Add validation to endpoint B
> 3. Add validation to endpoint C
```

### 4. Session Management

**Avoid unnecessary sessions:**

```
> Continue working in the current session
> (Don't start a new session for small changes)
```

## Resource Optimization

### 1. Memory Usage

**Monitor memory:**
```
> Show memory usage for this session
```

**Clean up when done:**
```
> Clear session memory
```

### 2. Disk Usage

**Manage large files:**
```
> Don't read binary files
> Use targeted searches instead of full scans
```

### 3. Network Usage

**Minimize external calls:**
```
> Cache API responses
> Use local data when possible
```

## Performance Monitoring

### 1. Session Metrics

**View session performance:**
```
> Show session metrics
```

**Output:**
```
Session: ses_abc123
Duration: 45 minutes
Tokens used: 12,500
Cost: $0.85
Tasks completed: 5
Files modified: 8
```

### 2. Task Metrics

**View task performance:**
```
> Show task T1 metrics
```

**Output:**
```
Task: T1 - Implement user auth
Duration: 25 minutes
Tokens used: 4,200
Cost: $0.28
Sub-agents spawned: 2
Tests written: 12
```

### 3. Model Metrics

**View model usage:**
```
> Show model usage breakdown
```

**Output:**
```
Model Usage:
- Gemini Flash: 8,000 tokens ($0.04)
- GPT-4o: 3,500 tokens ($0.25)
- Grok 4: 1,000 tokens ($0.35)
Total: $0.64
```

## Optimization Strategies

### Strategy 1: Right-Size the Model

**Don't use a sledgehammer for a nail:**

```
> Format this code
> (Don't use Grok 4 for formatting - use Gemini Flash)
```

### Strategy 2: Batch Similar Tasks

**Group related work:**

```
> Add validation to all API endpoints:
> - /api/users
> - /api/products
> - /api/orders
```

### Strategy 3: Use Sub-agents for Parallel Work

**Don't wait for sequential completion:**

```
> Fix these three independent bugs in parallel
```

### Strategy 4: Cache Repeated Patterns

**Remember what works:**

```
> Remember: We always use this error handling pattern
```

### Strategy 5: Minimize Context

**Only load what's needed:**

```
> Focus on src/auth/ directory only
```

## Performance Benchmarks

### Typical Performance

| Operation | Time | Tokens | Cost |
|-----------|------|--------|------|
| Simple edit | 5-10s | 500-1,000 | $0.01 |
| Bug fix | 1-2 min | 2,000-4,000 | $0.10 |
| Feature | 5-15 min | 5,000-15,000 | $0.25 |
| Review | 2-5 min | 3,000-8,000 | $0.20 |
| Architecture | 10-30 min | 10,000-30,000 | $0.80 |

### Optimization Impact

| Optimization | Speed Improvement | Cost Savings |
|--------------|-------------------|--------------|
| Model selection | 20-50% | 30-60% |
| Parallel execution | 50-200% | 10-20% |
| Token optimization | 10-30% | 20-40% |
| Caching | 10-20% | 10-20% |

## Best Practices

### DO's ✅

- Use appropriate models for each task
- Batch similar operations
- Use parallel execution for independent tasks
- Monitor costs regularly
- Cache repeated patterns

### DON'Ts ❌

- Don't over-engineer simple tasks
- Don't use expensive models for cheap work
- Don't ignore token usage
- Don't skip performance monitoring

## Optimization Checklist

### Before Starting

- [ ] Choose appropriate model
- [ ] Plan for parallel execution if applicable
- [ ] Minimize context size
- [ ] Set cost limits

### During Execution

- [ ] Monitor token usage
- [ ] Use batch operations
- [ ] Cache frequent patterns
- [ ] Track progress

### After Completion

- [ ] Review cost breakdown
- [ ] Analyze performance metrics
- [ ] Identify optimization opportunities
- [ ] Update memory with learnings

## Example: Optimized Workflow

```
User: Add validation to all API endpoints

Mimo:
1. Planning (Gemini Flash - $0.02)
   - Identify all endpoints
   - Plan validation approach

2. Implementation (GPT-4o - $0.15)
   - Implement validation for all endpoints
   - Use batch operations

3. Testing (Gemini Flash - $0.03)
   - Write tests for all endpoints
   - Run in parallel

4. Review (Claude 3.5 - $0.20)
   - Review all changes
   - Identify improvements

Total: $0.40
Time: 15 minutes
```

## Next Steps

You've completed the experienced developer guide! You now understand:
- What makes Mimo Code different
- Architecture internals
- The Compose Skill System
- Sub-agent architecture
- Memory deep dive
- Model configuration
- Advanced workflows
- Customization options
- Integration capabilities
- Performance optimization

**Ready for the complete reference?** Check out the [Reference](../reference/) section!

---

*Key Takeaway: Optimize performance by using appropriate models, batching operations, parallelizing independent tasks, and monitoring costs. Start with the cheapest model that can handle the task.*
