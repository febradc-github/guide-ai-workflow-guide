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

## How Components Work Together

The five framework components interact in a coordinated workflow. Understanding these interactions helps you design effective frameworks.

### Component Interaction Flow

```
USER ACTION                    FRAMEWORK RESPONSE                 COMPONENT INTERACTION
    │                                │                                    │
    ▼                                ▼                                    ▼
/feature auth         ───────>   Command matched        ───────>   Commands
    │                                │                                    │
    │                                ▼                                    │
    │                     Load skill definition          <───────────────┤
    │                                │                                    │
    │                                ▼                                    │
    │                     Read context files              <───────────────┤ Context Files
    │                                │                                    │
    │                                ▼                                    │
    │                     Execute skill phases                           │
    │                                │                                    │
    │                                ├──────── Dispatch agent ──────────>│ Agents
    │                                │                                    │ (fresh context)
    │                                │<─────── Agent results ─────────────┤
    │                                │                                    │
    │                                ▼                                    │
    │                     Run verification                              │
    │                                │                                    │
    │                                ├──────── Hook: post-tool-use ──────>│ Hooks
    │                                │                                    │
    │                                ▼                                    │
    │                     Update state files             ────────────────>│ Context Files
    │                                │                                    │
    ▼                                ▼                                    ▼
Complete              <────────  Report results                        Done
```

### Key Interaction Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| **Command → Skill** | Commands invoke skills by trigger pattern | `/feature` invokes `brainstorming` skill |
| **Skill → Agent** | Skills dispatch agents for specialized work | Planning skill dispatches `code-reviewer` agent |
| **Skill → Context** | Skills read and write context files | Execution skill reads `PLAN.md`, writes to `STATE.md` |
| **Hook → Tool** | Hooks intercept tool calls for validation | Git safety hook blocks `.git` modifications |
| **Agent → Context** | Agents receive focused context from dispatcher | Planner agent receives only requirements, not history |

### Context Flow Between Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CONTEXT FLOW                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  PROJECT.md ────┐                                                   │
│                 ├───> Session Context ───> Skills ───> Execution   │
│  STATE.md ──────┤              │                  │                │
│                 │              ▼                  ▼                │
│  PLAN.md ───────┘         Agent Context     State Updates        │
│                              │                  │                 │
│                              ▼                  ▼                 │
│                         Fresh Context      STATE.md Updated       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

**Context Isolation Principle:** When skills dispatch agents, agents receive fresh context windows. This prevents conversation history pollution and improves focus.

---

## File Formats Overview

Framework components use specific file formats for different purposes:

### Markdown Files (.md)

**Used for:** Skills, agents, context files, documentation

```markdown
---
name: skill-name
description: Use when [triggering condition]
triggers:
  - /command
---

# Skill Title

## Instructions
[Steps to follow]

## Checklist
- [ ] Item 1
- [ ] Item 2
```

**Key elements:**
- YAML frontmatter for metadata (between `---` markers)
- Headers (`#`, `##`) for structure
- Lists and code blocks for content
- Process flows using ASCII diagrams

### YAML Frontmatter

**Used for:** Metadata in skill and agent files

```yaml
---
name: brainstorming
description: Explore requirements through structured questions
triggers:
  - /brainstorm
  - /feature
dependencies:
  - planning
---
```

**Common fields:**
| Field | Purpose | Required |
|-------|---------|----------|
| `name` | Unique identifier | Yes |
| `description` | When to use (CSO pattern) | Yes |
| `triggers` | Command patterns that invoke this | Varies by platform |
| `dependencies` | Other skills/agents required | No |

### JSON Configuration

**Used for:** Hook configurations, settings files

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

**Key elements:**
- Nested objects for hierarchical configuration
- Arrays for multiple values
- String values for commands and paths

### Shell Scripts (.sh)

**Used for:** Hook implementations

