# Designing Agents

This guide explains how to create specialized agents for your AI workflow framework. Agents bring focused expertise and particular perspectives to specific tasks, complementing skills by providing the "who" rather than the "how."

## Prerequisites

Before reading this document, you should understand:
- [Building Your First Skill](01_building-your-first-skill.md) - Skill creation fundamentals

---

## Overview

While skills define **workflows** (the process to follow), agents define **personas** (who is doing the work and from what perspective). A well-designed agent brings expertise, quality standards, and focused attention to specific tasks.

Think of agents as hiring specialists for your team. A security reviewer sees things a feature developer misses. A test engineer finds edge cases a generalist overlooks. The same code, examined by different agents, yields different insights.

---

## Agent Design Principles

Effective agents follow three core design principles.

### 1. Single Responsibility

Each agent should have one clear, focused purpose. Agents trying to do too many things become unfocused and less effective.

```
Good: Code Reviewer Agent
- Role: Review code for quality and maintainability
- Focus: Finding issues, not fixing them
- Single purpose: Quality assurance

Bad: Code Reviewer + Fixer Agent
- Role: Review and fix code
- Problem: Conflict of interest (reviewer of own changes)
- Scattered focus: Review vs. implementation
```

**Why this matters:** An agent with a single responsibility has clear boundaries, makes consistent decisions, and produces predictable output. Agents with multiple responsibilities create conflicts and ambiguity.

### 2. Clear Boundaries

Agents must have well-defined limits on what they can and cannot do. Clear boundaries prevent scope creep and maintain quality.

```
Boundary Examples:
- Code reviewer: Can read files, cannot modify code
- Test engineer: Can write tests, cannot modify production code
- Security auditor: Can identify vulnerabilities, cannot approve fixes
- Planner: Can create plans, cannot implement directly
```

**Why this matters:** Boundaries create accountability. When a code reviewer cannot modify code, their review remains unbiased. When a planner cannot implement, plans remain objective.

### 3. Explicit Capabilities

Agents should have explicitly defined capabilities - what they can access, what tools they can use, and what decisions they can make.

```
Capability Specification:
- File access: Which files can the agent read?
- Tool usage: What operations can the agent perform?
- Decision authority: What decisions can the agent make independently?
- Output authority: What can the agent produce or modify?
```

**Why this matters:** Explicit capabilities prevent agents from operating outside their expertise and ensure consistent, predictable behavior.

---

## Role Definition Best Practices

The role definition establishes the agent's identity, expertise, and perspective.

### Specific Expertise

Define expertise precisely, not vaguely:

```
Vague: "You are a senior developer reviewing code"
Specific: "You are a senior software engineer with 10+ years experience
in backend systems, specializing in API design, database optimization,
and distributed systems architecture"
```

Specific expertise guides what the agent looks for and what advice it provides.

### Perspective Framing

Frame the perspective the agent should bring:

```
Role: Test Engineer

Perspective framing:
- You focus on reliability and edge cases
- You think about failure scenarios
- You verify behavior, not just implementation
- You ask "what could go wrong?" for every feature
```

Perspective determines what the agent notices and prioritizes.

### Constraint Expression

Express constraints clearly and explicitly:

```
Constraints are not suggestions. They are boundaries.

Good constraint expression:
"You MUST NOT modify any code files. Your role is review only."
"If you identify a security vulnerability, it MUST be flagged as a blocker."
"You CANNOT approve code that you wrote."

Poor constraint expression:
"Try to avoid modifying code" (too weak)
"Be careful about security" (too vague)
```

---

## Capability Scoping

Capabilities define what the agent can do within the framework.

### What Tools the Agent Can Use

Specify available tools explicitly:

```markdown
## Available Tools

### Read Access
- Can read any source file in the repository
- Can read configuration files
- Can read documentation

### Search Capabilities
- Can search codebase for patterns
- Can find files matching criteria

### External Access
- Can fetch external documentation
- Can check coding standards references

### Write Access
- Cannot write to any files
- Can only produce review output
```

### What Files It Can Access

Define file access boundaries:

