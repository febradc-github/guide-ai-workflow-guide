# Verification Patterns

This document explains evidence-based verification philosophies and patterns for ensuring work quality in AI workflow frameworks.

## Prerequisites

Before reading this document, you should understand:
- [Core Concepts](../01-foundations/core-concepts.md) - verification layers definition
- [Anatomy of a Framework](../01-foundations/anatomy-of-a-framework.md) - workflow lifecycle
- [Skills and Commands](../02-core-components/skills-and-commands.md) - HARD-GATE pattern

---

## Evidence Before Assertions Philosophy

The foundation of reliable AI-assisted development is simple: **never claim success without proof**.

### The Problem with Unverified Claims

AI assistants can confidently assert completion without evidence:

```
AI: "I've fixed the bug. The authentication should work now."
User: "How do you know?"
AI: "The code looks correct."
Result: Bug still exists, time wasted
```

This approach fails because:
- Code that "looks correct" may have hidden issues
- Logical errors can exist in syntactically valid code
- Edge cases may not be tested
- Integration with other components may be broken

### The Evidence-Based Approach

Frameworks enforce verification through structured evidence collection:

```
AI: "I've fixed the bug."
AI: "Evidence:"
AI: "  - npm test passes (all 42 tests)"
AI: "  - Manual test confirms login works"
AI: "  - Edge case tested: empty password rejected"
Result: Verified, trustworthy completion
```

### Verification as First-Class Citizen

In AI workflow frameworks, verification is not an afterthought. It is:

- **Required in task definitions** - Every task has verification criteria
- **Enforced by HARD-GATEs** - Work cannot complete without passing verification
- **Visible in workflow lifecycle** - Verification is an explicit phase
- **Traceable in context files** - Verification results are recorded

```
Task Definition (in PLAN.md):
<task id="auth-1" name="Implement password reset">
  <verification>
    - Unit tests pass: npm test
    - Integration test confirms email sent
    - Manual test: reset flow works end-to-end
  </verification>
</task>

Completion Criteria:
> HARD-GATE: Task cannot be marked complete until all verification items pass
```

---

## Verification Layers

Frameworks implement verification at three distinct layers, each serving a different purpose.

### Layer 1: Automated Verification

Automated verification runs without human intervention. It provides fast, repeatable checks.

| Type | Purpose | Commands |
|------|---------|----------|
| **Unit Tests** | Verify individual functions/components | `npm test`, `pytest`, `cargo test` |
| **Lint Checks** | Enforce code style and catch errors | `eslint`, `pylint`, `clippy` |
| **Type Checking** | Verify type correctness | `tsc --noEmit`, `mypy --strict` |
| **Build Verification** | Ensure code compiles/builds | `npm run build`, `cargo build` |
| **Integration Tests** | Test component interactions | `npm run test:integration` |

**Example automated verification in a skill:**

```markdown
## Verification Phase

Run the following commands:

1. `npm run lint` - Must exit with code 0
2. `npm run typecheck` - Must exit with code 0
3. `npm test` - All tests must pass
4. `npm run build` - Must complete without errors

HARD-GATE: Do NOT proceed if any command fails.
```

### Layer 2: Manual Verification

Manual verification requires human judgment. It catches issues automated checks miss.

| Type | Purpose | Who Performs |
|------|---------|--------------|
| **Code Review** | Assess code quality, patterns, maintainability | Team members |
| **Architecture Review** | Verify design decisions align with goals | Tech lead/architect |
| **Security Review** | Identify vulnerabilities and risks | Security specialist |
| **Performance Review** | Assess efficiency and scalability | Performance engineer |

**Example manual verification in a task:**

```xml
<task id="feature-1" name="Add payment processing">
  <verification>
    - All automated tests pass
    - Code review approved (link to PR)
    - Security review completed for PCI compliance
    - Performance benchmarks within acceptable range
  </verification>
</task>
```

### Layer 3: User Acceptance Verification

User acceptance verifies the work actually solves the intended problem.

| Question | What It Verifies |
|----------|-------------------|
| Does it work? | Basic functionality works as expected |
| Does it solve the problem? | The original request is addressed |
| Is it usable? | The solution is practical and accessible |
| Is it complete? | Edge cases and error handling are covered |

**Example user acceptance criteria:**

```markdown
## User Acceptance Criteria

Before marking complete, verify:

1. Original request: "Users can reset their password via email"
   - [ ] Password reset link is sent to registered email
   - [ ] Link expires after 24 hours
   - [ ] User can set a new password
   - [ ] User can log in with new password

2. Edge cases:
   - [ ] Invalid email shows appropriate error
   - [ ] Expired link shows appropriate message
   - [ ] Rate limiting prevents abuse
```

