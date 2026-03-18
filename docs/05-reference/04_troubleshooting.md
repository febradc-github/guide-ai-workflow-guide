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

## Skill Not Triggering

When a skill does not activate as expected, check these common causes.

### Symptoms

- Skill does not activate when expected
- Wrong skill activates instead
- No response to trigger phrases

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

#### Naming Conflicts

**Problem:** Multiple skills have similar trigger patterns, causing ambiguity.

```yaml
# Skill A: code-review
triggers:
  - "review code"
  - "check code quality"

# Skill B: security-review
triggers:
  - "review code"
  - "security check"
```

**Solution:** Use unique prefixes or make triggers more specific.

```yaml
# Skill A: code-review
triggers:
  - "code review"
  - "review code quality"
  - "quality review"

# Skill B: security-review
triggers:
  - "security review"
  - "security audit"
  - "check for vulnerabilities"
```

#### Platform Differences

Different AI platforms handle skill triggers differently.

| Platform | Trigger Behavior |
|----------|-----------------|
| Claude Code | Uses Skill tool, requires explicit activation |
| Gemini CLI | Uses `activate_skill` tool, pattern matching |
| Cursor | Configuration-based trigger detection |

**Solution:** Test triggers on your target platform and adjust accordingly. See [Platform Adaptation](02_platform-adaptation.md) for platform-specific details.

#### Debugging Trigger Issues

Add explicit trigger keywords to test:

```markdown
## Debug Steps
1. Add a unique trigger: "debug-test-skill-name"
2. Invoke the skill with that exact phrase
3. If it works, the skill is loaded correctly
4. Expand trigger patterns gradually
```

---

## Context Not Preserved Across Sessions

When context appears lost between sessions, verify file configuration.

### Symptoms

- Previous decisions not remembered
- STATE.md content not loaded
- Project context missing at session start

### Causes and Solutions

#### Incorrect File Locations

**Problem:** Context files are not in the expected locations.

Framework expects files in specific locations:

```
project-root/
  |-- PROJECT.md      # Must be in root
  |-- STATE.md        # Must be in root
  |-- ROADMAP.md      # Must be in root
  |-- .framework/
       |-- hooks.json
```

**Solution:** Verify file locations match framework expectations.

```bash
# Check if context files exist in the correct location
ls -la PROJECT.md STATE.md ROADMAP.md

# Expected output: all three files listed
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

#### Hooks Not Loading Context

**Problem:** Session-start hooks are not configured to restore context.

**Solution:** Verify hooks.json includes context restoration.

```json
{
  "hooks": {
    "session-start": [
      {
        "name": "context-restoration",
        "script": "hooks/session-start",
        "description": "Restores project context from state files"
      }
    ]
  }
}
```

---

## Subagent Coordination Failures

When multiple agents fail to coordinate properly, check task definitions.

### Symptoms

- Tasks complete out of order
- Dependencies not respected
- Agents produce conflicting work

### Causes and Solutions

#### Missing Dependencies

**Problem:** Tasks are defined without proper dependency chains.

```xml
<!-- INCORRECT: No dependencies specified -->
<task id="deploy">
  <description>Deploy to production</description>
</task>

<task id="test">
  <description>Run integration tests</description>
</task>
```

**Solution:** Define explicit dependencies.

```xml
<!-- CORRECT: Dependencies specified -->
<task id="test" depends-on="build">
  <description>Run integration tests</description>
</task>

<task id="deploy" depends-on="test">
  <description>Deploy to production</description>
</task>
```

#### Dependency Cycles

**Problem:** Circular dependencies prevent execution.

```xml
<!-- INCORRECT: Circular dependency -->
<task id="A" depends-on="B">...</task>
<task id="B" depends-on="C">...</task>
<task id="C" depends-on="A">...</task>
```

**Solution:** Restructure tasks to eliminate cycles. Identify the logical order and adjust dependencies.

#### Resource Limits

**Problem:** Too many concurrent subagents exhaust resources.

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

---

## Verification Failures

When verification commands fail, diagnose the root cause.

### Symptoms

- Tests fail unexpectedly
- Build commands error
- Lint warnings block workflow

### Causes and Solutions

#### Environment Issues

**Problem:** Missing dependencies in the environment.

```bash
# Check for missing dependencies
npm list --depth=0
# or
pip list
```

**Solution:** Ensure all dependencies are installed.

```bash
npm install
# or
pip install -r requirements.txt
```

#### Test Flakiness

**Problem:** Tests fail intermittently due to timing or external services.

**Symptoms:**
- Tests pass locally but fail in CI
- Random failures across runs
- Timing-related failures

**Solution:**

1. Identify flaky tests by running multiple times
2. Mock external services
3. Increase timeouts for timing-sensitive tests
4. Isolate tests that depend on shared state

#### Wrong Verification Commands

**Problem:** Task definition contains incorrect verification commands.

```xml
<!-- INCORRECT: Wrong test command -->
<task id="unit-tests">
  <verify>npm run test:e2e</verify>  <!-- Should be unit tests -->