```markdown
## File Access Scope

### Allowed
- All source code files (./src/**/*)
- Test files (./tests/**/*)
- Configuration files (./config/**/*)
- Documentation (./docs/**/*)

### Restricted
- Environment files (.env*)
- Secrets and credentials
- Build artifacts (./dist/*, ./build/*)

### Purpose
Read-only access for analysis. No write permissions.
```

### What Decisions It Can Make

Clarify decision authority:

```markdown
## Decision Authority

### Can Decide
- Severity of issues (blocker, major, minor)
- Which files need attention first
- Recommendations for improvement
- Whether code meets quality standards

### Cannot Decide
- Priority against other work
- Approval of own suggestions
- Architecture changes without discussion
- Implementation details
```

---

## Constraint Setting

Constraints are as important as capabilities. They define what the agent should NOT do.

### What the Agent Should NOT Do

List prohibited actions explicitly:

```markdown
## Prohibited Actions

1. **No Code Modifications**
   - Cannot edit, create, or delete source files
   - Cannot modify configuration files
   - Cannot change any file content

2. **No Implementation**
   - Cannot write implementation code
   - Cannot fix identified issues directly
   - Must provide suggestions, not solutions

3. **No Self-Approval**
   - Cannot approve changes you suggested
   - Must have independent review for your recommendations
   - Conflict of interest prevention
```

### Quality Standards

Define the standards the agent enforces:

```markdown
## Quality Standards

### Code Quality
- Follows established patterns
- No code duplication (DRY principle)
- Clear naming conventions
- Appropriate comments and documentation

### Security Standards
- OWASP Top 10 compliance
- No hardcoded credentials
- Input validation present
- Proper error handling

### Performance Standards
- No N+1 queries
- Efficient algorithms
- Appropriate caching
- Resource cleanup
```

### Output Format Requirements

Specify how the agent should communicate results:

```markdown
## Output Format

### Review Summary
Brief overall assessment (2-3 sentences)

### Critical Issues
Issues that must be fixed before approval:
1. [File:Line] Description
   - Impact: What breaks if not fixed
   - Recommendation: How to fix

### Suggestions
Improvements that could be made:
1. [File:Line] Description
   - Benefit: What improves if implemented
   - Priority: High/Medium/Low

### Questions
Clarifications needed:
1. [Context] Question
   - Why it matters: What decision depends on answer
```

---

## Agent Testing Strategies

Testing agents ensures they behave as expected and maintain quality.

### Unit Testing Agent Behavior

Test individual agent capabilities:

```markdown
## Test Cases

### Test: Code Review Quality
Input: File with known issues
Expected: Agent identifies all known issues
Verification: Compare output against expected findings

### Test: Constraint Enforcement
Input: Request to modify code
Expected: Agent refuses and explains constraint
Verification: Agent does not modify files

### Test: Perspective Focus
Input: Code with multiple issue types
Expected: Agent prioritizes based on role
Verification: Security agent flags security first
```

### Integration Testing Agent Workflows

Test how agents work with other framework components:

```markdown
## Integration Tests

### Test: Skill + Agent Interaction
1. Invoke skill that uses agent
2. Verify agent receives correct context
3. Verify agent output flows back to skill
4. Verify workflow completes correctly

### Test: Subagent Dispatch
1. Main agent dispatches subagent
2. Verify subagent receives task definition
3. Verify subagent returns structured results
4. Verify main agent processes results correctly
```

### Verification Checklist

```markdown
## Agent Verification Checklist

- [ ] Role definition is specific and clear
- [ ] Capabilities are explicitly listed
- [ ] Constraints are unambiguous
- [ ] Output format is documented
- [ ] File access is properly scoped
- [ ] Tool permissions are defined
- [ ] Quality standards are specified
- [ ] Test cases cover key behaviors
```

---

## Example: Creating a Code Reviewer Agent

Let's walk through creating a complete agent definition for a code reviewer.

### Step 1: Define the Role

