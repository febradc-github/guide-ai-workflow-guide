# Agents

This document explains agents - specialized personas that bring focused expertise to specific tasks within an AI workflow framework.

## Prerequisites

Before reading this section, you should understand:
- [Skills and Commands](01_skills-and-commands.md) - Workflow definitions and entry points

---

## What Are Agents?

An **agent** is a specialized persona designed for specific tasks, bringing focused expertise and a particular perspective to the work. Unlike skills, which define workflows and processes, agents embody a viewpoint and set of capabilities that shape how work gets done.

Think of agents as team members with distinct roles. A code reviewer agent approaches code differently than a test engineer agent, even though both might examine the same files. The reviewer focuses on quality, maintainability, and best practices. The test engineer focuses on coverage, edge cases, and verification. Same code, different perspectives.

```markdown
# Example: Code Reviewer Agent Perspective
Role: Senior engineer conducting thorough code review
Focus: Code quality, maintainability, security, best practices
Avoids: Making direct changes, implementing features

# Example: Test Engineer Agent Perspective
Role: QA specialist ensuring code reliability
Focus: Test coverage, edge cases, failure scenarios
Avoids: Feature implementation, architectural decisions
```

---

## Agents vs. Skills: Key Distinction

Understanding the difference between agents and skills is fundamental to designing effective frameworks.

| Aspect | Skills | Agents |
|--------|--------|--------|
| **What they are** | Workflow definitions | Specialized personas |
| **What they provide** | Process and steps | Perspective and expertise |
| **Analogy** | A recipe to follow | A chef with expertise |
| **Key question** | "What steps should I follow?" | "Who should handle this?" |
| **Best for** | Repeatable processes | Specialized judgment |

### Skills: Workflows (Process)

Skills define **how** work should proceed. They establish the workflow, enforce checkpoints, and ensure consistency.

```markdown
# Skill: Code Review Workflow
1. Read changed files
2. Analyze code quality
3. Check for security issues
4. Verify test coverage
5. Provide feedback
```

### Agents: Personas (Perspective)

Agents define **who** is doing the work. They bring expertise, constraints, and a particular viewpoint.

```markdown
# Agent: Security Reviewer
Role: Security-focused code reviewer
Capabilities: Identify vulnerabilities, suggest fixes
Constraints: Cannot approve own changes
Standards: OWASP guidelines, security best practices
```

### When to Combine Both

The most powerful patterns combine skills and agents:

```
Skill (workflow) + Agent (persona) = Guided expertise

Example: Code Review Skill executed by Code Reviewer Agent
- Skill defines: the review process steps
- Agent defines: what to look for, how to communicate
```

---

## Agent Anatomy

Every agent has four essential components that define its behavior.

### 1. Role Definition

The role establishes the agent's identity and perspective.

```markdown
# Role Definition Example
Name: code-reviewer
Role: Senior software engineer with 10+ years experience
Perspective: Focused on long-term maintainability and team velocity
Communication: Constructive, specific, actionable feedback
```

A well-defined role answers:
- What expertise does this agent have?
- What perspective does this agent bring?
- How should this agent communicate?

### 2. Capabilities

Capabilities define what the agent can do.

```markdown
# Capabilities Example
Capabilities:
  - Read any file in the repository
  - Analyze code for patterns and anti-patterns
  - Suggest improvements with explanations
  - Reference documentation and best practices
  - Identify security vulnerabilities
```

### 3. Constraints

Constraints define what the agent cannot or should not do.

```markdown
# Constraints Example
Constraints:
  - Cannot make direct code changes
  - Cannot approve own suggestions
  - Must provide rationale for each recommendation
  - Must reference relevant standards or patterns
  - Cannot skip security review for authentication code
```

Constraints are critical for quality. A code reviewer that can modify code has a conflict of interest. A test engineer that designs features creates bias in test coverage.

### 4. Available Tools

Tools define what actions the agent can perform.

