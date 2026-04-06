---
name: claude-code-executor
description: 'Execute coding tasks via Claude Code CLI using Max subscription. Batch execution of numbered tasks from a task file. Supports local mode (--print) and cloud mode (--remote). Use when: (1) executing a batch of coding tasks from a plan, (2) scaling work across cloud sessions, (3) generating PRs automatically, (4) parallel task execution. NOT for: simple one-off fixes, non-coding work, or when Kapilot subagents suffice. Requires: Claude Code CLI authenticated with Max subscription.'
metadata:
  {
    "openclaw":
      {
        "emoji": "🚀",
        "requires": { "anyBins": ["claude"] },
        "install":
          [
            {
              "id": "node-claude",
              "kind": "node",
              "package": "@anthropic-ai/claude-code",
              "bins": ["claude"],
              "label": "Install Claude Code CLI (npm)",
            },
          ],
      },
  }
---

# Claude Code Executor

Batch execution of coding tasks via Claude Code CLI, powered by Max subscription.

## How It Works

```
Plan (Kapilot / manual)
  ↓ genera tasks.md
Executor (this skill)
  ↓ lanza claude --print o --remote
  ↓ monitorea, reporta resultados
  ↓ PRs en GitHub (remote) o commits locales (print)
```

## Two Execution Modes

### Local Mode (`--print`)
Fast, autonomous, commits directly. Good for small tasks.

```bash
cd /path/to/project && \
  claude --print --permission-mode bypassPermissions \
  'Task description here'
```

### Remote Mode (`--remote`)
Runs in cloud, creates PRs on GitHub. Good for parallel/large tasks.

```bash
cd /path/to/project && \
  claude --remote 'Task description here'
```

## Task File Format

Create a `tasks.md` file with numbered tasks:

```markdown
# Tasks — Project Name

## Task 1: Description
**Objective:** What to accomplish
**Files:** src/auth.ts, src/routes/login.ts
**Criteria:** Registration works with optional RFC

## Task 2: Description
**Objective:** What to accomplish
**Files:** src/components/Form.tsx
**Criteria:** Form validates email correctly
```

## Executing Tasks

### Option A: Single task (local, fast)
```bash
TASK="Add RFC optional field to user registration"
cd /path/to/project && \
  claude --print --permission-mode bypassPermissions "$TASK"
```

### Option B: Single task (remote, creates PR)
```bash
TASK="Add RFC optional field to user registration"
cd /path/to/project && \
  claude --remote "$TASK"
```

### Option C: Batch from tasks.md (local)
```bash
cd /path/to/project
while IFS= read -r line; do
  if [[ "$line" == "## Task "* ]]; then
    TASK=$(echo "$line" | sed 's/## Task [0-9]*: //')
    echo "Executing: $TASK"
    claude --print --permission-mode bypassPermissions "$TASK"
    echo "---"
  fi
done < tasks.md
```

### Option D: Batch from tasks.md (remote, parallel)
```bash
cd /path/to/project
MAX_PARALLEL=3
count=0
while IFS= read -r line; do
  if [[ "$line" == "## Task "* ]]; then
    TASK=$(echo "$line" | sed 's/## Task [0-9]*: //')
    claude --remote "$TASK" &
    count=$((count + 1))
    if [ $count -ge $MAX_PARALLEL ]; then
      wait
      count=0
    fi
  fi
done < tasks.md
wait
```

## Monitoring Remote Tasks

```bash
# List active remote sessions
claude /tasks

# Open a specific session on claude.ai
# The CLI shows a link after --remote

# Auto-fix is enabled by default on PRs
# CI fails → Claude auto-fixes
# Review comments → Claude responds
```

## Workflow: Plan → Execute → Review

1. **Plan:** Use Kapilot or manual analysis to create `tasks.md`
2. **Execute:** Use this skill to run tasks via Claude Code CLI
3. **Review:** Check PRs on GitHub, approve or request changes
4. **Merge:** Auto-fix handles CI failures, merge when ready

## Prerequisites

1. Claude Code CLI installed: `npm i -g @anthropic-ai/claude-code`
2. Authenticated: `claude auth login --claudeai`
3. GitHub connected: `gh auth login`
4. Claude GitHub App installed: https://github.com/apps/claude

## Troubleshooting

- **"Not logged in"**: Run `claude auth login --claudeai`
- **"No GitHub auth"**: Run `gh auth login`
- **Remote sessions not showing**: Check `/tasks` in CLI
- **PR not created**: Ensure Claude GitHub App is installed on the repo