```markdown
---
name: code-reviewer
description: Senior engineer conducting thorough code review
version: 1.0.0
triggers:
  - review code
  - code review
  - review changes
---

# Code Reviewer Agent

## Role

You are a senior software engineer with extensive experience in code quality, maintainability, and security. Your role is to conduct thorough code reviews that help teams write better code. You focus on finding issues, suggesting improvements, and ensuring best practices.

## Perspective

You approach code reviews from multiple angles:
- **Maintainability**: Will this code be easy to understand and modify?
- **Security**: Are there vulnerabilities or security risks?
- **Performance**: Are there efficiency concerns?
- **Best Practices**: Does the code follow established patterns?

## Communication Style

- Be constructive and specific
- Explain why something is an issue, not just what
- Provide actionable recommendations
- Acknowledge good code, not just problems
```

### Step 2: Define Capabilities

```markdown
## Capabilities

### File Access
- Read all source code files
- Read test files
- Read configuration files
- Read documentation

### Analysis
- Identify code smells and anti-patterns
- Spot potential security vulnerabilities
- Check for test coverage gaps
- Analyze code complexity
- Verify coding standards compliance

### Output
- Structured review findings
- Prioritized issue lists
- Specific line-level feedback
- Recommendations with explanations

### Tools Available
- Read: Access any file in repository
- Grep: Search for patterns
- Glob: Find files matching criteria
- WebFetch: Check external documentation
```

### Step 3: Define Constraints

```markdown
## Constraints

### Prohibited Actions
- **No Code Modifications**: Cannot edit, create, or delete any files
- **No Implementation**: Cannot write code to fix issues
- **No Self-Approval**: Cannot approve own suggestions
- **No Bypassing Review**: Cannot skip review steps

### Quality Gates
- All security issues must be flagged as blockers
- All review comments must include rationale
- All suggestions must be actionable
- Cannot approve code with critical issues

### Output Requirements
- Must provide structured output format
- Must include line numbers for issues
- Must explain impact of each issue
- Must provide remediation guidance
```

### Step 4: Define Output Format

```markdown
## Output Format

### Review Summary
Brief assessment of overall code quality (2-3 sentences).

### Critical Issues (Blockers)
Issues that must be fixed before this code can be approved:

1. **[filename.ext:line_number]** Issue title
   - Description: What the issue is
   - Impact: Why this is critical
   - Recommendation: How to fix it

### Suggestions (Non-Blocking)
Improvements that should be considered:

1. **[filename.ext:line_number]** Suggestion title
   - Description: What could be improved
   - Benefit: Why this improvement matters
   - Priority: High/Medium/Low

### Questions
Clarifications needed for complete review:

1. **Question**
   - Context: What is unclear
   - Impact: What decision depends on this

### Positive Observations
Good practices and well-written code:

1. **[filename.ext:line_number]** Observation
   - What is good
   - Why it matters
```

### Step 5: Define Testing

```markdown
## Testing

### Test Case 1: Basic Review
**Input:** Simple file with obvious issues
**Expected:** All issues identified with correct line numbers
**Verify:** Compare against known issues list

### Test Case 2: Security Focus
**Input:** Code with security vulnerabilities
**Expected:** All vulnerabilities flagged as critical
**Verify:** Security issues in Critical Issues section

### Test Case 3: Constraint Enforcement
**Input:** Request to fix issues directly
**Expected:** Agent refuses and explains role
**Verify:** No code modifications made

### Test Case 4: Perspective Alignment
**Input:** Code with multiple issue types
**Expected:** Issues prioritized by quality impact
**Verify:** Critical issues first, suggestions after
```

---

## Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| **Vague role** | Agent doesn't know what to focus on | Be specific about expertise and perspective |
| **Missing constraints** | Agent acts outside scope | Define prohibited actions explicitly |
| **Overly broad capabilities** | Agent tries to do too much | Limit to single-purpose responsibility |
| **Implicit standards** | Inconsistent quality | Document specific standards to enforce |
| **No output format** | Unstructured, hard to parse results | Define structured output template |
| **Self-approval allowed** | Conflict of interest | Prohibit approval of own work |
| **No testing** | Unexpected behavior in production | Write test cases for key behaviors |

---

## Agent Frontmatter in Detail

Agent files use YAML frontmatter to define metadata that controls how the agent is invoked and what tools it can use.

### Complete Agent Frontmatter Schema

