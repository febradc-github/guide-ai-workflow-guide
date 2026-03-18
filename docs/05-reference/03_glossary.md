# Glossary

This glossary defines key terminology used throughout the AI Workflow Framework documentation. Each entry includes a definition and links to detailed explanations.

---

## Agent

A specialized persona designed to handle specific tasks with particular expertise and perspective. Agents differ from skills in that skills define workflows (the process), while agents define personas (who is doing the work and from what perspective). Agents bring domain expertise, quality standards, and focused attention to their assigned tasks.

**See also:** [Agents](../02-core-components/agents.md) - Deep dive into agent design and usage

---

## Checklist

A verification step within a skill that must be completed before proceeding to the next phase. Checklists serve as quality gates, ensuring that work meets defined standards before moving forward. They enforce discipline by requiring explicit confirmation of completion rather than assuming quality.

**See also:** [Building Your First Skill](../04-implementation-guide/building-your-first-skill.md) - How to create checklists in skills

---

## Command

A user-triggered entry point into a workflow. Commands are explicitly invoked by typing `/command-name` in the AI assistant interface. Unlike skills, which can auto-activate based on context, commands require intentional user action. Commands typically orchestrate skills and agents to accomplish complex tasks.

**See also:** [Creating Commands](../04-implementation-guide/creating-commands.md) - Guide to creating commands

---

## Context Engineering

The practice of managing what the AI knows across sessions to maintain quality and consistency. Context engineering involves creating and maintaining structured context files (such as PROJECT.md, STATE.md, PLAN.md) that preserve decisions, requirements, and state information. This discipline prevents context rot and ensures the AI has accurate, relevant information for each session.

**See also:** [Context Engineering](../02-core-components/context-engineering.md) - Deep dive into context management

---

## Context File

A structured file that preserves state and decisions across AI sessions. Context files serve as persistent memory for the AI, containing project vision (PROJECT.md), requirements (REQUIREMENTS.md), progress tracking (ROADMAP.md), current state (STATE.md), and task plans (PLAN.md). These files are updated throughout the development lifecycle to maintain continuity.

**See also:** [Context Engineering](../02-core-components/context-engineering.md) - Context file structures and usage

---

## Context Window

The AI's working memory with inherent token limits. A context window typically holds around 200,000 tokens and fills with conversation history as the session progresses. As the window fills, earlier context becomes less accessible, leading to quality degradation. Effective context engineering manages this limitation by using structured context files.

**See also:** [Core Concepts](../01-foundations/core-concepts.md) - Understanding context limitations

---

## Frontmatter

YAML or JSON metadata positioned at the top of a skill file that defines its properties. Frontmatter includes fields such as `name`, `description`, `triggers`, and `dependencies`. This metadata enables the framework to identify when and how to invoke the skill.

**See also:** [Schema Reference](01_schema-reference.md) - Complete frontmatter specification

---

## HARD-GATE

A mandatory checkpoint in a workflow that cannot be bypassed. When a workflow encounters a HARD-GATE, execution literally stops if the gate conditions are not met. HARD-GATES enforce critical quality standards and prevent premature progression, such as implementing code before design approval.

**See also:** [Core Concepts](../01-foundations/04_core-concepts.md) - HARD-GATE pattern explanation

---

## Hook

A lifecycle event handler that runs at specific points during AI assistant operation. Hooks enable automated actions at key moments such as session start, before tool use, and after tool use. Common uses include auto-formatting code, restoring context, and performing safety checks.

**See also:** [Hooks](../02-core-components/hooks.md) - Hook types and configuration

---

## Process Flow

A decision tree within a skill that shows the execution path and branching logic. Process flows define how the skill should respond to different conditions, including success paths, failure handling, and alternative approaches. They provide structure for complex workflows with multiple possible outcomes.

**See also:** [Building Your First Skill](../04-implementation-guide/building-your-first-skill.md) - Adding process flows to skills

---

## Skill

A reusable workflow definition containing structured instructions and verification steps. Skills encode best practices and enforce discipline through defined phases, checklists, and HARD-GATES. Unlike commands, skills can auto-activate based on context triggers, making them proactive rather than reactive.

**See also:** [Skills and Commands](../02-core-components/skills-and-commands.md) - Comprehensive skill documentation

---

## Subagent

An agent dispatched by another agent to handle a specific task. Subagents receive a fresh context window, enabling focused work without pollution from the parent conversation. This isolation improves quality by allowing specialized agents to work independently on well-defined tasks.

**See also:** [Multi-Agent Orchestration](../03-advanced-patterns/multi-agent-orchestration.md) - Advanced subagent patterns

---

## Verification Layer

A checkpoint for validating work at different stages of development. Verification layers operate at multiple levels: automated (tests, linters, type checks), manual (code review, design review), and user acceptance (does it solve the actual problem?). Evidence-based verification ensures quality before claiming completion.

**See also:** [Verification Patterns](../03-advanced-patterns/verification-patterns.md) - Verification philosophy and patterns

---

## Wave Execution

A task execution strategy that runs independent tasks in parallel waves based on dependency analysis. Tasks within a wave have no dependencies on each other and can execute simultaneously. Dependent tasks wait for their prerequisites to complete before joining subsequent waves. This approach optimizes for efficiency while respecting dependencies.

**See also:** [Multi-Agent Orchestration](../03-advanced-patterns/multi-agent-orchestration.md) - Wave execution deep dive