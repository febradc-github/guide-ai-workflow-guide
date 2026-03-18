# Building Your First Skill

This hands-on guide walks you through creating a skill from scratch. By the end, you will have a working skill that enforces a structured workflow with verification checkpoints.

## Prerequisites

Before reading this section, you should understand:
- All foundations ([../../01-foundations/](../../01-foundations/))
- All core components ([../../02-core-components/](../../02-core-components/))
- Your chosen platform's specifics ([../05-reference/platform-adaptation.md](../05-reference/platform-adaptation.md))

---

## Overview

A **skill** is a reusable workflow definition that guides the AI through specific phases with structured instructions and verification checkpoints. Creating your first skill is the most important step in building an AI workflow framework.

This guide creates a real skill: the **code-review skill**. This skill ensures code is reviewed systematically before being committed.

---

## Prerequisites and Setup

Before creating your first skill, ensure you have:

| Requirement | How to Verify |
|-------------|---------------|
| Framework directory structure | `skills/` directory exists |
| Platform configured | Platform-specific config file present |
| Basic skill template available | Can create new skill files |

### Repository Structure: Where Files Go

Skills live in a dedicated directory within your framework:

```
your-framework/
├── skills/
│   ├── code-review/
│   │   └── SKILL.md           # The skill definition
│   ├── tdd/
│   │   └── SKILL.md
│   └── verification/
│       └── SKILL.md
├── agents/
│   └── ...                    # Agent definitions
├── commands/
│   └── ...                    # Command definitions
└── hooks/
    └── ...                    # Hook configurations
```

**Directory conventions:**

| Platform | Skills Location | File Name |
|----------|-----------------|-----------|
| Claude Code | `skills/<name>/SKILL.md` | `SKILL.md` |
| Gemini CLI | `extension/skills/<name>.md` | `<name>.md` |
| Codex | `.agents/instructions/<name>.md` | `<name>.md` |

This guide uses the Claude Code convention. Adapt the directory structure for your platform as needed.

---

## Step-by-Step: Creating a Simple Skill

Let's create the **code-review skill** step by step.

### Step 1: Define the Skill Purpose

Before writing any code, clearly define what the skill does:

```markdown
Purpose: Review code changes systematically before commit
Trigger: /review or /code-review
When to use: Before committing changes to shared branches

Goals:
- Ensure code quality
- Catch bugs early
- Maintain consistent standards
- Document review decisions
```

A clear purpose statement prevents scope creep and guides all subsequent decisions.

### Step 2: Create the File Structure

Create the skill directory and file:

```bash
# Create the skill directory
mkdir -p skills/code-review

# Create the skill file
touch skills/code-review/SKILL.md
```

The directory name (`code-review`) becomes the skill identifier. The file name (`SKILL.md`) is the convention for skill definitions.

### Step 3: Write the Frontmatter

Open the skill file and add frontmatter at the top:

```yaml
---
name: code-review
description: Review code changes systematically before commit
triggers:
  - /review
  - /code-review
  - /cr
dependencies: []
---
```

**Frontmatter fields explained:**

| Field | Required | Purpose |
|-------|----------|---------|
| `name` | Yes | Unique identifier used to invoke the skill |
| `description` | Yes | Brief explanation shown to users |
| `triggers` | Yes | Command patterns that activate this skill |
| `dependencies` | No | Other skills or agents this skill requires |

The `triggers` field defines the commands users type to invoke the skill. Multiple triggers allow users to use short or descriptive command names.

### Step 4: Write the Instructions

Add the core workflow instructions after the frontmatter:

```markdown
## Instructions

You are conducting a systematic code review. Your goal is to identify issues, suggest improvements, and ensure quality before code is committed.

### Step 1: Gather Context

1. Identify the files to review
2. Read each changed file completely
3. Understand the purpose of the changes
4. Note any related context files

### Step 2: Review for Correctness

Check each file for:
- Logic errors or bugs
- Edge cases not handled
- Error handling gaps
- Incorrect assumptions

### Step 3: Review for Quality

Assess:
- Code readability
- Naming conventions
- Function and variable scope
- Code duplication
- Complexity (can this be simplified?)

### Step 4: Review for Security

Look for:
- Hardcoded credentials or secrets
- SQL injection vulnerabilities
- XSS vulnerabilities
- Authentication or authorization issues
- Data validation gaps

### Step 5: Review for Performance

Consider:
- Unnecessary loops or computations
- Memory inefficiencies
- Network request optimization
- Database query efficiency

### Step 6: Document Findings

Create a structured review:
- Critical issues (must fix)
- Suggestions (should consider)
- Questions (clarifications needed)
- Positive notes (what is done well)

### Step 7: HARD-GATE - Approval

> HARD-GATE: Do NOT approve the review until all critical issues are addressed

Present findings to the user. For each critical issue:
1. Explain the problem
2. Suggest a fix
3. Wait for resolution before proceeding
```

The instructions section defines exactly what the AI does and in what order. Each step builds on the previous one.

### Step 5: Add the Checklist

Add verification checkpoints after the instructions:

```markdown
## Checklist

Before marking this skill complete, verify:

- [ ] All changed files have been read completely
- [ ] Logic correctness has been assessed
- [ ] Security issues have been identified
- [ ] Performance concerns have been noted
- [ ] Findings are documented with severity levels
- [ ] Critical issues have been addressed or explicitly accepted
- [ ] HARD-GATE: Review is complete and documented
```

**Checklist best practices:**

| Practice | Example |
|----------|---------|
| Each item is verifiable | "Files have been read" not "Review is thorough" |
| Order matters | Read files before assessing security |
| Specific not vague | "SQL injection checked" not "Security reviewed" |
| Include HARD-GATEs | Critical checkpoints that cannot be skipped |

### Step 6: Add a Process Flow (Optional)

For complex skills, add a process flow diagram:

```markdown
## Process Flow

```
[User invokes /review]
        |
        v
[Gather context] --> [Read all changed files]
        |
        v
[Review correctness] --> [Check logic, edge cases]
        |
        v
[Review quality] --> [Assess readability, complexity]
        |
        v
[Review security] --> [Check for vulnerabilities]
        |
        v
[Review performance] --> [Check efficiency]
        |
        v
[Document findings]
        |
        v
[HARD-GATE: Critical issues addressed?]
        |
   +----+----+
   |         |
   v         v
[Yes]      [No] --> [Present issues to user]
   |                  |
   v                  v
[Complete]       [Wait for resolution]
                      |
                      v
               [Re-review changes]
```

Process flows help developers understand branching logic and where HARD-GATEs occur.

---

## Skill Frontmatter and Structure

### Required Frontmatter Fields

Every skill must have these frontmatter fields:

```yaml
---
name: unique-skill-name          # Required: lowercase, hyphen-separated
description: Brief description   # Required: one-line summary
triggers:                        # Required: list of commands
  - /trigger1
  - /trigger2
---
```

### Optional Frontmatter Fields

Additional fields can enhance skill behavior:

```yaml
---
name: code-review
description: Review code changes systematically
triggers:
  - /review
dependencies:                           # Optional
  - test-runner                          # Requires test-runner skill
  - lint-checker                         # Requires lint-checker skill
timeout: 300                             # Optional: max execution time (seconds)
requires_confirmation: true               # Optional: needs user approval
---
```

### Triggers: When to Invoke

Triggers define the commands that activate a skill:

```yaml
# Single trigger
triggers:
  - /review

# Multiple triggers (aliases)
triggers:
  - /review
  - /code-review
  - /cr
```

When a user types `/review` or `/cr`, the code-review skill activates.

### Dependencies: Other Skills

Dependencies specify other skills or agents this skill needs:

```yaml
# No dependencies
dependencies: []

# Has dependencies
dependencies:
  - test-runner        # Must run tests during review
  - lint-checker       # Must check lint during review
