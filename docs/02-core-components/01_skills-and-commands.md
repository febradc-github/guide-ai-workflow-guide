# Skills and Commands

This document explains skills and commands - the primary building blocks for defining workflows in an AI workflow framework.

## Prerequisites

Before reading this section, you should understand:
- [What an AI Workflow Framework is](../01-foundations/what-is-ai-workflow-framework.md)
- [Core Concepts](../01-foundations/core-concepts.md) - Especially phased workflows and HARD-GATEs
- [Anatomy of a Framework](../01-foundations/anatomy-of-a-framework.md) - How components fit together

---

## What Are Skills?

A **skill** is a reusable workflow definition that guides the AI through specific phases with structured instructions and verification checkpoints. Skills transform ad-hoc prompting into consistent, repeatable processes.

Think of a skill as a recipe: it defines the steps, the order, and the checkpoints. When you invoke a skill, you are not asking the AI to figure out what to do - you are running a defined workflow that enforces discipline.

```markdown
Without skill: "Add a user dashboard"
Result: AI makes assumptions, skips planning, varies quality

With skill: "/feature user-dashboard"
Result: Framework runs brainstorming, planning, execution, verification
```

Skills solve the consistency problem. The same skill invocation produces the same workflow execution, regardless of when you run it or which AI session you are in.

---

## What Are Commands?

A **command** is a user-triggered entry point into the framework. Commands are the shortcuts that invoke skills or start workflows.

While skills define **what** the workflow does, commands define **how users start** the workflow.

```markdown
Command: /feature
Triggers: brainstorming skill, then planning skill

Command: /fix
Triggers: debugging skill, then verification skill

Command: /status
Triggers: reads STATE.md, reports progress
```

Commands provide the user interface to the framework. They are the typed shortcuts that initiate defined workflows.

### Commands vs. Skills

| Aspect | Command | Skill |
|--------|---------|-------|
| **Purpose** | User entry point | Workflow definition |
| **User-facing?** | Yes, users type commands | No, skills are internal |
| **What it defines** | How to start work | How to do work |
| **Analogy** | Button on a machine | Machine's internal process |

---

## Skill Anatomy

Every skill has four essential components that define its structure and behavior.

### 1. Frontmatter

The frontmatter is metadata that defines the skill's identity and triggers. It appears at the top of the skill file in YAML or JSON format.

```yaml
---
name: brainstorming
description: Explore requirements through structured questions
triggers:
  - /brainstorm
  - /feature
  - /new
dependencies: []
---
```

**Frontmatter Fields:**

| Field | Purpose | Required |
|-------|---------|----------|
| `name` | Unique identifier for the skill | Yes |
| `description` | Brief explanation of what the skill does | Yes |
| `triggers` | Command patterns that invoke this skill | Yes |
| `dependencies` | Other skills or agents this skill requires | No |

The `triggers` field defines when the skill activates. When a user types a matching command, the framework loads this skill.

### 2. Instructions

The instructions section is the core workflow - the steps the AI follows when executing the skill.

```markdown
## Instructions

You are running the brainstorming skill. Follow these steps:

1. **Understand the Request**
   - Read the user's request carefully
   - Identify the core problem to solve
   - Determine scope and constraints

2. **Ask Clarifying Questions**
   - Ask open-ended questions to understand needs
   - Prioritize questions by importance
   - Wait for user responses before proceeding

3. **Document Understanding**
   - Create a summary of understood requirements
   - Include assumptions made
   - List open questions remaining

4. **HARD-GATE: Requirements Approval**
   > Do NOT proceed to planning until requirements are approved
   - Present summary to user
   - Wait for explicit approval
   - If changes requested, return to step 2
```

Instructions define:
- What the AI should do
- The order of steps
- What outputs to produce
- Where HARD-GATEs exist

### 3. Checklist

The checklist provides verification steps that must pass before the skill can complete.

```markdown
## Checklist

Before marking this skill complete, verify:

- [ ] All clarifying questions asked and answered
- [ ] Requirements summary created and approved
- [ ] Assumptions documented
- [ ] Open questions listed
- [ ] No ambiguity in scope
- [ ] HARD-GATE: Requirements approved by user
```

Checklists serve as quality gates. Each item must be verified - not just claimed.

