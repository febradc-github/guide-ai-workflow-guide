# Testing Frameworks

This document covers **testing philosophy and patterns** for AI workflow frameworks. For hands-on testing of your framework components, see [Testing Your Framework](../04-implementation-guide/testing-your-framework.md) in the implementation guide.

## Prerequisites

Before reading this document, you should understand:
- [Core Components](../02-core-components/) - Skills, agents, hooks, and context engineering
- [Skills and Commands](../02-core-components/skills-and-commands.md) - How workflows are defined
- [Verification Layers](../01-foundations/core-concepts.md#4-verification-layers) - The verification philosophy

---

## Why Testing AI-Generated Code Is Critical

AI-generated code presents unique testing challenges that traditional software development doesn't face.

### The Verification Gap

When you write code yourself, you understand:
- Why you made each decision
- What edge cases you considered
- What assumptions you made

When AI generates code, this understanding is missing. The code may be syntactically correct but logically wrong:

```
# Syntactically correct, logically wrong

def calculate_total(items):
    """Calculate total price of items."""
    return sum(item.price for item in items)

# Problem: No handling for:
# - Empty list (returns 0, might want error)
# - None values
# - Missing price attribute
# - Negative prices (should these be allowed?)
```

The AI produces working code for the happy path, but may miss edge cases, error handling, or domain-specific constraints.

### The AI Confidence Problem

AI assistants often present code with unwarranted confidence:

```
AI: "I've implemented the user authentication system. It's ready to use."

# Reality: No tests, no error handling, no edge cases considered
# The code "works" for the example shown, but fails in production
```

This creates a dangerous gap: AI claims completion, but verification reveals issues.

### Why Frameworks Must Enforce Testing

Without enforced testing:

| Scenario | Without Framework | With Framework |
|----------|------------------|----------------|
| AI writes code | Commits immediately | Must pass tests first |
| AI claims "done" | User accepts | Framework demands evidence |
| Bug appears later | Hard to trace | Tests provide safety net |
| Code review | Surface-level review | Tests document intent |

---

## Test-Driven Development for AI Workflows

Test-Driven Development (TDD) becomes essential when AI generates code. The RED-GREEN-REFACTOR cycle provides guardrails that keep AI honest.

### The RED Phase: Write Failing Tests First

Before AI writes implementation code, you must define success criteria through tests:

```markdown
# Task Definition with Tests First

## Task: User authentication API endpoint

### Requirements
- POST /auth/login with email and password
- Returns JWT token on success
- Returns 401 on invalid credentials
- Returns 400 on malformed input

### Test Cases (Must Pass Before Implementation)
```javascript
describe('POST /auth/login', () => {
  it('returns JWT token for valid credentials', async () => {
    const res = await request(app).post('/auth/login')
      .send({ email: 'user@example.com', password: 'valid' });
    expect(res.status).toBe(200);
    expect(res.body.token).toBeDefined();
  });

  it('returns 401 for invalid credentials', async () => {
    const res = await request(app).post('/auth/login')
      .send({ email: 'user@example.com', password: 'wrong' });
    expect(res.status).toBe(401);
  });

  it('returns 400 for missing email', async () => {
    const res = await request(app).post('/auth/login')
      .send({ password: 'password' });
    expect(res.status).toBe(400);
  });
});
```

### Implementation Instructions
Write the minimum code necessary to pass the above tests. Do not add features beyond what the tests require.
```

**Why this matters:** The tests define the contract. AI cannot "optimize" or "improve" beyond what tests specify.

### The GREEN Phase: Minimum Implementation

AI implements only what's needed to pass tests:

```markdown
> HARD-GATE: Do NOT add features beyond what tests require. Write minimum code to pass all tests.
```

This prevents AI from:
- Adding "helpful" features nobody asked for
- Creating over-engineered solutions
- Introducing complexity beyond requirements

Example:

```javascript
// AI generates minimum implementation

app.post('/auth/login', async (req, res) => {
  const { email, password } = req.body;

  // Test requirement: 400 for missing fields
  if (!email || !password) {
    return res.status(400).json({ error: 'Missing fields' });
  }

  const user = await User.findByEmail(email);

  // Test requirement: 401 for invalid credentials
  if (!user || !await user.validatePassword(password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  // Test requirement: JWT token on success
  const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET);
  return res.json({ token });
});
```

### The REFACTOR Phase: Improve Quality

After tests pass, AI can refactor for code quality while tests ensure behavior remains correct:

```markdown
## After Tests Pass

All tests pass. Now consider:
1. Is the code readable?
2. Are there duplications?
3. Can error messages be improved?
4. Is the structure maintainable?

> HARD-GATE: All tests must still pass after any refactoring. Run tests after each change.
```

---

## How Skills Enforce TDD

Framework skills embed TDD discipline into the workflow itself.

### TDD Skill Example

```markdown
# test-driven-development/SKILL.md

---
name: test-driven-development
description: Implement features using TDD methodology
triggers:
  - "implement using TDD"
  - "TDD approach"
---

## Instructions

### Phase 1: RED
1. Analyze requirements from PLAN.md
2. Write failing tests that define expected behavior
3. Run tests to confirm they fail for the right reasons
4. HARD-GATE: Tests must fail before proceeding

### Phase 2: GREEN
1. Write minimum code to pass all tests
2. Do not add features beyond test requirements
3. Run tests until all pass
4. HARD-GATE: All tests must pass before proceeding

### Phase 3: REFACTOR
1. Improve code quality while tests pass
2. Run tests after each change
3. HARD-GATE: Tests must continue to pass

## Checklist
- [ ] Tests written before implementation
- [ ] Tests fail correctly in RED phase
- [ ] Minimum code written in GREEN phase
- [ ] All tests pass
- [ ] Code refactored for quality
- [ ] Tests still pass after refactoring
```

### Enforcement Through HARD-GATEs

The skill enforces TDD through mandatory checkpoints:

```
RED Phase Gate: Tests must fail (proving they test something)
GREEN Phase Gate: Tests must pass (proving implementation works)
REFACTOR Gate: Tests must still pass (proving behavior preserved)
```

---

## Testing Levels for AI Workflows

### Unit Tests

Test individual functions and components in isolation:

```javascript
// Unit test example: Testing a single function

describe('formatUsername', () => {
  it('converts to lowercase', () => {
    expect(formatUsername('JOHN')).toBe('john');
  });

  it('trims whitespace', () => {
    expect(formatUsername('  john  ')).toBe('john');
  });

  it('handles empty string', () => {
    expect(formatUsername('')).toBe('');
  });
});
```

**Unit tests verify:** Single function correctness, edge cases, input validation.

### Integration Tests

Test how components work together:

```javascript
// Integration test example: Testing API and database

describe('User API integration', () => {
  beforeEach(async () => {
    await database.migrate();
    await database.seed();
  });

  afterEach(async () => {
    await database.rollback();
  });

  it('creates user and persists to database', async () => {
    const res = await request(app).post('/users')
      .send({ name: 'John', email: 'john@example.com' });

    expect(res.status).toBe(201);

    const user = await database.findUser(res.body.id);
    expect(user.name).toBe('John');
  });
});
```

**Integration tests verify:** Component interactions, data persistence, API contracts.

### End-to-End Verification

Test complete workflows from start to finish:

```javascript
// E2E test example: Complete user journey

describe('User registration flow', () => {
  it('user can register, login, and access protected resource', async () => {
    // Step 1: Register
    const registerRes = await request(app).post('/auth/register')
      .send({ email: 'test@example.com', password: 'password123' });
    expect(registerRes.status).toBe(201);

    // Step 2: Login
    const loginRes = await request(app).post('/auth/login')
      .send({ email: 'test@example.com', password: 'password123' });
    expect(loginRes.status).toBe(200);
    const token = loginRes.body.token;

    // Step 3: Access protected resource
    const profileRes = await request(app).get('/profile')
      .set('Authorization', `Bearer ${token}`);
    expect(profileRes.status).toBe(200);
  });
});
```

**End-to-end tests verify:** Complete workflows, real user scenarios, system integration.

---

## Verification Commands in Task Definitions

Embed verification directly in task definitions so AI knows what success looks like.

### Task Definition with Verification

```xml
<task id="implement-auth">
  <description>Implement user authentication</description>

  <verification>
    <command>npm test -- --grep "auth"</command>
    <command>npm run lint</command>
    <command>npm run typecheck</command>
    <command>npm run build</command>
  </verification>

  <success-criteria>
    - All auth tests pass
    - No linting errors
    - Type checking passes
    - Build succeeds
  </success-criteria>

  <files>
    <file>src/auth/controller.ts</file>
    <file>src/auth/service.ts</file>
    <file>tests/auth.test.ts</file>
  </files>
</task>
```

### Verification Commands Reference

| Command Type | Example | Purpose |
|--------------|---------|---------|
| Unit tests | `npm test` | Verify individual functions |
| Integration tests | `npm run test:integration` | Verify component interactions |
| Linting | `npm run lint` | Enforce code standards |
| Type checking | `npm run typecheck` | Catch type errors |
| Build | `npm run build` | Ensure compilation succeeds |
| Security scan | `npm audit` | Check for vulnerabilities |

---

## The Spec Review Loop Pattern

The **spec review loop** is a verification pattern where specs are reviewed by subagents, issues are fixed, and the spec is re-dispatched until approved.

### Pattern Definition

```markdown
**Spec Review Loop:** A verification pattern where specifications are reviewed by
specialized subagents, issues are identified and fixed, and the specification is
re-dispatched for additional review until all reviewers approve.
```

### How It Works

```
1. CREATE: Write specification for implementation
      |
      v
2. DISPATCH: Send to review agents
      |
      v
3. REVIEW: Each agent reviews from their perspective
      |
      v
4. COLLECT: Gather all feedback
      |
      v
5. ASSESS: Are there issues?
      |
   +--+--+
   |     |
  Yes    No --> DONE
   |           |
   v           v
6. FIX   8. APPROVE
   |           |
   v           v
7. RE-DISPATCH --> Return to step 2
```

### Implementation Example

```markdown
# Spec Review Loop

## Phase 1: Create Specification
Create detailed specification in SPEC.md including:
- Functional requirements
- Technical constraints
- Acceptance criteria
- Test requirements

## Phase 2: Dispatch Review Agents
Dispatch to multiple specialized agents in parallel:
- architecture-reviewer: Check architectural alignment
- security-reviewer: Identify security concerns
- test-reviewer: Verify test coverage requirements
- ux-reviewer: Validate user experience considerations

## Phase 3: Collect Feedback
Each agent provides structured feedback:
```yaml
agent: architecture-reviewer
status: NEEDS_CHANGES
issues:
  - issue: "Database schema violates naming conventions"
    location: "SPEC.md#database-schema"
    severity: medium
    suggestion: "Use snake_case for table names"
```

## Phase 4: Assess and Iterate
If any agent reports NEEDS_CHANGES:
1. Address all issues
2. Update specification
3. Re-dispatch to reviewers
4. Repeat until all agents approve

HARD-GATE: All reviewers must approve before implementation begins
```

### Benefits of Spec Review Loop

| Benefit | Description |
|---------|-------------|
| **Multiple perspectives** | Different agents catch different issues |
| **Fresh context** | Each agent starts with clean context window |
| **Documented feedback** | All issues tracked and resolved |
| **Forced iteration** | Cannot proceed until all concerns addressed |
| **Quality isolation** | Review agents are not implementation agents |

---

## Summary

Testing AI-generated code requires intentional discipline:

| Concept | Practice |
|---------|----------|
| **RED Phase** | Write failing tests before implementation |
| **GREEN Phase** | Write minimum code to pass tests |
| **REFACTOR Phase** | Improve quality while tests pass |
| **Verification Commands** | Embed success criteria in task definitions |
| **Spec Review Loop** | Multiple agents review until all approve |

The framework enforces these patterns through HARD-GATEs that prevent shortcuts.

---

## See Also

- [Testing Your Framework](../04-implementation-guide/05_testing-your-framework.md) - Hands-on guide to testing framework components
- [Verification Patterns](03_verification-patterns.md) - Deep dive into verification philosophy
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - How to define verification in skills
- [Glossary](../05-reference/03_glossary.md) - Term definitions

---

**Next:** [Multi-Agent Orchestration](02_multi-agent-orchestration.md) - Advanced patterns for coordinating multiple agents