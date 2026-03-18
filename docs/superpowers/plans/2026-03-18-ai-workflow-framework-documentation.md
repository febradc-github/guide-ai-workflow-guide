# AI Workflow Framework Documentation Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create comprehensive documentation teaching beginners how to create AI workflow frameworks, structured in progressive learning sections.

**Architecture:** 5-section documentation structure (Foundations → Core Components → Advanced Patterns → Implementation Guide → Reference) with cross-references, prerequisites, and glossary for beginner accessibility.

**Tech Stack:** Markdown documentation with examples drawn from GSD (github.com/gsd-build/get-shit-done) and Superpowers (github.com/obra/superpowers) frameworks.

---

## File Structure

```
docs/
├── 01-foundations/
│   ├── prerequisites.md        # Setup requirements
│   ├── what-is-ai-workflow-framework.md
│   ├── why-you-need-one.md
│   ├── core-concepts.md
│   └── anatomy-of-a-framework.md
├── 02-core-components/
│   ├── skills-and-commands.md
│   ├── agents.md
│   ├── hooks.md
│   └── context-engineering.md
├── 03-advanced-patterns/
│   ├── testing-frameworks.md
│   ├── multi-agent-orchestration.md
│   ├── verification-patterns.md
│   └── integration-patterns.md
├── 04-implementation-guide/
│   ├── building-your-first-skill.md
│   ├── creating-commands.md
│   ├── designing-agents.md
│   ├── implementing-hooks.md
│   └── testing-your-framework.md
├── 05-reference/
│   ├── schema-reference.md
│   ├── platform-adaptation.md
│   ├── glossary.md
│   └── troubleshooting.md
└── README.md                   # Navigation index
```

---

## Chunk 1: Foundation Documents

### Task 1: Create prerequisites.md

**Files:**
- Create: `docs/01-foundations/prerequisites.md`

- [ ] **Step 1: Create directory structure**

```bash
mkdir -p docs/01-foundations docs/02-core-components docs/03-advanced-patterns docs/04-implementation-guide docs/05-reference
```

- [ ] **Step 2: Write prerequisites.md**

Create file with content covering:
- Required knowledge (basic programming, CLI, git)
- Required tools (Node.js 18+/Python 3.9+, Git, AI platform)
- Required accounts
- Setup verification commands
- What you don't need (AI/ML experience, framework experience)

```markdown
# Prerequisites

Before diving into this documentation, ensure you have the following setup complete.

## Required Knowledge

This documentation assumes you have:

- **Basic programming knowledge** - Variables, functions, conditionals in any language
- **Command line familiarity** - Navigating directories, running commands
- **Git fundamentals** - Clone, commit, push, pull operations

If you're new to programming entirely, consider completing a basic programming course first.

## Required Tools

Ensure these tools are installed:

| Tool | Minimum Version | Verification Command |
|------|-----------------|---------------------|
| Node.js | 18.x | `node --version` |
| Git | 2.x | `git --version` |
| Text Editor | Any | - |

> **Note:** Python 3.9+ can substitute for Node.js if you prefer Python-based tooling.

## AI Coding Assistant

You'll need access to an AI coding assistant platform:

- **Claude Code** - Anthropic's CLI for Claude
- **Gemini CLI** - Google's Gemini command line interface
- **Cursor** - AI-powered code editor
- **Codex** - OpenAI's coding assistant

Choose one based on your preferences and access. Platform-specific setup instructions are in [Platform Adaptation](../05-reference/platform-adaptation.md).

## Verifying Your Setup

Run these commands to verify your environment:

```bash
# Check Node.js
node --version
# Expected: v18.x.x or higher

# Check Git
git --version
# Expected: git version 2.x.x

