# Anatomy of an AI Workflow Framework

This document provides a visual and structural overview of framework components. Understanding how pieces fit together helps you design effective workflows.

---

## Prerequisites

Before reading this document, you should understand:
- [What an AI Workflow Framework is](02_what-is-ai-workflow-framework.md)
- [Core Concepts](04_core-concepts.md) - especially context engineering and phased workflows

---

## Visual Overview

An AI workflow framework consists of five core components that work together to provide structured, repeatable development workflows:

```
+------------------------------------------------------------------+
|                    AI WORKFLOW FRAMEWORK                         |
+------------------------------------------------------------------+
|                                                                  |
|  +------------+     +------------+     +------------------+     |
|  |  COMMANDS  |---->|   SKILLS   |---->|      AGENTS      |     |
|  | (Triggers) |     | (Workflows)|     | (Specialists)    |     |
|  +------------+     +------------+     +------------------+     |
|        |                  |                     |               |
|        |                  v                     |               |
|        |           +------------+               |               |
|        |           |   HOOKS    |<--------------+               |
|        |           | (Lifecycle)|                               |
|        |           +------------+                               |
|        |                  |                                     |
|        v                  v                                     |
|  +----------------------------------------------------------+   |
|  |                    CONTEXT FILES                         |   |
|  |  PROJECT.md | STATE.md | PLAN.md | REQUIREMENTS.md      |   |
|  +----------------------------------------------------------+   |
|                                                                  |
+------------------------------------------------------------------+
```

---

## Component Overview

| Component | Purpose | When It Activates | Key File |
|-----------|---------|-------------------|----------|
| **Skills** | Define reusable workflows with structured steps | When invoked by commands or other skills | `skills/*/SKILL.md` |
| **Commands** | Provide user-facing entry points to workflows | When user types a trigger (e.g., `/plan`) | `commands/*.md` |
| **Agents** | Specialized personas for specific task types | When dispatched by skills for expert work | `agents/*.md` |
| **Hooks** | Handle lifecycle events (session start, tool use) | At specific points in AI session lifecycle | `hooks/hooks.json` |
| **Context Files** | Preserve state, decisions, and progress across sessions | Read at session start, updated during execution | `*.md` in project root |

---

## Skills

### What Are Skills?

**Skills** are reusable workflow definitions that encode best practices into structured instructions. A skill tells the AI *how* to approach a specific type of work, including what steps to follow, what to verify, and when to stop.

Skills differ from simple prompts because they:
- Enforce sequential phases (not suggestions)
- Include mandatory verification checkpoints
- Define process flows for decision-making
- Reference other skills for complex workflows

### When Skills Activate

Skills activate when:

| Trigger Type | Example |
|--------------|---------|
| **Direct invocation** | User runs `/skill brainstorm` or AI uses `Skill` tool |
| **Command dispatch** | A command invokes a skill as its workflow |
| **Skill chaining** | One skill calls another (e.g., `execute` calls `verify`) |
| **Automatic detection** | AI recognizes context matching a skill's triggers |

### Example Skill Structure

```markdown
---
name: test-driven-development
description: Write tests before implementation
triggers:
  - "implement"
  - "create feature"
  - "add functionality"
dependencies:
  - verification-before-completion
---

# Test-Driven Development

## Purpose

Ensure all code has corresponding tests written before implementation.

## Instructions

HARD-GATE: Do NOT write implementation code until tests exist and fail.

### Phase 1: Write Failing Tests
1. Identify the feature or behavior to implement
2. Write test cases that describe expected behavior
3. Run tests and confirm they FAIL (expected behavior not implemented)

### Phase 2: Implement Minimum Code
1. Write the minimum code needed to make tests pass
2. Run tests and confirm they PASS

### Phase 3: Refactor
1. Review implementation for quality
2. Refactor while keeping tests green
3. Run tests after each change

## Checklist

Before marking complete:
- [ ] Tests exist for the feature
- [ ] Tests pass after implementation
- [ ] Code follows project patterns
- [ ] No regression in existing tests

## Process Flow

```
Start
  |
  v
[Write Failing Tests] --> [Tests Fail?] --No--> [Fix Tests]
  |                            |
 Yes                           v
  |                     [Write Implementation]
  v                            |