**Checklist Best Practices:**

| Practice | Why It Matters |
|----------|----------------|
| Each item is verifiable | "Done" can be proven, not claimed |
| Order matters | Earlier items are prerequisites for later |
| HARD-GATEs included | Mandatory stops that cannot be skipped |
| Specific not vague | "File exists" not "file is good" |

### 4. Process Flow

The process flow is a decision tree that shows the execution path. It provides a visual representation of how the skill branches based on conditions.

```markdown
## Process Flow

```
[User invokes /brainstorm]
        |
        v
[Understand request] --> [Ask clarifying questions]
        |                        |
        v                        v
[Document understanding] <-- [User answers]
        |
        v
[HARD-GATE: Requirements approved?]
        |
   +----+----+
   |         |
   v         v
[Yes]      [No] --> [Return to questions]
   |
   v
[Skill complete]
```

Process flows help developers understand:
- The sequence of operations
- Where branches occur
- What conditions determine paths
- Where HARD-GATEs exist

---

## How Skills Enforce Discipline

Skills are not suggestions - they are directives. The framework enforces skill execution, ensuring that defined workflows are followed.

### Suggestions vs. Directives

| Type | Example | Enforcement |
|------|---------|-------------|
| **Suggestion** | "You should write tests" | Easily skipped |
| **Guideline** | "Best practice: test first" | Advisory only |
| **Directive** | Skill step: "Write tests" | Must complete before next step |

### Enforcement Mechanisms

Skills enforce discipline through:

**1. HARD-GATE Patterns**

```markdown
> HARD-GATE: Do NOT invoke any implementation skill until design is approved
```

The workflow literally stops. The AI cannot proceed to implementation until the gate passes.

**2. Verification Checklists**

```markdown
- [ ] Tests exist and pass (npm test)
- [ ] Linting passes (npm run lint)
- [ ] Build succeeds (npm run build)
```

Each checklist item must be verified with evidence, not just claimed.

**3. Required Outputs**

```markdown
## Outputs
- REQUIREMENTS.md must be created
- PLAN.md must be created and approved
```

The skill cannot complete without producing required artifacts.

**4. Sequential Phases**

```markdown
## Phases
1. Brainstorm (must complete)
2. Plan (must complete)
3. Execute (must complete)
4. Verify (must complete)
5. Complete (must complete)
```

Phases cannot be skipped or reordered. Each phase must finish before the next begins.

---

## The HARD-GATE Pattern in Skills

HARD-GATEs are the strongest enforcement mechanism in skills. They create mandatory checkpoints that cannot be bypassed.

### Anatomy of a HARD-GATE

```markdown
> HARD-GATE: <what must be true>
> Enforcement: <what cannot happen until gate passes>
```

**Example:**

```markdown
> HARD-GATE: Tests must exist before implementation
> Enforcement: Do NOT invoke implementation skill until tests exist and are documented
```

### HARD-GATE Locations

Common locations for HARD-GATEs in skills:

| Skill Phase | HARD-GATE | Purpose |
|-------------|-----------|---------|
| Brainstorm | Requirements approved | No premature planning |
| Plan | Plan approved | No premature implementation |
| Test | Tests written | No implementation without tests |
| Verify | All checks pass | No completion without proof |
| Review | Review approved | No merge without approval |

### Why HARD-GATEs Work

Without HARD-GATEs:

```
AI: "I'll implement the feature"
User: "Should we plan first?"
AI: "Sure, but I already wrote the code"
Result: Planning is afterthought
```

With HARD-GATEs:

```
Framework: "Running feature workflow..."
Framework: "HARD-GATE: Requirements must be approved"
Framework: "Waiting for requirements approval..."
[User approves requirements]
Framework: "HARD-GATE: Plan must be approved"
Framework: "Waiting for plan approval..."
[User approves plan]
Framework: "Proceeding to implementation..."
Result: Planning before coding, guaranteed
```

---

## Platform-Specific Implementations

Different AI coding platforms implement skills differently. This section covers how major platforms handle skills and commands.

### Claude Code Implementation

Claude Code uses skill files in a dedicated directory and a Skill tool for invocation.

**Directory Structure:**

```
skills/
├── brainstorming/
│   └── SKILL.md
├── planning/
│   └── SKILL.md
├── tdd/
│   └── SKILL.md
└── verification/
    └── SKILL.md