```

When a skill has dependencies, the framework ensures those components are available before executing the skill.

---

## Writing Clear Instructions

Instructions are the core of a skill. They tell the AI exactly what to do.

### Directives vs. Suggestions

Use directives for required actions, suggestions for optional guidance:

```markdown
## Directives (Must Do)

1. Read all changed files completely
2. Check for security vulnerabilities
3. Document findings with severity levels

## Suggestions (Should Consider)

Consider checking performance implications
You might want to review related test coverage
```

**When to use each:**

| Type | Use For | Example |
|------|---------|---------|
| Directive | Core workflow steps | "Read all changed files" |
| Directive | HARD-GATEs | "Do NOT approve until tests pass" |
| Suggestion | Optional improvements | "Consider checking edge cases" |
| Suggestion | Nice-to-have checks | "You might want to review documentation" |

### The HARD-GATE Pattern

HARD-GATEs create mandatory checkpoints. Use them for critical phases:

```markdown
### Step 4: HARD-GATE - Requirements Approval

> HARD-GATE: Do NOT proceed to planning until requirements are approved

Present the requirements summary. Ask:
- Is this understanding correct?
- Are there additions or changes?
- Are you ready to approve for planning?

If changes requested, return to Step 2.
```

**Anatomy of a HARD-GATE:**

1. Clear condition: "Requirements must be approved"
2. Enforcement: "Do NOT proceed until..."
3. Verification: How to confirm the condition is met
4. Alternative path: What happens if not met

### Process Flow Diagrams

Process flows show the execution path visually:

```markdown
## Process Flow

```
[Start]
   |
   v
[Step 1]
   |
   v
[HARD-GATE: Condition?]
   |
   +---[No]---> [Alternative path]
   |
   +---[Yes]--> [Continue]
                    |
                    v
               [Complete]
```
```

Keep process flows simple. Focus on decision points and HARD-GATEs.

---

## Adding Checklists

Checklists ensure verification happens before completion.

### What to Verify

Include items that are:
- Specific and measurable
- Ordered by dependency
- Relevant to the skill's purpose

```markdown
## Checklist

- [ ] All files have been read completely
- [ ] Security vulnerabilities have been identified
- [ ] Performance concerns have been documented
- [ ] Findings include severity levels
- [ ] Critical issues have been addressed
- [ ] HARD-GATE: Review is documented
```

### Order Matters

Order checklist items by dependency. Earlier items are prerequisites for later ones:

```markdown
# Good: Ordered by dependency
- [ ] Files read completely          # Must happen first
- [ ] Security issues identified    # Depends on reading files
- [ ] Issues documented             # Depends on identifying issues
- [ ] HARD-GATE: Review complete    # Final gate

# Bad: Random order
- [ ] HARD-GATE: Review complete    # Too early
- [ ] Files read completely
- [ ] Security issues identified
```

### Evidence Requirements

For verification to be meaningful, require evidence:

```markdown
## Checklist

- [ ] Tests exist and pass
      Evidence: Run `npm test` and report results

- [ ] Lint passes
      Evidence: Run `npm run lint` and report results

- [ ] Type checks pass
      Evidence: Run `npm run typecheck` and report results

- [ ] No hardcoded secrets
      Evidence: Grep for common secret patterns
```

---

## Testing Your Skill

After creating your skill, test it thoroughly.

### Manual Testing

Invoke the skill and verify expected behavior:

```bash
# Invoke the skill
/review

# Expected behavior:
# 1. AI asks which files to review
# 2. AI reads all files completely
# 3. AI follows each review step
# 4. AI documents findings
# 5. AI waits for approval at HARD-GATE
```

### Test Checklist

Create a test checklist for your skill:

```markdown
## Skill Test Checklist