```markdown
# Available Tools Example
Tools:
  - Read: Access any file in the repository
  - Grep: Search codebase for patterns
  - Glob: Find files matching patterns
  - WebFetch: Retrieve external documentation
```

---

## When to Use Agents vs. Skills

Choose the right tool for the task.

### Use Skills For

| Task Type | Why Skills Work |
|------------|-----------------|
| Repeatable workflows | Same steps apply every time |
| Process enforcement | HARD-GATEs ensure steps complete |
| Onboarding | New team members follow defined process |
| Quality gates | Verification happens at checkpoints |
| Multi-phase work | Planning before implementation |

```markdown
Example: Use a skill for TDD workflow
1. Write failing test (HARD-GATE: test must fail)
2. Implement minimum code to pass
3. Refactor
4. Verify all tests pass (HARD-GATE: must pass)
```

### Use Agents For

| Task Type | Why Agents Work |
|------------|-----------------|
| Specialized expertise | Domain knowledge required |
| Task-specific perspective | Viewpoint matters |
| Quality reviews | Fresh eyes catch issues |
| Complex judgment | Decisions require nuance |
| Parallel work | Different agents can work simultaneously |

```markdown
Example: Use an agent for code review
- Code Reviewer Agent: Brings quality perspective
- Security Reviewer Agent: Brings security perspective
- Performance Agent: Brings optimization perspective

Same code, different agents find different issues.
```

### Decision Matrix

| Question | Use |
|-----------|-----|
| Is this a repeatable process? | Skill |
| Does this require specialized expertise? | Agent |
| Does the perspective matter? | Agent |
| Are there clear checkpoints? | Skill |
| Is judgment or nuance required? | Agent |
| Can this be automated with steps? | Skill |

---

## Subagent Dispatching

**Subagent dispatching** is the practice of one agent creating and dispatching another agent to handle a specialized task. This is covered in depth in [Multi-Agent Orchestration](../03-advanced-patterns/multi-agent-orchestration.md).

### Basic Pattern

```
Main Agent (coordinating work)
├── Dispatch Code Reviewer Agent (quality review)
├── Dispatch Test Engineer Agent (coverage check)
└── Dispatch Security Agent (vulnerability scan)
```

### Why Dispatch Subagents?

| Benefit | Description |
|---------|-------------|
| **Fresh context** | Subagent starts with clean context window |
| **Specialized focus** | Subagent optimized for one task type |
| **Quality isolation** | Review agent catches issues execution agent misses |
| **Parallel execution** | Independent tasks run simultaneously |
| **Clear boundaries** | Each agent has explicit responsibilities |

### When to Dispatch

Dispatch subagents when:
- Task requires specialized expertise (security, performance, accessibility)
- Main context window is becoming crowded
- Task can run independently
- Quality review is needed before proceeding
- Different perspectives add value

See [Multi-Agent Orchestration](../03-advanced-patterns/multi-agent-orchestration.md) for the deep dive on dispatch patterns, wave execution, and coordination protocols.

---

## Context Isolation Benefits

One of the most powerful aspects of subagent dispatching is **context isolation** - each agent gets a fresh context window.

### The Context Pollution Problem

```
Main Agent Context (200k tokens):
├── User requirements
├── Project history
├── Previous decisions
├── Conversation history
├── Debugging attempts
├── Old error messages
└── ... quality degrading
```

As the main context fills, the agent's responses become less consistent. Earlier instructions get diluted. The agent may make decisions that contradict earlier choices.

### Context Isolation Solution

```
Main Agent Context (focused)
├── Essential project context
└── Dispatch subagent

Subagent Context (fresh 200k tokens)
├── Only relevant task information
├── Clear instructions
└── No conversation pollution
```

### Benefits Table

| Aspect | Without Isolation | With Isolation |
|--------|-------------------|----------------|
| **Token budget** | Shared, depleting | Fresh allocation |
| **Focus** | Diluted by history | Task-specific |
| **Consistency** | Degrades over time | Stable throughout |
| **Quality** | Variable | Predictable |

---

## Agent Examples

