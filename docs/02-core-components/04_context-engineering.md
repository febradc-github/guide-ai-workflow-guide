# Context Engineering

This document explains how to manage what the AI knows across sessions to maintain quality and consistency.

## Prerequisites

Before reading this section, you should understand:
- [Core concepts](../01-foundations/core-concepts.md) - context engineering definition

---

## The Context Problem

AI assistants have a fundamental limitation: their working memory (context window) is finite and degrades over time.

### Why Memory Degrades

Three primary factors cause context degradation:

**1. Token Limits**

Every AI model has a maximum number of tokens it can process:

```
Context Window: 200,000 tokens (approximately 150,000 words)
```

As conversations grow longer, earlier messages occupy valuable token space that could be used for relevant context.

**2. Context Window Pollution**

Not all information in a conversation is equally valuable:

```
Conversation History:
├── User request 1
├── AI response 1
├── User request 2
├── AI response 2
├── Clarification questions
├── Error messages and debugging
├── Off-topic tangents
└── User request 50
```

This pollution dilutes the AI's focus. Important decisions get buried in noise.

**3. Information Dilution**

When the context window fills with conversation history:

- Earlier decisions become harder to retrieve
- The AI may contradict previous choices
- Quality degrades as relevant information competes with noise
- Consistency suffers across long sessions

This degradation is called **context rot** - the gradual loss of coherence and consistency as the context window fills.

---

## Context Files

Context engineering solves this problem through structured files that persist essential information across sessions.

### File Purposes

| File | Purpose | Update Frequency |
|------|---------|-------------------|
| **PROJECT.md** | Vision, scope, architecture decisions | Rarely (major changes only) |
| **REQUIREMENTS.md** | Scoped features for current milestone | Per milestone |
| **ROADMAP.md** | Progress tracking and milestones | Weekly or per milestone |
| **STATE.md** | Current decisions, blockers, next steps | Daily or per session |
| **PLAN.md** | Atomic tasks with verification | Per feature |
| **CONTEXT.md** | Implementation decisions and patterns | As needed |

### PROJECT.md - Vision and Scope

Defines what the project is, why it exists, and what it will not become.

```markdown
# Project Name

## Vision
Brief description of what the project aims to achieve.

## Scope
What is included in this project.

## Out of Scope
What this project will NOT do (prevents scope creep).

## Architecture Decisions
Key technical decisions with rationale.

## Technology Stack
Primary languages, frameworks, and tools.
```

**When to update:** Only when the fundamental vision changes or major architecture decisions are made.

**Best practice:** Keep it short. A PROJECT.md longer than 100 lines signals unclear scope.

### REQUIREMENTS.md - Scoped Features

Defines the specific features for the current milestone.

```markdown
# Requirements

## Milestone: User Authentication

### Must Have
- Email/password login
- Password reset flow
- Session management

### Should Have
- OAuth integration
- Remember me functionality

### Nice to Have
- Two-factor authentication

### Out of Scope for This Milestone
- Social login providers
- Enterprise SSO
```

**When to update:** At milestone boundaries. Do not add requirements mid-milestone without updating PLAN.md.

**Best practice:** Scope tightly. Better to complete a small milestone than abandon a large one.

### ROADMAP.md - Progress Tracking

Tracks overall project progress across milestones.

```markdown
# Roadmap

## Completed
- [x] Project setup
- [x] Database design
- [x] User authentication

## In Progress
- [ ] Dashboard implementation (80% complete)

## Upcoming
- [ ] Reporting features
- [ ] API documentation

## Future
- [ ] Mobile app
- [ ] Performance optimization
```

**When to update:** Weekly or at milestone completions.

**Best practice:** Be honest about progress. Inaccurate roadmaps mislead both humans and AI.

### STATE.md - Decisions and Blockers

Captures the current state for session recovery.

```markdown
# State

## Current Focus
Implementing user dashboard with real-time updates.

## Recent Decisions
1. **Chose WebSockets over SSE** (2024-03-19)
   - Rationale: Better bidirectional communication for future features
   - Alternatives considered: Server-Sent Events, long polling

2. **Using Redis for session storage** (2024-03-18)
   - Rationale: Faster than database lookups, supports TTL

## Blockers
- Waiting on API credentials from ops team
- Need clarification on data retention policy

## Next Steps
1. Complete dashboard WebSocket integration
2. Add error handling for connection drops
3. Write integration tests

## Last Updated
2024-03-19T14:30:00Z
```

**When to update:** At the end of every session, or whenever significant progress is made.

**Best practice:** Include rationale for decisions. The "why" is often more important than the "what."

### PLAN.md - Atomic Tasks

Defines specific, verifiable tasks using XML structure.