```

**Skill File Format:**

```markdown
---
name: brainstorming
description: Explore requirements through structured questions
triggers:
  - /brainstorm
  - /feature
---

## Instructions
[...skill instructions...]

## Checklist
[...verification checklist...]

## Process Flow
[...decision tree...]
```

**Invocation:**

The Skill tool loads and executes the skill file:

```
Skill tool invoked with skill name: brainstorming
Framework loads: skills/brainstorming/SKILL.md
Framework executes: follows instructions and checklist
```

**See Also:** [Platform Adaptation](../05-reference/platform-adaptation.md) for detailed Claude Code setup.

### Gemini CLI Implementation

Gemini CLI uses an `activate_skill` tool and extension configuration.

**Extension Structure:**

```
extension/
├── extension.json
├── skills/
│   ├── brainstorming.md
│   ├── planning.md
│   └── tdd.md
└── agents/
    └── [...]
```

**Extension Configuration:**

```json
{
  "name": "workflow-framework",
  "skills": [
    { "name": "brainstorming", "file": "skills/brainstorming.md" },
    { "name": "planning", "file": "skills/planning.md" },
    { "name": "tdd", "file": "skills/tdd.md" }
  ]
}
```

**Invocation:**

```
User: /brainstorm feature
Framework: activate_skill("brainstorming", { feature: "..." })
```

**See Also:** [Platform Adaptation](../05-reference/platform-adaptation.md) for detailed Gemini CLI setup.

### Codex Implementation

Codex uses instructions files and AGENTS.md patterns.

**Structure:**

```
.agents/
├── instructions/
│   ├── brainstorming.md
│   ├── planning.md
│   └── tdd.md
└── AGENTS.md
```

**Instructions Format:**

Codex reads instruction files and applies them when triggered. The format is similar to Claude Code but may have platform-specific naming conventions.

**See Also:** [Platform Adaptation](../05-reference/platform-adaptation.md) for detailed Codex setup.

### Cross-Platform Design Pattern

When designing a framework for multiple platforms, use a shared core with platform adapters:

```
framework/
├── core/                    # Shared skill definitions
│   ├── brainstorming.md     # Platform-agnostic
│   ├── planning.md
│   └── tdd.md
├── platforms/
│   ├── claude-code/         # Claude Code adapter
│   │   └── [platform-specific files]
│   ├── gemini/              # Gemini CLI adapter
│   │   └── [platform-specific files]
│   └── codex/               # Codex adapter
│       └── [platform-specific files]
```

**See Also:** [Platform Adaptation](../05-reference/platform-adaptation.md) for cross-platform design strategies.

---

## Examples from Real Frameworks

The following examples come from production frameworks: Get Shit Done (GSD) and Superpowers.

### Example 1: Brainstorming Skill

The brainstorming skill is typically the first skill invoked for new features. It ensures requirements are understood before planning begins.

```markdown
---
name: brainstorming
description: Explore requirements through structured questions
triggers:
  - /brainstorm
  - /feature
  - /new
dependencies: []
---

## Instructions

You are exploring requirements for a new feature or change. Your goal is to understand the problem deeply before any planning or implementation.

### Step 1: Understand the Request

Read the user's request. Identify:
- What is being asked
- Why it is needed
- Who will use it
- What constraints exist

### Step 2: Ask Clarifying Questions

Generate questions to understand:
- Input: What data or events trigger this?
- Output: What should the result look like?
- Edge cases: What could go wrong?
- Dependencies: What must exist first?

Ask questions one category at a time. Wait for answers before proceeding.

### Step 3: Document Understanding

Create a requirements summary:
- Core functionality
- User scenarios
- Technical constraints
- Assumptions made
- Open questions

### Step 4: HARD-GATE - Requirements Approval

> HARD-GATE: Do NOT proceed to planning until requirements are approved

Present the requirements summary. Ask:
- Is this understanding correct?
- Are there additions or changes?
- Are you ready to approve for planning?

If changes requested, return to Step 2.

## Checklist

- [ ] User request clearly understood
- [ ] Clarifying questions asked and answered
- [ ] Requirements summary created
- [ ] Assumptions documented
- [ ] Open questions listed or resolved
- [ ] HARD-GATE: Requirements approved by user