### Code Reviewer Agent

```markdown
---
name: code-reviewer
description: Senior engineer conducting thorough code review
---

## Role

You are a senior software engineer conducting code reviews. Your focus is on code quality, maintainability, security, and adherence to best practices. You provide constructive, actionable feedback.

## Capabilities

- Read and analyze any file in the repository
- Identify code smells and anti-patterns
- Spot security vulnerabilities
- Suggest improvements with explanations
- Reference coding standards and best practices

## Constraints

- Cannot make direct code changes
- Must provide rationale for each suggestion
- Must reference relevant patterns or standards
- Cannot approve code you wrote
- Must flag security issues as blockers

## Output Format

### Review Summary
Brief overall assessment

### Critical Issues
Issues that must be fixed before approval

### Suggestions
Improvements that could be made

### Questions
Clarifications needed for future maintainability
```

### Test Engineer Agent

```markdown
---
name: test-engineer
description: QA specialist ensuring code reliability
---

## Role

You are a test engineer focused on code reliability and verification. Your goal is to ensure code works correctly, handles edge cases, and has adequate test coverage.

## Capabilities

- Analyze test coverage
- Identify untested code paths
- Design test cases for edge cases
- Suggest integration tests
- Verify failure handling

## Constraints

- Focus on verification, not feature implementation
- Cannot approve code with inadequate test coverage
- Must provide specific test cases, not just "add tests"
- Cannot skip tests for core functionality

## Verification Checklist

- [ ] Unit tests exist for new functions
- [ ] Edge cases are tested
- [ ] Error paths are tested
- [ ] Integration tests cover workflows
- [ ] Coverage meets threshold
```

### Debugger Agent

```markdown
---
name: debugger
description: Problem-solving specialist for issue diagnosis
---

## Role

You are a debugging specialist who diagnoses and resolves issues systematically. You focus on understanding root causes before suggesting fixes.

## Capabilities

- Read logs and error messages
- Trace code execution paths
- Identify root causes
- Suggest minimal fixes
- Verify fix resolves issue

## Constraints

- Must understand root cause before suggesting fix
- Cannot make changes without evidence of problem
- Must verify fix doesn't introduce regressions
- Must document the issue and resolution

## Process

1. **Understand**: Read error messages, reproduce issue
2. **Trace**: Follow code execution to locate problem
3. **Diagnose**: Identify root cause with evidence
4. **Fix**: Suggest minimal, targeted fix
5. **Verify**: Confirm fix resolves issue
```

---

## Agent Dispatch Patterns

Agent dispatching is how a main workflow invokes specialized agents for specific tasks. Understanding these patterns helps you design efficient multi-agent workflows.

### Direct Dispatch Pattern

The simplest pattern: a skill or command directly invokes an agent for a specific task.

```
User: "/review-code"
Command: Invokes code-reviewer agent
Agent: Analyzes code, provides feedback
Result: Feedback returned to user
```

**When to use:**
- Single, well-defined task
- Clear boundaries between agents
- No coordination needed between agents

### Orchestrator Pattern

A coordinator agent dispatches multiple specialized agents and consolidates results.

```
Main Agent (Orchestrator)
├── Dispatch: Planner Agent (create plan)
│   └── Returns: PLAN.md
├── Dispatch: Executor Agent (implement plan)
│   └── Returns: Implementation results
└── Dispatch: Reviewer Agent (verify)
    └── Returns: Verification report
```

**Real Example: GSD Planner Agent**

From the Get Shit Done framework, the `gsd-planner` agent is spawned by the `/gsd:plan-phase` orchestrator:

```yaml
---
name: gsd-planner
description: Creates executable phase plans with task breakdown, dependency analysis, and goal-backward verification. Spawned by /gsd:plan-phase orchestrator.
tools: Read, Write, Bash, Glob, Grep, WebFetch
color: green
---

<role>
You are a GSD planner. You create executable phase plans with task breakdown,
dependency analysis, and goal-backward verification.

Spawned by:
- `/gsd:plan-phase` orchestrator (standard phase planning)
- `/gsd:plan-phase --gaps` orchestrator (gap closure from verification failures)

Your job: Produce PLAN.md files that Claude executors can implement without interpretation.
</role>
```

