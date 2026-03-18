# Troubleshooting

This guide covers common issues encountered when working with AI workflow frameworks and their solutions.

---

## Prerequisites

Before reading this document, you should understand:
- [Core Concepts](../01-foundations/core-concepts.md)
- [Anatomy of a Framework](../01-foundations/anatomy-of-a-framework.md)
- [Skills and Commands](../02-core-components/skills-and-commands.md)
- [Context Engineering](../02-core-components/context-engineering.md)

---

## Skill Not Activating

When a skill does not activate as expected, check these common causes.

### Symptoms

- Skill does not activate when expected
- Wrong skill activates instead
- No response to trigger phrases
- Skill works sometimes but not others

### Causes and Solutions

#### Trigger Pattern Issues

Skills use trigger patterns defined in frontmatter to determine when to activate.

**Problem:** Trigger patterns are too specific or do not match common phrasing.

```yaml
# Example: Overly specific trigger
triggers:
  - "execute the tdd workflow for user authentication"
```

**Solution:** Add multiple trigger variations covering common phrasings.

```yaml
# Better: Multiple trigger variations
triggers:
  - "tdd"
  - "test driven development"
  - "write tests first"
  - "implement using tdd"
```

#### Platform Activation Differences

Different platforms handle skill triggers differently. Understanding these differences is critical for cross-platform frameworks.

| Platform | Activation Method | Common Issues |
|----------|-------------------|---------------|
| Claude Code | Skill tool, auto-detection | Requires explicit trigger match |
| Gemini CLI | `activate_skill` tool | Manual activation required |
| Codex | AGENTS.md keyword match | Pattern matching less precise |
| Cursor | .cursorrules patterns | No native skill system |

**Solution:** Test triggers on your target platform and adjust accordingly. See [Platform Adaptation](02_platform-adaptation.md) for platform-specific details.

#### Skill File Issues

**Problem:** Skill file not found or not loaded.

```bash
# Check skill file location
ls -la .claude/skills/
# Expected output: skill-name.md files

# Check frontmatter format
head -20 .claude/skills/my-skill.md
```

**Common issues:**
- File in wrong directory
- Missing `.md` extension
- Invalid YAML frontmatter
- Syntax errors in markdown

**Solution:** Verify file location and format.

```markdown
# Correct skill file structure
---
name: my-skill
description: Brief description
triggers:
  - "trigger phrase"
---

# Skill Title

## Instructions
[Workflow steps]

## Checklist
- [ ] Item 1
- [ ] Item 2
```

#### Dependency Issues

**Problem:** Skill has dependencies that aren't loaded.

```yaml
# Skill with dependencies
---
name: deploy
dependencies:
  - test
  - build
---
```

**Solution:** Ensure dependent skills are run first.

```markdown
## Instructions

1. Run test skill first (dependency)
2. Run build skill second (dependency)
3. Continue with deployment
```

#### Debugging Skill Activation

Add explicit trigger keywords to test:

```markdown
## Debug Steps
1. Add a unique trigger: "debug-test-skill-name"
2. Invoke the skill with that exact phrase
3. If it works, the skill is loaded correctly
4. Expand trigger patterns gradually
5. Test each trigger variation
```

---

## Agent Not Dispatching

When agents fail to dispatch or coordinate properly, check these issues.

### Symptoms

- Agent never starts
- Subagent times out
- Wrong agent dispatched
- Agents conflict with each other

### Causes and Solutions

#### Agent Configuration Issues

**Problem:** Agent file missing required fields.

```yaml
# Missing required fields
---
description: Code reviewer agent
---
# Missing: name, triggers
```

**Solution:** Include all required fields.

```yaml
---
name: code-reviewer
description: Security-focused code reviewer
triggers:
  - "review code"
  - "code review"
model: inherit
tools: Read, Grep, Glob
---
```

#### Subagent Resource Limits

**Problem:** Too many concurrent subagents.

**Symptoms:**
- Timeout errors
- Incomplete responses
- Platform rate limiting

**Solution:** Reduce concurrent subagents or run sequentially.

```markdown
## Sequential Execution Pattern

Instead of dispatching all tasks in parallel:
1. Dispatch task A, wait for completion
2. Dispatch task B, wait for completion
3. Continue sequentially
```

