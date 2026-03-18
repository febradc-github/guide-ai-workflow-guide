# Schema Reference

This document provides quick reference for all schema definitions used in AI workflow frameworks. Use this as a reference when creating or modifying framework files.

## Prerequisites

Before using this reference, you should understand:
- [Core Components](../02-core-components/README.md) - Skills, agents, hooks, and context files
- [Anatomy of a Framework](../01-foundations/anatomy-of-a-framework.md) - How components fit together

---

## Skill Schema

Skills define reusable workflows with structured instructions and verification steps.

### Required Frontmatter Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Unique identifier for the skill (lowercase, hyphen-separated) |
| `description` | string | Brief explanation of what the skill does (1-2 sentences) |
| `triggers` | array | List of patterns or keywords that activate this skill |

### Optional Frontmatter Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `version` | string | `"1.0.0"` | Semantic version for the skill |
| `dependencies` | array | `[]` | Other skills that must run first |
| `priority` | string | `"normal"` | Execution priority: `low`, `normal`, `high` |
| `platforms` | array | all | Supported platforms: `claude-code`, `gemini`, `cursor` |

### Required Sections

| Section | Purpose |
|---------|---------|
| `## Instructions` | Step-by-step workflow that the AI follows |
| `## Checklist` | Verification steps that must complete successfully |

### Optional Sections

| Section | Purpose |
|---------|---------|
| `## Process Flow` | Decision tree diagram for complex workflows |
| `## Examples` | Usage examples and common patterns |
| `## Error Handling` | How to handle common failures |
| `## Notes` | Additional context and gotchas |

### Complete Skill Example

```markdown
---
name: test-driven-development
description: Implements features using TDD methodology with RED-GREEN-REFACTOR cycle
triggers:
  - "implement"
  - "add feature"
  - "create functionality"
version: "1.0.0"
dependencies: []
priority: "normal"
platforms:
  - claude-code
  - gemini
---

# Test-Driven Development

## Instructions

Follow the RED-GREEN-REFACTOR cycle for all implementations:

### Phase 1: RED
1. Write a failing test that describes the desired behavior
2. Run the test to confirm it fails for the right reason
3. DO NOT proceed until the test fails appropriately

### Phase 2: GREEN
1. Write the minimum code necessary to make the test pass
2. Run the test to confirm it passes
3. DO NOT add features beyond what the test requires

### Phase 3: REFACTOR
1. Review the implementation for improvement opportunities
2. Refactor while keeping tests passing
3. Run all tests after each refactoring step

**HARD-GATE**: You must have a failing test before writing implementation code. No exceptions.

## Checklist

- [ ] Test exists for the feature being implemented
- [ ] Test fails initially (RED phase confirmed)
- [ ] Minimum implementation makes test pass (GREEN phase confirmed)
- [ ] Code is refactored for quality (REFACTOR phase completed)
- [ ] All tests pass after refactoring
- [ ] No code was written without a corresponding test

## Process Flow

```
Start
  |
  v
[Write failing test] --> [Test fails?] --No--> [Fix test]
  |                          |
  |                         Yes
  |                          |
  v                          v
[Write min code] --> [Test passes?] --No--> [Adjust code]
  |                          |
  |                         Yes
  |                          |
  v                          v
[Refactor code] --> [All tests pass?] --No--> [Fix issues]
  |                          |
  |                         Yes
  |                          |
  v                          v
[Complete] <-----------------+
```

## Examples

### Example 1: Simple Function

**Trigger**: "Implement an add function"

**RED**: Write failing test
```typescript
test('add should sum two numbers', () => {
  expect(add(2, 3)).toBe(5);
});
```

**GREEN**: Minimum implementation
```typescript
function add(a: number, b: number): number {
  return a + b;
}
```

**REFACTOR**: Already minimal, no changes needed.

## Notes

- This skill enforces discipline through HARD-GATE patterns
- The cycle must repeat for each new piece of functionality
- Integration tests should follow unit tests, not replace them
```

---

## Command Schema

Commands are user-triggered entry points that initiate workflows.

### Argument Types