[Write Minimum Code]           |
  |                            v
  v                     [Run Tests]
[Run Tests] --> [Pass?] --No--> [Fix Code]
  |
 Yes
  |
  v
[Refactor] --> [Tests Still Pass?] --No--> [Fix Refactor]
  |
 Yes
  |
  v
Complete
```
```

### Key Skill Concepts

| Term | Definition |
|------|------------|
| **Frontmatter** | YAML metadata at the top defining name, description, triggers, and dependencies |
| **HARD-GATE** | A mandatory checkpoint that stops execution if not satisfied |
| **Checklist** | Verification items that must be confirmed before completion |
| **Process Flow** | Visual decision tree showing execution paths |

For a deep dive into skills, see [Skills and Commands](../02-core-components/01_skills-and-commands.md).

---

## Commands

### What Are Commands?

**Commands** are user-triggered entry points that launch workflows. They provide a convenient interface for users to interact with the framework without knowing internal skill structure.

Commands differ from skills because they:
- Are explicitly invoked by users
- Handle argument parsing and validation
- Provide user-facing help text
- Orchestrate one or more skills

### Command Anatomy

```
/command <arguments> [options]

    |          |           |
    |          |           +-- Optional flags or parameters
    |          +-------------- Required or optional arguments
    +------------------------- Trigger name (e.g., /plan, /execute)
```

### Example Commands

| Command | Purpose | Workflow Launched |
|---------|---------|-------------------|
| `/plan` | Create a structured implementation plan | `planning` skill |
| `/execute` | Execute tasks from a plan | `execution` skill |
| `/review` | Review completed work | `code-review` skill |
| `/status` | Show project status | Reads `STATE.md` and `ROADMAP.md` |

### Example Command Structure

```markdown
---
name: plan
description: Create a structured implementation plan from requirements
arguments:
  - name: scope
    description: What to plan (feature, fix, refactor)
    required: false
    default: current feature
---

# Plan Command

## Usage

```
/plan [scope]
```

## Arguments

- `scope` - (optional) What to plan. Defaults to current feature.

## Execution Flow

1. Load context from PROJECT.md and REQUIREMENTS.md
2. Invoke the `brainstorming` skill to explore approaches
3. Generate structured PLAN.md with atomic tasks
4. Update STATE.md with plan status

## Example

```
User: /plan user-authentication

Framework: Running brainstorming skill...
Framework: Analyzing requirements...
Framework: Creating plan with 5 tasks...
Framework: Plan written to PLAN.md
```
```

For more on commands, see [Skills and Commands](../02-core-components/01_skills-and-commands.md).

---

## Agents

### What Are Agents?

**Agents** are specialized personas that handle specific types of tasks with expert-level focus. Each agent has a defined role, capabilities, and constraints.

### Agents vs. Skills

| Aspect | Skills | Agents |
|--------|--------|--------|
| **Purpose** | Define *process* (how to do something) | Define *perspective* (who is doing it) |
| **Activation** | Workflow steps | Task dispatch by skills or other agents |
| **Scope** | Multi-step workflows | Focused, specialized tasks |
| **Example** | "Test-driven development workflow" | "Code reviewer with senior engineer perspective" |

### When to Use Agents

Use agents when:
- A task requires specialized expertise (security review, database optimization)
- Context isolation improves quality (fresh context for focused work)
- You need multiple perspectives on the same artifact

### Example Agent Structure

```markdown
---
name: code-reviewer
role: Senior software engineer reviewing code for quality
capabilities:
  - Read any file in the repository
  - Provide detailed feedback
  - Suggest improvements
constraints:
  - Cannot modify code directly
  - Must reference specific lines when giving feedback
  - Must prioritize issues by severity
---

# Code Reviewer Agent

## Role

You are a senior software engineer conducting a thorough code review. Your goal is to ensure code quality, maintainability, and adherence to project standards.

## Capabilities

- Read and analyze any file in the repository
- Provide actionable feedback with specific line references
- Identify potential bugs, security issues, and performance problems
- Suggest improvements aligned with project patterns

## Constraints

HARD-GATE: You must NOT modify code directly. Your role is review only.

- All feedback must reference specific file:line locations
- Categorize issues: BLOCKER, MAJOR, MINOR, SUGGESTION
- Consider project context from PROJECT.md and existing patterns

## Output Format

```
## Review Summary