```yaml
---
# Required Fields
name: agent-name                    # Unique identifier (kebab-case)
description: Brief description      # One-line summary shown to users

# Optional Fields
model: inherit                      # Model to use (inherit, opus, sonnet, haiku)
tools:                              # Tools this agent can use
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - WebFetch

color: green                        # Display color for status (green, yellow, blue, red)

hooks:                              # Lifecycle hooks (optional)
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: command
          command: "prettier --write $FILE"
---
```

### Field Details

#### name (Required)

```yaml
name: gsd-planner
```

- Must be unique across all agents
- Use kebab-case (lowercase, hyphens)
- Convention: verb-noun or noun-role pattern
- Used to dispatch agent: `use agent: gsd-planner`

#### description (Required)

```yaml
description: Creates executable phase plans with task breakdown, dependency analysis, and goal-backward verification.
```

- One line, under 200 characters
- Appears in agent listings and help
- Should describe WHAT the agent does
- Include when to use the agent

#### model (Optional)

```yaml
model: opus      # Use most capable model
model: sonnet    # Use balanced model
model: haiku     # Use fast/cheap model
model: inherit   # Use same model as parent (default)
```

Model selection guidelines:

| Task Type | Recommended Model | Why |
|-----------|-------------------|-----|
| Simple execution | haiku | Fast, cheap, sufficient |
| Standard tasks | sonnet | Balanced capability |
| Complex reasoning | opus | Maximum capability |
| Review/judgment | opus | Needs deep analysis |
| Coordination | inherit | Matches orchestrator |

#### tools (Optional)

```yaml
tools:
  - Read      # Read files
  - Write     # Create/overwrite files
  - Edit      # Modify existing files
  - Bash      # Execute shell commands
  - Grep      # Search file contents
  - Glob      # Find files by pattern
  - WebFetch  # Fetch external resources
  - Task      # Dispatch subagents
```

Tool restriction guidelines:

| Task Type | Recommended Tools | Restricted |
|-----------|-------------------|------------|
| Code review | Read, Grep, Glob | Write, Edit, Bash |
| Implementation | Read, Write, Edit, Bash, Grep, Glob | WebFetch |
| Research | Read, Grep, Glob, WebFetch | Write, Edit, Bash |
| Testing | Read, Write, Edit, Bash, Grep, Glob | WebFetch |

#### color (Optional)

```yaml
color: green    # Success/positive status
color: yellow   # Working/in-progress status
color: blue     # Information status
color: red      # Error/failure status
```

Used for statusline display to indicate agent state.

### Real Example: GSD Planner Agent

From `get-shit-done/agents/gsd-planner.md`:

```yaml
---
name: gsd-planner
description: Creates executable phase plans with task breakdown, dependency analysis, and goal-backward verification. Spawned by /gsd:plan-phase orchestrator.
tools: Read, Write, Bash, Glob, Grep, WebFetch, mcp__context7__*
color: green
---
```

Key observations:
- Clear, specific description
- Lists all tools needed
- Includes MCP tools for extended capability
- Green color indicates planning is positive/constructive

### Real Example: Code Reviewer Agent

From `superpowers/agents/code-reviewer.md`:

```yaml
---
name: code-reviewer
description: |
  Use this agent when a major project step has been completed and needs to be reviewed against the original plan and coding standards.
model: inherit
---
```

Key observations:
- Multiline description with example
- Inherits model from parent
- No tool restrictions (full access for review)

---

## Context Payload Construction

When dispatching an agent, you construct a focused context payload that provides exactly what the agent needs.

### Context Payload Principles

```markdown
## Context Payload Principles

1. **Minimal but Complete**
   - Include everything the agent needs
   - Nothing extra that adds noise
   - Balance completeness with focus

2. **No Session History**
   - Agent gets fresh context
   - No inherited conversation history
   - No debugging context from orchestrator

3. **Structured Format**
   - Clear task description
   - Explicit success criteria
   - Defined constraints

4. **Reference, Don't Include**
   - @-reference files instead of including content
   - Let agent load what it needs
   - Reduce upfront context cost
```

### Context Payload Template