- [ ] Skill activates on trigger commands
- [ ] Frontmatter is parsed correctly
- [ ] Instructions are followed in order
- [ ] HARD-GATEs stop execution correctly
- [ ] Checklist items are verified
- [ ] Skill completes successfully
- [ ] Skill handles errors gracefully
```

### Common Test Scenarios

| Scenario | What to Verify |
|----------|----------------|
| Normal execution | All steps complete in order |
| HARD-GATE failure | Execution stops at gate |
| Missing context | Skill requests needed information |
| User cancellation | Skill exits cleanly |
| Error conditions | Skill handles and reports errors |

---

## Common Mistakes to Avoid

### Mistake 1: Vague Instructions

**Bad:**
```markdown
## Instructions
Review the code and fix issues.
```

**Good:**
```markdown
## Instructions
1. Read all changed files completely
2. Check for logic errors and edge cases
3. Identify security vulnerabilities
4. Document findings with severity levels
5. Present findings to user for approval
```

### Mistake 2: Skipping HARD-GATEs

**Bad:**
```markdown
## Instructions
Review the code and approve when done.
```

**Good:**
```markdown
## Instructions
Review the code.

> HARD-GATE: Do NOT approve until all critical issues are addressed
```

### Mistake 3: Unverifiable Checklists

**Bad:**
```markdown
## Checklist
- [ ] Code is good
- [ ] Everything works
```

**Good:**
```markdown
## Checklist
- [ ] All files read completely
- [ ] Security vulnerabilities identified
- [ ] Tests pass (`npm test`)
- [ ] Lint passes (`npm run lint`)
```

### Mistake 4: Too Many Triggers

**Bad:**
```yaml
triggers:
  - /review
  - /code-review
  - /cr
  - /check
  - /audit
  - /inspect
  - /examine
```

**Good:**
```yaml
triggers:
  - /review
  - /code-review
```

Limit triggers to 2-3 common variations. Too many create confusion.

### Mistake 5: Missing Dependencies

**Bad:**
```yaml
# Skill uses tests but doesn't declare dependency
dependencies: []
```

**Good:**
```yaml
dependencies:
  - test-runner
```

If your skill relies on other skills or agents, declare them.

### Mistake 6: Overly Complex Process Flows

**Bad:**
```markdown
## Process Flow
[200-line flowchart with dozens of branches]
```

**Good:**
```markdown
## Process Flow
[Simple flow showing main path and HARD-GATEs]
```

Keep process flows simple. Complex flows belong in instructions, not diagrams.

---

## Complete Example: Code Review Skill

Here is the complete code-review skill:

```yaml
---
name: code-review
description: Review code changes systematically before commit
triggers:
  - /review
  - /code-review
  - /cr
dependencies: []
---

## Instructions

You are conducting a systematic code review. Your goal is to identify issues, suggest improvements, and ensure quality before code is committed.

### Step 1: Gather Context

1. Identify the files to review
2. Read each changed file completely
3. Understand the purpose of the changes
4. Note any related context files

### Step 2: Review for Correctness

Check each file for:
- Logic errors or bugs
- Edge cases not handled
- Error handling gaps
- Incorrect assumptions

### Step 3: Review for Quality

Assess:
- Code readability
- Naming conventions
- Function and variable scope
- Code duplication
- Complexity (can this be simplified?)

### Step 4: Review for Security

Look for:
- Hardcoded credentials or secrets
- SQL injection vulnerabilities
- XSS vulnerabilities
- Authentication or authorization issues
- Data validation gaps

### Step 5: Review for Performance

Consider:
- Unnecessary loops or computations
- Memory inefficiencies
- Network request optimization
- Database query efficiency

### Step 6: Document Findings

Create a structured review:
- Critical issues (must fix)
- Suggestions (should consider)
- Questions (clarifications needed)
- Positive notes (what is done well)

### Step 7: HARD-GATE - Approval

> HARD-GATE: Do NOT approve the review until all critical issues are addressed

Present findings to the user. For each critical issue:
1. Explain the problem
2. Suggest a fix
3. Wait for resolution before proceeding

## Checklist

Before marking this skill complete, verify:

- [ ] All changed files have been read completely
- [ ] Logic correctness has been assessed
- [ ] Security issues have been identified
- [ ] Performance concerns have been noted
- [ ] Findings are documented with severity levels
- [ ] Critical issues have been addressed or explicitly accepted
- [ ] HARD-GATE: Review is complete and documented