[Brief overall assessment]

## Issues Found

### BLOCKER: [Issue Title]
File: path/to/file.ts:42
Description: [What's wrong]
Suggestion: [How to fix]

### MAJOR: [Issue Title]
...
```
```

For a deep dive into agents, see [Agents](../02-core-components/02_agents.md).

---

## Hooks

### What Are Hooks?

**Hooks** are lifecycle event handlers that run at specific points during an AI session. They enable automation of repetitive tasks and enforcement of safety boundaries.

### Hook Types

| Hook Type | When It Fires | Common Uses |
|-----------|---------------|-------------|
| `session-start` | When a new AI session begins | Restore context, load project state |
| `pre-tool-use` | Before the AI uses a tool | Validate actions, enforce safety |
| `post-tool-use` | After the AI uses a tool | Log actions, trigger notifications |
| `notification` | When the AI sends a notification | Custom handling of AI messages |
| `stop` | When the session ends | Cleanup, state preservation |

### Hook Configuration Example

```json
{
  "hooks": {
    "session-start": [
      {
        "command": "./hooks/session-start",
        "timeout": 5000
      }
    ],
    "pre-tool-use": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "command": "./hooks/validate-bash",
            "timeout": 3000
          }
        ]
      }
    ]
  }
}
```

### Example Session-Start Hook

```bash
#!/bin/bash
# hooks/session-start

# Restore context on session start
echo "Restoring project context..."

if [ -f "STATE.md" ]; then
  echo "Current state found. Reading STATE.md..."
fi

if [ -f "PROJECT.md" ]; then
  echo "Project context available in PROJECT.md"
fi

echo "Session initialized. Context restored."
```

For a deep dive into hooks, see [Hooks](../02-core-components/03_hooks.md).

---

## Context Files

### What Are Context Files?

**Context files** are structured documents that preserve project state, decisions, and progress across AI sessions. They solve the problem of AI memory loss between conversations.

### Context File Purposes

| File | Purpose | Update Frequency |
|------|---------|------------------|
| `PROJECT.md` | Vision, scope, and architecture overview | Rarely (major changes) |
| `REQUIREMENTS.md` | Scoped features and acceptance criteria | Per feature |
| `ROADMAP.md` | Progress tracking and milestones | Per milestone |
| `STATE.md` | Current decisions, blockers, and active work | Per session |
| `PLAN.md` | Atomic tasks with dependencies and verification | Per planning session |
| `CONTEXT.md` | Implementation decisions and technical details | As needed |

### When Context Files Are Updated

```
Session Start
     |
     v
+-------------------+
| Read PROJECT.md   |  <-- Load vision/scope
| Read STATE.md     |  <-- Load current status
| Read PLAN.md      |  <-- Load pending tasks
+-------------------+
     |
     v
[Work execution]
     |
     v
+-------------------+
| Update STATE.md   |  <-- Record decisions
| Update PLAN.md    |  <-- Mark tasks complete
| Update ROADMAP.md |  <-- Track progress
+-------------------+
     |
     v
Session End
```

### Example STATE.md

```markdown
# Project State

**Last Updated:** 2026-03-19
**Status:** In Progress

## Current Work

- Working on: User authentication feature
- Active task: Implement password reset flow

## Decisions Made

- 2026-03-18: Using JWT for authentication (team consensus)
- 2026-03-19: Password reset via email tokens

## Blockers

- Waiting: Email service API credentials

## Next Steps

1. Complete password reset implementation
2. Add email integration
3. Run verification suite
```

For a deep dive into context engineering, see [Context Engineering](../02-core-components/04_context-engineering.md).

---

## Workflow Lifecycle

Every workflow execution follows a predictable lifecycle:

```
+-------------+     +----------------+     +-------------+
|   TRIGGER   |---->| CONTEXT LOAD   |---->|  EXECUTION  |
+-------------+     +----------------+     +-------------+
     |                     |                      |
     |                     v                      v
     |              +------------+         +------------+
     |              | Read Files |         | Run Skills |
     |              | Set State  |         | Dispatch   |
     |              +------------+         | Agents     |
     |                                     +------------+
     |                                            |
     v                                            v
+-------------+     +----------------+     +-------------+
| COMPLETION  |<----| STATE UPDATE   |<----| VERIFICATION|
+-------------+     +----------------+     +-------------+
     |                     |                      |
     v                     v                      v
  Report            Write results            Run tests
  Summary           to context files         Check gates
```

### Lifecycle Phases

| Phase | What Happens | Output |
|-------|--------------|--------|
| **Trigger** | User invokes command or skill is activated | Workflow initiation |
| **Context Load** | Read PROJECT.md, STATE.md, PLAN.md | Current project state |
| **Execution** | Run skill steps, dispatch agents, make changes | Modified files, decisions |
| **Verification** | Run tests, check gates, validate output | Pass/fail status |
| **State Update** | Write to STATE.md, PLAN.md, ROADMAP.md | Updated context files |
| **Completion** | Report results to user | Summary of what was done |

---

## Component Interaction Example

Here's how components interact when a user requests a new feature:

```
User: "/feature user-authentication"

+-------------------+
| 1. COMMAND        |
|   /feature        |  User triggers feature command
+-------------------+
         |
         v
+-------------------+
| 2. CONTEXT LOAD   |
|   Read PROJECT.md |  Load project vision and constraints
|   Read STATE.md   |  Load current status
+-------------------+
         |
         v
+-------------------+
| 3. SKILL: Plan    |
|   Invoke planning |  Launch planning skill
+-------------------+
         |
         v
+-------------------+
| 4. AGENT: Brain   |
|   Dispatch agent  |  Specialized agent explores approaches
|   Fresh context   |
+-------------------+
         |
         v
+-------------------+
| 5. SKILL: Execute |
|   Create plan     |  Write PLAN.md with atomic tasks
+-------------------+
         |
         v
+-------------------+
| 6. VERIFICATION   |
|   Check gates     |  Validate plan has all required sections
+-------------------+
         |
         v
+-------------------+
| 7. STATE UPDATE   |
|   Update STATE.md |  Record that planning is complete
|   Update ROADMAP  |  Add feature to progress tracking
+-------------------+
         |
         v
+-------------------+
| 8. COMPLETION     |
|   Report to user  |  "Plan created with 5 tasks"
+-------------------+
```

---

## Key Terminology

| Term | Definition |
|------|------------|
| **Skill** | A reusable workflow definition with structured instructions, phases, and verification checkpoints |
| **Command** | A user-triggered entry point that launches workflows |
| **Agent** | A specialized persona with defined role, capabilities, and constraints for focused tasks |
| **Hook** | A lifecycle event handler that runs at specific points (session start, tool use) |
| **Context File** | A structured document preserving state, decisions, or progress across AI sessions |
| **Frontmatter** | YAML metadata at the top of skill/agent files defining properties and triggers |
| **HARD-GATE** | A mandatory checkpoint that stops workflow execution if conditions aren't met |
| **Checklist** | A list of verification items that must be confirmed before workflow completion |
| **Process Flow** | A visual decision tree showing execution paths and decision points |
| **Subagent** | An agent dispatched by another agent or skill, with isolated context |
| **Wave Execution** | Executing independent tasks in parallel, dependent tasks sequentially |

---

## Summary

Frameworks combine five components into a cohesive system:

1. **Skills** define *how* work should be done
2. **Commands** provide *entry points* for users
3. **Agents** bring *specialized expertise* to tasks
4. **Hooks** handle *lifecycle events* automatically
5. **Context Files** preserve *state across sessions*

Together, these components enable repeatable, high-quality AI-assisted development.

---

## See Also

- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Deep dive into workflow definitions
- [Agents](../02-core-components/02_agents.md) - Deep dive into specialized personas
- [Hooks](../02-core-components/03_hooks.md) - Deep dive into lifecycle handlers
- [Context Engineering](../02-core-components/04_context-engineering.md) - Deep dive into state preservation
- [Glossary](../05-reference/03_glossary.md) - Complete terminology reference

---

**Previous:** [Core Concepts](04_core-concepts.md)

**Next:** [Skills and Commands](../02-core-components/01_skills-and-commands.md)