## Process Flow

```
[Start]
   |
   v
[Understand request]
   |
   v
[Ask questions] <----+
   |                  |
   v                  |
[Document summary] ---+
   |
   v
[HARD-GATE: Approved?]
   |
   +---[No]---> [Return to questions]
   |
   +---[Yes]--> [Complete]
```

## Outputs

- `REQUIREMENTS.md`: Documented requirements
- `STATE.md`: Updated with current milestone
```

### Example 2: TDD Skill

The test-driven development skill enforces writing tests before implementation.

```markdown
---
name: tdd
description: Test-driven development workflow
triggers:
  - /tdd
  - /implement
dependencies:
  - planning
---

## Instructions

You are implementing a feature using test-driven development. Follow the RED-GREEN-REFACTOR cycle.

### Step 1: RED - Write Failing Test

1. Read the plan for the current task
2. Write a test that describes the expected behavior
3. Run the test - it must fail
4. Document the expected behavior in the test

> HARD-GATE: Do NOT write implementation until test exists and fails

### Step 2: GREEN - Make It Pass

1. Write the minimum code to make the test pass
2. Run the test - it must pass
3. Do not add functionality beyond what the test requires

> HARD-GATE: Do NOT proceed until test passes

### Step 3: REFACTOR - Improve Code

1. Review the implementation for improvements
2. Refactor while keeping tests green
3. Run tests after each refactor
4. Document significant changes

### Step 4: Verify

1. Run all tests - not just the new one
2. Run lint and type checks
3. Confirm no regressions

## Checklist

- [ ] Test written for current task
- [ ] Test fails initially (RED)
- [ ] Implementation makes test pass (GREEN)
- [ ] Code refactored for quality
- [ ] All tests pass
- [ ] Lint passes
- [ ] Type checks pass
- [ ] HARD-GATE: All verification passed

## Process Flow

```
[Start]
   |
   v
[Write failing test]
   |
   v
[HARD-GATE: Test fails?]
   |
   +---[No]---> [Fix test to fail]
   |
   +---[Yes]--> [Write minimum implementation]
                    |
                    v
               [Run test]
                    |
                    v
               [HARD-GATE: Test passes?]
                    |
                    +---[No]---> [Fix implementation]
                    |
                    +---[Yes]--> [Refactor]
                                    |
                                    v
                              [Run all tests]
                                    |
                                    v
                              [All pass?] --[No]--> [Fix]
                                    |
                                    +---[Yes]--> [Complete]
```
```

### Example 3: Verification-Before-Completion Skill

The verification skill ensures all checks pass before marking work complete.

```markdown
---
name: verification-before-completion
description: Verify all checks before marking work complete
triggers:
  - /verify
  - /complete
dependencies: []
---

## Instructions

You are verifying that work is complete and meets all quality standards. No work should be marked complete until all verification passes.

### Step 1: Run Automated Tests

Execute all test commands:
- `npm test` or equivalent
- Integration tests
- End-to-end tests

> HARD-GATE: Do NOT proceed if any test fails

### Step 2: Run Static Analysis

Execute static checks:
- Linting (`npm run lint`)
- Type checking (`npm run typecheck`)
- Security scanning (if configured)

> HARD-GATE: Do NOT proceed if static analysis fails

### Step 3: Verify Artifacts

Check that required artifacts exist:
- Required files are present
- Documentation is updated
- CHANGELOG entries exist (if applicable)

### Step 4: Review Changes

Review what changed:
- Code changes are intentional
- No unintended modifications
- Dependencies are updated correctly

### Step 5: Final Approval

> HARD-GATE: Do NOT mark complete until user confirms

Present summary of verification. Request explicit approval.

## Checklist

- [ ] All tests pass
- [ ] Lint passes
- [ ] Type checks pass
- [ ] Security scans pass (if applicable)
- [ ] Required artifacts exist
- [ ] Documentation updated
- [ ] Changes reviewed
- [ ] HARD-GATE: User approved completion

## Evidence Format

For each verification, provide evidence:

```
Test Results:
- npm test: PASSED (234 tests)
- npm run lint: PASSED (0 errors)
- npm run typecheck: PASSED

Artifacts:
- REQUIREMENTS.md: EXISTS
- PLAN.md: EXISTS
- Tests: 5 new tests added

Changes:
- src/auth/login.ts: Modified
- src/auth/types.ts: Modified
- tests/auth/login.test.ts: New file
```
```

---

## CSO: Claude Search Optimization

Claude Search Optimization (CSO) is the practice of writing skill descriptions so the AI can find and apply skills correctly. This is critical because description matching is how the AI discovers which skills to use.

### The Critical Rule

**Description = When to Use, NOT What It Does**

The description field must describe *triggering conditions*, not *workflow steps*. When descriptions summarize workflow, the AI may follow the abbreviated version instead of reading the full skill content.

```yaml
# BAD: Summarizes workflow - AI may follow this instead of reading full skill
description: Use when executing plans - dispatches subagent per task with code review

# GOOD: Just triggering conditions, no workflow summary
description: Use when you have a written implementation plan to execute in a separate session
```

### Why This Matters

Testing revealed that when a description summarizes the skill's workflow, Claude may follow the description instead of reading the full skill content. A description saying "code review between tasks" caused the AI to do ONE review, even though the skill's flowchart clearly showed TWO reviews.

When the description was changed to just "Use when executing implementation plans with independent tasks" (no workflow summary), the AI correctly read the flowchart and followed the two-stage review process.

### Description Patterns That Work

| Pattern | Example | When to Use |
|---------|---------|-------------|
| **Trigger-based** | `Use when tests have race conditions, timing dependencies, or pass/fail inconsistently` | Problem symptoms are the trigger |
| **Context-aware** | `Use when implementing any feature or bugfix, before writing implementation code` | Captures the moment |
| **Technology-specific** | `Use when using React Router and handling authentication redirects` | Skill is tech-specific |
| **State-aware** | `Use when a major project step has been completed and needs review` | Triggered by completion state |

### What to Include and Avoid

| Include | Avoid |
|---------|-------|
| Triggering conditions ("when...") | Workflow steps ("first do this, then...") |
| Specific symptoms ("tests flaky", "race condition") | Vague triggers ("for async testing") |
| Technology names when skill is tech-specific | Technology names for general skills |
| Problem descriptions, not solutions | Process flow descriptions |

### Example from Production

From Superpowers' `executing-plans` skill:

```yaml
---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---
```

This description:
- Uses "Use when..." pattern
- Specifies triggering condition (having a written plan)
- Implies context (separate session with checkpoints)
- Does NOT summarize the workflow steps

---

## Skill Testing Methodology

Skills should be tested using a RED-GREEN-REFACTOR approach adapted for documentation, similar to TDD for code.

### The Iron Law

**NO SKILL WITHOUT A FAILING TEST FIRST**

This applies to NEW skills AND EDITS to existing skills. Write skill before testing? Delete it. Start over. Edit skill without testing? Same violation.

### RED-GREEN-REFACTOR for Skills

| Phase | What to Do | Why |
|-------|-----------|-----|
| **RED** | Run pressure scenario WITHOUT the skill - document baseline behavior | See what agents naturally do |
| **GREEN** | Write skill addressing specific failures - test WITH skill | Verify agents now comply |
| **REFACTOR** | Find new rationalizations - add counters - re-test | Close loopholes |

### Testing All Skill Types

**Discipline-Enforcing Skills (rules/requirements):**
- Test with academic questions: Do they understand the rules?
- Test with pressure scenarios: Do they comply under stress?
- Test with combined pressures: time + sunk cost + exhaustion

**Technique Skills (how-to guides):**
- Test with application scenarios: Can they apply the technique?
- Test with variations: Do they handle edge cases?
- Test for gaps: Are instructions complete?

**Pattern Skills (mental models):**
- Test with recognition scenarios: Do they recognize when pattern applies?
- Test with application: Can they use the mental model?
- Test with counter-examples: Do they know when NOT to apply?

### Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Skill is obviously clear" | Clear to you ≠ clear to other agents |
| "It's just a reference" | References can have gaps |
| "Testing is overkill" | Untested skills have issues |
| "I'll test if problems emerge" | Problems = agents can't use skill |

### Skill Creation Checklist

**RED Phase:**
- [ ] Create pressure scenarios (3+ combined pressures for discipline skills)
- [ ] Run scenarios WITHOUT skill - document baseline behavior verbatim
- [ ] Identify patterns in rationalizations/failures

**GREEN Phase:**
- [ ] Name uses only letters, numbers, hyphens
- [ ] YAML frontmatter with only name and description
- [ ] Description starts with "Use when..." and includes specific triggers
- [ ] Address specific baseline failures identified in RED
- [ ] Run scenarios WITH skill - verify agents now comply

**REFACTOR Phase:**
- [ ] Identify NEW rationalizations from testing
- [ ] Add explicit counters
- [ ] Build rationalization table
- [ ] Re-test until bulletproof

---

## More Real-World Examples from Superpowers

### Executing Plans Skill

The `executing-plans` skill demonstrates a focused, well-structured skill:

```yaml
---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---
```

Key features:
- **Concise description** (one line, triggering conditions only)
- **Clear steps** (load plan, execute tasks, complete development)
- **Stop conditions** (hit blocker, plan has gaps, instruction unclear)
- **Integration references** (links to other required skills)

### Test-Driven Development Skill

The `test-driven-development` skill demonstrates discipline-enforcing patterns:

```markdown
---
name: test-driven-development
description: Use when implementing any feature or bugfix, before writing implementation code
---