## Process Flow

```
[User invokes /review]
        |
        v
[Gather context]
        |
        v
[Review correctness]
        |
        v
[Review quality]
        |
        v
[Review security]
        |
        v
[Review performance]
        |
        v
[Document findings]
        |
        v
[HARD-GATE: Critical issues addressed?]
        |
   +----+----+
   |         |
   v         v
[Yes]      [No] --> [Wait for resolution]
   |                  |
   v                  v
[Complete]       [Re-review changes]
```
```

---

## YAML Frontmatter in Detail

The YAML frontmatter at the top of a skill file defines metadata that frameworks use to load and execute the skill.

### Complete Frontmatter Schema

```yaml
---
# Required Fields
name: skill-name                    # Unique identifier (kebab-case)
description: Brief description      # One-line summary shown to users
triggers:                           # Commands that activate this skill
  - /skill-name
  - /alias
  - "natural language trigger"

# Optional Fields
dependencies:                       # Other skills/agents required
  - skill-name
  - agent-name

allowed-tools:                      # Tools this skill can use
  - Read
  - Write
  - Bash

model: inherit                      # Model to use (inherit, opus, sonnet, haiku)

timeout: 300                         # Max execution time in seconds

requires-confirmation: false        # Ask user before proceeding
---
```

### Field Details

#### name (Required)

```yaml
name: code-review
```

- Must be unique across all skills
- Use kebab-case (lowercase, hyphens)
- Should be descriptive and memorable
- Convention: verb-noun pattern (`write-plans`, `request-code-review`)

#### description (Required)

```yaml
description: Review code changes systematically before commit
```

- One line, under 100 characters
- Appears in skill listings and help
- Should start with a verb
- Describes WHAT the skill does, not HOW

#### triggers (Required)

```yaml
triggers:
  - /code-review          # Explicit slash command
  - /cr                    # Short alias
  - "review my code"       # Natural language
  - "check this code"      # Alternative phrasing
```

- At least one trigger required
- Slash commands are most reliable
- Natural language triggers are platform-dependent
- Keep to 2-4 triggers (don't over-specify)

#### dependencies (Optional)

```yaml
dependencies:
  - verification-before-completion   # Skill must be available
  - code-reviewer                    # Agent must be available
```

- Lists other skills or agents this skill needs
- Framework verifies dependencies before execution
- Fails early if dependencies missing

#### allowed-tools (Optional)

```yaml
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
```

- Restricts which tools the skill can use
- If omitted, inherits platform defaults
- Use for security-sensitive skills
- Common tools: Read, Write, Edit, Bash, Glob, Grep

#### model (Optional)

```yaml
model: opus      # Use most capable model
model: sonnet    # Use balanced model
model: haiku     # Use fast/cheap model
model: inherit   # Use same model as parent (default)
```

- Controls which AI model handles this skill
- Use `opus` for complex reasoning tasks
- Use `haiku` for simple, fast tasks
- Default is `inherit`

### Real Example from Superpowers

From `superpowers/skills/verification-before-completion/SKILL.md`:

```yaml
---
name: verification-before-completion
description: Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any success claims; evidence before assertions always
triggers:
  - "mark complete"
  - "done"
  - "finished"
  - "complete task"
  - "tests pass"
  - "fixed"
dependencies: []
---
```

### Real Example from GSD

From `get-shit-done/commands/gsd/plan-phase.md`:

```yaml
---
name: gsd:plan-phase
description: Create detailed phase plan (PLAN.md) with verification loop
argument-hint: "[phase] [--auto] [--research] [--skip-research] [--gaps] [--skip-verify] [--prd <file>]"
agent: gsd-planner
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - Task
  - WebFetch
  - mcp__context7__*
---
```

Note the additional fields:
- `argument-hint`: Shows user how to pass arguments
- `agent`: Specifies which agent handles this command

---

## Writing Effective HARD-GATEs

HARD-GATEs are the enforcement mechanism for workflow phases. Writing them effectively is critical.

### HARD-GATE Anatomy

```markdown
> HARD-GATE: Do NOT [action] until [condition]