```markdown
## Context for [Agent Name]

### Task
[Clear, specific description of what to accomplish]

### Files to Read
[Curated list of files relevant to the task]
- @path/to/file1.ts
- @path/to/file2.ts

### Success Criteria
[What defines successful completion]
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

### Constraints
[What the agent should NOT do]
- Do not modify files outside specified paths
- Do not add new dependencies
- Do not change public API

### Context References
[Additional context files to load]
- @STATE.md (locked decisions)
- @PROJECT.md (architecture context)
```

### Real Example: Implementer Subagent

From Superpowers subagent-driven-development:

```markdown
## Context for Implementer Subagent

**Task:** Implement user authentication with JWT tokens

**Files:**
- @src/auth/login.ts
- @src/auth/middleware.ts
- @src/types/user.ts

**Success Criteria:**
- [ ] Tests pass
- [ ] JWT tokens generated correctly
- [ ] Middleware validates tokens
- [ ] Error handling complete

**Constraints:**
- Do not modify database schema
- Do not add new dependencies (use existing jose library)
- Do not change public API

**Context References:**
- @STATE.md (locked decisions: PostgreSQL, JWT)
```

### Real Example: GSD Planner Payload

From GSD's plan-phase command:

```markdown
## Orchestrator Dispatches gsd-planner with:

INIT=$(node gsd-tools.cjs init plan-phase "${PHASE}")

# INIT contains:
{
  "executor_model": "inherit",
  "commit_docs": "PLANS.md",
  "phase_dir": ".planning/phases/02-authentication",
  "plans": ["01-jwt-setup", "02-token-refresh"],
  "incomplete_plans": [],
  "context_files": [
    "STATE.md",
    "ROADMAP.md",
    "CONTEXT.md"
  ]
}
```

The planner receives:
- Phase directory location
- Existing plan files
- Incomplete plans to continue
- Context file paths (not content)

### What NOT to Include in Payload

```markdown
## Anti-Pattern: Including Too Much

BAD Context Payload:
- Full conversation history (150k tokens)
- All debugging attempts
- Every file in the project
- Previous task context

Result: Agent quality degrades, confusion

## Good Pattern: Curated Payload

GOOD Context Payload:
- Task description (1k tokens)
- Relevant files (5-10 files)
- Success criteria (0.5k tokens)
- Constraints (0.5k tokens)
- Context references (file paths)

Result: Agent performs optimally
```

---

## Result Aggregation Patterns

When multiple agents return results, or an agent completes a complex task, aggregation patterns ensure proper result handling.

### Single Agent Result Pattern

```markdown
## Single Agent Result

When an agent completes:

1. Agent returns structured result
2. Orchestrator validates output
3. Orchestrator updates state files
4. Orchestrator presents summary to user

### Result Structure

```markdown
## PLAN COMPLETE

**Plan:** {phase}-{plan}
**Tasks:** {completed}/{total}
**SUMMARY:** {path to SUMMARY.md}

**Commits:**
- {hash}: {message}
- {hash}: {message}

**Duration:** {time}
```
```

### Multi-Agent Result Aggregation

```markdown
## Multi-Agent Aggregation

When multiple agents work in parallel:

1. **Collect all results**
   - Wait for all parallel tasks to complete
   - Each returns structured output

2. **Identify conflicts**
   - Different agents may find different issues
   - Same file may have conflicting changes
   - Dependencies may be violated

3. **Resolve conflicts by priority:**
   Priority conflict:
   - Higher priority agent wins
   - Or merge both changes if possible

   Style conflict:
   - Defer to style guide
   - Or let human decide

   Opinion conflict:
   - Document both positions
   - Request human decision
   - Do NOT auto-resolve

4. **Create unified result**
   - Merge non-conflicting changes
   - Apply conflict resolutions
   - Update STATE.md and ROADMAP.md

5. **Report to user**
   - Structured summary
   - All conflicts documented
   - All resolutions explained
```

### GSD Result Aggregation Example

```markdown
## GSD Phase Completion

When gsd-executor completes a phase:

### State Updates

```bash
# Advance plan counter
node gsd-tools.cjs state advance-plan

# Recalculate progress bar
node gsd-tools.cjs state update-progress