```markdown
# Plan: User Dashboard

## Overview
Implement real-time dashboard with user statistics.

## Tasks

<task id="dashboard-1" name="Create WebSocket connection handler">
  <description>
    Implement the WebSocket server endpoint for real-time updates.
  </description>
  <dependencies></dependencies>
  <verification>
    - Unit tests pass
    - Connection established successfully
    - Heartbeat mechanism works
  </verification>
</task>

<task id="dashboard-2" name="Add dashboard component" depends="dashboard-1">
  <description>
    Create React component for dashboard display.
  </description>
  <dependencies>
    <task ref="dashboard-1" />
  </dependencies>
  <verification>
    - Component renders correctly
    - Real-time updates display
    - E2E tests pass
  </verification>
</task>

<task id="dashboard-3" name="Implement data aggregation" depends="dashboard-1">
  <description>
    Create backend service for aggregating user statistics.
  </description>
  <dependencies>
    <task ref="dashboard-1" />
  </dependencies>
  <verification>
    - Service returns correct data
    - Performance under 100ms
    - Caching works correctly
  </verification>
</task>
```

**When to update:** At the start of each feature implementation, refined as work progresses.

**Best practice:** Each task should be completable in one session. If a task feels large, split it.

### CONTEXT.md - Implementation Decisions

Captures patterns and decisions made during implementation.

```markdown
# Context

## Active Patterns
- Repository pattern for data access
- Dependency injection for services
- Event-driven architecture for real-time features

## Coding Standards
- TypeScript strict mode enabled
- ESLint configuration in .eslintrc.js
- Prettier for formatting

## Key Files
- `src/services/DashboardService.ts` - Main business logic
- `src/handlers/WebSocketHandler.ts` - Connection handling
- `tests/integration/dashboard.test.ts` - Integration tests

## Recent Changes
- Added caching layer (2024-03-19)
- Refactored error handling (2024-03-18)
```

**When to update:** When new patterns are adopted or key files change.

**Best practice:** Keep technical, focused on "how" rather than "what."

---

## XML Task Formats

PLAN.md uses XML structure for task definitions. This format enables structured execution with clear dependencies and verification.

### Task Structure with Verification

Each task follows this structure:

```xml
<task id="unique-id" name="Human-readable name" priority="high|medium|low">
  <description>
    Clear, specific description of what needs to be done.
  </description>
  <dependencies>
    <task ref="dependency-id" />
    <task ref="another-dependency" />
  </dependencies>
  <verification>
    - First verification criterion
    - Second verification criterion
    - Commands to run (e.g., npm test)
  </verification>
  <notes>
    Optional: Additional context or gotchas.
  </notes>
</task>
```

### Dependency Chains

Dependencies create execution order:

```xml
<!-- These tasks must run sequentially -->
<task id="auth-1" name="Create user model">
  <dependencies></dependencies>
</task>

<task id="auth-2" name="Add password hashing" depends="auth-1">
  <dependencies>
    <task ref="auth-1" />
  </dependencies>
</task>

<task id="auth-3" name="Create login endpoint" depends="auth-2">
  <dependencies>
    <task ref="auth-2" />
  </dependencies>
</task>
```

This ensures:
- `auth-1` must complete before `auth-2` starts
- `auth-2` must complete before `auth-3` starts
- Clear execution order without ambiguity

### Wave Execution

**Wave execution** is the practice of executing tasks in parallel waves based on dependencies. Tasks without dependencies run first (Wave 1), then tasks that depend on Wave 1 tasks run (Wave 2), and so on.

```
Wave 1: Tasks with no dependencies (can run in parallel)
├── task-1
├── task-2
└── task-3

Wave 2: Tasks depending on Wave 1 (can run in parallel after Wave 1)
├── task-4 (depends on task-1)
├── task-5 (depends on task-2)
└── task-6 (depends on task-2, task-3)

Wave 3: Tasks depending on Wave 2
└── task-7 (depends on task-4, task-5)
```

Example from PLAN.md:

```xml
<!-- Wave 1: Foundation tasks (no dependencies) -->
<task id="setup-1" name="Initialize project structure">
  <dependencies></dependencies>
</task>

<task id="setup-2" name="Configure TypeScript">
  <dependencies></dependencies>
</task>

<task id="setup-3" name="Setup ESLint and Prettier">
  <dependencies></dependencies>
</task>

<!-- Wave 2: Depends on Wave 1 -->
<task id="db-1" name="Create database schema" depends="setup-1,setup-2">
  <dependencies>
    <task ref="setup-1" />
    <task ref="setup-2" />
  </dependencies>
</task>

<task id="api-1" name="Create API foundation" depends="setup-1,setup-2,setup-3">
  <dependencies>
    <task ref="setup-1" />
    <task ref="setup-2" />
    <task ref="setup-3" />
  </dependencies>
</task>

<!-- Wave 3: Depends on Wave 2 -->
<task id="feature-1" name="Implement user endpoints" depends="db-1,api-1">
  <dependencies>
    <task ref="db-1" />
    <task ref="api-1" />
  </dependencies>
</task>
```