# Check your AI platform (example for Claude Code)
claude --version
# Expected: claude-code version x.x.x
```

## What You Don't Need

This documentation does NOT require:

- Prior AI/ML experience
- Framework development experience
- Advanced programming skills
- Knowledge of specific programming languages

We explain every concept from scratch.

## How to Use This Documentation

### For Complete Beginners

Read the documentation in order:

1. Start with [What is an AI Workflow Framework?](what-is-ai-workflow-framework.md)
2. Continue through each foundations document
3. Move to Core Components after completing Foundations
4. Implementation Guide comes after understanding Core Components

### For Experienced Developers

Jump to what you need:

- Need reference? Go to [Reference](../05-reference/)
- Building a framework? Go to [Implementation Guide](../04-implementation-guide/)
- Looking up a term? Go to [Glossary](../05-reference/glossary.md)

### Cross-Reference Conventions

Throughout this documentation:

- `[Link text](./path/to/file.md)` - Links to related topics
- **Bold terms** - Defined in the [Glossary](../05-reference/glossary.md)
- `code blocks` - Commands, code, or file paths
- > Note boxes - Important information or tips

---

**Next:** [What is an AI Workflow Framework?](what-is-ai-workflow-framework.md)
```

- [ ] **Step 3: Verify file structure**

Run: `ls -la docs/01-foundations/`
Expected: Directory exists with prerequisites.md

- [ ] **Step 4: Commit**

```bash
git add docs/01-foundations/prerequisites.md
git commit -m "docs: add prerequisites.md to foundations section

Explains required knowledge, tools, and setup before starting
the documentation. Includes verification commands and navigation
guide for different reader types.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 2: Create what-is-ai-workflow-framework.md

**Files:**
- Create: `docs/01-foundations/what-is-ai-workflow-framework.md`

- [ ] **Step 1: Write the document**

Create content covering:
- Definition of AI workflow frameworks
- The problem of "vibecoding"
- Context rot explanation
- Evolution from simple prompts to frameworks
- Context engineering vs. prompt engineering

```markdown
# What is an AI Workflow Framework?

An AI workflow framework is a structured system for organizing how AI coding assistants work. Instead of asking an AI to "just do something," you run a defined workflow that guides the AI through specific phases with verification checkpoints.

## The Problem: Vibecoding

"Vibecoding" refers to ad-hoc prompting where you ask an AI to do something without structure:

```
You: "Fix the login bug"
AI: *makes changes*
You: "Did it work?"
AI: "I think so?"
You: *tests manually*
Result: Maybe fixed, maybe broke something else
```

This approach has several problems:

| Problem | Impact |
|---------|--------|
| Inconsistent results | Same prompt produces different code each time |
| Lost context | AI forgets decisions from previous sessions |
| No verification | Changes aren't tested before claiming success |
| Team friction | No shared standard for how AI should work |

### Context Rot

As conversations with AI assistants grow longer, the quality of responses degrades. This is called **context rot**:

1. The AI's context window fills with conversation history
2. Earlier instructions get diluted or forgotten
3. The AI makes decisions that contradict earlier choices
4. Code quality decreases over time

A workflow framework combats context rot by:
- Structuring what information persists across sessions
- Defining clear phases that reset or refresh context
- Using specialized agents for focused tasks

## From Prompts to Workflows

The evolution looks like this:

| Stage | Approach | Characteristics |
|-------|----------|-----------------|
| 1. Ad-hoc prompting | "Do X" | No structure, unpredictable |
| 2. Prompt engineering | Crafted prompts | Better inputs, still ad-hoc |
| 3. Context engineering | Structured context | Persistent state, but manual |
| 4. Workflow frameworks | Defined workflows | Phases, verification, automation |

**Context engineering** is the practice of managing what the AI knows across sessions. **Prompt engineering** is crafting individual prompts for better outputs. They're related but different:

- Prompt engineering: "How do I ask this question better?"
- Context engineering: "What information should the AI always have?"

## The Workflow Approach

Instead of "fix the login bug," a workflow approach looks like:

```
1. Brainstorm: Understand the bug through structured questions
2. Plan: Create a verified implementation plan
3. Execute: Implement with fresh context per task
4. Verify: Run tests and checks automatically
5. Complete: Archive decisions and move on
```

Each phase has:
- **Clear entry criteria** - What must be true before starting
- **Defined outputs** - What the phase produces
- **Verification checkpoints** - How to confirm success
- **HARD-GATEs** - Mandatory stops that can't be bypassed

### HARD-GATE Pattern