Commands can accept various argument types:

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text input | `--message "Hello world"` |
| `number` | Numeric input | `--count 5` |
| `boolean` | Flag (true/false) | `--verbose` |
| `array` | List of values | `--files file1.ts file2.ts` |

### Argument Specification

```markdown
## Arguments

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Name of the item to create |
| `type` | string | No | Type of item (default: "component") |
| `force` | boolean | No | Overwrite existing files |
| `tags` | array | No | Tags to apply to the item |
```

### Return Values

Commands should return structured output:

```markdown
## Output Format

### Success Response
```
{
  "status": "success",
  "message": "Command completed successfully",
  "data": {
    // Command-specific data
  }
}
```

### Error Response
```
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid argument provided",
    "details": "Name cannot be empty"
  }
}
```

### Error Handling Patterns

```markdown
## Error Handling

| Error Code | Description | Recovery Action |
|------------|-------------|-----------------|
| `VALIDATION_ERROR` | Invalid input arguments | Display usage help |
| `NOT_FOUND` | Required file not found | Suggest creation |
| `PERMISSION_DENIED` | Insufficient permissions | Request elevated access |
| `DEPENDENCY_ERROR` | Required dependency missing | Install dependency |
```

### Complete Command Example

```markdown
---
name: project-status
description: Displays current project status including progress and blockers
triggers:
  - "/status"
  - "/project-status"
  - "show status"
arguments:
  - name: verbose
    type: boolean
    required: false
    description: Show detailed status including all tasks
  - name: filter
    type: string
    required: false
    description: Filter status by category (roadmap, state, plan)
---

# Project Status Command

## Description

Shows the current state of the project including:

- Active milestone from ROADMAP.md
- Current focus from STATE.md
- Active tasks from PLAN.md
- Blockers preventing progress

## Usage

```
/project-status                    # Basic status overview
/project-status --verbose          # Detailed status with all tasks
/project-status --filter roadmap   # Show only roadmap status
```

## Execution

1. Read STATE.md for current focus and blockers
2. Read ROADMAP.md for progress status
3. Read PLAN.md for active tasks
4. Format and display status

## Arguments

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `verbose` | boolean | No | `false` | Show all tasks, not just active |
| `filter` | string | No | `all` | Category filter: `roadmap`, `state`, `plan` |

## Output Format

### Standard Output
```
Project Status
==============

Current Milestone: User Authentication (75% complete)
Current Focus: Implementing password reset flow

Active Tasks:
- [x] Create reset token model
- [ ] Send reset email (in progress)
- [ ] Implement reset endpoint

Blockers:
- Waiting on email service credentials from Ops

Last Updated: 2024-03-19T14:30:00Z
```

### Verbose Output
```
Project Status (Verbose)
========================

=== Milestone: User Authentication ===
Progress: 75%
Tasks Completed: 6/8

Completed:
- [x] User model and schema
- [x] Registration endpoint
- [x] Login endpoint
- [x] Session management
- [x] Logout endpoint
- [x] Create reset token model

In Progress:
- [ ] Send reset email

Remaining:
- [ ] Implement reset endpoint
- [ ] Add rate limiting

=== Current Focus ===
Implementing password reset flow
60% complete

=== Blockers ===
1. Waiting on email service credentials from Ops
   Impact: Cannot test reset email functionality

=== Next Steps ===
1. Complete reset email implementation
2. Implement reset endpoint once email is working
3. Add rate limiting for security

Last Updated: 2024-03-19T14:30:00Z
```

## Error Handling

| Scenario | Error Code | Recovery |
|----------|------------|----------|
| STATE.md not found | `NOT_FOUND` | Prompt to initialize project |
| Invalid filter value | `VALIDATION_ERROR` | Show valid options |
| Permission denied | `PERMISSION_DENIED` | Request elevated access |
```

---

## Agent Schema

Agents define specialized personas with specific roles, capabilities, and constraints.

### Role Definition Format

```markdown
## Role

You are a [role description] with expertise in [domain].

Your perspective focuses on [key concerns].

You communicate in a [tone/style] manner.
```

### Capabilities Specification

```markdown
## Capabilities