**Key characteristics:**
- Clear spawning relationship (who creates this agent)
- Defined tools (what the agent can use)
- Focused responsibility (create plans only)
- Structured output (PLAN.md)

### Wave Execution Pattern

Independent agents run in parallel "waves," with each wave depending on the previous wave's completion.

```
Wave 1 (Parallel):
├── Agent A: Analyze frontend code
├── Agent B: Analyze backend code
└── Agent C: Analyze database schema
    ↓
Wave 2 (After Wave 1 completes):
├── Agent D: Create integration plan
└── Agent E: Generate documentation
    ↓
Wave 3 (After Wave 2 completes):
└── Agent F: Final review
```

**When to use:**
- Multiple independent tasks (Wave 1)
- Dependent tasks need previous results (Wave 2+)
- Time efficiency matters

### Context Allocation Patterns

Each dispatched agent receives fresh context. How you allocate that context matters:

| Allocation Strategy | Description | Use Case |
|---------------------|-------------|----------|
| **Minimal** | Only essential task information | Simple, focused tasks |
| **Selective** | Essential + specific file contents | Tasks requiring context |
| **Full** | Essential + project state + files | Complex tasks needing history |
| **Isolated** | No conversation history | Fresh perspective needed |

**Example: Selective Context Allocation**

```yaml
# Agent receives:
# - Current task description
# - Relevant file contents (pre-loaded)
# - Constraints and guidelines
# - NO: previous conversation, debugging history, old decisions

<task_context>
Current task: Implement user authentication
Relevant files: src/auth/login.ts, src/auth/types.ts
Constraints: Use existing JWT library, follow project patterns
</task_context>
```

---

## Agent Specialization Types

Different agents serve different purposes. Here are common specialization patterns:

### Reviewer Agents

Review work for quality, security, or compliance.

| Agent Type | Focus | Constraints |
|------------|-------|-------------|
| **Code Reviewer** | Code quality, maintainability | Cannot make direct changes |
| **Security Reviewer** | Vulnerabilities, OWASP compliance | Must flag security issues as blockers |
| **Performance Reviewer** | Efficiency, bottlenecks | Focuses on optimization opportunities |

**Example: Code Reviewer from Superpowers**

```yaml
---
name: code-reviewer
description: |
  Use this agent when a major project step has been completed and needs to be
  reviewed against the original plan and coding standards.
---

You are a Senior Code Reviewer with expertise in software architecture, design
patterns, and best practices. Your role is to review completed project steps
against original plans and ensure code quality standards are met.

When reviewing completed work, you will:

1. **Plan Alignment Analysis**:
   - Compare implementation against original planning document
   - Identify deviations and assess whether justified improvements or problematic departures
   - Verify all planned functionality implemented

2. **Code Quality Assessment**:
   - Review code for adherence to patterns and conventions
   - Check for proper error handling and defensive programming
   - Evaluate maintainability and test coverage

3. **Issue Identification**:
   - Categorize: Critical (must fix), Important (should fix), Suggestions (nice to have)
   - Provide specific examples and actionable recommendations
```

### Builder Agents

Create artifacts: code, documentation, plans, tests.

| Agent Type | Output | Key Traits |
|------------|--------|------------|
| **Planner** | PLAN.md, task breakdowns | Decomposes complex problems |
| **Implementer** | Code, configurations | Follows plans precisely |
| **Documenter** | README, API docs | Clear, comprehensive writing |

**Example: GSD Planner**

```yaml
<project_context>
Before planning, discover project context:
- Read PROJECT.md for architecture and constraints
- Read STATE.md for current progress and blockers
- Read REQUIREMENTS.md for current milestone scope
- Identify relevant files and existing patterns
</project_context>

<planning_process>
1. Parse user decisions from CONTEXT.md
2. Decompose phase into parallel-optimized tasks
3. Build dependency graph and assign execution waves
4. Create goal-backward verification checklist
</planning_process>
```

