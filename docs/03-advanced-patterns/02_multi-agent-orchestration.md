# Multi-Agent Orchestration

This document explains sophisticated multi-agent coordination patterns for complex AI workflow frameworks.

## Prerequisites

Before reading this section, you should understand:
- [Agents](../02-core-components/agents.md) - Agent basics, roles, and capabilities
- [Context Engineering](../02-core-components/context-engineering.md) - Context files and wave execution fundamentals

---

## Overview

Multi-agent orchestration coordinates multiple specialized AI agents to accomplish complex tasks that would be difficult or inefficient for a single agent. Think of it like managing a team: different specialists bring different expertise, work can happen in parallel, and careful coordination ensures everyone stays aligned.

### When Orchestration Becomes Necessary

Single-agent approaches work well for straightforward tasks. Multi-agent orchestration becomes valuable when:

| Scenario | Why Orchestration Helps |
|----------|------------------------|
| **Complex multi-step tasks** | Different phases need different expertise |
| **Specialized knowledge required** | Security, performance, and features need distinct reviewers |
| **Context window limits** | Fresh contexts prevent quality degradation |
| **Parallel execution opportunity** | Independent tasks can run simultaneously |
| **Quality isolation needed** | Review agents catch issues execution agents miss |

---

## When to Dispatch Subagents

The [Agents](../02-core-components/agents.md) document covers subagent basics. This section provides the decision framework for when dispatching makes sense.

### Decision Criteria

Dispatch a subagent when ANY of these conditions apply:

```
DISPATCH WHEN:
1. Task requires specialized expertise not in main agent role
   Example: Main agent is generalist, need security review

2. Main context window is crowded (>50% full)
   Example: Long conversation, quality declining

3. Task can run independently
   Example: Research task that doesn't need immediate decisions

4. Quality review is needed before proceeding
   Example: Code review before merge

5. Different perspective adds value
   Example: Test engineer sees issues developer misses
```

### When NOT to Dispatch

Dispatching adds overhead. Skip it when:

| Situation | Why Skip Dispatch |
|-----------|-------------------|
| Simple task | Overhead exceeds benefit |
| Sequential dependencies | Tasks must run in order anyway |
| Context is still fresh | No quality degradation yet |
| Single perspective sufficient | No need for specialized view |
| Task completes quickly | Dispatch takes longer than task |

### Dispatch Decision Flow

```
START
  |
  v
Is task complex or specialized?
  |-- No --> Handle with main agent
  |-- Yes
       |
       v
     Is main context crowded?
       |-- Yes --> DISPATCH subagent
       |-- No
            |
            v
          Can tasks run in parallel?
            |-- Yes --> DISPATCH multiple subagents
            |-- No
                 |
                 v
               Is quality review needed?
                 |-- Yes --> DISPATCH review agent
                 |-- No --> Handle with main agent
```

---

## Wave Execution Deep Dive

**Wave execution** is the practice of executing tasks in parallel waves based on dependency analysis. This pattern maximizes efficiency while respecting task dependencies.

### Understanding Waves

Tasks have dependencies. Some must complete before others start. Wave execution groups tasks by dependency level:

```
Wave 1: Tasks with no dependencies (can run immediately)
Wave 2: Tasks depending on Wave 1 (can run after Wave 1)
Wave 3: Tasks depending on Wave 2 (can run after Wave 2)
... and so on
```

### Wave Diagram

```
Time -->
          Wave 1              Wave 2              Wave 3
     ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
     │                 │ │                 │ │                 │
     │  ┌─────┐        │ │  ┌─────┐        │ │                 │
     │  │Task1│        │ │  │Task4│        │ │  ┌─────┐        │
     │  └─────┘        │ │  └─────┘        │ │  │Task7│        │
     │                 │ │                 │ │  └─────┘        │
     │  ┌─────┐        │ │  ┌─────┐        │ │                 │
     │  │Task2│────────┼─┼──│     │        │ │                 │
     │  └─────┘        │ │  │Task5│────────┼─┼──│     │        │
     │                 │ │  │     │        │ │  │Task8│        │
     │  ┌─────┐        │ │  └─────┘        │ │  └─────┘        │
     │  │Task3│────────┼─┼─────────────────┼─┼──│     │        │
     │  └─────┘        │ │  ┌─────┐        │ │  │Task9│        │
     │                 │ │  │Task6│        │ │  └─────┘        │
     │                 │ │  └─────┘        │ │                 │
     └─────────────────┘ └─────────────────┘ └─────────────────┘

Task Dependencies:
- Task1, Task2, Task3: No dependencies (Wave 1)
- Task4: Depends on Task1 (Wave 2)
- Task5: Depends on Task2 (Wave 2)
- Task6: Depends on Task2, Task3 (Wave 2)
- Task7: Depends on Task4, Task5 (Wave 3)
- Task8: Depends on Task5 (Wave 3)
- Task9: Depends on Task3 (Wave 3)
```

