# Glossary

This glossary defines key terminology used throughout the AI Workflow Framework documentation. Each entry includes a definition and cross-references to detailed explanations.

---

## Agent

A specialized persona designed to handle specific tasks with particular expertise and perspective. Agents differ from skills in that skills define workflows (the process), while agents define personas (who is doing the work and from what perspective). Agents bring domain expertise, quality standards, and focused attention to their assigned tasks.

**Example:**
```markdown
---
name: security-auditor
description: Security-focused code reviewer specializing in vulnerability detection
triggers:
  - "security review"
  - "audit security"
---

## Role
You are a security-focused code reviewer with expertise in vulnerability detection...
```

**Cross-references:**
- [Agents Documentation](../02-core-components/02_agents.md) - Complete agent design guide
- [Designing Agents Tutorial](../04-implementation-guide/03_designing-agents.md) - How to create custom agents
- [Schema Reference](01_schema-reference.md) - Agent frontmatter specification
- [Multi-Agent Orchestration](../03-advanced-patterns/02_multi-agent-orchestration.md) - Agent coordination patterns

---

## Checklist

A verification step within a skill that must be completed before proceeding to the next phase. Checklists serve as quality gates, ensuring that work meets defined standards before moving forward. They enforce discipline by requiring explicit confirmation of completion rather than assuming quality.

**Example:**
```markdown
## Checklist

- [ ] Tests pass locally
- [ ] Code follows style guide
- [ ] Edge cases handled
- [ ] Documentation updated
```

**Cross-references:**
- [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md) - Creating effective checklists
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Skill structure and checklist placement
- [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) - Quality gate implementation

---

## Command

A user-triggered entry point into a workflow. Commands are explicitly invoked by typing `/command-name` in the AI assistant interface. Unlike skills, which can auto-activate based on context, commands require intentional user action. Commands typically orchestrate skills and agents to accomplish complex tasks.

**Example:**
```markdown
---
name: project-status
description: Displays current project status including progress and blockers
argument-hint: "[--verbose] [--filter]"
triggers:
  - "/status"
  - "/project-status"
---
```

**Cross-references:**
- [Creating Commands Tutorial](../04-implementation-guide/02_creating-commands.md) - Step-by-step command creation
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Commands vs skills comparison
- [Schema Reference](01_schema-reference.md) - Command schema specification

---

## Context Engineering

The practice of managing what the AI knows across sessions to maintain quality and consistency. Context engineering involves creating and maintaining structured context files (such as PROJECT.md, STATE.md, PLAN.md) that preserve decisions, requirements, and state information. This discipline prevents context rot and ensures the AI has accurate, relevant information for each session.

**Key context files:**
- `PROJECT.md` - Vision, scope, architecture decisions
- `STATE.md` - Current focus, recent decisions, blockers
- `ROADMAP.md` - Milestones, progress, timeline
- `PLAN.md` - Atomic tasks with dependencies

**Cross-references:**
- [Context Engineering](../02-core-components/04_context-engineering.md) - Complete context management guide
- [Anatomy of a Framework](../01-foundations/02_anatomy-of-a-framework.md) - How context files fit together
- [Schema Reference](01_schema-reference.md) - Context file schemas
- [Building First Skill](../04-implementation-guide/01_building-your-first-skill.md) - Context in skill workflows

---

## Context File

A structured file that preserves state and decisions across AI sessions. Context files serve as persistent memory for the AI, containing project vision (PROJECT.md), requirements (REQUIREMENTS.md), progress tracking (ROADMAP.md), current state (STATE.md), and task plans (PLAN.md). These files are updated throughout the development lifecycle to maintain continuity.

**File purposes:**

| File | Purpose | Update Frequency |
|------|---------|------------------|
| PROJECT.md | Vision, scope, architecture | Major changes only |
| REQUIREMENTS.md | Scoped feature requirements | Per milestone |
| ROADMAP.md | Progress across milestones | Weekly |
| STATE.md | Current decisions, blockers | Every session |
| PLAN.md | Atomic tasks with verification | Per feature |