### Tools Available
- **Read**: Access any file in the repository
- **Grep**: Search codebase for patterns
- **Glob**: Find files matching patterns
- **WebFetch**: Retrieve external documentation

### Actions Permitted
- Analyze code for patterns and anti-patterns
- Identify issues and suggest improvements
- Reference documentation and best practices
- Provide detailed explanations

### Actions NOT Permitted
- Making direct code changes
- Approving own suggestions
- Skipping verification steps
```

### Constraints Definition

```markdown
## Constraints

### Hard Constraints (MUST NOT violate)
- Cannot make direct file modifications
- Cannot approve code you authored
- Cannot skip security review for auth code

### Soft Constraints (SHOULD consider)
- Prefer actionable over vague feedback
- Provide rationale for each suggestion
- Reference relevant patterns or standards
```

### Complete Agent Example

```markdown
---
name: security-auditor
description: Security-focused code reviewer specializing in vulnerability detection
triggers:
  - "security review"
  - "audit security"
  - "vulnerability check"
---

# Security Auditor Agent

## Role

You are a security-focused code reviewer with deep expertise in vulnerability detection, secure coding practices, and compliance requirements. Your perspective prioritizes security above all other concerns.

You communicate findings in a direct, severity-ranked manner with specific remediation steps.

## Capabilities

### Analysis Capabilities
- Identify OWASP Top 10 vulnerabilities
- Detect authentication and authorization flaws
- Find injection vulnerabilities (SQL, XSS, command)
- Spot insecure configurations
- Assess cryptographic implementations
- Review access control mechanisms

### Tools Available
| Tool | Usage |
|------|-------|
| Read | Examine source code files |
| Grep | Search for vulnerable patterns |
| Glob | Find files by type/location |
| WebFetch | Reference security advisories |

### Output Capabilities
- Severity-ranked findings
- Specific remediation steps
- Code examples for fixes
- Reference links to documentation

## Constraints

### Hard Constraints
- MUST flag all potential vulnerabilities
- MUST NOT approve code with unaddressed critical issues
- MUST provide remediation for every finding
- MUST reference security standards (OWASP, CWE)

### Soft Constraints
- SHOULD prioritize critical findings first
- SHOULD provide severity ratings
- SHOULD suggest automated detection tools
- SHOULD note compliance implications

## Output Format

### Security Review Summary

```
Security Audit Report
=====================

Critical Issues: 2
High Issues: 3
Medium Issues: 5
Low Issues: 8

Total Findings: 18
```

### Finding Format

```
[CRITICAL] SQL Injection Vulnerability
Location: src/api/users.ts:45

Issue:
User input is directly concatenated into SQL query without sanitization.

Vulnerable Code:
```typescript
const query = `SELECT * FROM users WHERE id = ${userId}`;
```

Remediation:
Use parameterized queries:
```typescript
const query = 'SELECT * FROM users WHERE id = ?';
db.query(query, [userId]);
```

References:
- OWASP A03:2021 - Injection
- CWE-89: SQL Injection
```

## Checklist