#### Agent Tool Restrictions

**Problem:** Agent lacks required tool access.

```yaml
# Agent without tools
---
name: file-writer
description: Writes files
---
# Missing tools specification
```

**Solution:** Specify required tools.

```yaml
---
name: file-writer
description: Writes files
tools: Write, Edit, Read
---
```

#### Subagent Context Isolation

**Problem:** Subagent lacks necessary context.

**Symptoms:**
- Subagent asks for information parent had
- Subagent duplicates work parent already did
- Subagent makes inconsistent decisions

**Solution:** Pass context explicitly to subagent.

```markdown
## Subagent Dispatch

When dispatching subagent, include:

1. **Objective**: Clear, specific task
2. **Context**: Relevant files to read
3. **Constraints**: What to avoid
4. **Output**: Expected format

Example dispatch:
"You are a test engineer. Read src/auth.ts and write comprehensive unit tests. Focus on edge cases. Output: test file path."
```

#### Platform Subagent Support

| Platform | Subagent Support | Notes |
|----------|------------------|-------|
| Claude Code | Full | Agent tool available |
| Gemini CLI | Limited | Check documentation |
| Codex | None | Use sequential execution |
| Cursor | None | Use sequential execution |

---

## Hook Not Firing

When hooks don't execute as expected, check these issues.

### Symptoms

- Session-start hooks don't run
- Pre-tool-use hooks not blocking
- Post-tool-use hooks not formatting
- Hook errors silently ignored

### Causes and Solutions

#### Hook Configuration Issues

**Problem:** Hooks not properly configured in hooks.json.

```json
// Wrong: Missing hooks wrapper
{
  "session-start": [
    { "name": "restore", "script": "hooks/restore.sh" }
  ]
}
```

**Solution:** Use correct structure.

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "command": "hooks/session-start",
            "async": false
          }
        ]
      }
    ]
  }
}
```

#### Hook Script Issues

**Problem:** Hook script not executable or missing.

```bash
# Check hook script
ls -la hooks/session-start
# Should show: -rwxr-xr-x (executable)

# Check script content
cat hooks/session-start
```

**Solution:** Make script executable and verify content.

```bash
# Make executable
chmod +x hooks/session-start

# Test manually
./hooks/session-start
```

#### Hook Timing Issues

**Problem:** Hook timing conflicts with other operations.

**Symptoms:**
- Hook runs but too late
- Hook interferes with tool operation
- Race conditions between hooks

**Solution:** Adjust hook timing and async settings.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "hooks/validate.sh",
            "async": false,
            "timeout": 5000
          }
        ]
      }
    ]
  }
}
```

#### Platform Hook Support

| Platform | Hook Support | Limitations |
|----------|--------------|-------------|
| Claude Code | Full | JSON configuration |
| Gemini CLI | Partial | YAML configuration |
| Codex | None | Use pre-commit hooks |
| Cursor | None | Use IDE automation |
| OpenCode | Full | YAML configuration |

**Workaround for platforms without hooks:**

```yaml
# Use pre-commit hooks instead
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: validate-state
        name: Validate STATE.md
        entry: ./scripts/validate-state.sh
        language: script
```

---

## Context File Issues

When context files cause problems, check these common issues.

### Symptoms

- Context not preserved across sessions
- STATE.md not loaded
- PROJECT.md content ignored
- Context files out of sync

### Causes and Solutions

#### File Location Issues

**Problem:** Context files not in expected locations.

Framework expects files in specific locations:

```
project-root/
  |-- PROJECT.md      # Must be in root
  |-- STATE.md        # Must be in root
  |-- ROADMAP.md      # Must be in root
  |-- .planning/      # Alternative location
       |-- PROJECT.md
       |-- STATE.md
```

**Solution:** Verify file locations match framework expectations.

```bash
# Check if context files exist in correct location
ls -la PROJECT.md STATE.md ROADMAP.md

# Alternative: check .planning directory
ls -la .planning/
```

#### File Format Issues

**Problem:** Files have invalid markdown or incorrect headers.

