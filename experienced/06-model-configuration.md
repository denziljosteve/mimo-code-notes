# Model Configuration

## Multi-Model Support

Mimo Code supports multiple AI models from different providers, with cost-aware routing to optimize performance and expenses.

## Model Catalog

**Location:** `~/.cache/mimocode/models.json`

### Available Providers

| Provider | Models | Strengths |
|----------|--------|-----------|
| **Requesty** | Router to multiple providers | Cost optimization, fallback |
| **xAI** | Grok 4, Grok 4 Fast | Reasoning, speed |
| **Google** | Gemini 2.5 Pro/Flash | Long context, multimodal |
| **OpenAI** | GPT-4o, GPT-4o Mini | General purpose |
| **Anthropic** | Claude 3.5 Sonnet | Code generation |

### Model Tiers

| Tier | Models | Use Cases | Cost |
|------|--------|-----------|------|
| **Cheap** | Gemini Flash, GPT-4o Mini | Mechanical tasks | $ |
| **Standard** | Gemini Pro, GPT-4o | Implementation | $$ |
| **Capable** | Grok 4, Claude 3.5 | Architecture, review | $$$ |

## Model Selection

### Automatic Selection

Mimo Code automatically selects models based on:
- Task complexity
- Required capabilities
- Cost constraints
- Context size needs

### Manual Selection

**View available models:**
```
> Show available models
```

**Select a model:**
```
> Use Gemini Pro for this task
```

**Set default:**
```
> Set default model to GPT-4o
```

## Model Configuration

### Configuration File

**Location:** `~/.local/state/mimocode/model.json`

```json
{
  "recent": ["google/gemini-2.5-pro", "xai/grok-4"],
  "favorite": ["google/gemini-2.5-pro", "xai/grok-4"],
  "variant": {
    "mimo/mimo-auto": "default"
  }
}
```

### Configuration Options

| Option | Description |
|--------|-------------|
| `recent` | Recently used models |
| `favorite` | Favorited models for quick access |
| `variant` | Model variant modes |

## Cost Management

### Cost Tiers

Each model has cost metadata:

```json
{
  "cost": {
    "input": 0.000003,
    "output": 0.000015,
    "cache_read": 0.0000003,
    "cache_write": 0.000003
  }
}
```

### Cost Optimization Strategies

**1. Use Cheap Models for Mechanical Tasks**
```
> Use Gemini Flash for formatting this code
```

**2. Use Standard Models for Implementation**
```
> Use GPT-4o for implementing this feature
```

**3. Use Capable Models for Architecture**
```
> Use Grok 4 for reviewing this architecture
```

### Cost Tracking

**View session costs:**
```
> Show token usage for this session
```

**Set cost limits:**
```
> Set maximum cost per session to $5
```

## Model Capabilities

### Capability Matrix

| Model | Text | Code | Reasoning | Image | Audio | Video | PDF |
|-------|------|------|-----------|-------|-------|-------|-----|
| Grok 4 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Gemini Pro | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Gemini Flash | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ |
| GPT-4o | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| Claude 3.5 | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |

### Context Limits

| Model | Standard Context | Extended Context |
|-------|------------------|------------------|
| Grok 4 | 128K tokens | 128K tokens |
| Gemini Pro | 1M tokens | 2M tokens |
| Gemini Flash | 1M tokens | 1M tokens |
| GPT-4o | 128K tokens | 128K tokens |
| Claude 3.5 | 200K tokens | 200K tokens |

### Cost-Dependent Pricing

Some models have different pricing based on context size:

```json
{
  "google/gemini-2.5-pro": {
    "cost": {
      "input": 0.00000125,
      "input_above_200k": 0.0000025
    }
  }
}
```

## Task-Based Model Selection

### When to Use Each Tier

**Cheap Models ($):**
- Code formatting
- Simple file edits
- Basic refactoring
- Documentation updates
- Simple test fixes

**Standard Models ($$):**
- Feature implementation
- Bug fixing
- Test writing
- Code review
- Refactoring

**Capable Models ($$$):**
- Architecture decisions
- Complex debugging
- Security review
- Performance optimization
- System design

### Example: Model Selection

```
User: Implement user authentication

Mimo: 
For this task, I recommend:
1. Plan: Use Gemini Pro (architecture thinking)
2. Implement: Use GPT-4o (balanced cost/quality)
3. Review: Use Grok 4 (deep analysis)
4. Tests: Use Gemini Flash (mechanical)

Total estimated cost: ~$0.50
```

## Advanced Configuration

### Custom Model Endpoints

```json
{
  "custom_models": {
    "my-local-model": {
      "endpoint": "http://localhost:8080/v1",
      "cost": { "input": 0, "output": 0 },
      "context": 4096
    }
  }
}
```

### Model Fallback

Configure automatic fallback:

```json
{
  "fallback": {
    "primary": "google/gemini-2.5-pro",
    "fallback": "xai/grok-4",
    "trigger": "rate_limit"
  }
}
```

### Rate Limiting

```json
{
  "rate_limits": {
    "requests_per_minute": 60,
    "tokens_per_minute": 1000000
  }
}
```

## Performance Tuning

### Temperature Settings

Higher temperature = more creative
Lower temperature = more precise

```json
{
  "temperature": {
    "code_generation": 0.3,
    "brainstorming": 0.7,
    "review": 0.2
  }
}
```

### Max Tokens

Control response length:

```json
{
  "max_tokens": {
    "short_response": 1024,
    "code_generation": 4096,
    "detailed_analysis": 8192
  }
}
```

## Monitoring and Debugging

### View Model Usage

```
> Show model usage breakdown for this session
```

### Debug Model Selection

```
> Why did you choose this model for this task?
```

### Check Model Health

```
> Check if all models are available
```

## Best Practices

### DO's ✅

- Use appropriate model tier for each task
- Monitor costs regularly
- Set up fallbacks for critical tasks
- Review model selection after tasks

### DON'Ts ❌

- Don't use capable models for simple tasks
- Don't ignore cost limits
- Don't skip model verification
- Don't use deprecated models

## Example: Cost-Optimized Workflow

```
User: Add user registration with tests

Mimo: 
I'll use a cost-optimized approach:
1. Plan: Gemini Pro ($0.10)
2. Implement: GPT-4o ($0.20)
3. Tests: Gemini Flash ($0.05)
4. Review: Grok 4 ($0.15)
5. Final verification: Gemini Flash ($0.05)

Total: ~$0.55
```

## Next Steps

Now that you understand model configuration, let's explore advanced workflows:

→ [Advanced Workflows](./07-advanced-workflows.md)

---

*Key Takeaway: Mimo Code supports multiple models with cost-aware routing. Use cheap models for mechanical tasks, standard models for implementation, and capable models for architecture and review.*