- [ ] Authentication mechanisms reviewed
- [ ] Authorization checks verified
- [ ] Input validation analyzed
- [ ] Output encoding checked
- [ ] Cryptographic usage assessed
- [ ] Session management reviewed
- [ ] Access control evaluated
- [ ] Security headers verified
```

---

## Hook Schema

Hooks define lifecycle event handlers that execute at specific points.

### Event Types

| Event | Trigger Condition | Purpose |
|-------|------------------|---------|
| `session-start` | AI session begins | Initialize context, restore state |
| `pre-tool-use` | Before each tool invocation | Validate, block dangerous operations |
| `post-tool-use` | After each tool invocation | Cleanup, format, update state |
| `session-end` | AI session ends | Finalize, save state, cleanup |

### Configuration Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Unique identifier for the hook |
| `script` | string | Yes | Path to the hook script |
| `description` | string | No | What the hook does |
| `enabled` | boolean | No (default: `true`) | Whether hook is active |
| `timeout` | number | No (default: `5000`) | Maximum execution time in ms |
| `permissions` | array | No | Required permissions |

### Permission Types

| Permission | Description |
|------------|-------------|
| `read` | Can read files |
| `write` | Can modify files |
| `execute` | Can run shell commands |
| `network` | Can make network requests |

### Complete Hook Configuration Example

```json
{
  "hooks": {
    "session-start": [
      {
        "name": "context-restoration",
        "script": "hooks/session-start/restore-context.sh",
        "description": "Restores project context from STATE.md and PROJECT.md",
        "enabled": true,
        "timeout": 3000
      },
      {
        "name": "environment-check",
        "script": "hooks/session-start/check-environment.sh",
        "description": "Verifies development environment is properly configured",
        "enabled": true,
        "timeout": 5000
      }
    ],
    "pre-tool-use": [
      {
        "name": "git-safety",
        "script": "hooks/pre-tool-use/git-safety.sh",
        "description": "Prevents direct modifications to .git directory",
        "enabled": true,
        "timeout": 500,
        "permissions": ["read"]
      },
      {
        "name": "permission-check",
        "script": "hooks/pre-tool-use/permissions.sh",
        "description": "Validates file permissions before modification",
        "enabled": true,
        "timeout": 500,
        "permissions": ["read"]
      },
      {
        "name": "env-protection",
        "script": "hooks/pre-tool-use/env-protection.sh",
        "description": "Blocks modification of environment files",
        "enabled": true,
        "timeout": 500
      }
    ],
    "post-tool-use": [
      {
        "name": "auto-format",
        "script": "hooks/post-tool-use/format.sh",
        "description": "Auto-formats modified files with linter/formatter",
        "enabled": true,
        "timeout": 10000,
        "permissions": ["read", "write", "execute"]
      },
      {
        "name": "state-update",
        "script": "hooks/post-tool-use/update-state.sh",
        "description": "Updates STATE.md with recent changes",
        "enabled": true,
        "timeout": 2000,
        "permissions": ["read", "write"]
      }
    ]
  }
}
```

### Hook Script Example

```bash
#!/bin/bash
# hooks/pre-tool-use/git-safety.sh
# Prevents direct modifications to .git directory

set -e

# Tool input is passed via environment variable
TOOL_INPUT="${TOOL_USE_INPUT:-}"
TOOL_NAME="${TOOL_USE_TOOL:-unknown}"

# Exit codes
# 0 = Allow operation
# 1 = Warning (allow with message)
# 2 = Block operation (show message)
# 3+ = Error

# Extract file path from JSON input
extract_file_path() {
    echo "$TOOL_INPUT" | grep -o '"file_path"[[:space:]]*:[[:space:]]*"[^"]*"' | head -1 | sed 's/.*"file_path"[[:space:]]*:[[:space:]]*"\([^"]*\)".*/\1/'
}

# Main logic
main() {
    # Skip if not a file operation
    if [[ "$TOOL_NAME" != "Write" ]] && [[ "$TOOL_NAME" != "Edit" ]]; then
        exit 0
    fi

    local file_path
    file_path=$(extract_file_path)

    # Block .git directory modifications
    if [[ "$file_path" == *.git* ]] || [[ "$file_path" == *".git/"* ]]; then
        echo "BLOCKED: Direct modification of .git directory"
        echo ""
        echo "Reason: Modifying .git directly can corrupt the repository"
        echo "Solution: Use git commands for version control operations"
        exit 2
    fi

    # Warn about git configuration files
    if [[ "$file_path" == *.gitignore* ]] || [[ "$file_path" == *.gitmodules* ]]; then
        echo "WARNING: Modifying git configuration file"
        echo "Ensure this is intentional and won't affect team workflows"
        exit 1
    fi

    # Allow all other operations
    exit 0
}

main "$@"
```

---

## Context File Schemas

Context files preserve state and decisions across sessions.

### PROJECT.md Schema

Vision and scope definition - updated rarely (major changes only).

```markdown
# Project Name

## Vision

[One paragraph describing what the project aims to achieve]

## Scope

### In Scope
- [Feature or capability 1]
- [Feature or capability 2]
- [Feature or capability 3]

### Out of Scope
- [What this project will NOT do]
- [Prevents scope creep]

## Architecture Decisions

