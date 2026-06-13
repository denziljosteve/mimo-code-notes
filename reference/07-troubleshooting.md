# Troubleshooting

## Common Issues and Solutions

### Installation Issues

#### Issue: "Command not found"

**Cause:** Mimo Code not in PATH

**Solution:**
```bash
# Find npm global bin location
npm config get prefix

# Add to PATH (add to ~/.bashrc or ~/.zshrc)
export PATH="$(npm config get prefix)/bin:$PATH"

# Reload shell
source ~/.bashrc
```

#### Issue: "Node.js version too old"

**Cause:** Node.js version < 18

**Solution:**
```bash
# Using nvm
nvm install 20
nvm use 20

# Or download from https://nodejs.org
```

#### Issue: "Permission denied"

**Cause:** Global npm permissions

**Solution:**
```bash
# Option A: Use npx (no install needed)
npx mimocode

# Option B: Fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
# Add to PATH: export PATH=~/.npm-global/bin:$PATH
```

### Startup Issues

#### Issue: "Database error"

**Cause:** Corrupted or missing database

**Solution:**
```bash
# Remove and recreate database
rm ~/.local/share/mimocode/mimocode.db*
mimocode --init-db
```

#### Issue: "Memory system error"

**Cause:** Corrupted memory files

**Solution:**
```bash
# Check memory directory
ls -la ~/.local/share/mimocode/memory/

# Remove corrupted files (backup first!)
cp -r ~/.local/share/mimocode/memory/ ~/backups/
rm ~/.local/share/mimocode/memory/projects/global/MEMORY.md
```

#### Issue: "Skills not loading"

**Cause:** Missing or corrupted skill files

**Solution:**
```bash
# Check skills directory
ls -la ~/.local/share/mimocode/compose/0.1.0/skills/

# Reinstall if needed
npm install -g mimocode --force
```

### Runtime Issues

#### Issue: "AI not responding"

**Cause:** Model connection issues

**Solution:**
```
> Check model availability
> Try a different model
> Check internet connection
```

#### Issue: "Slow responses"

**Cause:** Large context or expensive model

**Solution:**
```
> Use a cheaper model for simple tasks
> Reduce context size
> Clear session memory
```

#### Issue: "Memory not working"

**Cause:** Memory not set or corrupted

**Solution:**
```
> Show me what you remember about this project
> Set up project memory: [rules]
```

### File Operation Issues

#### Issue: "Permission denied" (file operations)

**Cause:** File permissions

**Solution:**
```bash
# Check file permissions
ls -la <file>

# Fix permissions
chmod 644 <file>
```

#### Issue: "File not found"

**Cause:** Incorrect file path

**Solution:**
```
> List files in the directory
> Find the correct file path
```

### Git Issues

#### Issue: "Git repository not found"

**Cause:** Not in a git repository

**Solution:**
```bash
# Initialize git repository
git init

# Or navigate to correct directory
cd /path/to/git/repo
```

#### Issue: "Merge conflicts"

**Cause:** Conflicting changes

**Solution:**
```
> Show me the merge conflicts
> Help me resolve them
```

### Model Issues

#### Issue: "Model not available"

**Cause:** Model configuration issue

**Solution:**
```
> Show available models
> Switch to a different model
```

#### Issue: "Cost limit exceeded"

**Cause:** Session cost limit reached

**Solution:**
```
> Show current cost
> Increase cost limit or start new session
```

### Performance Issues

#### Issue: "High memory usage"

**Cause:** Too many sessions or large context

**Solution:**
```
> Clear session memory
> Start a new session
```

#### Issue: "Slow file operations"

**Cause:** Large files or many files

**Solution:**
```
> Use targeted searches instead of full scans
> Focus on specific directories
```

## Debugging Commands

### System Health

```bash
# Check Mimo Code health
mimocode --health

# Check version
mimocode --version

# Check database
sqlite3 ~/.local/share/mimocode/mimocode.db ".tables"
```

### Log Files

```bash
# View recent logs
ls -la ~/.local/share/mimocode/log/

# View specific log
cat ~/.local/share/mimocode/log/<logfile>
```

### Memory Inspection

```bash
# Check memory files
ls -la ~/.local/share/mimocode/memory/

# Check project memory
cat ~/.local/share/mimocode/memory/projects/global/MEMORY.md

# Check global memory
cat ~/.local/share/mimocode/memory/global/MEMORY.md
```

## Recovery Procedures

### Corrupted Database

```bash
# Backup current database
cp ~/.local/share/mimocode/mimocode.db ~/backups/

# Remove corrupted database
rm ~/.local/share/mimocode/mimocode.db*

# Restart Mimo Code (will recreate database)
mimocode
```

### Corrupted Memory

```bash
# Backup memory
cp -r ~/.local/share/mimocode/memory/ ~/backups/

# Remove corrupted memory
rm -rf ~/.local/share/mimocode/memory/

# Restart Mimo Code (will recreate memory)
mimocode
```

### Corrupted Configuration

```bash
# Backup configuration
cp -r ~/.config/mimocode/ ~/backups/

# Remove configuration
rm -rf ~/.config/mimocode/

# Restart Mimo Code (will recreate configuration)
mimocode
```

## Prevention Tips

### DO's ✅

- Backup important files regularly
- Use version control for project memory
- Monitor disk space
- Keep Mimo Code updated

### DON'Ts ❌

- Don't edit system files directly
- Don't ignore error messages
- Don't skip backups
- Don't run multiple sessions simultaneously

## Getting Help

### In-Session Help

```
> /help
> Show me available commands
> What can you do?
```

### Documentation

- Check the [FAQ](./10-faq.md)
- Review [Best Practices](./08-best-practices.md)
- Consult the [Glossary](./09-glossary.md)

### Community

- Check community forums
- Search for similar issues
- Ask for help with specific error messages

## Next Steps

For best practices:

→ [Best Practices](./08-best-practices.md)

---

*Key Takeaway: Most issues can be resolved by checking permissions, verifying configuration, and restarting Mimo Code. Always backup before making changes.*