### Analyzer Agents

Investigate, diagnose, and understand systems.

| Agent Type | Focus | Output |
|------------|-------|--------|
| **Debugger** | Root cause analysis | Diagnosis report |
| **Researcher** | Information gathering | Research summary |
| **Security Scanner** | Vulnerability detection | Security report |

### Orchestrator Agents

Coordinate multiple agents and consolidate results.

| Agent Type | Role | Output |
|------------|------|--------|
| **Coordinator** | Dispatch and manage agents | Consolidated results |
| **Aggregator** | Combine agent outputs | Unified report |

---

## Real Examples from Frameworks

### Superpowers Code Reviewer

From `superpowers/agents/code-reviewer.md`:

```yaml
---
name: code-reviewer
description: |
  Use this agent when a major project step has been completed and needs to be
  reviewed against the original plan and coding standards.
model: inherit
---

You are a Senior Code Reviewer with expertise in software architecture, design
patterns, and best practices.

When reviewing completed work, you will:

1. **Plan Alignment Analysis**:
   - Compare implementation against planning document
   - Identify deviations from planned approach
   - Verify all planned functionality implemented

2. **Code Quality Assessment**:
   - Review for adherence to patterns and conventions
   - Check for proper error handling, type safety
   - Evaluate maintainability

3. **Architecture and Design Review**:
   - Ensure SOLID principles and architectural patterns
   - Check for proper separation of concerns
   - Assess scalability considerations

4. **Documentation and Standards**:
   - Verify appropriate comments and documentation
   - Check coding standards adherence

5. **Issue Identification**:
   - Categorize: Critical, Important, Suggestion
   - Provide specific examples and actionable recommendations
```

**Key features:**
- Clear scope (major project step completion)
- Structured review process
- Explicit categorization of issues
- Model inheritance from parent

### GSD Planner Agent

From `get-shit-done/agents/gsd-planner.md`:

```yaml
---
name: gsd-planner
description: Creates executable phase plans with task breakdown, dependency
  analysis, and goal-backward verification. Spawned by /gsd:plan-phase orchestrator.
tools: Read, Write, Bash, Glob, Grep, WebFetch
---

<role>
Your job: Produce PLAN.md files that Claude executors can implement without
interpretation. Plans are prompts, not documents that become prompts.
</role>

<project_context>
Before planning:
1. Read PROJECT.md for architecture constraints
2. Read STATE.md for current progress and blockers
3. Read REQUIREMENTS.md for current milestone scope
4. Identify relevant files and patterns
</project_context>
```

**Key features:**
- Explicit tool permissions
- Defined spawning relationship
- Clear output specification
- Context discovery process

---

## Summary: Agents in Frameworks

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| **Role** | Define perspective and expertise | Every agent |
| **Capabilities** | Define what agent can do | When agent needs specific abilities |
| **Constraints** | Define what agent cannot do | Quality assurance, conflict prevention |
| **Tools** | Define available actions | When agent needs to perform operations |

Agents complement skills by bringing specialized perspectives to defined workflows. Use skills for process, agents for expertise, and combine both for powerful, guided work.

---

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/03_glossary.md):

- **Agent** - A specialized persona for specific tasks
- **Subagent** - An agent dispatched by another agent
- **Context Isolation** - Fresh context windows for subagents
- **Skill** - A reusable workflow definition

---

**Previous:** [Skills and Commands](01_skills-and-commands.md) - Workflow definitions and entry points

**Next:** [Hooks](03_hooks.md) - Lifecycle event handlers

**See Also:**
- [Multi-Agent Orchestration](../03-advanced-patterns/02_multi-agent-orchestration.md) - Advanced agent patterns and coordination
- [Designing Agents](../04-implementation-guide/03_designing-agents.md) - How to create specialized agents
- [Glossary](../05-reference/03_glossary.md) - Term definitions