```bash
#!/bin/bash
# Hook: session-start
# Purpose: Restore context on session start

STATE_FILE="STATE.md"

if [ -f "$STATE_FILE" ]; then
    echo "Context loaded from $STATE_FILE"
fi

exit 0
```

**Key elements:**
- Shebang line (`#!/bin/bash`)
- Comments explaining purpose
- Exit codes (0 = success, 2 = block operation)
- Environment variables for hook input

### JavaScript Files (.js)

**Used for:** Advanced hooks, Node.js-based tools

```javascript
#!/usr/bin/env node
// Hook: context-monitor
// Purpose: Monitor context usage and warn when low

const fs = require('fs');

// Read JSON from stdin
let input = '';
process.stdin.on('data', chunk => input += chunk);
process.stdin.on('end', () => {
  const data = JSON.parse(input);
  // Process hook logic
  const output = { /* result */ };
  process.stdout.write(JSON.stringify(output));
});
```

**Key elements:**
- Shebang for executable scripts
- stdin/stdout for communication
- JSON parsing for hook input
- Exit codes for blocking

### File Format Summary

| Component | Primary Format | Purpose |
|-----------|---------------|---------|
| Skills | Markdown + YAML | Workflow definitions with metadata |
| Agents | Markdown + YAML | Persona definitions with capabilities |
| Commands | Markdown + YAML | User-facing entry points |
| Hooks | JSON config + Shell/JS | Lifecycle event handlers |
| Context Files | Markdown | State persistence across sessions |

---

## File Formats in Frameworks

Frameworks use specific file formats for different components. Understanding these formats helps you create and modify framework files.

### Markdown Files (.md)

Most framework files use Markdown for human-readable documentation and instructions.

| File Type | Purpose | Key Sections |
|-----------|---------|--------------|
| **Skill files** (SKILL.md) | Define workflow steps and verification | Frontmatter, instructions, checklist |
| **Agent files** (*.md) | Define agent role and capabilities | Role, capabilities, constraints |
| **Context files** (*.md) | Store project state and decisions | Structured sections, decisions, blockers |
| **Command files** (*.md) | Define user-facing command interface | Usage, arguments, execution flow |

**Example: Skill Frontmatter**
```yaml
---
name: test-driven-development
description: Use when implementing features or fixing bugs before writing code
triggers:
  - /tdd
  - /implement
---
```

### YAML Frontmatter

Skills and agents use YAML frontmatter to define metadata that the AI uses for discovery and routing.

| Field | Purpose | Required |
|-------|---------|----------|
| `name` | Unique identifier for skill/agent | Yes |
| `description` | When to use (for discovery) | Yes |
| `triggers` | Command patterns that invoke this skill | No |
| `dependencies` | Other skills/agents required | No |

**Critical for discovery:** The `description` field must describe *when to use* the skill, not *what it does*. See [Core Concepts](04_core-concepts.md#7-skill-activation-and-discovery) for CSO patterns.

### JSON Configuration Files

Hooks and settings use JSON for structured configuration.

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
        "hooks": [{ "command": "./hooks/validate-bash", "timeout": 3000 }]
      }
    ]
  }
}
```

### Shell Scripts (.sh, .bash)

Hooks are often implemented as shell scripts for fast execution.

```bash
#!/bin/bash
# Hook: session-start
# Purpose: Restore context at session start

if [ -f "STATE.md" ]; then
    echo "Current milestone: $(grep 'Milestone:' STATE.md | head -1)"
fi
exit 0
```

### JavaScript Files (.js)

Advanced hooks use Node.js for complex logic, file I/O, and API interactions.

```javascript
#!/usr/bin/env node
// Hook: post-tool-use
// Purpose: Format files after modification

const fs = require('fs');
const filePath = process.env.FILE_PATH;