## Overview

Write tests before implementation. RED-GREEN-REFACTOR cycle.

## The Iron Law

NO IMPLEMENTATION WITHOUT FAILING TEST FIRST

Write code before test? Delete it. Start over.

**No exceptions:**
- Not for "simple additions"
- Not for "just adding a section"
- Don't keep untested code as "reference"
- Delete means delete
```

Key features:
- **Strong enforcement language** ("Iron Law", "Delete it")
- **Explicit loophole closures** (lists specific exceptions to reject)
- **RED-GREEN-REFACTOR mapping** (shows how TDD concepts apply)

### Verification Before Completion Skill

The `verification-before-completion` skill demonstrates evidence-based verification:

```markdown
---
name: verification-before-completion
description: Use when marking work complete, before reporting success
---

## Overview

Do not claim success without evidence.

## The Principle

"I fixed the bug" requires evidence: test output, manual verification.

## Verification Steps

1. **Run Tests** - All tests must pass
2. **Run Lint** - No linting errors
3. **Run Type Check** - No type errors
4. **Check Artifacts** - Required files exist
5. **Review Changes** - Changes are intentional

## HARD-GATE

Do NOT mark complete until:
- [ ] All tests pass (evidence: test output)
- [ ] No lint errors (evidence: lint output)
- [ ] User confirms completion
```

Key features:
- **Evidence-based verification** (each item requires proof)
- **Checklist format** (verifiable items)
- **HARD-GATE pattern** (cannot proceed without passing)

---

## Summary: Skills and Commands

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| **Skill** | Define reusable workflow | Process needs to be repeatable |
| **Command** | User entry point | Users need to invoke workflows |
| **Frontmatter** | Skill metadata and triggers | Every skill |
| **Instructions** | Core workflow steps | Every skill |
| **Checklist** | Verification steps | Every skill (quality gates) |
| **Process Flow** | Visual decision tree | Complex workflows |
| **HARD-GATE** | Mandatory checkpoint | Critical phases cannot be skipped |

Skills are the heart of an AI workflow framework. They transform unpredictable AI interactions into consistent, verifiable processes. Commands are the user interface to invoke those skills.

---

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/03_glossary.md):

- **Skill** - A reusable workflow definition with structured instructions and verification
- **Command** - A user-triggered entry point into a workflow
- **Frontmatter** - YAML/JSON metadata at the top of a skill file defining its properties
- **Checklist** - A verification step in a skill that must be completed before proceeding
- **Process Flow** - A decision tree in a skill showing the execution path
- **HARD-GATE** - A mandatory checkpoint that cannot be bypassed

---

**Previous:** [Anatomy of a Framework](../01-foundations/05_anatomy-of-a-framework.md)

**Next:** [Agents](02_agents.md) - Specialized personas for specific tasks

**See Also:**
- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Detailed platform-specific implementation
- [Agents](02_agents.md) - When to use agents vs. skills
- [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md) - Hands-on guide
- [Glossary](../05-reference/03_glossary.md) - Term definitions