```markdown
# INCORRECT: Missing required headers
Some random content without structure...

# CORRECT: Proper markdown structure
# Project Name

## Overview
Project description here.

## Current Milestone
Feature implementation
```

**Solution:** Validate markdown format and ensure proper headers exist.

#### Stale Information

**Problem:** Context files contain outdated information that causes confusion.

```markdown
# STATE.md with stale content
## Current Task
Implementing feature X (completed 2 weeks ago)
```

**Solution:** Update STATE.md at the end of each session or milestone.

```markdown
# STATE.md with current content
## Current Task
Implementing feature Y - authentication flow
## Status
In Progress - 60% complete
## Last Updated
2026-03-19
```

#### Context Window Overflow

**Problem:** Loading too many context files bloats the context window.

**Symptoms:**
- AI forgets earlier context
- Responses become generic
- Quality degradation

**Solution:** Load only relevant context files for each task.

```markdown
# Instead of loading all context files:
PROJECT.md + STATE.md + ROADMAP.md + REQUIREMENTS.md + CONTEXT.md

# Load only what is needed:
PROJECT.md + STATE.md (for current task context)
```

#### Context File Synchronization

**Problem:** Multiple context files contradict each other.

**Solution:** Establish clear ownership and update order.

```markdown
## Update Order

1. PLAN.md - Update after task completion
2. STATE.md - Update at session end
3. ROADMAP.md - Update weekly or at milestones
4. PROJECT.md - Update rarely (major changes only)
```

---

## Platform-Specific Problems

Issues that only occur on specific platforms.

### Claude Code Issues

#### Skill Activation Timeout

**Symptoms:** Skill takes too long to activate or times out.

**Solutions:**
- Reduce skill file size
- Split large skills into smaller ones
- Use lazy-loading for skill resources
- Check for circular dependencies

#### Hook Execution Errors

**Symptoms:** Hooks fail with permission or path errors.

**Solutions:**
```bash
# Check hook permissions
ls -la .claude/hooks/

# Check script path
cat hooks.json | grep "script"

# Test hook manually
./hooks/session-start
```

### Gemini CLI Issues

#### Manual Activation Required

**Symptoms:** Skills don't auto-activate like in Claude Code.

**Solution:** Use explicit `activate_skill` calls.

```markdown
# Gemini CLI skill activation
User: "Use the brainstorm skill"
AI: Invokes activate_skill("brainstorm")
```

#### Extension Not Loading

**Symptoms:** Extension.json not recognized.

**Solutions:**
- Verify extension.json location in `.gemini/`
- Check JSON syntax validity
- Ensure file paths are relative to extension root
- Verify skill triggers are properly formatted

### Cursor Issues

#### .cursorrules Not Loading

**Symptoms:** Rules defined in .cursorrules not applied.

**Solutions:**
- Verify .cursorrules is in project root
- Check for syntax errors in file
- Restart Cursor to reload rules
- Verify file encoding (UTF-8)

#### No Hook System

**Symptoms:** Need automation but Cursor lacks hooks.

**Solutions:**
- Use pre-commit hooks for git operations
- Use GitHub Actions for CI/CD automation
- Use IDE extensions for file-watch automation

### Codex Issues

#### AGENTS.md Not Loading

**Symptoms:** Instructions in AGENTS.md not followed.

**Solutions:**
- Verify AGENTS.md location in project root
- Check for markdown syntax errors
- Ensure file is not too large (may be truncated)
- Use clear section headers for instructions

#### No Subagent Support

**Symptoms:** Cannot dispatch specialized agents.

**Solutions:**
- Use sequential execution in single context
- Combine agent roles into single comprehensive instructions
- Use explicit step-by-step workflows instead of agent dispatch

---

## See Also

- [Context Engineering](../02-core-components/04_context-engineering.md) - Managing context files
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Skill configuration
- [Agents](../02-core-components/02_agents.md) - Agent dispatching
- [Hooks](../02-core-components/03_hooks.md) - Hook configuration
- [Multi-Agent Orchestration](../03-advanced-patterns/02_multi-agent-orchestration.md) - Subagent coordination
- [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) - Verification strategies
- [Platform Adaptation](02_platform-adaptation.md) - Platform-specific details
- [Schema Reference](01_schema-reference.md) - File schemas