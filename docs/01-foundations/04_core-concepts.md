# Core Concepts

This document establishes the fundamental mental models and vocabulary for understanding AI workflow frameworks. All terms defined here appear in the [Glossary](../05-reference/03_glossary.md) for quick reference.

## Prerequisites

Before reading this document, you should understand:
- [What an AI Workflow Framework is](02_what-is-ai-workflow-framework.md)
- [Why you need one](03_why-you-need-one.md)

---

## 1. Context Engineering

**Context engineering** is the practice of managing what the AI knows across sessions to maintain quality and consistency.

### The Context Window Problem

AI assistants have limited "working memory" called the **context window**:

```
Context Window: 200,000 tokens (roughly 150,000 words)
```

As conversations grow longer:
- Earlier messages get compressed or forgotten
- Important decisions may be lost
- AI responses become less consistent
- Quality degrades over time

This degradation is called **context rot** - the gradual loss of coherence and consistency as the context window fills with conversation history.

### Context Files

Context engineering solves this through structured files that persist essential information across sessions:

| File | Purpose | Update Frequency |
|------|---------|-------------------|
| **PROJECT.md** | Vision, scope, architecture decisions | Rarely (major changes) |
| **REQUIREMENTS.md** | Scoped features for current milestone | Per milestone |
| **STATE.md** | Current decisions, blockers, progress | Daily or per session |
| **PLAN.md** | Atomic tasks with verification | Per feature |

These files ensure the AI always has essential context, even in new sessions.

### Context Engineering vs. Prompt Engineering

| Aspect | Prompt Engineering | Context Engineering |
|--------|-------------------|---------------------|
| Focus | Single prompt | Session persistence |
| Timeframe | Immediate | Long-running |
| Scope | One task | Entire project |
| Skill level | Basic | Advanced |
| Files | None | PROJECT.md, STATE.md, etc. |

Both are valuable, but context engineering scales to complex, long-running projects where prompt engineering alone falls short.

**Deep Dive:** See [Context Engineering](../02-core-components/04_context-engineering.md) for detailed implementation guidance.

---

## 2. Phased Workflows

A **phased workflow** is a sequential execution pattern where each phase must complete before the next begins.

### The Workflow Cycle

Most frameworks follow this pattern:

```
1. Brainstorm
   └── Understand the problem through structured questions

2. Plan
   └── Create verified implementation steps

3. Execute
   └── Implement with fresh context per task

4. Verify
   └── Run automated checks

5. Complete
   └── Archive decisions, update state
```

### Why Phases Matter

Without phases, AI jumps straight to implementation:

```
You: "Add user dashboard"
AI: *starts coding immediately*
Problem: Wrong features, wrong architecture, no plan
```

With phases:

```
You: "Add user dashboard"
Framework: Let me understand requirements first...
Framework: Now let me create a plan...
Framework: Plan approved? Now I'll implement...
Result: Correct features, consistent architecture
```

### Phase Benefits

| Benefit | Without Phases | With Phases |
|---------|----------------|-------------|
| Planning | Skipped or rushed | Required before coding |
| Verification | "I think it works" | Proven with tests |
| Quality | Inconsistent | Predictable |
| Recovery | Start over | Resume from last phase |

**Deep Dive:** See [Skills and Commands](../02-core-components/01_skills-and-commands.md) for how to implement phased workflows.

---

## 3. HARD-GATE Pattern

A **HARD-GATE** is a mandatory checkpoint in a workflow that cannot be bypassed. The workflow stops if the gate conditions are not met.

### Definition

```
> HARD-GATE: Do NOT invoke any implementation skill until design is approved
```

This is not a suggestion - it is enforced by the framework. The AI will refuse to proceed until the gate conditions are satisfied.

### HARD-GATE vs. Suggestions

| Type | Example | Enforcement |
|------|---------|-------------|
| **Suggestion** | "Consider writing tests first" | Easily skipped |
| **HARD-GATE** | "Write tests BEFORE implementing" | Workflow stops otherwise |

### Examples

**Planning Gate:**
```
> HARD-GATE: Do NOT proceed to execution until PLAN.md is approved
```

**Testing Gate:**
```
> HARD-GATE: Do NOT mark complete until all tests pass
```

**Review Gate:**
```
> HARD-GATE: Do NOT merge until code review is approved
```

### Why HARD-GATEs Work

- **Enforce discipline** - Critical steps cannot be skipped
- **Prevent premature implementation** - Planning must complete first
- **Ensure verification** - Tests must pass before completion
- **Create accountability** - Clear checkpoints for progress

---

## 4. Verification Layers

**Verification layers** are checkpoints for validating work at different stages: automated (tests), manual (review), and user acceptance.

