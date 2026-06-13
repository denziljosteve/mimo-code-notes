# Installation & Setup

## System Requirements

Before installing Mimo Code, ensure your system meets these requirements:

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **OS** | macOS, Linux, Windows (WSL2) | Latest version |
| **Node.js** | v18+ | v20+ (LTS) |
| **RAM** | 4GB | 8GB+ |
| **Disk Space** | 500MB | 1GB+ |
| **Internet** | Required for AI models | Stable connection |

## Installation

### Option 1: npm (Recommended)

```bash
# Install globally
npm install -g mimocode

# Verify installation
mimocode --version
```

### Option 2: yarn

```bash
# Install globally
yarn global add mimocode

# Verify installation
mimocode --version
```

### Option 3: pnpm

```bash
# Install globally
pnpm add -g mimocode

# Verify installation
mimocode --version
```

## First Launch

### 1. Navigate to Your Project

```bash
cd /path/to/your/project
```

### 2. Start Mimo Code

```bash
mimocode
```

### 3. Initial Setup

On first launch, Mimo Code will:
1. Create necessary directories
2. Initialize the memory system
3. Load available skills
4. Present the terminal interface

You'll see something like:

```
┌─────────────────────────────────────────────────────┐
│ Mimo Code v21                                        │
├─────────────────────────────────────────────────────┤
│ Working Directory: /home/user/my-project             │
│ Model: mimo/mimo-auto                               │
├─────────────────────────────────────────────────────┤
│ Welcome! Type your message or use /help for commands │
└─────────────────────────────────────────────────────┘
```

## Configuration Files

After installation, Mimo Code creates these directories:

```
~/.config/mimocode/          # User configuration
~/.local/share/mimocode/     # Core data (skills, memory, database)
~/.local/state/mimocode/     # Runtime state
~/.cache/mimocode/           # Cache (binaries, model catalog)
```

**Important**: You typically don't need to edit these files directly. Mimo Code manages them automatically.

## Verifying Your Installation

### Check Version

```bash
mimocode --version
# Expected output: 21 or higher
```

### Check Health

```bash
mimocode --health
```

This verifies:
- ✅ Node.js version
- ✅ Database connection
- ✅ Memory system
- ✅ Model catalog
- ✅ Skills loaded

### Test Basic Functionality

Start Mimo Code and try:

```
> Hello! Can you help me?
```

If you get a response, you're all set!

## Common Setup Issues

### Issue 1: "Command not found"

**Cause**: npm global binaries not in PATH

**Solution**:
```bash
# Find npm global bin location
npm config get prefix

# Add to PATH (add to ~/.bashrc or ~/.zshrc)
export PATH="$(npm config get prefix)/bin:$PATH"

# Reload shell
source ~/.bashrc
```

### Issue 2: "Node.js version too old"

**Cause**: Node.js version < 18

**Solution**:
```bash
# Using nvm
nvm install 20
nvm use 20

# Or download from https://nodejs.org
```

### Issue 3: "Permission denied"

**Cause**: Global npm permissions

**Solution**:
```bash
# Option A: Use npx (no install needed)
npx mimocode

# Option B: Fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
# Add to PATH: export PATH=~/.npm-global/bin:$PATH
```

### Issue 4: "Database error"

**Cause**: Corrupted or missing database

**Solution**:
```bash
# Remove and recreate database
rm ~/.local/share/mimocode/mimocode.db*
mimocode --init-db
```

## Post-Installation Checklist

- [ ] `mimocode --version` works
- [ ] `mimocode --health` passes all checks
- [ ] Can start a session in a project directory
- [ ] AI responds to basic questions

## Next Steps

Now that Mimo Code is installed, let's take your first steps:

→ [First Steps](./03-first-steps.md)

---

*Key Takeaway: Install Mimo Code via npm, run `mimocode` in your project directory, and verify with `mimocode --health`. Most issues are related to PATH configuration or Node.js version.*