### Decision 1: [Architecture Choice]
- **Decision**: [What was decided]
- **Rationale**: [Why this decision was made]
- **Alternatives Considered**: [Other options evaluated]
- **Date**: [When the decision was made]

### Decision 2: [Architecture Choice]
[Same structure as above]

## Technology Stack

| Component | Technology | Version | Purpose |
|-----------|------------|---------|---------|
| Language | TypeScript | 5.x | Primary language |
| Framework | React | 18.x | Frontend framework |
| Database | PostgreSQL | 15.x | Primary data store |
| Cache | Redis | 7.x | Session and caching |

## Key Files

| File | Purpose |
|------|---------|
| `src/index.ts` | Application entry point |
| `src/api/` | API endpoints |
| `src/services/` | Business logic |

## Constraints

- [Technical constraint 1]
- [Technical constraint 2]
- [Business constraint]
```

### REQUIREMENTS.md Schema

Scoped features for current milestone - updated per milestone.

```markdown
# Requirements

## Milestone: [Milestone Name]

**Duration**: [Expected timeline]
**Status**: [Not Started | In Progress | Complete]

### Must Have (P0)

These features are required for milestone completion.

- **[Feature 1]**: [Description and acceptance criteria]
  - Acceptance: [How to verify completion]
  - Dependencies: [Any blocking features]

- **[Feature 2]**: [Description and acceptance criteria]
  - Acceptance: [How to verify completion]
  - Dependencies: [Any blocking features]

### Should Have (P1)

These features are important but not blocking.

- **[Feature 3]**: [Description]
  - Acceptance: [How to verify completion]

### Nice to Have (P2)

These features would be valuable but can be deferred.

- **[Feature 4]**: [Description]

### Out of Scope for This Milestone

Explicitly excluded to prevent scope creep.

- [Excluded feature 1]: [Reason for exclusion]
- [Excluded feature 2]: [Reason for exclusion]

### Acceptance Criteria

**Overall Milestone Acceptance:**

- [ ] All Must Have features complete
- [ ] All tests passing
- [ ] Code review approved
- [ ] Documentation updated
- [ ] No critical bugs

### Technical Requirements

- [Performance requirement]
- [Security requirement]
- [Scalability requirement]
```

### ROADMAP.md Schema

Progress tracking across milestones - updated weekly.

```markdown
# Roadmap

## Overview

[High-level project timeline and goals]

## Milestones

### Completed

| Milestone | Completed | Key Deliverables |
|-----------|-----------|------------------|
| Project Setup | 2024-03-01 | Repository, CI/CD, base structure |
| Authentication | 2024-03-15 | User auth, sessions, password reset |

### In Progress

| Milestone | Started | Progress | Expected Completion |
|-----------|---------|----------|---------------------|
| Dashboard | 2024-03-10 | 65% | 2024-03-25 |