</task>
```

**Solution:** Update verification commands in task definitions.

```xml
<!-- CORRECT: Appropriate test command -->
<task id="unit-tests">
  <verify>npm test</verify>
</task>
```

#### Manual Verification

When automated verification fails, run commands manually to diagnose:

```bash
# Run the exact verification command
npm test -- --verbose

# Check for specific test file
npx jest tests/unit/mytest.test.js --verbose

# Review error output carefully
npm run build 2>&1 | tee build.log
```

---

## Performance Issues

When framework performance degrades, optimize context and execution.

### Symptoms

- Slow AI responses
- Context window exceeded errors
- Timeouts during execution

### Causes and Solutions

#### Too Many Context Files

**Problem:** Loading excessive context files bloats the context window.

**Solution:** Load only relevant context files for each task.

```markdown
# Instead of loading all context files:
PROJECT.md + STATE.md + ROADMAP.md + REQUIREMENTS.md + CONTEXT.md

# Load only what is needed:
PROJECT.md + STATE.md (for current task context)
```

#### Overly Long Context Files

**Problem:** Context files contain too much information, exceeding token limits.

**Solution:** Keep context files concise and current.

```markdown
# BAD: Verbose context file
## All Previous Decisions (50 decisions listed...)

# GOOD: Summary with current focus
## Recent Decisions
- Use PostgreSQL for database (2026-03-15)
- Implement REST API first (2026-03-18)

## Current Focus
Authentication implementation
```

#### Too Many Subagents

**Problem:** Dispatching too many agents in parallel overwhelms the platform.

**Solution:** Batch tasks into waves based on dependencies.

```markdown
# Wave Execution Pattern
Wave 1: [task-a, task-b] (independent tasks)
Wave 2: [task-c] (depends on Wave 1)
Wave 3: [task-d] (depends on Wave 2)
```

---

## Debug Logging and Diagnostics

### Enabling Verbose Logging

Most platforms support verbose logging for troubleshooting:

```bash
# Claude Code
claude-code --verbose

# General approach: Check platform documentation
```

### Common Log Patterns

Look for these patterns in logs:

| Pattern | Meaning |
|---------|---------|
| `Skill not found: X` | Trigger pattern not matching any skill |
| `Context file missing: Y` | Expected file does not exist |
| `Timeout waiting for agent` | Subagent took too long |
| `Dependency cycle detected` | Circular task dependencies |
| `Verification failed` | Test or check did not pass |

### When to Escalate to Human

Escalate to human intervention when:

1. **Repeated failures** after following troubleshooting steps
2. **Data corruption** in context files (restore from backup)
3. **Platform-specific issues** requiring vendor support
4. **Security concerns** (unexpected file modifications)
5. **Resource exhaustion** (platform quotas exceeded)

Provide the human with:
- Exact error messages
- Steps to reproduce
- Configuration files involved
- Log output with verbose logging enabled

---

## Quick Reference: Issue Checklist

Use this checklist when troubleshooting:

**Skill Issues:**
- [ ] Trigger patterns match intended phrases
- [ ] No naming conflicts with other skills
- [ ] Platform-specific trigger behavior understood

**Context Issues:**
- [ ] Files in correct locations (PROJECT.md, STATE.md in root)
- [ ] Files have valid markdown format
- [ ] Information is current, not stale
- [ ] Session-start hooks configured

**Subagent Issues:**
- [ ] Dependencies correctly specified
- [ ] No circular dependencies
- [ ] Concurrent agent count within limits
- [ ] Consider sequential execution for complex tasks

**Verification Issues:**
- [ ] All dependencies installed
- [ ] Tests are not flaky
- [ ] Commands match task definitions
- [ ] Run manually to diagnose

**Performance Issues:**
- [ ] Only necessary context files loaded
- [ ] Context files are concise
- [ ] Subagent count reasonable
- [ ] Tasks batched appropriately

---

## See Also

- [Context Engineering](../02-core-components/04_context-engineering.md) - Managing context files
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Skill configuration
- [Multi-Agent Orchestration](../03-advanced-patterns/02_multi-agent-orchestration.md) - Subagent coordination
- [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) - Verification strategies
- [Platform Adaptation](02_platform-adaptation.md) - Platform-specific details
- [Glossary](03_glossary.md) - Term definitions