[What happens if condition not met]
[How to satisfy the condition]
[What happens after condition is met]
```

### Effective HARD-GATE Examples

```markdown
### Verification Phase

Run verification commands:

1. `npm test` - Must exit with code 0
2. `npm run lint` - Must exit with code 0
3. `npm run build` - Must complete without errors

> HARD-GATE: Do NOT mark complete until all three commands pass

If any command fails:
1. Fix the issue
2. Re-run the failing command
3. Only proceed when all commands pass

When all pass:
- Document results in STATE.md
- Proceed to next phase
```

### HARD-GATE Patterns from Real Frameworks

From Superpowers `verification-before-completion`:

```markdown
## The Iron Law

NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE

If you haven't run the verification command in this message,
you cannot claim it passes.

## The Gate Function

BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim

Skip any step = lying, not verifying
```

From Superpowers `systematic-debugging`:

```markdown
## The Iron Law

NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST

If you haven't completed Phase 1, you cannot propose fixes.

### Phase 1: Root Cause Investigation

BEFORE attempting ANY fix:

1. Read Error Messages Carefully
2. Reproduce Consistently
3. Check Recent Changes
4. Gather Evidence in Multi-Component Systems
5. Trace Data Flow

> HARD-GATE: Do NOT proceed to Phase 2 until Phase 1 complete
```

From GSD `gsd-executor` agent:

```markdown
<deviation_rules>
**RULE 4: Ask about architectural changes**

**Trigger:** Fix requires significant structural modification

**Examples:** New DB table, major schema changes, new service layer

**Action:** STOP → return checkpoint with: what found, proposed change, why needed

> HARD-GATE: Architectural decisions require human approval
</deviation_rules>
```

### HARD-GATE Best Practices

```markdown
## DO: Be Specific About Conditions

> HARD-GATE: Do NOT proceed until `npm test` shows 0 failures

## DON'T: Be Vague About Conditions

> HARD-GATE: Do NOT proceed until tests pass  # Which tests? What output?

## DO: Explain How to Satisfy

> HARD-GATE: Do NOT commit until code review approved
>
> If no reviewer available:
> 1. Request review in #code-review channel
> 2. Wait for approval comment
> 3. Then proceed to commit

## DON'T: Leave User Stuck

> HARD-GATE: Do NOT commit until approved  # How? Who?

## DO: Use in Phases

### Phase 1: Research
[gather information]

> HARD-GATE: Do NOT start implementation until research complete

### Phase 2: Implementation
[write code]

> HARD-GATE: Do NOT mark complete until tests pass

### Phase 3: Review
[code review]

> HARD-GATE: Do NOT merge until approved

## DON'T: Use for Every Step

> HARD-GATE: Do NOT proceed until read file  # Too granular
```

---

## Creating Process Flow Diagrams

Process flow diagrams visualize skill execution paths, especially branching and HARD-GATEs.

### Basic Flow Diagram Syntax

```markdown
## Process Flow

```
[Start]
   |
   v
[Step 1: Gather Context]
   |
   v
[Step 2: Analyze]
   |
   v
[HARD-GATE: Analysis complete?]
   |
   +---[No]---> [More analysis needed]
   |                    |
   |                    v
   |            [Return to Step 2]
   |
   +---[Yes]---> [Step 3: Document]
                    |
                    v
               [Complete]
```
```

### Complex Flow from Superpowers

From `subagent-driven-development`:

```markdown
## The Process

```
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Per Task";
        "Dispatch implementer subagent" [shape=box];
        "Implementer asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer implements, tests, commits, self-reviews" [shape=box];
        "Dispatch spec reviewer subagent" [shape=box];
        "Spec reviewer confirms code matches spec?" [shape=diamond];
        "Implementer fixes spec gaps" [shape=box];
        "Dispatch code quality reviewer subagent" [shape=box];
        "Code quality reviewer approves?" [shape=diamond];
        "Implementer fixes quality issues" [shape=box];
        "Mark task complete" [shape=box];
    }

    "Read plan, extract all tasks" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Dispatch final code reviewer" [shape=box];
    "Use finishing skill" [shape=box style=filled fillcolor=lightgreen];
}
```
```

### Key Diagram Elements

```markdown
## Diagram Symbol Guide