**For a complete explanation of wave execution with multi-agent orchestration**, see [Multi-Agent Orchestration](../03-advanced-patterns/multi-agent-orchestration.md).

---

## State Preservation Across Sessions

### The Recovery Problem

Without state management:

```
Session 1: Working on authentication, session ends unexpectedly
Session 2: "What was I doing?"
Problem: No context, must restart or waste time reconstructing
```

With proper state management:

```
Session 1: Working on authentication, session ends
           STATE.md captures: decisions, progress, blockers
Session 2: Read STATE.md, continue exactly where stopped
Result: Zero context loss, immediate productivity
```

### Session Recovery Protocol

At the **start** of a session:

1. Read `PROJECT.md` for vision and constraints
2. Read `STATE.md` for current status
3. Read `ROADMAP.md` for overall progress
4. Check `PLAN.md` for active tasks

At the **end** of a session:

1. Update `STATE.md` with progress
2. Record any new decisions with rationale
3. Document blockers encountered
4. List next steps clearly

### State Recovery Template

Use this structure in STATE.md for reliable recovery:

```markdown
# State

## Current Focus
[Single sentence: what you're working on right now]

## Session Goal
[What you intend to accomplish in this session]

## Recent Decisions
1. **Decision** (date)
   - Rationale: [Why this choice]
   - Alternatives considered: [What else was evaluated]

## Blockers
- [What's preventing progress, if any]

## Next Steps
1. [Specific next action]
2. [Following action]
3. [Following action]

## Last Updated
[ISO 8601 timestamp]
```

---

## Anti-Patterns to Avoid

### Overly Long Context Files

**Problem:** Files become dumping grounds for everything.

```
BAD: PROJECT.md is 500 lines of scattered notes
EFFECT: AI misses important constraints buried in noise
```

**Solution:** Keep files focused and concise.

```
GOOD: PROJECT.md is 50 lines of essential decisions
EFFECT: AI consistently respects scope and constraints
```

### Stale Information

**Problem:** Information becomes outdated and misleading.

```
BAD: STATE.md says "Implementing OAuth" (completed 2 weeks ago)
EFFECT: AI thinks OAuth is still in progress, may duplicate work
```

**Solution:** Update regularly, archive completed items.

```
GOOD: STATE.md reflects current work, completed items in ROADMAP
EFFECT: AI always has accurate current state
```

### Missing Decisions

**Problem:** Important choices go unrecorded.

```
BAD: Chose PostgreSQL over MongoDB, but never documented why
EFFECT: Later, AI may suggest MongoDB without knowing the decision
```

**Solution:** Record all decisions with rationale.

```
GOOD: STATE.md captures "Chose PostgreSQL (2024-03-15): relational data
      model needed, strong consistency requirements"
EFFECT: AI respects past decisions and can explain them
```

### Incomplete State

**Problem:** STATE.md lacks essential recovery information.

```
BAD: STATE.md says "Working on feature" with no details
EFFECT: Next session wastes time figuring out what "feature" means
```

**Solution:** Complete all required fields.

```
GOOD: STATE.md says "Implementing WebSocket handler for dashboard
      real-time updates. 60% complete. Next: add heartbeat mechanism."
EFFECT: Next session can resume immediately with full context
```

---

## When to Update Each File

| File | Update Trigger | Who Updates |
|------|----------------|-------------|
| PROJECT.md | Major vision change, architecture shift | Human (with AI input) |
| REQUIREMENTS.md | Milestone boundary, scope change | Human (with AI input) |
| ROADMAP.md | Milestone completion, weekly review | Either |
| STATE.md | End of session, significant progress | AI (human review) |
| PLAN.md | Start of feature, task completion | AI (human review) |
| CONTEXT.md | Pattern adoption, key file changes | AI (human review) |

### Update Frequency Guidelines

- **PROJECT.md**: Quarterly or less often
- **REQUIREMENTS.md**: Monthly or per milestone
- **ROADMAP.md**: Weekly
- **STATE.md**: Every session
- **PLAN.md**: Per feature
- **CONTEXT.md**: As needed

---

## See Also

- [Multi-Agent Orchestration](../03-advanced-patterns/multi-agent-orchestration.md) - Wave execution deep dive
- [Schema Reference](../05-reference/schema-reference.md) - Context file schemas
- [Core Concepts](../01-foundations/core-concepts.md) - Context engineering fundamentals