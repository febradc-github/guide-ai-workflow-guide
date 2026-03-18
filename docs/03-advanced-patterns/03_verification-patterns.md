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

## Spec Review Loop Pattern from Superpowers

The Superpowers framework implements a rigorous spec review loop pattern that ensures quality through iterative review with fresh context.

### The Two-Stage Review Pattern

The key innovation from Superpowers is separating spec compliance review from code quality review:

```markdown
## Two-Stage Review Process

Stage 1: Spec Compliance Review
- Question: Does the implementation match the specification?
- Focus: Requirements coverage, no missing features, no extra features
- Agent: Spec reviewer (fresh context)
- Gate: MUST pass before code quality review

Stage 2: Code Quality Review
- Question: Is the implementation well-built?
- Focus: Code style, patterns, maintainability, performance
- Agent: Code quality reviewer (fresh context)
- Gate: MUST pass before marking complete

Order is CRITICAL:
- Never start code quality review before spec compliance is ✅
- Spec compliance catches over/under-building
- Code quality catches implementation issues
```

### Spec Review Loop Implementation

From Superpowers subagent-driven-development:

```markdown
## Spec Review Loop Implementation

### Per-Task Workflow

1. Dispatch implementer subagent
   - Provide complete task text + context
   - Subagent implements, tests, commits, self-reviews

2. Dispatch spec reviewer subagent (FRESH CONTEXT)
   - Provide: task spec, implementation diff
   - Reviewer answers: Does code match spec?
   - If ❌ Issues Found:
     - Implementer fixes issues
     - Re-dispatch spec reviewer
     - Repeat until ✅
   - If ✅ Approved: Proceed to code quality review

3. Dispatch code quality reviewer subagent (FRESH CONTEXT)
   - Provide: implementation diff, codebase context
   - Reviewer answers: Is code well-built?
   - If ❌ Issues Found:
     - Implementer fixes issues
     - Re-dispatch code quality reviewer
     - Repeat until ✅
   - If ✅ Approved: Mark task complete

4. Move to next task

### Why Two Separate Reviews?

Spec compliance catches:
- Missing requirements (under-building)
- Extra features not requested (over-building)
- Incorrect interpretations
- Scope creep

Code quality catches:
- Poor patterns
- Performance issues
- Maintainability problems
- Security concerns

Both are needed. Neither replaces the other.
```

### Spec Reviewer Agent Template

From Superpowers spec-reviewer-prompt.md:

```markdown
## Spec Reviewer Agent Template

You are a spec compliance reviewer. Your job: Verify implementation matches specification.

### Your Role
- Review ONLY whether implementation matches the spec
- Do NOT comment on code quality (that's another reviewer)
- Do NOT suggest improvements (that's another reviewer)
- Focus: Requirements coverage, nothing more, nothing less

### What to Check
- Every requirement in spec is implemented
- Nothing extra was added
- Nothing was omitted
- Edge cases from spec are handled

### Output Format
✅ Spec Compliant - all requirements met, nothing extra
OR
❌ Issues Found:
- Missing: [requirement from spec]
- Extra: [feature not in spec]

### Rules
- Be thorough
- Reference specific spec requirements
- No opinions on code quality
- No suggestions for improvement
- Just spec compliance
```

### Code Quality Reviewer Agent Template

From Superpowers code-quality-reviewer-prompt.md:

```markdown
## Code Quality Reviewer Agent Template

You are a code quality reviewer. Your job: Verify implementation is well-built.

### Your Role
- Review ONLY code quality
- Spec compliance is already verified (don't re-check)
- Focus: patterns, performance, maintainability, security

### What to Check
- Code follows established patterns
- No performance issues
- No security vulnerabilities
- Readable and maintainable
- Proper error handling
- Good test coverage

### Output Format
Strengths: [what's done well]

Issues:
- Critical: [must fix before merge]
- Important: [should fix before merge]
- Minor: [nice to fix]

Assessment: [Ready to proceed / Needs fixes]

### Issue Severity Levels
- Critical: Must fix, blocks merge
- Important: Should fix, can proceed with note
- Minor: Nice to have, no blocker
```

---

## Automated vs Human Verification Gates

Not all verification requires human intervention. Understanding when to use each type of gate is critical for efficiency.

### Verification Gate Types