### Layer Interaction

The three layers work together in sequence:

```
Automated Verification
    |
    v
[Pass] -----> Manual Verification
[Fail]            |
    |             v
    |        [Pass] -----> User Acceptance
    |        [Fail]           |
    |             |            v
    |             |       [Pass] -----> COMPLETE
    |             |       [Fail]
    |             |            |
    v             v            v
[Fix and Re-verify Cycle]
```

---

## Common Verification Commands

Different ecosystems have standard verification commands. Include these in your framework.

### JavaScript/TypeScript

```bash
# Linting
npm run lint              # ESLint
npm run lint:fix          # Auto-fix issues

# Type Checking
npm run typecheck         # TypeScript compiler check
tsc --noEmit             # Type check without emitting

# Testing
npm test                  # Unit tests
npm run test:coverage    # Tests with coverage report
npm run test:integration # Integration tests

# Build
npm run build            # Production build
```

### Python

```bash
# Linting
ruff check .            # Fast linter
pylint src/             # Comprehensive linting
black --check .         # Format check

# Type Checking
mypy --strict src/      # Type verification

# Testing
pytest                  # Unit tests
pytest --cov=src        # Tests with coverage
pytest tests/integration/ # Integration tests
```

### Rust

```bash
# Linting
cargo clippy            # Comprehensive linter

# Type Checking (built into compiler)
cargo check             # Fast type checking

# Testing
cargo test              # Unit and integration tests
cargo test --all        # All targets

# Build
cargo build             # Debug build
cargo build --release   # Release build
```

### Go

```bash
# Linting
golangci-lint run       # Comprehensive linter

# Type Checking (built into compiler)
go build ./...          # Compile check

# Testing
go test ./...           # All tests
go test -cover ./...    # Tests with coverage
go test -race ./...     # Race condition detection
```

---

## Handling Verification Failures

When verification fails, frameworks follow a structured approach to diagnosis and recovery.

### Debug Agent Dispatch

For complex failures, frameworks dispatch specialized debug agents:

```markdown
## On Verification Failure

If tests fail:
1. Do NOT immediately fix code
2. Analyze failure output
3. If cause unclear, dispatch debug agent:
   - Agent: debugging-detective
   - Context: Failed test output, recent changes
   - Goal: Identify root cause

4. Once root cause identified:
   - Create targeted fix
   - Run verification again
```

### Failure Analysis Protocol

```markdown
## Failure Analysis Steps

1. Capture the failure output
2. Identify failure category:
   - Compilation error
   - Test assertion failure
   - Type error
   - Runtime error
   - Integration failure

3. Check recent changes:
   - What files were modified?
   - What functions changed?
   - Did dependencies change?

4. Determine root cause:
   - Is the fix in modified code?
   - Is it a pre-existing bug?
   - Is it a dependency issue?

5. Document in STATE.md:
   - What failed
   - Root cause
   - Fix applied
```

### Fix and Re-verify Cycle

```markdown
## Fix and Re-verify Cycle

┌─────────────────┐
│ Verification    │
│ Fails           │
└────────┬────────┘
         │
         v
┌─────────────────┐
│ Analyze Failure │
│ Output          │
└────────┬────────┘
         │
         v
┌─────────────────┐     ┌─────────────────┐
│ Root Cause      │────>│ Dispatch Debug  │
│ Identified?     │ No  │ Agent           │
└────────┬────────┘     └─────────────────┘
         │ Yes
         v
┌─────────────────┐
│ Create Targeted │
│ Fix             │
└────────┬────────┘
         │
         v
┌─────────────────┐
│ Re-run          │
│ Verification    │<────┐
└────────┬────────┘     │
         │              │
         v              │
    ┌────────┐          │
    │ Pass?  │──No──────┘
    └────┬───┘
         │ Yes
         v
    ┌────────┐
    │ Done   │
    └────────┘
```

---

## The Spec Review Loop Pattern

For complex artifacts (specs, plans, designs), frameworks use a **spec review loop** - a verification pattern where artifacts are reviewed by specialized subagents, issues are fixed, and artifacts are re-dispatched until approved.

### How It Works

```
1. Create Spec
      |
      v
2. Dispatch Review Agent (fresh context)
      |
      v
3. Review Agent Analyzes
      |
      v
  ┌───────┐
  │ Issues │──Yes──> Fix Issues
  │ Found? │              |
  └───────┘<──────────────┘
      │ No
      v
4. Spec Approved
```

### Implementation in a Skill