### Three Layers

```
Layer 1: Automated Verification
├── Unit tests (npm test, pytest)
├── Linting (eslint, pylint)
├── Type checking (tsc, mypy)
└── Build verification

Layer 2: Manual Verification
├── Code review
├── Architecture review
└── Security review

Layer 3: User Acceptance
├── Does it solve the problem?
├── Does it match requirements?
└── Is it usable?
```

### Evidence Before Assertions Philosophy

Frameworks require proof before claiming success:

```
❌ Bad: "I fixed the bug, it should work now"
✅ Good: "I fixed the bug. Evidence: npm test passes, manual test confirms fix"
```

This philosophy means:
- Never claim success without supporting evidence
- Verification commands must run and pass
- Test results, lint output, and build status are required

### The Cost of Unverified Work

| Scenario | Unverified | Verified |
|----------|-----------|----------|
| Bug fix | "Seems fixed" | Tests pass, no regression |
| Feature | "It works on my machine" | CI passes, deployed correctly |
| Refactor | "Nothing broke" | All tests pass, coverage maintained |
| Release | "Should be fine" | All checks pass, changelog updated |

**Deep Dive:** See [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) for advanced verification strategies.

---

## 5. Subagent Orchestration

**Subagent orchestration** is the practice of dispatching specialized agents to handle specific tasks, each with fresh context windows.

### Why Use Subagents?

Main context window fills with conversation history. Subagents get fresh contexts:

```
Main Agent (200k tokens used, quality degrading)
├── Research Agent (fresh 200k tokens)
├── Planning Agent (fresh 200k tokens)
└── Execution Agent (fresh 200k tokens)
```

### Task Specialization

Different agents have different roles and expertise:

| Agent Type | Responsibility | Focus |
|------------|---------------|-------|
| **Research** | Gather information, understand requirements | Discovery |
| **Planning** | Create implementation steps | Strategy |
| **Execution** | Write code, make changes | Implementation |
| **Verification** | Run tests, validate output | Quality |
| **Review** | Check quality, suggest improvements | Assessment |

### Benefits of Subagent Orchestration

| Benefit | Description |
|---------|-------------|
| **Fresh context** | No conversation pollution from earlier messages |
| **Specialized focus** | Agent optimized for one task type |
| **Quality isolation** | Review agents catch issues execution agents miss |
| **Parallel execution** | Independent tasks run simultaneously |
| **Clear boundaries** | Each agent has explicit responsibilities |

### When to Dispatch Subagents

Use subagents when:
- Task requires specialized expertise (security review, performance optimization)
- Main context is becoming crowded
- Task is independent and can run in parallel
- Quality review is needed before proceeding

**Deep Dive:** See [Multi-Agent Orchestration](../03-advanced-patterns/02_multi-agent-orchestration.md) for advanced patterns.

---

## 6. State Management

**State management** preserves decisions, progress, and context across AI sessions using structured files.

### State Files Structure

```
STATE.md
├── Current milestone
├── Decisions made (with rationale)
├── Blockers (what's preventing progress)
├── Next steps (what to do next)
└── Last updated timestamp
```

### Recovery From Interrupted Work

Without state management:
```
Session 1: Working on feature, session ends unexpectedly
Session 2: "What was I doing?" No context, must restart
```

With state management:
```
Session 1: Working on feature, session ends
           STATE.md updated with progress
Session 2: Read STATE.md, continue exactly where stopped
           Zero context loss
```

### Anti-Patterns to Avoid

| Anti-Pattern | Problem | Solution |
|--------------|---------|----------|
| **Overly long files** | Context dilution, AI misses important info | Keep files focused and concise |
| **Stale information** | Misleading context, wrong decisions | Update regularly, remove outdated info |
| **Missing decisions** | AI forgets choices, makes contradicting decisions | Record all decisions with rationale |
| **Incomplete state** | Can't recover work, must restart | Complete all required fields |
| **Mixed concerns** | Files become dumping grounds | Separate by purpose (PROJECT.md vs STATE.md) |

### State File Best Practices

1. **Update after each session** - Don't let state go stale
2. **Record rationale** - Not just what, but why
3. **Track blockers** - What's preventing progress
4. **Keep current** - Archive old info, keep active info visible
5. **Be specific** - "Working on auth" vs "Implementing OAuth2 refresh token flow"

---

## 7. Skill Activation and Discovery

**Skill activation** is how AI assistants find and apply the right skills based on context and user requests. Understanding this process helps you design skills that are discovered and triggered correctly.

### How Skills Trigger

Skills activate through several mechanisms:

| Trigger Type | Mechanism | Example |
|--------------|-----------|---------|
| **Explicit invocation** | User types command directly | `/plan`, `/brainstorm`, `/tdd` |
| **Description matching** | AI matches skill description to task | "implement a feature" triggers execution skill |
| **Context detection** | AI recognizes situation from context | Error messages trigger debugging skill |
| **Skill chaining** | One skill calls another | Planning skill calls execution skill |

### Description Matching (CSO Patterns)

**Claude Search Optimization (CSO)** is the practice of writing skill descriptions so the AI can find and apply them correctly. The description is critical because it's the primary way the AI decides which skill to use.

**The Critical Rule: Description = When to Use, NOT What It Does**

```
# BAD: Summarizes workflow - AI may follow this instead of reading full skill
description: Use when executing plans - dispatches subagent per task with code review

# GOOD: Just triggering conditions, no workflow summary
description: Use when executing implementation plans with independent tasks
```

**Why this matters:** When descriptions summarize workflow, the AI may follow the abbreviated version instead of reading the full skill content. This leads to incomplete execution.

### Effective Description Patterns

```yaml
# Pattern 1: Triggering conditions
description: Use when implementing any feature or bugfix, before writing implementation code

# Pattern 2: Problem symptoms
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# Pattern 3: Technology-specific triggers
description: Use when using React Router and handling authentication redirects

# Pattern 4: Contextual triggers
description: Use when a major project step has been completed and needs review
```

### What to Include in Descriptions

| Include | Avoid |
|---------|-------|
| Triggering conditions ("when...") | Workflow steps ("first do this, then...") |
| Specific symptoms ("tests flaky", "race condition") | Vague triggers ("for async") |
| Technology names when skill is tech-specific | Technology names for general skills |
| Problem descriptions, not solution summaries | Process flow descriptions |

### Skill Priority When Multiple Apply

When multiple skills could apply, the AI uses several factors to choose:

| Factor | How It Works |
|--------|--------------|
| **Description match quality** | How well the description matches the current task |
| **Specificity** | More specific skills trump general ones |
| **Keyword presence** | Error messages, symptoms, tool names in context |
| **Explicit reference** | Skills explicitly referenced take priority |

**Design Implications:**

1. **Be specific in descriptions** - Vague skills get skipped in favor of specific ones
2. **Use symptom keywords** - Include error messages, conditions, and symptoms
3. **Consider overlap** - If two skills overlap, one should be more specific
4. **Use technology explicitly** - When skill is tech-specific, say so in the description

### Real-World Example from Superpowers

```yaml
# From superpowers/skills/executing-plans/SKILL.md
---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---
```

This description:
- Uses "Use when..." pattern
- Specifies triggering condition (having a written plan)
- Implies context (separate session with checkpoints)
- Doesn't summarize the workflow steps

**Deep Dive:** See [Skills and Commands](../02-core-components/01_skills-and-commands.md) for detailed skill design patterns and CSO optimization techniques.

---

## Summary: The Seven Concepts

These seven concepts form the foundation of all AI workflow frameworks:

| Concept | What It Solves | Key Practice |
|---------|----------------|--------------|
| **Context Engineering** | Lost decisions across sessions | Persist essential info in files |
| **Phased Workflows** | Premature implementation | Sequential phases with gates |
| **HARD-GATEs** | Skipped critical steps | Mandatory checkpoints |
| **Verification Layers** | Unverified work claims | Evidence before assertions |
| **Subagent Orchestration** | Context window pollution | Fresh contexts for tasks |
| **State Management** | Cannot resume work | Structured state files |
| **Skill Activation** | Wrong skills applied to tasks | Description matching (CSO) |

Understanding these concepts makes everything else in framework development logical and predictable.

---

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/03_glossary.md):

- **Context Engineering** - Managing what the AI knows across sessions
- **Context Window** - The AI's working memory with token limits
- **Phased Workflow** - Sequential execution pattern
- **HARD-GATE** - Mandatory checkpoint that cannot be bypassed
- **Verification Layer** - Checkpoint for validating work
- **Subagent** - Agent dispatched by another agent
- **State Management** - Preserving decisions across sessions
- **Skill Activation** - How AI platforms discover and load skills based on context
- **CSO (Claude Search Optimization)** - Writing descriptions for optimal skill discovery
- **Skill Activation** - How AI platforms discover and load appropriate skills
- **CSO** - Claude Search Optimization; writing descriptions for skill discovery

---

**Next:** [Anatomy of a Framework](05_anatomy-of-a-framework.md) - Visual overview of how components interact

**See Also:**
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Deep dive on workflow definitions
- [Context Engineering](../02-core-components/04_context-engineering.md) - Deep dive on context files
- [Glossary](../05-reference/03_glossary.md) - Term definitions