### Parallel vs. Sequential Execution

**Parallel Execution (within a wave):**
- Tasks in same wave have no dependencies on each other
- All can execute simultaneously
- Different subagents can handle each task
- Maximum efficiency within constraints

**Sequential Execution (between waves):**
- Tasks must wait for dependencies
- Wave 2 cannot start until Wave 1 completes
- Ensures correctness through dependency ordering

### Dependency Graph Construction

Before executing waves, construct the dependency graph:

```
Step 1: List all tasks
        - Task A: Create database schema
        - Task B: Setup API framework
        - Task C: Implement user endpoints
        - Task D: Write tests

Step 2: Identify dependencies
        - Task C depends on Task A (needs database)
        - Task C depends on Task B (needs API framework)
        - Task D depends on Task C (needs endpoints to test)

Step 3: Build dependency graph
        Task A ─────┐
                    ├──> Task C ──> Task D
        Task B ─────┘

Step 4: Assign wave numbers
        - Wave 1: Task A, Task B (no dependencies)
        - Wave 2: Task C (depends on Wave 1)
        - Wave 3: Task D (depends on Wave 2)

Step 5: Execute
        - Dispatch Task A and Task B in parallel (Wave 1)
        - Wait for both to complete
        - Dispatch Task C (Wave 2)
        - Wait for completion
        - Dispatch Task D (Wave 3)
```

### Cycle Detection

Dependency graphs must not contain cycles. A cycle means tasks depend on each other circularly, making execution impossible:

```
INVALID (cycle):
Task A depends on Task B
Task B depends on Task C
Task C depends on Task A

VALID (resolved):
Task A depends on nothing (or combine A, B, C into single task)
```

Always validate for cycles before execution:

```markdown
Cycle Detection Algorithm:
1. For each task, traverse dependency chain
2. If task appears in its own dependency chain, cycle exists
3. Report cycle and refuse execution until resolved
```

### Wave Execution in PLAN.md

Tasks defined in PLAN.md include dependency information:

```xml
<!-- Wave 1: No dependencies -->
<task id="setup-1" name="Initialize project">
  <dependencies></dependencies>
</task>

<task id="setup-2" name="Configure TypeScript">
  <dependencies></dependencies>
</task>

<!-- Wave 2: Depends on Wave 1 -->
<task id="db-1" name="Create database schema" depends="setup-1">
  <dependencies>
    <task ref="setup-1" />
  </dependencies>
</task>

<!-- Wave 3: Depends on Wave 2 -->
<task id="api-1" name="Implement endpoints" depends="db-1">
  <dependencies>
    <task ref="db-1" />
  </dependencies>
</task>
```

---

## Task Dependency Management

### Dependency Types

**Hard Dependencies:**
Task B literally cannot start until Task A completes.

```
Example: Cannot implement API until database schema exists
Task A: Create schema
Task B: Implement API (hard dependency on A)
```

**Soft Dependencies:**
Task B can technically start but should wait for Task A for efficiency.

```
Example: Tests can be written before API complete, but running them requires API
Task A: Implement API
Task B: Write tests (soft dependency - can write, cannot run)
```

**No Dependencies:**
Tasks are independent and can run in any order.

```
Example: Frontend and backend setup are independent
Task A: Setup frontend
Task B: Setup backend
```

### Managing Complex Dependencies

For complex projects with many interdependencies:

```
Dependency Management Strategies:

1. Group related tasks
   - Create task groups by feature area
   - Define group-level dependencies
   - Simplifies graph complexity

2. Use milestone markers
   - Define completion criteria for groups
   - Milestones become dependency targets
   - Easier to track progress

3. Document rationale
   - Why does this dependency exist?
   - What would break if order changed?
   - Helps future modifications

4. Review for optimization
   - Are all hard dependencies truly hard?
   - Can some tasks be parallelized?
   - Are there artificial constraints?
```

---

## Context Window Management Strategies

Managing context windows is critical for multi-agent orchestration. Each subagent gets a fresh context, but information must flow between agents.

### Fresh Context Allocation

When dispatching a subagent, provide only essential context:

```
Main Agent Context (crowded, 150k tokens):
├── Original requirements
├── Long conversation history
├── Previous debugging attempts
├── Off-topic discussions
└── Current task

Subagent Context (fresh, 5k tokens focused):
├── Task description
├── Relevant code files
├── Success criteria
└── Constraints
```

**Benefits:**
- Subagent has full token budget
- No pollution from irrelevant history
- Better focus on task at hand

### Information Passing Between Agents

When agents need to communicate results:

```
Information Flow Pattern:

1. Main agent dispatches subagent
   └── Provides: task, context, success criteria

2. Subagent executes task
   └── Works within constraints
   └── Produces results

3. Subagent returns results
   └── Structured summary
   └── Key findings
   └── Recommendations

4. Main agent receives results
   └── Extracts essential information
   └── Updates context files
   └── Makes decisions
```

### Result Aggregation

When multiple subagents return results, aggregate effectively:

```markdown
Aggregation Strategy:

1. Collect all results
   - Wait for all parallel tasks to complete
   - Each returns structured output

2. Identify conflicts
   - Different agents may find different issues
   - Same file may have conflicting changes
   - Dependencies may have been violated

3. Resolve conflicts
   - Priority-based resolution
   - Human intervention for ambiguous cases
   - Document resolution decisions

4. Create unified result
   - Merge non-conflicting changes
   - Apply conflict resolutions
   - Update PLAN.md and STATE.md
```

### Context Handoff Template

When passing context to a subagent:

```markdown
## Task Context for [Subagent Name]

### Objective
[Clear, specific goal for this task]

### Background
[Essential context - no more than 200 words]

### Relevant Files
[List of files to read, with paths]

### Success Criteria
[What defines successful completion]

### Constraints
[What the agent must NOT do]

### Output Format
[Expected structure of results]

### Dependencies
[What must complete before this task]
```

---

## Agent Specialization Patterns

Different tasks require different agent expertise. Common specialization patterns follow.

### Research Agents

**Role:** Gather information, explore possibilities, understand requirements.

```markdown
Research Agent Profile:

Role: Information gatherer and analyzer
Focus: Discovery, not decision-making

Capabilities:
- Read and analyze documentation
- Search codebase for patterns
- Fetch external resources
- Identify options and trade-offs

Constraints:
- Cannot make architectural decisions
- Cannot modify code
- Cannot commit to implementations

Output:
- Findings summary
- Options with pros/cons
- Recommendations (not decisions)
```

### Planning Agents

**Role:** Create implementation steps, define task breakdowns.

```markdown
Planning Agent Profile:

Role: Strategist and task decomposer
Focus: Creating actionable plans

Capabilities:
- Analyze requirements
- Break down complex tasks
- Identify dependencies
- Estimate effort and risk

Constraints:
- Cannot implement directly
- Cannot skip planning phase
- Must consider all dependencies

Output:
- PLAN.md with task breakdown
- Dependency graph
- Risk assessment
- Verification criteria per task
```

### Execution Agents

**Role:** Write code, make changes, implement features.

```markdown
Execution Agent Profile:

Role: Implementer
Focus: Getting code written correctly

Capabilities:
- Write and modify code
- Run build commands
- Execute tests
- Fix simple issues

Constraints:
- Must follow approved plan
- Cannot change scope without approval
- Must run verification commands

Output:
- Implemented code
- Test results
- Documentation of changes
```

### Verification Agents

**Role:** Validate work, find issues, ensure quality.

```markdown
Verification Agent Profile:

Role: Quality assurer
Focus: Finding issues, not fixing them

Capabilities:
- Run all test suites
- Analyze code quality
- Check security patterns
- Identify edge cases

Constraints:
- Cannot make code changes
- Must document all findings
- Cannot approve own work

Output:
- Verification report
- Issue list with severity
- Test coverage analysis
- Recommendations for fixes
```

### Coordination Agent Pattern

Sometimes a dedicated coordination agent manages other agents:

```markdown
Coordination Agent Profile:

Role: Orchestrator
Focus: Managing other agents, not doing work directly

Capabilities:
- Dispatch subagents
- Track progress across agents
- Aggregate results
- Resolve conflicts

Constraints:
- Cannot implement directly
- Must delegate to specialists
- Must maintain global view

Responsibilities:
- Wave planning
- Agent dispatch timing
- Result collection
- Progress reporting
```

---

## Coordination and Handoff Protocols

### Handoff Protocol

When transferring work between agents:

```
Handoff Protocol:

1. Source agent completes task
   └── Runs verification
   └── Documents completion

2. Source agent creates handoff summary
   └── What was done
   └── What was found
   └── What remains

3. Source agent updates STATE.md
   └── Records decisions made
   └── Notes blockers if any

4. Destination agent receives handoff
   └── Reads STATE.md
   └── Reads handoff summary
   └── Asks clarifying questions

5. Destination agent confirms understanding
   └── Repeats key points
   └── Identifies questions
   └── Proceeds with work
```

### Conflict Resolution Protocol

When agents produce conflicting results:

```
Conflict Resolution:

1. Detect conflict
   └── Compare results from different agents
   └── Identify incompatibilities

2. Categorize conflict
   └── Priority conflict: Must resolve before continuing
   └── Style conflict: Can resolve later
   └── Opinion conflict: Requires human decision

3. Resolution strategies by type:

   Priority conflict:
   - Higher priority agent wins
   - Or merge both changes if possible

   Style conflict:
   - Defer to style guide
   - Or let human decide

   Opinion conflict:
   - Document both positions
   - Request human decision
   - Do not auto-resolve

4. Document resolution
   └── What was decided
   └── Why
   └── Alternative considered
```

### Progress Tracking Protocol

Track progress across multiple agents:

```markdown
## Progress Tracking Format

### Active Agents
| Agent | Task | Status | Started | ETA |
|-------|------|--------|---------|-----|
| researcher-1 | API research | In Progress | 14:00 | 14:30 |
| planner-2 | DB schema | In Progress | 14:05 | 14:45 |

### Completed Waves
- Wave 1: Complete (3 tasks)
- Wave 2: In Progress (2 of 4 tasks complete)

### Pending Waves
- Wave 3: Waiting (depends on Wave 2)
- Wave 4: Waiting (depends on Wave 3)

### Blockers
- None currently
```

---

## Examples from GSD and Superpowers

### GSD Framework Pattern

The Get Shit Done (GSD) framework uses wave execution for spec-driven development:

```
GSD Wave Pattern:

Wave 1: Discovery
├── Research Agent: Understand requirements
└── Context Agent: Gather existing code context

Wave 2: Planning
├── Spec Writer Agent: Create SPEC.md
└── Plan Writer Agent: Create PLAN.md

Wave 3: Review
└── Review Agent: Validate spec and plan
    (HARD-GATE: Must approve before execution)

Wave 4: Execution
├── Implement Agent: Execute tasks
└── Test Agent: Verify each task

Wave 5: Completion
└── Review Agent: Final verification
```

### Superpowers Framework Pattern

The Superpowers framework uses a spec review loop with agent dispatch:

```
Superpowers Spec Review Loop:

1. Create initial spec
   └── Main agent drafts spec

2. Dispatch review agent
   └── Fresh context reviews spec
   └── Identifies issues

3. Fix issues
   └── Main agent addresses feedback

4. Re-dispatch review agent
   └── Fresh context reviews again
   └── Finds different issues (new eyes)

5. Loop until approved
   └── Each review finds fewer issues
   └── Converges on quality spec

6. Proceed to execution
   └── HARD-GATE passed: spec approved
```

This pattern ensures specs are reviewed with fresh context each time, catching issues the original author misses.

---

## Summary: Multi-Agent Orchestration at a Glance

| Aspect | Key Practice |
|--------|--------------|
| **When to Dispatch** | Specialized expertise, crowded context, parallel opportunity, quality review |
| **Wave Execution** | Group by dependencies, parallel within waves, sequential between |
| **Context Management** | Fresh allocation, essential context only, structured handoffs |
| **Agent Types** | Research, Planning, Execution, Verification, Coordination |
| **Handoffs** | Complete work, summarize, update state, confirm understanding |
| **Conflicts** | Detect, categorize, resolve by priority, document |

---

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/glossary.md):

- **Wave Execution** - Executing tasks in parallel waves based on dependencies
- **Subagent** - An agent dispatched by another agent
- **Context Isolation** - Fresh context windows for subagents
- **Dependency Graph** - Visual representation of task dependencies
- **Handoff Protocol** - Structured transfer of work between agents

---

**Previous:** [Testing Frameworks](01_testing-frameworks.md) - Testing philosophy and patterns

**Next:** [Verification Patterns](03_verification-patterns.md) - Evidence-based verification

**See Also:**
- [Agents](../02-core-components/02_agents.md) - Agent basics and roles
- [Context Engineering](../02-core-components/04_context-engineering.md) - Context files and state management
- [Designing Agents](../04-implementation-guide/03_designing-agents.md) - How to create specialized agents
- [Glossary](../05-reference/03_glossary.md) - Term definitions