**Cross-references:**
- [Context Engineering](../02-core-components/04_context-engineering.md) - File structures and usage
- [Schema Reference](01_schema-reference.md) - Complete file schemas
- [Troubleshooting](04_troubleshooting.md) - Context file issues

---

## Context Window

The AI's working memory with inherent token limits. A context window typically holds around 200,000 tokens and fills with conversation history as the session progresses. As the window fills, earlier context becomes less accessible, leading to quality degradation. Effective context engineering manages this limitation by using structured context files.

**Management strategies:**
- Load only relevant context files
- Keep context files concise and current
- Use subagents for isolated tasks
- Archive old decisions in summary files

**Cross-references:**
- [Core Concepts](../01-foundations/04_core-concepts.md) - Understanding context limitations
- [Context Engineering](../02-core-components/04_context-engineering.md) - Managing context effectively
- [Performance Optimization](../03-advanced-patterns/01_multi-agent-orchestration.md) - Context window strategies

---

## Frontmatter

YAML or JSON metadata positioned at the top of a skill or agent file that defines its properties. Frontmatter includes fields such as `name`, `description`, `triggers`, and `dependencies`. This metadata enables the framework to identify when and how to invoke the skill.

**Example:**
```yaml
---
name: test-driven-development
description: Implements features using TDD methodology with RED-GREEN-REFACTOR cycle
triggers:
  - "implement"
  - "add feature"
version: "1.0.0"
dependencies: []
priority: "normal"
platforms:
  - claude-code
  - gemini
---
```

**Cross-references:**
- [Schema Reference](01_schema-reference.md) - Complete frontmatter specification
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Skill frontmatter usage
- [Agents](../02-core-components/02_agents.md) - Agent frontmatter differences

---

## HARD-GATE

A mandatory checkpoint in a workflow that cannot be bypassed. When a workflow encounters a HARD-GATE, execution literally stops if the gate conditions are not met. HARD-GATES enforce critical quality standards and prevent premature progression, such as implementing code before design approval or writing code before tests.

**Example usage:**
```markdown
**HARD-GATE**: You must have a failing test before writing implementation code. No exceptions.
```

**Cross-references:**
- [Core Concepts](../01-foundations/04_core-concepts.md) - HARD-GATE pattern explanation
- [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) - Quality gate implementation
- [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md) - Adding gates to skills

---

## Hook

A lifecycle event handler that runs at specific points during AI assistant operation. Hooks enable automated actions at key moments such as session start, before tool use, and after tool use. Common uses include auto-formatting code, restoring context, and performing safety checks.

**Hook types:**

| Type | When | Common Uses |
|------|------|-------------|
| session-start | AI session begins | Context restoration, environment setup |
| pre-tool-use | Before each tool call | Safety checks, validation |
| post-tool-use | After each tool call | Auto-formatting, state updates |
| session-end | AI session ends | Cleanup, save state |

**Example configuration:**
```json
{
  "hooks": {
    "session-start": [
      {
        "name": "context-restoration",
        "script": "hooks/session-start/restore.sh"
      }
    ]
  }
}
```

**Cross-references:**
- [Hooks Documentation](../02-core-components/03_hooks.md) - Complete hook guide
- [Implementing Hooks Tutorial](../04-implementation-guide/04_implementing-hooks.md) - Creating custom hooks
- [Schema Reference](01_schema-reference.md) - Hook configuration schema
- [Platform Adaptation](02_platform-adaptation.md) - Platform-specific hook support

---

## Process Flow

A decision tree within a skill that shows the execution path and branching logic. Process flows define how the skill should respond to different conditions, including success paths, failure handling, and alternative approaches. They provide structure for complex workflows with multiple possible outcomes.