[Box] - Action/Step
   Normal step in the process

[Diamond] - Decision Point
   Branch in the flow

[Diamond] ? --> Condition check

[Box with rounded corners] - Start/End
   Beginning or conclusion

[Box with style=filled] - Success State
   Final completion

Arrows (-->) - Flow Direction
   Sequence of steps

Labels on arrows - Conditions
   What triggers the branch
```

### Flow Diagram Best Practices

1. **Show HARD-GATEs Clearly**
   - Every HARD-GATE should be a diamond decision point
   - Label both branches (Yes/No or Pass/Fail)

2. **Show Loop Paths**
   - When a gate fails, show the return path
   - Don't create infinite loops without exit conditions

3. **Keep Diagrams Readable**
   - Maximum 15-20 nodes
   - Use subgraphs for complex sections
   - Align parallel flows horizontally

4. **Match Diagram to Instructions**
   - Every step in diagram should be in instructions
   - Every instruction step should be in diagram

---

## Complete Worked Example: Verification Skill

Here is a complete, real-world skill example based on Superpowers patterns:

```yaml
---
name: systematic-verification
description: Verify implementation matches specification before completion
triggers:
  - /verify
  - "verify implementation"
  - "check against spec"
dependencies: []
---
```

```markdown
# Systematic Verification

## Overview

Verify that implementation matches specification before claiming completion.

**Core principle:** Evidence before claims, always.

## When to Use

Use when:
- Completing a feature implementation
- Before merging code
- After fixing a bug
- Before marking a task complete

## Instructions

### Phase 1: Specification Review

1. **Identify the specification**
   - Find the spec document, task description, or requirements
   - Read the complete specification
   - List all requirements

2. **Extract requirements checklist**
   ```markdown
   Requirements from SPEC.md:
   - [ ] Requirement 1
   - [ ] Requirement 2
   - [ ] Requirement 3
   ```

3. **Create verification checklist**
   - Each requirement becomes a verification item
   - Define what "done" looks like for each

> HARD-GATE: Do NOT proceed to implementation review until requirements checklist is complete

### Phase 2: Implementation Verification

1. **Read implementation files**
   - Open all modified/created files
   - Read each file completely
   - Note any areas of concern

2. **Check each requirement**
   - For each requirement in checklist:
     - Find implementation code
     - Verify it addresses the requirement
     - Mark checklist item complete or note gap

3. **Check for extra implementation**
   - Any code not tied to requirements?
   - Is it necessary or scope creep?
   - Document extras

> HARD-GATE: Do NOT proceed until all requirements are verified

### Phase 3: Quality Gates

1. **Run automated tests**
   ```bash
   npm test
   ```
   - Exit code must be 0
   - All tests must pass

2. **Run lint check**
   ```bash
   npm run lint
   ```
   - Exit code must be 0

3. **Run build**
   ```bash
   npm run build
   ```
   - Must complete without errors

> HARD-GATE: Do NOT proceed until all automated checks pass

### Phase 4: Gap Resolution

If gaps found:

1. **Missing requirements**
   - Document what's missing
   - Implement missing functionality
   - Return to Phase 2

2. **Extra implementation**
   - Evaluate if necessary
   - Remove if scope creep
   - Document if intentional

3. **Test failures**
   - Fix failing tests
   - Return to Phase 3

## Checklist

- [ ] Specification document identified and read
- [ ] Requirements checklist created
- [ ] Each requirement verified against implementation
- [ ] No missing requirements
- [ ] No extra implementation (or documented)
- [ ] All tests pass
- [ ] Lint passes
- [ ] Build succeeds
- [ ] HARD-GATE: All phases complete

## Process Flow