A **HARD-GATE** is a mandatory checkpoint in a workflow. The workflow literally stops if the gate conditions are not met:

```
> HARD-GATE: Do NOT invoke any implementation skill until design is approved
```

This isn't a suggestion - it's enforced by the framework. The AI will refuse to write implementation code until the design document passes review.

## What a Framework Provides

| Capability | Without Framework | With Framework |
|------------|------------------|----------------|
| Consistency | Varies by session | Predictable patterns |
| Context preservation | Lost between sessions | Persistent state files |
| Verification | Manual testing | Automated checks |
| Team collaboration | Individual preferences | Shared standards |
| Recovery | Start over | Resume from last state |

## Real Examples

Two production frameworks illustrate these concepts:

### Get Shit Done (GSD)

A spec-driven development framework that implements:
- Context engineering files (PROJECT.md, REQUIREMENTS.md, STATE.md)
- Multi-agent orchestration for fresh contexts
- Wave execution for parallel/sequential tasks
- Six-phase workflow: Initialize → Discuss → Plan → Execute → Verify → Complete

### Superpowers

An agentic skills framework implementing:
- Mandatory sequential phases (brainstorm → worktree → plan → execute → review)
- Test-driven development enforcement
- Evidence-based verification (claim nothing without proof)
- Subagent-driven development for quality isolation

## Key Takeaway

An AI workflow framework transforms AI coding from ad-hoc, unpredictable interactions into a structured, reliable process. It's the difference between "hope it works" and "verified, documented, tested."

---

**Prerequisites:** None (this is the starting point)

**Next:** [Why You Need One](why-you-need-one.md)

**See Also:**
- [Core Concepts](core-concepts.md) - Deep dive into the building blocks
- [Anatomy of a Framework](anatomy-of-a-framework.md) - Visual overview
```

- [ ] **Step 2: Commit**

```bash
git add docs/01-foundations/what-is-ai-workflow-framework.md
git commit -m "docs: add what-is-ai-workflow-framework.md

Defines AI workflow frameworks, explains vibecoding problems,
context rot, and the evolution from prompts to workflows.
Introduces HARD-GATE pattern with real examples from GSD and Superpowers.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 3: Create why-you-need-one.md

**Files:**
- Create: `docs/01-foundations/why-you-need-one.md`

- [ ] **Step 1: Write the document**

```markdown
# Why You Need an AI Workflow Framework

Understanding the problem helps appreciate the solution. This document explains the pain points of unstructured AI development and when frameworks provide the most value.

## Pain Points Without Structure

### Inconsistent Code Quality

Without a framework, the same prompt produces different code each time:

```
Day 1: "Add user authentication"
Result: JWT-based auth with refresh tokens

Day 5: "Add admin authentication"
Result: Session-based auth with cookies

Problem: Two incompatible auth systems in one codebase
```

A framework enforces patterns so auth works consistently across features.

### Lost Context Between Sessions

AI assistants don't remember previous conversations. Each session starts fresh:

```
Session 1: You discuss architecture decisions
Session 2: AI suggests contradicting decisions
Session 3: You repeat explanations from Session 1
```

Context files (PROJECT.md, STATE.md) preserve decisions so every session has the same context.

### Debugging AI-Generated Code

When AI writes code that breaks, debugging is painful:

```
You: "This doesn't work"
AI: "Let me try a different approach"
*changes something else*
AI: "Is it working now?"
You: "No, and you broke something else"
```

Frameworks require verification before claiming success:

```
> Verify: Run `npm test` and confirm all tests pass
> Verify: Run `npm run lint` and confirm no errors
```

### Team Collaboration Challenges

When each team member prompts differently:

```
Developer A: Uses TDD workflow
Developer B: Asks for code directly
Developer C: Skips testing entirely