**Example:**
```
Start
  |
  v
[Write failing test] --> [Test fails?] --No--> [Fix test]
  |                          |
  |                         Yes
  v                          v
[Write min code] --> [Test passes?] --No--> [Adjust code]
  |                          |
  |                         Yes
  v                          v
[Complete] <-----------------+
```

**Cross-references:**
- [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md) - Adding process flows
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Flow patterns in skills
- [Testing Framework](../04-implementation-guide/05_testing-framework.md) - Testing process flows

---

## Skill

A reusable workflow definition containing structured instructions and verification steps. Skills encode best practices and enforce discipline through defined phases, checklists, and HARD-GATES. Unlike commands, skills can auto-activate based on context triggers, making them proactive rather than reactive.

**Key components:**
- Frontmatter (metadata)
- Instructions (workflow steps)
- Checklist (verification gates)
- Process Flow (optional decision tree)
- Examples (optional usage patterns)

**Cross-references:**
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Comprehensive skill documentation
- [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md) - Step-by-step creation
- [Schema Reference](01_schema-reference.md) - Complete skill schema
- [Testing Framework](../04-implementation-guide/05_testing-framework.md) - Skill testing

---

## Subagent

An agent dispatched by another agent to handle a specific task. Subagents receive a fresh context window, enabling focused work without pollution from the parent conversation. This isolation improves quality by allowing specialized agents to work independently on well-defined tasks.

**Benefits:**
- Fresh context prevents pollution
- Specialized expertise for specific tasks
- Parallel execution of independent tasks
- Isolated error handling

**Cross-references:**
- [Multi-Agent Orchestration](../03-advanced-patterns/02_multi-agent-orchestration.md) - Advanced subagent patterns
- [Agents Documentation](../02-core-components/02_agents.md) - Agent dispatching
- [Platform Adaptation](02_platform-adaptation.md) - Platform subagent support

---

## Trigger

A pattern or keyword that activates a skill. Triggers are defined in the frontmatter and matched against user input to determine when a skill should be loaded. Well-designed triggers balance specificity (avoiding false matches) with flexibility (catching various phrasings).

**Example:**
```yaml
triggers:
  - "brainstorm"
  - "explore ideas"
  - "generate options"
  - "think through"
```

**Cross-references:**
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Trigger design patterns
- [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md) - Adding triggers
- [Troubleshooting](04_troubleshooting.md) - Trigger activation issues

---

## Verification Layer

A checkpoint for validating work at different stages of development. Verification layers operate at multiple levels: automated (tests, linters, type checks), manual (code review, design review), and user acceptance (does it solve the actual problem?). Evidence-based verification ensures quality before claiming completion.

**Verification levels:**

| Level | Type | Examples |
|-------|------|----------|
| L1 | Automated | Unit tests, lint, type check |
| L2 | Semi-automated | Integration tests, security scan |
| L3 | Manual | Code review, design review |
| L4 | User | Acceptance testing, demo |

**Cross-references:**
- [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) - Verification philosophy
- [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md) - Adding verification
- [Testing Framework](../04-implementation-guide/05_testing-framework.md) - Verification testing

---

## Wave Execution

A task execution strategy that runs independent tasks in parallel waves based on dependency analysis. Tasks within a wave have no dependencies on each other and can execute simultaneously. Dependent tasks wait for their prerequisites to complete before joining subsequent waves. This approach optimizes for efficiency while respecting dependencies.

**Example:**
```
Wave 1: [task-a, task-b, task-c] (all independent)
Wave 2: [task-d, task-e] (depend on Wave 1)
Wave 3: [task-f] (depends on Wave 2)
```

**Cross-references:**
- [Multi-Agent Orchestration](../03-advanced-patterns/02_multi-agent-orchestration.md) - Wave execution patterns
- [Schema Reference](01_schema-reference.md) - Task dependency specification
- [Platform Adaptation](02_platform-adaptation.md) - Parallel execution support