```
[Start: User invokes /verify]
        |
        v
[Phase 1: Specification Review]
        |
        v
[Requirements checklist created?]
   |---[No]---> [Create checklist]
   |                  |
   |                  v
   |            [Return to Phase 1]
   |
   +---[Yes]---> [Phase 2: Implementation Verification]
                    |
                    v
               [All requirements verified?]
                    |
                    +---[No]---> [Document gaps]
                    |                  |
                    |                  v
                    |            [Return to Phase 2]
                    |
                    +---[Yes]---> [Phase 3: Quality Gates]
                                     |
                                     v
                                [All checks pass?]
                                     |
                                     +---[No]---> [Fix issues]
                                     |                  |
                                     |                  v
                                     |            [Return to Phase 3]
                                     |
                                     +---[Yes]---> [Phase 4: Gap Resolution]
                                                      |
                                                      v
                                                 [Gaps found?]
                                                      |
                                                      +---[Yes]---> [Resolve gaps]
                                                      |                   |
                                                      |                   v
                                                      |             [Return to Phase 2]
                                                      |
                                                      +---[No]---> [Complete]
```

## On Failure

If verification cannot pass:

1. Document all gaps in STATE.md
2. List specific blockers
3. Provide recommendations
4. Do NOT mark complete
```

---

## Testing Your Skills

After creating your skill, test it thoroughly.

### Testing Phases

```markdown
## Testing Phases

### Phase 1: Syntax Validation
- Frontmatter parses correctly
- YAML is valid
- No syntax errors

### Phase 2: Trigger Activation
- Skill activates on specified triggers
- Does not activate on similar but different input
- Works with all defined trigger variations

### Phase 3: Instruction Execution
- Each step executes in order
- Steps complete without error
- HARD-GATEs block correctly

### Phase 4: Checklist Verification
- All checklist items are verifiable
- Checklist items execute in order
- HARD-GATE in checklist stops execution

### Phase 5: Error Handling
- Skill handles missing input gracefully
- Skill handles invalid input gracefully
- Skill recovers from errors appropriately
```

### Test Cases Template

```markdown
## Test Cases for [Skill Name]

### Test 1: Normal Execution
**Input:** [standard input]
**Expected:** [expected output/behavior]
**Verification:** [how to verify]

### Test 2: HARD-GATE Blocking
**Input:** [input that fails HARD-GATE]
**Expected:** Execution stops at HARD-GATE
**Verification:** Skill does not proceed past gate

### Test 3: Missing Context
**Input:** [input without required context]
**Expected:** Skill requests missing context
**Verification:** Appropriate error message

### Test 4: Edge Case
**Input:** [edge case input]
**Expected:** [expected handling]
**Verification:** [how to verify]

### Test 5: Error Recovery
**Input:** [input that causes error]
**Expected:** Error handled gracefully
**Verification:** Skill continues or exits cleanly
```

### Testing Checklist

```markdown
## Skill Testing Checklist

- [ ] Skill file is valid YAML/markdown
- [ ] Frontmatter parses without errors
- [ ] All triggers activate the skill
- [ ] Instructions execute in correct order
- [ ] HARD-GATEs block execution correctly
- [ ] Checklist items are all verifiable
- [ ] Skill handles missing input
- [ ] Skill handles invalid input
- [ ] Skill handles edge cases
- [ ] Skill completes successfully when all conditions met
```

---

## Next Steps

Now that you have created your first skill, you can:

- **[Create Commands](02_creating-commands.md)** - Build user entry points that invoke your skills
- **[Design Agents](03_designing-agents.md)** - Create specialized personas for specific tasks
- **[Implement Hooks](04_implementing-hooks.md)** - Add lifecycle event handlers
- **[Review Schema Reference](../05-reference/01_schema-reference.md)** - Deep dive into skill schemas

---

## See Also

- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Detailed skill and command documentation
- [Schema Reference](../05-reference/01_schema-reference.md) - Complete skill schema reference
- [Creating Commands](02_creating-commands.md) - How to create user entry points
- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Platform-specific implementation details
- [Glossary](../05-reference/03_glossary.md) - Term definitions