Result: Inconsistent codebase, difficult code reviews
```

A framework provides shared standards everyone follows.

## Benefits Frameworks Provide

### Consistency and Predictability

| Aspect | Without Framework | With Framework |
|--------|-------------------|----------------|
| Auth implementation | Varies by developer | Follows defined pattern |
| Test coverage | Random | Enforced by workflow |
| Code review | Ad-hoc comments | Structured checklist |

### Quality Preservation Across Sessions

Context files ensure quality doesn't degrade:

```
PROJECT.md      - Vision and scope (doesn't change often)
REQUIREMENTS.md - What we're building (scoped features)
STATE.md        - Current decisions and blockers
```

Each session reads these files and continues with full context.

### Maintainability and Debugging

When issues arise, the framework provides:

- **Traceability** - Every change links to a verified plan
- **Isolation** - Subagents have focused contexts, easier to debug
- **Recovery** - STATE.md captures where work stopped

### Team-Wide Standards

Shared frameworks mean:

- Code reviews use the same checklist
- Features follow the same workflow
- Everyone uses the same verification commands
- New team members ramp up faster

## When Frameworks Help

| Scenario | Framework Value |
|----------|-----------------|
| Solo developer, small project | Low - overhead exceeds benefit |
| Team of 3+ | High - shared standards critical |
| Long-running project (months) | High - context preservation essential |
| Complex multi-feature work | High - coordination benefits |
| Quick prototype | Low - framework may slow you down |
| Production codebase | High - quality enforcement valuable |

### The Overkill Threshold

Don't use a framework when:

- Project is under 1 week of work
- Single developer who remembers everything
- Throwaway prototype
- Exploratory spike

Do use a framework when:

- Project spans multiple sessions
- Multiple developers involved
- Production code with tests
- Complex features with dependencies

## Real-World Scenarios

### Scenario 1: Feature Development

**Without framework:**
```
Developer: "Add password reset"
AI: *implements*
Developer: "Did you add tests?"
AI: "No, want me to?"
Developer: "Yes"
AI: *adds tests*
Developer: "The tests fail"
AI: "Let me fix that"
*cycle continues*
```

**With framework:**
```
Developer: "/feature password-reset"
Framework: Running brainstorming skill...
Framework: Plan created, running tests...
Framework: Tests pass. Commit created.
Developer: Done in 1/3 the time.
```

### Scenario 2: Bug Fix

**Without framework:**
```
Developer: "Fix the login bug"
AI: *makes changes*
*bug "fixed" but broke registration*
Developer: "You broke registration"
AI: "Sorry, let me fix that"
*registration fixed but broke password reset*
```

**With framework:**
```
Developer: "/fix login-bug"
Framework: Running debugging skill...
Framework: Isolated root cause
Framework: Implemented fix
Framework: All tests pass
Framework: No regressions detected
```

### Scenario 3: Team Handoff

**Without framework:**
```
Developer A leaves project
Developer B asks: "What were you working on?"
Developer A: "Uh, check the commit history"
Developer B spends days understanding context
```

**With framework:**
```
Developer B reads STATE.md
Developer B reads PROJECT.md
Developer B continues from exact stopping point
Zero context loss
```

## Key Takeaway

Frameworks are an investment. They add structure overhead but pay dividends in consistency, quality, and team coordination. The larger the project and team, the greater the return on that investment.

---

**Prerequisites:** [What is an AI Workflow Framework?](what-is-ai-workflow-framework.md)

**Next:** [Core Concepts](core-concepts.md)

**See Also:**
- [Anatomy of a Framework](anatomy-of-a-framework.md) - Components that solve these problems
```

- [ ] **Step 2: Commit**

```bash
git add docs/01-foundations/why-you-need-one.md
git commit -m "docs: add why-you-need-one.md

Explains pain points of unstructured AI development, benefits
frameworks provide, and when frameworks are worth the overhead.
Includes real-world scenarios with and without frameworks.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 4: Create core-concepts.md

**Files:**
- Create: `docs/01-foundations/core-concepts.md`

- [ ] **Step 1: Write the document**

```markdown
# Core Concepts

This document establishes the fundamental mental models and vocabulary for understanding AI workflow frameworks. All terms defined here appear in the [Glossary](../05-reference/glossary.md) for quick reference.

## 1. Context Engineering

**Context engineering** is the practice of managing what the AI knows across sessions to maintain quality and consistency.

### The Context Problem

AI assistants have limited "working memory" called the **context window**:

```
Context Window: 200,000 tokens (roughly 150,000 words)
```

As conversations grow longer:
- Earlier messages get compressed or forgotten
- Important decisions may be lost
- AI responses become less consistent

### Managing Context

Context engineering solves this through structured files:

| File | Purpose |
|------|---------|
| PROJECT.md | Vision, scope, architecture decisions |
| REQUIREMENTS.md | Scoped features for current milestone |
| STATE.md | Current decisions, blockers, progress |
| PLAN.md | Atomic tasks with verification |

These files persist across sessions, ensuring the AI always has essential context.

### Context Engineering vs. Prompt Engineering

| Aspect | Prompt Engineering | Context Engineering |
|--------|-------------------|---------------------|
| Focus | Single prompt | Session persistence |
| Timeframe | Immediate | Long-running |
| Scope | One task | Entire project |
| Skill level | Basic | Advanced |

Both are valuable, but context engineering scales to complex projects.

## 2. Phased Workflows

A **phased workflow** is a sequential execution pattern where each phase must complete before the next begins.

### The Workflow Cycle

Most frameworks follow this pattern:

```
1. Brainstorm
   └── Understand the problem through questions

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

### HARD-GATE Pattern

A **HARD-GATE** is a mandatory checkpoint that cannot be bypassed. The workflow stops if conditions aren't met.

```
> HARD-GATE: Do NOT invoke any implementation skill until design is approved
```

This is different from a suggestion:

| Type | Example | Enforcement |
|------|---------|-------------|
| Suggestion | "Consider writing tests first" | Easily skipped |
| HARD-GATE | "Write tests BEFORE implementing" | Workflow stops otherwise |

## 3. Verification Layers

**Verification layers** are checkpoints for validating work at different stages.

### Three Layers

```
Layer 1: Automated
├── Unit tests (npm test, pytest)
├── Linting (eslint, pylint)
├── Type checking (tsc, mypy)
└── Build verification

Layer 2: Manual
├── Code review
├── Architecture review
└── Security review

Layer 3: User Acceptance
├── Does it solve the problem?
├── Does it match requirements?
└── Is it usable?
```

### Evidence Before Assertions

Frameworks require proof before claiming success:

```
❌ Bad: "I fixed the bug, it should work now"
✅ Good: "I fixed the bug. Verify: npm test passes, manual test confirms fix"
```

### The Cost of Unverified Work

| Scenario | Unverified | Verified |
|----------|-----------|----------|
| Bug fix | "Seems fixed" | Tests pass, no regression |
| Feature | "It works on my machine" | CI passes, deployed correctly |
| Refactor | "Nothing broke" | All tests pass, coverage maintained |

## 4. Subagent Orchestration

**Subagent orchestration** is the practice of dispatching specialized agents to handle specific tasks, each with fresh context windows.

### Why Use Subagents?

Main context window fills with conversation history. Subagents get fresh contexts:

```
Main Agent (200k tokens used)
├── Research Agent (fresh 200k)
├── Planning Agent (fresh 200k)
└── Execution Agent (fresh 200k)
```

### Task Specialization

Different agents have different roles:

| Agent Type | Responsibility |
|------------|---------------|
| Research | Gather information, understand requirements |
| Planning | Create implementation steps |
| Execution | Write code, make changes |
| Verification | Run tests, validate output |
| Review | Check quality, suggest improvements |

### Benefits

- **Fresh context** - No conversation pollution
- **Specialized focus** - Agent optimized for one task type
- **Quality isolation** - Review agents catch issues
- **Parallel execution** - Independent tasks run simultaneously

## 5. State Management

**State management** preserves decisions, progress, and context across AI sessions using structured files.

### State Files

```
STATE.md
├── Current milestone
├── Decisions made
├── Blockers
├── Next steps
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
Session 2: Read STATE.md, continue exactly where stopped
```

### Anti-Patterns to Avoid

| Anti-Pattern | Problem | Solution |
|--------------|---------|----------|
| Overly long files | Context dilution | Keep files focused |
| Stale information | Misleading context | Update regularly |
| Missing decisions | AI forgets choices | Record all decisions |
| Incomplete state | Can't recover work | Complete all fields |

## 6. Skills and Commands

**Skills** are reusable workflow definitions. **Commands** are user-triggered entry points.

### Skill Anatomy

```markdown
---
name: brainstorming
description: Turn ideas into designs through questions
triggers:
  - "brainstorm"
  - "I want to create"
---

## Instructions
[Workflow steps with HARD-GATEs]

## Checklist
- [ ] Requirements understood
- [ ] Design approved
```

### Skill vs. Command

| Aspect | Skill | Command |
|--------|-------|---------|
| Trigger | Automatic (context-based) | Manual (user types `/command`) |
| Scope | Workflow | Single action |
| Example | `brainstorming` skill | `/status` command |

## Key Takeaway

These six concepts form the foundation of all AI workflow frameworks:

1. **Context Engineering** - Manage what the AI knows
2. **Phased Workflows** - Structure execution顺序
3. **HARD-GATEs** - Enforce mandatory checkpoints
4. **Verification Layers** - Prove work before claiming success
5. **Subagent Orchestration** - Use fresh contexts for quality
6. **State Management** - Persist across sessions

Understanding these concepts makes everything else in framework development logical and predictable.

---

**Prerequisites:** [What is an AI Workflow Framework?](what-is-ai-workflow-framework.md), [Why You Need One](why-you-need-one.md)

**Next:** [Anatomy of a Framework](anatomy-of-a-framework.md)

**See Also:**
- [Skills and Commands](../02-core-components/skills-and-commands.md) - Deep dive
- [Context Engineering](../02-core-components/context-engineering.md) - Deep dive
- [Glossary](../05-reference/glossary.md) - Term definitions
```

- [ ] **Step 2: Commit**

```bash
git add docs/01-foundations/core-concepts.md
git commit -m "docs: add core-concepts.md

Defines six fundamental concepts: context engineering,
phased workflows, HARD-GATEs, verification layers,
subagent orchestration, and state management. Each concept
includes definitions, examples, and anti-patterns.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 5: Create anatomy-of-a-framework.md

**Files:**
- Create: `docs/01-foundations/anatomy-of-a-framework.md`

- [ ] **Step 1: Write the document**

```markdown
# Anatomy of a Framework

This document provides a visual and structural overview of how framework components interact. Understanding this anatomy helps you reason about framework design and debugging.

## Framework Components

A complete AI workflow framework consists of five main components:

```
┌─────────────────────────────────────────────────────────────┐
│                     AI Workflow Framework                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Skills     │  │   Commands   │  │   Agents     │       │
│  │   (Workflows)│  │   (Triggers) │  │   (Personas) │       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘       │
│         │                 │                  │               │
│         └─────────────────┼──────────────────┘               │
│                           │                                  │
│                    ┌──────▼───────┐                          │
│                    │    Hooks     │                          │
│                    │  (Lifecycle) │                          │
│                    └──────┬───────┘                          │
│                           │                                  │
│                    ┌──────▼───────┐                          │
│                    │ Context Files│                          │
│                    │   (State)    │                          │
│                    └──────────────┘                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Component Overview

| Component | Purpose | Analogy |
|-----------|---------|---------|
| **Skills** | Define workflows | Recipes in a cookbook |
| **Commands** | User entry points | Menu items to order |
| **Agents** | Specialized personas | Expert consultants |
| **Hooks** | Lifecycle handlers | Automated checks |
| **Context Files** | Persist state | Project notebook |

## Skills (Workflow Definitions)

Skills define reusable workflows. Each skill specifies:

```markdown
---
name: verification-before-completion
description: Verify work before claiming completion
triggers:
  - "complete"
  - "done"
---

## HARD-GATE
Do NOT mark work complete until verification passes.

## Checklist
- [ ] All tests pass
- [ ] Linting passes
- [ ] Code review approved
- [ ] Documentation updated
```

### When Skills Activate

Skills can trigger automatically based on context:

```
User: "I'm done with the feature"
Framework: Detects "done" keyword → activates verification-before-completion skill
```

Or manually via commands:

```
User: /verify
Framework: Activates verification skill explicitly
```

## Commands (User Triggers)

Commands are explicit entry points users invoke:

```
/status     - Show current project state
/plan       - Create implementation plan
/verify     - Run verification checks
/review     - Request code review
```

### Command Anatomy

```json
{
  "name": "status",
  "trigger": "/status",
  "description": "Display current project state",
  "action": "Read STATE.md and display"
}
```

## Agents (Specialized Personas)

Agents are specialized personas for specific tasks. Unlike skills (workflows), agents bring expertise and perspective:

| Agent | Role | Tools |
|-------|------|-------|
| code-reviewer | Review code quality | Read, Suggest |
| test-engineer | Write/run tests | Read, Write, Bash |
| debugger | Diagnose issues | Read, Bash, Grep |
| architect | Design systems | Read, Write |

### Agent vs. Skill

Use **skills** for:
- Repeatable workflows
- Process enforcement
- Standard procedures

Use **agents** for:
- Specialized expertise
- Task-specific perspectives
- Quality reviews

## Hooks (Lifecycle Handlers)

Hooks run at specific points in the workflow lifecycle:

```
Session Start
├── session-start hook
│   └── Load context from files
│
User Interaction
├── pre-tool-use hook
│   └── Validate before action
│
Tool Execution
├── [Tool runs]
│
Post-Execution
├── post-tool-use hook
│   └── Log, cleanup, format
│
Session End
└── [Context saved]
```

### Hook Types

| Hook | When | Common Use |
|------|------|------------|
| session-start | AI session begins | Load context files |
| pre-tool-use | Before tool execution | Validate permissions |
| post-tool-use | After tool execution | Format output, log |
| session-end | AI session ends | Save state |

## Context Files (State Persistence)

Context files persist information across sessions:

```
project/
├── PROJECT.md        # Vision and scope
├── REQUIREMENTS.md   # Current milestone features
├── ROADMAP.md        # Progress tracking
├── STATE.md          # Decisions and blockers
├── PLAN.md           # Atomic tasks
└── CONTEXT.md        # Implementation details
```

### File Purposes

| File | What It Stores | When Updated |
|------|----------------|--------------|
| PROJECT.md | Architecture, vision | Rarely |
| REQUIREMENTS.md | Feature specs | Per milestone |
| ROADMAP.md | Progress, timeline | Weekly |
| STATE.md | Current decisions | Daily |
| PLAN.md | Task breakdown | Per feature |
| CONTEXT.md | Implementation notes | As needed |

## Workflow Lifecycle

The complete lifecycle of a workflow execution:

```
1. Trigger
   └── User types command OR skill auto-activates

2. Context Load
   └── Hooks load context files
   └── AI gains project awareness

3. Skill/Agent Execution
   └── Workflow runs through phases
   └── HARD-GATEs enforce checkpoints

4. Verification
   └── Automated tests run
   └── Review agents check quality

5. State Update
   └── Context files updated
   └── Progress recorded

6. Completion
   └── Results reported to user
   └── Hooks perform cleanup
```

## Component Interaction

Here's how components work together in a typical feature request:

```
User: "Add user dashboard"
        │
        ▼
┌───────────────────┐
│ Command Detection │
│ "/feature" cmd    │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Hook: Load       │
│ Context Files    │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Skill: Brainstorm│
│ Phase 1: Questions│
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Agent: Planner    │
│ Creates PLAN.md   │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ HARD-GATE: Plan   │
│ Must be approved  │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Agent: Executor  │
│ Fresh context     │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Agent: Verifier  │
│ Run tests        │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Hook: Save State │
│ Update STATE.md  │
└────────┬──────────┘
         │
         ▼
      Complete
```

## Key Terminology

| Term | Definition |
|------|------------|
| **Workflow** | A series of phases that accomplish a goal |
| **Phase** | One step in a workflow (brainstorm, plan, execute) |
| **HARD-GATE** | Mandatory checkpoint that stops progress if not met |
| **Skill** | A reusable workflow definition |
| **Command** | A user-triggered entry point |
| **Agent** | A specialized persona for specific tasks |
| **Hook** | A function that runs at workflow lifecycle points |
| **Context File** | A structured file persisting state across sessions |
| **Subagent** | An agent dispatched by another agent |

## Key Takeaway

Framework components work together:

1. **Commands** provide user entry points
2. **Skills** define the workflows to execute
3. **Agents** bring specialized expertise
4. **Hooks** manage lifecycle events
5. **Context Files** persist state across sessions

Understanding how these components interact helps you design, debug, and extend frameworks.

---

**Prerequisites:** [Core Concepts](core-concepts.md)

**Next:** [Skills and Commands](../02-core-components/skills-and-commands.md)

**See Also:**
- [Agents](../02-core-components/agents.md) - Deep dive on agents
- [Hooks](../02-core-components/hooks.md) - Deep dive on hooks
- [Context Engineering](../02-core-components/context-engineering.md) - Deep dive on context files
```

- [ ] **Step 2: Commit**

```bash
git add docs/01-foundations/anatomy-of-a-framework.md
git commit -m "docs: add anatomy-of-a-framework.md

Provides visual overview of framework components, explains
how skills, commands, agents, hooks, and context files
interact. Includes component interaction diagram and
workflow lifecycle explanation.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 6: Create foundations README

**Files:**
- Create: `docs/01-foundations/README.md`

- [ ] **Step 1: Write the README**

```markdown
# Foundations

This section establishes the fundamental concepts you need to understand AI workflow frameworks. Read these documents in order if you're new to frameworks.

## Documents

### 1. [Prerequisites](prerequisites.md)
What you need before starting: tools, knowledge, and setup verification.

### 2. [What is an AI Workflow Framework?](what-is-ai-workflow-framework.md)
Definition of frameworks, the problem they solve, and why structure matters.

### 3. [Why You Need One](why-you-need-one.md)
Pain points of unstructured development, benefits frameworks provide, and when to use them.

### 4. [Core Concepts](core-concepts.md)
The six fundamental concepts: context engineering, phased workflows, HARD-GATEs, verification layers, subagent orchestration, and state management.

### 5. [Anatomy of a Framework](anatomy-of-a-framework.md)
Visual overview of how skills, commands, agents, hooks, and context files work together.

## Reading Order

For beginners, read in order:

```
prerequisites.md
    └── what-is-ai-workflow-framework.md
        └── why-you-need-one.md
            └── core-concepts.md
                └── anatomy-of-a-framework.md
```

## After This Section

Once you understand foundations, continue to:

- [Core Components](../02-core-components/) - Deep dives into each component type
- Skip to [Implementation Guide](../04-implementation-guide/) if you want to start building

## Key Terms

All terms are defined in the [Glossary](../05-reference/glossary.md). Key terms from this section:

- Context Engineering
- Phased Workflow
- HARD-GATE
- Verification Layer
- Subagent
- State Management
```

- [ ] **Step 2: Commit**

```bash
git add docs/01-foundations/README.md
git commit -m "docs: add foundations README

Navigation and reading order for the foundations section.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

## Chunk 2: Core Components Documents

### Task 7: Create skills-and-commands.md

**Files:**
- Create: `docs/02-core-components/skills-and-commands.md`

- [ ] **Step 1: Write the document**

*(Content continues with full skills-and-commands.md document...)*

---

**NOTE:** This plan continues with the remaining tasks for all 23 documents. Each follows the same structure: create file, write content, commit. The full plan would include:

- Tasks 7-10: Core Components section (skills-and-commands.md, agents.md, hooks.md, context-engineering.md)
- Tasks 11-14: Advanced Patterns section (testing-frameworks.md, multi-agent-orchestration.md, verification-patterns.md, integration-patterns.md)
- Tasks 15-19: Implementation Guide section (building-your-first-skill.md, creating-commands.md, designing-agents.md, implementing-hooks.md, testing-your-framework.md)
- Tasks 20-23: Reference section (schema-reference.md, platform-adaptation.md, glossary.md, troubleshooting.md)
- Task 24: Main README.md

Each task follows the same pattern: create directory if needed, write file with full content, commit with descriptive message.