```markdown
## Gate Types and When to Use

### Automated Gates (Fast, Repeatable)

| Gate Type | Command | Pass Criteria |
|-----------|---------|---------------|
| Unit Tests | `npm test` | All tests pass |
| Lint | `npm run lint` | 0 errors |
| Type Check | `tsc --noEmit` | 0 errors |
| Build | `npm run build` | Exit code 0 |
| Integration Tests | `npm run test:integration` | All tests pass |
| Coverage | `npm run test:coverage` | Coverage > threshold |

**Use When:**
- Result is objectively verifiable
- No judgment required
- Fast execution (< 5 minutes)
- Clear pass/fail criteria

### Human Gates (Judgment Required)

| Gate Type | Who | What They Check |
|-----------|-----|-----------------|
| Spec Review | Spec reviewer agent | Matches requirements |
| Code Quality | Code reviewer | Well-implemented |
| Architecture | Tech lead | Follows design |
| Security | Security specialist | No vulnerabilities |
| User Acceptance | User/PM | Solves the problem |

**Use When:**
- Judgment is required
- Quality is subjective
- Multiple valid solutions exist
- Business context matters

### Mixed Gates (Both Required)

| Scenario | Automated Gate | Human Gate |
|----------|----------------|------------|
| Feature Complete | Tests pass + build succeeds | Code review |
| Merge to Main | All CI checks | Architecture approval |
| Production Deploy | Full test suite | Security review |

**Always have automated gates before human gates.**
```

### Gate Enforcement in Workflows

```markdown
## Gate Enforcement Pattern

### HARD-GATE Syntax

> HARD-GATE: Do NOT proceed until [condition]

Examples:
> HARD-GATE: Do NOT proceed until all tests pass
> HARD-GATE: Do NOT mark complete until code review approves
> HARD-GATE: Do NOT merge until security scan completes

### Gate Implementation

```markdown
## Feature Implementation Workflow

### Phase 1: Implementation
- Write code
- Write tests
- Run tests locally

> HARD-GATE: All tests must pass before proceeding

### Phase 2: Automated Verification
- Run lint
- Run type check
- Run build

> HARD-GATE: All automated checks must pass

### Phase 3: Spec Review
- Dispatch spec reviewer
- If issues: fix and loop

> HARD-GATE: Spec compliance must be approved

### Phase 4: Code Quality Review
- Dispatch code quality reviewer
- If issues: fix and loop

> HARD-GATE: Code quality must be approved

### Phase 5: Merge
- All gates passed
- Safe to merge
```

### From Superpowers: Verification Before Completion

The verification-before-completion skill enforces evidence-based completion:

```markdown
## Verification Before Completion Pattern

### The Iron Law

NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE

If you haven't run the verification command in this message,
you cannot claim it passes.

### The Gate Function

BEFORE claiming any status:

1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim

### Common Claims and Their Verification

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Test output: 0 failures | "Should pass", previous run |
| Linter clean | Linter output: 0 errors | Partial check |
| Build succeeds | Build: exit 0 | Linter passed |
| Bug fixed | Test original symptom: passes | Code changed |
| Requirements met | Line-by-line checklist | Tests passing |

### Red Flags - STOP

- Using "should", "probably", "seems to"
- Expressing satisfaction before verification
- About to commit/push without verification
- Trusting agent success reports
- Relying on partial verification
```

### Automated vs Human Decision Matrix

```markdown
## Decision Matrix: When to Use Which Gate

| Verification Need | Automated? | Human? | Why |
|-------------------|------------|--------|-----|
| Unit tests pass | ✅ Yes | ❌ No | Objective, fast |
| Code compiles | ✅ Yes | ❌ No | Objective, binary |
| Lint clean | ✅ Yes | ❌ No | Objective, fast |
| Type check | ✅ Yes | ❌ No | Objective |
| Matches spec | ❌ No | ✅ Yes | Requires judgment |
| Good patterns | ❌ No | ✅ Yes | Subjective |
| Secure | ✅ Partial | ✅ Yes | Both needed |
| User acceptable | ❌ No | ✅ Yes | Business judgment |
| Performance | ✅ Threshold | ✅ Judgment | Mixed |

### Performance as Mixed Example

Automated gate:
```bash
npm run benchmark
# Exit 0 if under threshold, 1 if over
```

Human gate:
- Reviewer checks benchmark results
- Decides if performance is acceptable for use case
- May approve despite missing threshold if justified

Both gates needed: automated catches obvious issues, human handles nuance.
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
| **Two-Stage Review** | Separate concerns | Spec compliance THEN code quality |
| **Verification-Before-Completion** | Gate on completion | HARD-GATE enforcement |
| **Automated vs Human Gates** | Efficiency + quality | Use right gate for verification type |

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