```markdown
## Spec Review Loop

> HARD-GATE: Spec must be reviewed and approved before implementation

### Phase 1: Create Draft Spec
1. Gather requirements from context files
2. Create initial spec document
3. Include: requirements, constraints, acceptance criteria

### Phase 2: Dispatch Review Agent
Invoke the review agent:
- Agent: spec-reviewer
- Input: Draft spec
- Context: PROJECT.md, REQUIREMENTS.md

### Phase 3: Process Feedback
If issues found:
1. Document each issue
2. Fix issues systematically
3. Re-dispatch review agent
4. Repeat until approved

### Phase 4: Approval
When review agent approves:
1. Mark spec as reviewed
2. Update STATE.md
3. Proceed to implementation
```

**For a complete explanation of review agents**, see [Multi-Agent Orchestration](02_multi-agent-orchestration.md).

---

## Verification-Before-Completion Skill Example

Here is a complete skill that enforces verification before marking work complete:

```markdown
---
name: verification-before-completion
description: Ensure all work is verified before completion
triggers:
  - "mark complete"
  - "done"
  - "finished"
  - "complete task"
dependencies: []
---

# Verification Before Completion

## Purpose

Ensure no work is marked complete without proper verification. This skill is called by other skills as a final gate.

## Instructions

HARD-GATE: Do NOT skip any verification step. All must pass.

### Phase 1: Automated Verification

Run all automated verification:

1. **Lint Check**
   ```bash
   npm run lint
   ```
   Must exit with code 0.

2. **Type Check**
   ```bash
   npm run typecheck
   ```
   Must exit with code 0.

3. **Unit Tests**
   ```bash
   npm test
   ```
   All tests must pass.

4. **Build**
   ```bash
   npm run build
   ```
   Must complete without errors.

If any check fails:
- Document failure in STATE.md
- Fix issues
- Re-run this verification phase

### Phase 2: Integration Verification

If integration tests exist:

```bash
npm run test:integration
```

All integration tests must pass.

### Phase 3: Manual Review Checklist

Verify all manual review items:

- [ ] Code follows project patterns (check PROJECT.md)
- [ ] No TODO comments without linked issues
- [ ] Error handling is complete
- [ ] Edge cases are handled

### Phase 4: Update Context Files

Before marking complete:

1. Update STATE.md:
   - Mark task complete
   - Record what was done
   - Note any decisions made

2. Update ROADMAP.md:
   - Mark milestone progress if applicable

3. Archive or close PLAN.md items:
   - Mark task as complete
   - Record verification evidence

## Checklist

Before marking complete, confirm:

- [ ] All automated checks pass
- [ ] All tests pass (unit and integration)
- [ ] Manual review items verified
- [ ] STATE.md updated
- [ ] ROADMAP.md updated (if applicable)
- [ ] PLAN.md task marked complete

## Process Flow

```
Start
  |
  v
[Run Automated Checks] --> [All Pass?] --No--> [Fix Issues]
  |                              |
 Yes                            v
  |                        [Re-run Checks]
  v
[Run Integration Tests] --> [All Pass?] --No--> [Fix Issues]
  |                              |
 Yes                            v
  |                        [Re-run Tests]
  v
[Manual Review] --> [All Items OK?] --No--> [Address Issues]
  |                              |
 Yes                            v
  |                        [Re-review]
  v
[Update Context Files]
  |
  v
Complete
```

## On Failure

If verification cannot pass:

1. Document blockers in STATE.md
2. Identify what is preventing completion
3. Create follow-up tasks if needed
4. Do NOT mark complete until all gates pass
```

---

## Summary

Verification patterns ensure AI-assisted work meets quality standards:

| Pattern | Purpose | Key Practice |
|---------|---------|--------------|
| **Evidence Before Assertions** | Never claim without proof | Require verification evidence |
| **Three Verification Layers** | Comprehensive quality | Automated + Manual + User Acceptance |
| **Fix and Re-verify** | Handle failures systematically | Analyze, fix, re-verify cycle |
| **Spec Review Loop** | Validate complex artifacts | Review agent with fresh context |
| **Verification-Before-Completion** | Gate on completion | HARD-GATE enforcement |

These patterns combine to create a framework where quality is verified, not assumed.

---

## See Also

- [Testing Frameworks](01_testing-frameworks.md) - TDD patterns and test philosophy
- [Troubleshooting](../05-reference/04_troubleshooting.md) - Verification failure diagnosis
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - HARD-GATE pattern
- [Multi-Agent Orchestration](02_multi-agent-orchestration.md) - Debug and review agent dispatch

---

**Previous:** [Testing Frameworks](01_testing-frameworks.md)

**Next:** [Integration Patterns](04_integration-patterns.md)