// Read, process, output JSON
let input = '';
process.stdin.on('data', chunk => input += chunk);
process.stdin.on('end', () => {
    const data = JSON.parse(input);
    // Process and respond
    process.stdout.write(JSON.stringify(result));
});
```

### Platform-Specific File Locations

| Platform | Skills Location | Agents Location | Hooks Location |
|----------|-----------------|-----------------|----------------|
| **Claude Code** | `~/.claude/skills/*/SKILL.md` | `agents/*.md` | `settings.json` |
| **Gemini CLI** | `extension/skills/*.md` | `extension/agents/*.md` | `extension.json` |
| **Cursor** | `.cursorrules` file | Not supported | Not supported |
| **Codex** | `.agents/instructions/*.md` | `.agents/AGENTS.md` | Not supported |

---

## How Components Work Together

Understanding component interaction is essential for building effective frameworks. Here's a practical view of how the pieces connect.

### Data Flow Between Components

```
+------------------+
|   User Request   |
|  "/feature auth" |
+------------------+
         |
         v
+------------------+     +------------------+
|    COMMAND       |---->|   Context Files  |
|  (Entry Point)   |     |  PROJECT.md      |
+------------------+     |  STATE.md        |
         |               +------------------+
         v                        |
+------------------+               | Read for context
|     SKILL        |<-------------+
|  (Workflow)      |
+------------------+
         |
         | Dispatch
         v
+------------------+     +------------------+
|    AGENT         |---->|   HOOKS          |
|  (Specialist)    |     |  (Lifecycle)     |
+------------------+     +------------------+
         |                        |
         v                        v
+------------------+     +------------------+
|  Make Changes    |     | Validate/Format |
+------------------+     +------------------+
         |                        |
         +-----------+------------+
                     |
                     v
         +------------------+
         | STATE UPDATE     |
         | Write STATE.md    |
         | Update PLAN.md    |
         +------------------+
```

### Component Responsibilities

| Component | Responsibilities | Interacts With |
|-----------|-----------------|----------------|
| **Commands** | Parse user input, invoke skills | Skills, Context Files |
| **Skills** | Execute workflow, dispatch agents | Agents, Context Files, Hooks |
| **Agents** | Perform specialized work | Context Files, Tools |
| **Hooks** | Validate, transform, respond | All components (lifecycle events) |
| **Context Files** | Store state, provide history | All components (read/write) |

### When to Use Each Component

| Need | Use | Why |
|------|-----|-----|
| User-triggered workflow | Command | Provides entry point |
| Multi-step process | Skill | Defines workflow phases |
| Specialized expertise | Agent | Brings focused perspective |
| Validation/checking | Hook | Intercepts automatically |
| State persistence | Context File | Survives session restart |

---

## Real-World Example: Feature Development Workflow

This example shows all components working together in a realistic scenario.

### The Request

```
User: "/plan user-authentication"
```

### Component Activation Sequence

```
1. COMMAND (/plan)
   └── Reads user input
   └── Loads context from PROJECT.md, STATE.md
   └── Invokes planning skill

2. SKILL (planning)
   └── Follows workflow steps
   └── Dispatches brainstorm agent
   └── Creates PLAN.md

3. AGENT (brainstorm)
   └── Receives fresh context
   └── Explores requirements
   └── Returns structured questions

4. HOOK (pre-tool-use)
   └── Validates write to PLAN.md
   └── Checks for conflicts
   └── Allows operation

5. CONTEXT FILES
   └── STATE.md updated with "Planning complete"
   └── PLAN.md created with tasks
   └── ROADMAP.md updated with feature

6. HOOK (post-tool-use)
   └── Formats PLAN.md
   └── Logs state change
```

### Key Interaction Points

1. **Command-to-Skill**: Command parses args and invokes skill
2. **Skill-to-Agent**: Skill dispatches agent for specialized work
3. **Agent-to-Context**: Agent reads/writes context files
4. **Hook-to-Operation**: Hooks validate at lifecycle points
5. **Context-to-All**: All components read/write state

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