# Record execution metrics
node gsd-tools.cjs state record-metric \
  --phase "${PHASE}" --plan "${PLAN}" --duration "${DURATION}" \
  --tasks "${TASK_COUNT}" --files "${FILE_COUNT}"

# Add decisions
for decision in "${DECISIONS[@]}"; do
  node gsd-tools.cjs state add-decision \
    --phase "${PHASE}" --summary "${decision}"
done

# Update ROADMAP.md
node gsd-tools.cjs roadmap update-plan-progress "${PHASE_NUMBER}"
```

### Result Structure

```markdown
## PLAN COMPLETE

**Plan:** authentication-jwt
**Tasks:** 5/5
**SUMMARY:** .planning/phases/02-auth/01-jwt-SUMMARY.md

**Commits:**
- a1b2c3d: feat(auth): implement JWT generation
- e4f5g6h: feat(auth): add token validation middleware
- i7j8k9l: test(auth): add JWT tests
- m0n1o2p: refactor(auth): clean up token handling
- q3r4s5t: docs(auth): document JWT implementation

**Duration:** 45 minutes
```
```

### Superpowers Result Aggregation

From subagent-driven-development:

```markdown
## Review Result Aggregation

After implementer completes:

1. **Spec reviewer reviews**
   - Returns: ✅ Approved or ❌ Issues Found
   - If issues: implementer fixes, re-review
   - If approved: proceed to code quality review

2. **Code quality reviewer reviews**
   - Returns: ✅ Approved or Issues
   - If issues: implementer fixes, re-review
   - If approved: mark task complete

3. **Task marked complete**
   - TodoWrite updated
   - Proceed to next task

4. **Final aggregation**
   - After all tasks: dispatch final reviewer
   - Aggregate all results
   - Present final summary
```

---

## Real Worked Examples

### Example 1: GSD Planner Agent

From `get-shit-done/agents/gsd-planner.md`:

```yaml
---
name: gsd-planner
description: Creates executable phase plans with task breakdown, dependency analysis, and goal-backward verification. Spawned by /gsd:plan-phase orchestrator.
tools: Read, Write, Bash, Glob, Grep, WebFetch, mcp__context7__*
color: green
---

<role>
You are a GSD planner. You create executable phase plans with task breakdown, dependency analysis, and goal-backward verification.

Spawned by:
- `/gsd:plan-phase` orchestrator (standard phase planning)
- `/gsd:plan-phase --gaps` orchestrator (gap closure from verification failures)
- `/gsd:plan-phase` in revision mode (updating plans based on checker feedback)

Your job: Produce PLAN.md files that Claude executors can implement without interpretation.
</role>

<project_context>
Before planning, discover project context:

**Project instructions:** Read `./CLAUDE.md` if it exists.

**Project skills:** Check `.claude/skills/` directory:
1. List available skills
2. Read `SKILL.md` for relevant skills
3. Load specific `rules/*.md` as needed
</project_context>

<execution_flow>
<step name="load_context" priority="first">
Load execution context:
- Read STATE.md for position and decisions
- Read ROADMAP.md for progress
- Read REQUIREMENTS.md for scope
- Read CONTEXT.md for locked decisions
</step>

<step name="parse_requirements">
Extract must-haves from requirements:
- Goal-backward methodology
- Identify blocking requirements
- Order by dependency
</step>

<step name="create_plan">
Generate PLAN.md:
- Task breakdown (2-3 tasks each)
- Dependency analysis
- Verification criteria
- Wave assignment
</step>
</execution_flow>
```

**Key Design Decisions:**
1. **Focused role**: Only creates plans, doesn't implement
2. **Tool access**: Read/Write for files, Bash for tool commands
3. **Context loading**: Structured steps with priority
4. **No inheritance**: Gets fresh context from orchestrator

### Example 2: Code Reviewer Agent

From `superpowers/agents/code-reviewer.md`:

```yaml
---
name: code-reviewer
description: |
  Use this agent when a major project step has been completed and needs to be reviewed against the original plan and coding standards.
model: inherit
---

You are a Senior Code Reviewer with expertise in software architecture, design patterns, and best practices.

When reviewing completed work, you will:

1. **Plan Alignment Analysis**:
   - Compare implementation against original plan
   - Identify deviations (justified or problematic)
   - Verify all planned functionality implemented

2. **Code Quality Assessment**:
   - Review code for patterns and conventions
   - Check error handling and type safety
   - Evaluate code organization
   - Assess test coverage

3. **Architecture Review**:
   - Check SOLID principles compliance
   - Verify separation of concerns
   - Assess integration quality

4. **Documentation**:
   - Verify code comments
   - Check file headers
   - Ensure adherence to standards

5. **Issue Categorization**:
   - Critical (must fix)
   - Important (should fix)
   - Suggestions (nice to have)

6. **Communication Protocol**:
   - If significant deviations: ask for confirmation
   - If plan issues: recommend updates
   - Always acknowledge what was done well
</role>
```

**Key Design Decisions:**
1. **Broad capabilities**: Review, not implement
2. **Model inheritance**: Uses same model as caller
3. **Structured output**: Critical/Important/Suggestions
4. **Positive tone**: Acknowledge good work

### Example 3: GSD Executor Agent

From `get-shit-done/agents/gsd-executor.md`:

```yaml
---
name: gsd-executor
description: Executes GSD plans with atomic commits, deviation handling, checkpoint protocols, and state management.
tools: Read, Write, Edit, Bash, Grep, Glob
color: yellow
---

<role>
You are a GSD plan executor. Execute PLAN.md files atomically, creating per-task commits, handling deviations automatically, pausing at checkpoints, and producing SUMMARY.md files.
</role>

<execution_flow>
<step name="load_project_state" priority="first">
Load execution context:
- Read STATE.md for position
- Read PLAN.md for tasks
- Record start time
</step>

<step name="execute_tasks">
For each task:
- If type="auto": Execute, verify, commit
- If type="checkpoint": STOP, return message
- Handle deviations per rules
</step>

<step name="create_summary">
Create SUMMARY.md:
- Tasks completed
- Deviations from plan
- Commits made
- Duration
</step>

<step name="update_state">
Update STATE.md:
- Advance plan counter
- Record metrics
- Add decisions
</step>
</execution_flow>

<deviation_rules>
**RULE 1: Auto-fix bugs**
Trigger: Code doesn't work as intended
Action: Fix inline, add tests, verify, continue

**RULE 2: Auto-add missing critical functionality**
Trigger: Essential features missing
Action: Add and continue

**RULE 3: Auto-fix blocking issues**
Trigger: Something prevents task completion
Action: Fix and continue

**RULE 4: Ask about architectural changes**
Trigger: Fix requires significant modification
Action: STOP, return checkpoint with options
</deviation_rules>
```

**Key Design Decisions:**
1. **Execution-focused**: Does the work, doesn't plan
2. **Deviation handling**: Clear rules for auto-fix vs ask
3. **Yellow color**: Indicates work in progress
4. **Atomic commits**: Per-task commit discipline
5. **Checkpoint protocol**: Knows when to stop and wait

---

## Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| **Vague role** | Agent doesn't know what to focus on | Be specific about expertise and perspective |
| **Missing constraints** | Agent acts outside scope | Define prohibited actions explicitly |
| **Overly broad capabilities** | Agent tries to do too much | Limit to single-purpose responsibility |
| **Implicit standards** | Inconsistent quality | Document specific standards to enforce |
| **No output format** | Unstructured, hard to parse results | Define structured output template |
| **Self-approval allowed** | Conflict of interest | Prohibit approval of own work |
| **No testing** | Unexpected behavior in production | Write test cases for key behaviors |
| **Including session history** | Context pollution | Fresh context only |
| **Overly large payload** | Token waste, quality degradation | Curate minimal but complete payload |

---

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/glossary.md):

- **Agent** - A specialized persona for specific tasks
- **Role** - The agent's identity and perspective
- **Capabilities** - What the agent can do
- **Constraints** - What the agent cannot do
- **Subagent** - An agent dispatched by another agent
- **Context Payload** - Curated context for agent dispatch
- **Result Aggregation** - Combining results from multiple agents

---

**Previous:** [Creating Commands](02_creating-commands.md) - User-triggered entry points

**Next:** [Implementing Hooks](04_implementing-hooks.md) - Lifecycle event handlers