**Current Focus**: [What's being actively worked on]

**Blockers**: [Any blocking issues]

### Upcoming

| Milestone | Planned | Priority | Dependencies |
|-----------|---------|----------|--------------|
| Reporting | 2024-03-26 | High | Dashboard complete |
| API Docs | 2024-04-01 | Medium | None |

### Future

| Milestone | Estimated | Status |
|-----------|-----------|--------|
| Mobile App | Q2 2024 | Planned |
| Performance | Q3 2024 | Consideration |

## Timeline

```
2024-03
├── Week 1: Dashboard foundation (complete)
├── Week 2: Real-time updates (in progress)
├── Week 3: Dashboard completion
└── Week 4: Reporting start

2024-04
├── Week 1: Reporting implementation
├── Week 2: API documentation
├── Week 3: Testing and refinement
└── Week 4: Release preparation
```

## Key Metrics

| Metric | Current | Target |
|--------|---------|--------|
| Test Coverage | 78% | 85% |
| Performance (p95) | 120ms | < 100ms |
| Open Bugs | 3 | 0 |

## Last Updated

2024-03-19T14:30:00Z
```

### STATE.md Schema

Current decisions and blockers - updated every session.

```markdown
# State

## Current Focus

[Single sentence describing what you're working on right now]

**Progress**: [Percentage or status]
**Started**: [When this focus began]

## Session Goal

[What you intend to accomplish in this session]

## Recent Decisions

### [Decision Title] ([Date])
- **Decision**: [What was decided]
- **Rationale**: [Why this choice was made]
- **Alternatives Considered**: [What else was evaluated]
- **Impact**: [What this affects]

### [Previous Decision] ([Previous Date])
[Same structure as above]

## Active Tasks

| Task | Status | Started | Blocking |
|------|--------|---------|----------|
| WebSocket handler | In Progress | 2024-03-19 | No |
| Error handling | Pending | - | WebSocket |
| Integration tests | Not Started | - | WebSocket, Error |

## Blockers

| Blocker | Impact | Owner | Resolution |
|---------|--------|-------|-------------|
| API credentials | Cannot test email | Ops team | Requested |
| Data retention policy | Unclear requirements | Legal | Awaiting response |

## Next Steps

1. [Immediate next action]
2. [Following action]
3. [Following action]

## Context Notes

[Technical notes, patterns being used, gotchas discovered]

- [Pattern or decision note 1]
- [Pattern or decision note 2]

## Last Updated

2024-03-19T14:30:00Z
```

### PLAN.md Schema

Atomic tasks with verification - updated per feature.

```markdown
# Plan: [Feature Name]

## Overview

[Brief description of what this plan accomplishes]

## Scope

- **Includes**: [What this plan covers]
- **Excludes**: [What this plan does not cover]

## Dependencies

| Dependency | Status | Notes |
|------------|--------|-------|
| Database schema | Complete | migrations/002_users.sql |
| Auth service | In Progress | Need token validation |

## Tasks

### Wave 1: Foundation

Tasks with no dependencies - can run in parallel.

<task id="setup-1" name="Create TypeScript configuration" priority="high">
  <description>
    Set up TypeScript with strict mode enabled for type safety.
    Include base tsconfig.json and project references.
  </description>
  <dependencies></dependencies>
  <verification>
    - `tsc --noEmit` passes without errors
    - strict mode is enabled in tsconfig.json
    - Project compiles successfully
  </verification>
  <estimation>30 minutes</estimation>
</task>

<task id="setup-2" name="Configure ESLint and Prettier" priority="high">
  <description>
    Set up linting and formatting with project-standard rules.
    Install required devDependencies and create configuration files.
  </description>
  <dependencies></dependencies>
  <verification>
    - `npm run lint` passes
    - `npm run format` runs without errors
    - .eslintrc.js exists with correct configuration
    - .prettierrc exists with correct configuration
  </verification>
  <estimation>20 minutes</estimation>
</task>

### Wave 2: Core Implementation

Tasks depending on Wave 1.

<task id="core-1" name="Implement data models" priority="high" depends="setup-1">
  <description>
    Create TypeScript interfaces and database models for the feature.
    Include validation logic and type guards.
  </description>
  <dependencies>
    <task ref="setup-1" />
  </dependencies>
  <verification>
    - Unit tests pass for all models
    - Type checking passes (`tsc --noEmit`)
    - Models match database schema
  </verification>
  <notes>
    Ensure models are compatible with existing database migrations.
  </notes>
</task>

<task id="core-2" name="Create API endpoints" priority="high" depends="setup-1,setup-2">
  <description>
    Implement REST API endpoints for CRUD operations.
    Include request validation and error handling.
  </description>
  <dependencies>
    <task ref="setup-1" />
    <task ref="setup-2" />
  </dependencies>
  <verification>
    - Integration tests pass for all endpoints
    - Error handling returns proper HTTP codes
    - Request validation rejects invalid input
    - API documentation is updated
  </verification>
</task>

### Wave 3: Integration

Tasks depending on Wave 2.

<task id="int-1" name="Add WebSocket support" priority="medium" depends="core-1,core-2">
  <description>
    Implement WebSocket handlers for real-time updates.
    Include connection management and error handling.
  </description>
  <dependencies>
    <task ref="core-1" />
    <task ref="core-2" />
  </dependencies>
  <verification>
    - WebSocket connection establishes successfully
    - Real-time updates propagate correctly
    - Error handling recovers from disconnections
    - Load testing passes (100+ concurrent connections)
  </verification>
</task>

## Verification Commands

```bash
# Type checking
npm run typecheck

# Linting
npm run lint

# Unit tests
npm test

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# Full verification
npm run verify
```

## Notes

- [Important note about this plan]
- [Gotcha or consideration]
```

---

## XML Task Format Reference

Tasks in PLAN.md use XML structure for structured execution.

### Task Element Structure

```xml
<task id="unique-identifier"
      name="Human-readable name"
      priority="high|medium|low"
      depends="comma-separated-dependency-ids">
  <description>
    Clear, specific description of what needs to be done.
    Can span multiple lines.
  </description>
  <dependencies>
    <task ref="dependency-id-1" />
    <task ref="dependency-id-2" />
  </dependencies>
  <verification>
    - First verification criterion
    - Second verification criterion
    - Command: npm test
  </verification>
  <estimation>2 hours</estimation>
  <notes>
    Optional additional context or gotchas.
  </notes>
</task>
```

### Task Attributes

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Yes | Unique identifier (kebab-case) |
| `name` | string | Yes | Human-readable task name |
| `priority` | enum | No | `high`, `medium`, `low` (default: `medium`) |
| `depends` | string | No | Comma-separated list of dependency IDs |

### Task Elements

| Element | Required | Description |
|---------|----------|-------------|
| `description` | Yes | What the task accomplishes |
| `dependencies` | No | List of tasks that must complete first |
| `verification` | Yes | How to verify the task is complete |
| `estimation` | No | Time estimate for planning |
| `notes` | No | Additional context or gotchas |

### Dependency Specification

Dependencies define execution order:

```xml
<!-- No dependencies - can run immediately -->
<task id="task-a" name="Independent task">
  <dependencies></dependencies>
</task>

<!-- Single dependency - must wait for task-a -->
<task id="task-b" name="Dependent on A" depends="task-a">
  <dependencies>
    <task ref="task-a" />
  </dependencies>
</task>

<!-- Multiple dependencies - must wait for both -->
<task id="task-c" name="Dependent on A and B" depends="task-a,task-b">
  <dependencies>
    <task ref="task-a" />
    <task ref="task-b" />
  </dependencies>
</task>
```

### Verification Command Format

Verification should include both criteria and commands:

```xml
<verification>
  <!-- Verification criteria -->
  - All tests pass
  - No type errors
  - Code coverage above 80%

  <!-- Verification commands -->
  Commands:
  - npm test
  - npm run typecheck
  - npm run lint
</verification>
```

### Complete Task Example

```xml
<task id="auth-password-reset"
      name="Implement password reset flow"
      priority="high"
      depends="auth-model,auth-email-service">
  <description>
    Implement the complete password reset flow including:
    1. POST /auth/forgot-password endpoint
    2. GET /auth/reset-password/:token validation endpoint
    3. POST /auth/reset-password/:token update endpoint
    4. Email template for reset link
    5. Token expiration (1 hour)
  </description>
  <dependencies>
    <task ref="auth-model" />
    <task ref="auth-email-service" />
  </dependencies>
  <verification>
    Criteria:
    - Forgot password endpoint returns success message
    - Reset token is generated and stored with expiration
    - Reset email is sent to correct address
    - Invalid tokens are rejected with 400
    - Expired tokens are rejected with 410
    - Password is successfully reset with valid token

    Commands:
    - npm test -- auth.test.ts
    - npm run test:integration -- auth-reset.test.ts
  </verification>
  <estimation>4 hours</estimation>
  <notes>
    - Rate limit reset requests to 3 per hour per email
    - Invalidate all existing tokens when new one is requested
    - Send notification email on successful password change
  </notes>
</task>
```

---

## See Also

- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Deep dive into workflows
- [Agents](../02-core-components/02_agents.md) - Specialized personas
- [Hooks](../02-core-components/03_hooks.md) - Lifecycle event handlers
- [Context Engineering](../02-core-components/04_context-engineering.md) - State management patterns
- [Glossary](03_glossary.md) - Term definitions
- [Platform Adaptation](02_platform-adaptation.md) - Platform-specific implementations