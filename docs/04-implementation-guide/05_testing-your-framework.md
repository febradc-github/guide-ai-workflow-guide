# Testing Your Framework

This document covers **how to test your framework**. For testing philosophy and patterns, see [Testing Frameworks](../03-advanced-patterns/01_testing-frameworks.md) in advanced patterns.

## Prerequisites

Before reading this section, you should understand:
- [Building Your First Skill](01_building-your-first-skill.md) - Creating workflow definitions
- [Designing Agents](03_designing-agents.md) - Creating specialized personas

---

## Why Testing Frameworks Matters

AI workflow frameworks orchestrate complex behavior across multiple components. Without testing, small changes can cascade into unexpected failures. Testing ensures your framework behaves predictably across different scenarios.

```
Framework Testing Goals:
├── Verify skills execute correctly
├── Ensure agents produce expected outputs
├── Validate workflow transitions
├── Confirm context files update properly
└── Catch regressions before deployment
```

---

## Framework Testing Strategies

Testing an AI workflow framework requires three levels of verification:

| Strategy | Scope | Purpose |
|----------|-------|---------|
| **Unit Testing** | Individual skills, commands, agents | Verify component behavior in isolation |
| **Integration Testing** | Multi-skill workflows, agent dispatch | Verify components work together correctly |
| **End-to-End Testing** | Full workflow execution | Verify complete user scenarios |

### Testing Pyramid

```
         /\
        /  \        End-to-End Tests
       /----\       (Few, slow, high value)
      /      \
     /--------\     Integration Tests
    /          \    (Moderate number, medium speed)
   /            \
  /--------------\ Unit Tests
 /                \(Many, fast, foundational)
/__________________\
```

---

## Unit Testing Skills and Commands

Unit tests verify individual framework components work correctly in isolation.

### What to Test in Skills

Each skill test should verify:

| Test Target | Description | Example |
|-------------|-------------|---------|
| **Frontmatter** | Name, description, triggers parsed correctly | Skill loads without errors |
| **Instructions** | Core workflow produces expected output | Skill follows defined steps |
| **Checklist** | All verification steps complete | Checklist items are satisfiable |
| **Process Flow** | Decision branches work correctly | All paths in flowchart reachable |

### What to Test in Commands

Each command test should verify:

| Test Target | Description | Example |
|-------------|-------------|---------|
| **Trigger Detection** | Command activates on correct input | `/project-status` triggers status command |
| **Argument Handling** | Arguments parsed and validated | Required args enforced, optional args default |
| **Output Format** | Output matches expected structure | JSON output has required fields |
| **Error Handling** | Errors reported clearly | Invalid input produces helpful message |

### Mock AI Responses

Testing AI-powered components requires mocking AI responses to achieve predictable, reproducible tests.

#### Mock Response Pattern

```javascript
// test/mocks/ai-responses.js

// Mock responses for different skill phases
const mockResponses = {
  brainstorm: {
    understandingQuestions: [
      "What is the primary goal of this feature?",
      "Who are the target users?",
      "What are the success criteria?"
    ],
    clarifiedRequirements: {
      goal: "Add user dashboard",
      users: "Site administrators",
      successCriteria: ["View metrics", "Manage users", "Export reports"]
    }
  },

  plan: {
    tasks: [
      { id: "task-1", description: "Create dashboard component", dependencies: [] },
      { id: "task-2", description: "Add metrics API", dependencies: ["task-1"] },
      { id: "task-3", description: "Implement export feature", dependencies: ["task-1"] }
    ]
  },

  verify: {
    testResults: {
      passed: 42,
      failed: 0,
      coverage: "87%"
    }
  }
};

module.exports = { mockResponses };
```

#### Using Mocks in Tests

```javascript
// test/unit/skills/brainstorm.test.js

const { mockResponses } = require('../mocks/ai-responses');
const { Skill } = require('../../../src/framework/skill');

describe('Brainstorm Skill', () => {
  let skill;

  beforeEach(() => {
    skill = new Skill('brainstorm');
    // Inject mock AI responses
    skill.ai = createMockAI(mockResponses.brainstorm);
  });

  test('loads frontmatter correctly', () => {
    expect(skill.name).toBe('brainstorm');
    expect(skill.triggers).toContain('brainstorm');
    expect(skill.triggers).toContain('understand requirements');
  });

  test('executes understanding phase', async () => {
    const result = await skill.execute({ input: 'Add user dashboard' });

    expect(result.phase).toBe('understanding');
    expect(result.questions).toHaveLength(3);
    expect(result.questions).toContain('What is the primary goal of this feature?');
  });

  test('produces clarified requirements', async () => {
    const result = await skill.execute({
      input: 'Add user dashboard',
      phase: 'complete'
    });

    expect(result.requirements.goal).toBe('Add user dashboard');
    expect(result.requirements.users).toBe('Site administrators');
    expect(result.requirements.successCriteria).toHaveLength(3);
  });
});
```

### Verify Workflow Execution

Test that skills follow their defined workflow correctly.

```javascript
// test/unit/skills/tdd-workflow.test.js

describe('TDD Workflow Execution', () => {
  test('follows RED-GREEN-REFACTOR cycle', async () => {
    const tddSkill = new Skill('tdd');

    // Phase 1: RED - Test must fail
    const redResult = await tddSkill.execute({
      phase: 'red',
      description: 'User authentication'
    });
    expect(redResult.testStatus).toBe('failing');
    expect(redResult.canProceed).toBe(true); // Failing test is expected

    // Phase 2: GREEN - Implement minimum to pass
    const greenResult = await tddSkill.execute({
      phase: 'green',
      testFile: redResult.testFile
    });
    expect(greenResult.testStatus).toBe('passing');

    // Phase 3: REFACTOR - Improve while maintaining tests
    const refactorResult = await tddSkill.execute({
      phase: 'refactor',
      code: greenResult.code
    });
    expect(refactorResult.testStatus).toBe('passing');
    expect(refactorResult.qualityScore).toBeGreaterThan(greenResult.qualityScore);
  });
});
```

### Checklist Validation

Test that skill checklists are complete and satisfiable.

```javascript
// test/unit/skills/checklist.test.js

describe('Skill Checklists', () => {
  test('all checklist items are verifiable', () => {
    const skill = new Skill('verification-before-completion');

    skill.checklist.forEach(item => {
      // Every checklist item must have a verification method
      expect(item.verificationMethod).toBeDefined();

      // Every checklist item must be testable
      expect(item.verifiable).toBe(true);
    });
  });

  test('checklist items execute in order', async () => {
    const skill = new Skill('verification-before-completion');
    const executionOrder = [];

    // Mock each checklist item
    skill.checklist.forEach(item => {
      item.execute = jest.fn().mockImplementation(() => {
        executionOrder.push(item.id);
        return { passed: true };
      });
    });

    await skill.executeChecklist();

    // Verify execution order matches definition
    const expectedOrder = skill.checklist.map(item => item.id);
    expect(executionOrder).toEqual(expectedOrder);
  });

  test('checklist stops on HARD-GATE failure', async () => {
    const skill = new Skill('verification-before-completion');

    // Mock a failing HARD-GATE
    skill.checklist[1].execute = jest.fn().mockResolvedValue({
      passed: false,
      isHardGate: true
    });

    const result = await skill.executeChecklist();

    expect(result.passed).toBe(false);
    expect(result.stoppedAt).toBe(skill.checklist[1].id);
    // Items after the HARD-GATE should not execute
    expect(skill.checklist[2].execute).not.toHaveBeenCalled();
  });
});
```

---

## Integration Testing Workflows

Integration tests verify that framework components work together correctly.

### Multi-Skill Interactions

Test that skills can chain or reference each other correctly.

```javascript
// test/integration/skill-chaining.test.js

describe('Skill Chaining', () => {
  test('brainstorm skill chains to plan skill', async () => {
    // Execute brainstorm skill
    const brainstormResult = await framework.executeSkill('brainstorm', {
      input: 'Add user dashboard'
    });

    expect(brainstormResult.phase).toBe('complete');
    expect(brainstormResult.output).toHaveProperty('requirements');

    // Plan skill should receive brainstorm output
    const planResult = await framework.executeSkill('plan', {
      requirements: brainstormResult.output.requirements
    });

    expect(planResult.tasks).toBeDefined();
    expect(planResult.tasks.length).toBeGreaterThan(0);

    // Verify task dependencies are valid
    planResult.tasks.forEach(task => {
      task.dependencies.forEach(depId => {
        const depExists = planResult.tasks.some(t => t.id === depId);
        expect(depExists).toBe(true);
      });
    });
  });

  test('workflow preserves context between skills', async () => {
    const workflow = new Workflow(['brainstorm', 'plan', 'execute']);

    const result = await workflow.run({ input: 'Add search feature' });

    // Final result should contain context from all phases
    expect(result.brainstorm).toBeDefined();
    expect(result.plan).toBeDefined();
    expect(result.execution).toBeDefined();

    // Context should be preserved
    expect(result.execution.requirements).toEqual(result.brainstorm.requirements);
  });
});
```

### Agent Dispatch Testing

Test that agents are dispatched correctly and produce expected outputs.

```javascript
// test/integration/agent-dispatch.test.js

describe('Agent Dispatch', () => {
  test('dispatches code reviewer agent for review phase', async () => {
    const workflow = new Workflow(['implement', 'review']);

    // Spy on agent dispatch
    const dispatchSpy = jest.spyOn(framework, 'dispatchAgent');

    await workflow.run({
      task: 'Implement authentication',
      code: mockCode
    });

    // Verify correct agent was dispatched
    expect(dispatchSpy).toHaveBeenCalledWith('code-reviewer', expect.any(Object));

    // Verify agent received correct context
    const dispatchedContext = dispatchSpy.mock.calls[0][1];
    expect(dispatchedContext.code).toBe(mockCode);
    expect(dispatchedContext.reviewType).toBe('quality');
  });

  test('agent receives isolated context', async () => {
    const mainContext = {
      projectHistory: '...', // Large history
      currentTask: 'Review authentication code',
      relevantCode: mockAuthCode
    };

    const agentContext = await framework.prepareAgentContext('code-reviewer', mainContext);

    // Agent context should only contain relevant information
    expect(agentContext.code).toBe(mockAuthCode);
    expect(agentContext.task).toBe('Review authentication code');

    // Agent context should NOT contain irrelevant history
    expect(agentContext.projectHistory).toBeUndefined();
  });

  test('agent dispatch results update context files', async () => {
    // Start with empty STATE.md
    await contextFiles.reset('STATE.md');

    // Dispatch agent
    await framework.dispatchAgent('code-reviewer', {
      code: mockCode,
      task: 'Review changes'
    });

    // Verify STATE.md was updated
    const state = await contextFiles.read('STATE.md');
    expect(state.lastReview).toBeDefined();
    expect(state.lastReview.timestamp).toBeDefined();
    expect(state.lastReview.agent).toBe('code-reviewer');
  });
});
```

### Context File Updates

Test that context files are read and updated correctly throughout workflows.

```javascript
// test/integration/context-updates.test.js

describe('Context File Updates', () => {
  beforeEach(async () => {
    await contextFiles.reset();
  });

  test('STATE.md updates after each workflow step', async () => {
    const initialState = await contextFiles.read('STATE.md');
    expect(initialState.currentTask).toBeUndefined();

    // Execute skill that should update STATE.md
    await framework.executeSkill('implement', {
      task: 'Add user authentication'
    });

    const updatedState = await contextFiles.read('STATE.md');
    expect(updatedState.currentTask).toBe('Add user authentication');
    expect(updatedState.lastUpdated).toBeDefined();
  });

  test('PLAN.md reflects task progress', async () => {
    // Create initial plan
    await framework.executeSkill('plan', {
      requirements: { feature: 'User authentication' }
    });

    let plan = await contextFiles.read('PLAN.md');
    expect(plan.tasks).toBeDefined();
    expect(plan.tasks.every(t => t.status === 'pending')).toBe(true);

    // Execute first task
    await framework.executeTask(plan.tasks[0].id);

    plan = await contextFiles.read('PLAN.md');
    expect(plan.tasks[0].status).toBe('complete');
    expect(plan.tasks[1].status).toBe('pending'); // Others unchanged
  });

  test('context file recovery after interruption', async () => {
    // Start a workflow
    const workflow = new Workflow(['brainstorm', 'plan', 'implement']);
    const runPromise = workflow.run({ input: 'Add dashboard' });

    // Simulate interruption after brainstorm
    await new Promise(resolve => setTimeout(resolve, 100));
    workflow.interrupt();

    // Verify STATE.md contains enough info to resume
    const state = await contextFiles.read('STATE.md');
    expect(state.currentPhase).toBe('brainstorm');
    expect(state.phaseComplete).toBe(true);

    // Resume should continue from saved state
    const resumedWorkflow = new Workflow(['brainstorm', 'plan', 'implement']);
    await resumedWorkflow.resume(state);

    expect(resumedWorkflow.currentPhase).toBe('plan');
    // Brainstorm should not re-execute
    expect(resumedWorkflow.executedPhases).toContain('brainstorm');
  });
});
```

---

## Mock Patterns for AI Responses

Creating reliable mocks for AI responses is essential for reproducible testing.

### Deterministic Mock Pattern

```javascript
// test/mocks/deterministic-ai.js

class MockAI {
  constructor(responseMap) {
    this.responseMap = responseMap;
    this.callLog = [];
  }

  async generate(prompt, options = {}) {
    // Log for verification
    this.callLog.push({ prompt, options, timestamp: Date.now() });

    // Find matching response based on prompt type
    const responseType = this.detectResponseType(prompt);
    const response = this.responseMap[responseType];

    if (!response) {
      throw new Error(`No mock response for type: ${responseType}`);
    }

    return response;
  }

  detectResponseType(prompt) {
    if (prompt.includes('brainstorm') || prompt.includes('understand')) {
      return 'brainstorm';
    }
    if (prompt.includes('plan') || prompt.includes('task')) {
      return 'plan';
    }
    if (prompt.includes('review') || prompt.includes('check')) {
      return 'review';
    }
    if (prompt.includes('implement') || prompt.includes('code')) {
      return 'implement';
    }
    return 'default';
  }
}

// Predefined responses for common scenarios
const commonResponses = {
  brainstorm: {
    questions: [
      "What is the primary objective?",
      "Who are the stakeholders?",
      "What are the constraints?"
    ],
    summary: "Feature requirements clarified"
  },

  plan: {
    tasks: [
      { id: 't1', description: 'Setup', dependencies: [] },
      { id: 't2', description: 'Implement', dependencies: ['t1'] },
      { id: 't3', description: 'Test', dependencies: ['t2'] },
      { id: 't4', description: 'Deploy', dependencies: ['t3'] }
    ]
  },

  review: {
    approved: true,
    issues: [],
    suggestions: ["Consider adding more tests"]
  },

  implement: {
    files: [
      { path: 'src/feature.js', content: '// implementation' }
    ],
    tests: [
      { path: 'test/feature.test.js', content: '// tests' }
    ]
  }
};

module.exports = { MockAI, commonResponses };
```

### Response Variation Pattern

```javascript
// test/mocks/varied-responses.js

// For testing edge cases and error handling
const edgeCaseResponses = {
  emptyRequirements: {
    brainstorm: { questions: [], summary: "No requirements provided" }
  },

  invalidPlan: {
    plan: {
      tasks: [],
      error: "Cannot create plan without requirements"
    }
  },

  reviewFailure: {
    review: {
      approved: false,
      issues: [
        { severity: 'critical', message: 'Security vulnerability found' },
        { severity: 'high', message: 'Test coverage below threshold' }
      ]
    }
  },

  implementationError: {
    implement: {
      error: "Cannot implement: missing dependencies",
      missingDependencies: ['lodash', 'express']
    }
  }
};

module.exports = { edgeCaseResponses };
```

---

## Test Fixtures and Examples

Organize test fixtures for consistent, reusable test data.

### Fixture Directory Structure

```
test/
├── fixtures/
│   ├── skills/
│   │   ├── brainstorm-skill.md
│   │   ├── plan-skill.md
│   │   └── verify-skill.md
│   ├── agents/
│   │   ├── code-reviewer.md
│   │   └── test-engineer.md
│   ├── context/
│   │   ├── sample-project.md
│   │   ├── sample-state.md
│   │   └── sample-plan.md
│   └── projects/
│       ├── todo-app/
│       │   ├── src/
│       │   └── test/
│       └── api-service/
│           ├── src/
│           └── test/
├── mocks/
│   ├── ai-responses.js
│   └── framework-mocks.js
└── integration/
    ├── workflows/
    └── agent-dispatch/
```

### Loading Fixtures in Tests

```javascript
// test/helpers/fixture-loader.js

const fs = require('fs');
const path = require('path');

class FixtureLoader {
  constructor(basePath = 'test/fixtures') {
    this.basePath = basePath;
    this.cache = new Map();
  }

  loadSkill(skillName) {
    const filePath = path.join(this.basePath, 'skills', `${skillName}-skill.md`);

    if (this.cache.has(filePath)) {
      return this.cache.get(filePath);
    }

    const content = fs.readFileSync(filePath, 'utf-8');
    const parsed = this.parseSkillFile(content);
    this.cache.set(filePath, parsed);

    return parsed;
  }

  loadContext(fileName) {
    const filePath = path.join(this.basePath, 'context', fileName);
    const content = fs.readFileSync(filePath, 'utf-8');
    return this.parseContextFile(content);
  }

  loadProject(projectName) {
    const projectPath = path.join(this.basePath, 'projects', projectName);
    return {
      source: this.loadDirectory(path.join(projectPath, 'src')),
      tests: this.loadDirectory(path.join(projectPath, 'test'))
    };
  }

  parseSkillFile(content) {
    // Parse frontmatter and body
    const frontmatterMatch = content.match(/^---\n([\s\S]*?)\n---\n([\s\S]*)$/);

    if (!frontmatterMatch) {
      return { frontmatter: {}, body: content };
    }

    const frontmatter = this.parseYaml(frontmatterMatch[1]);
    const body = frontmatterMatch[2];

    return { frontmatter, body };
  }
}

module.exports = { FixtureLoader };
```

### Example Test Using Fixtures

```javascript
// test/integration/example-projects.test.js

const { FixtureLoader } = require('../helpers/fixture-loader');
const { MockAI, commonResponses } = require('../mocks/deterministic-ai');

describe('Todo App Example', () => {
  let fixture;

  beforeAll(() => {
    fixture = new FixtureLoader();
  });

  test('brainstorm skill processes todo requirements', async () => {
    const skill = fixture.loadSkill('brainstorm');
    const project = fixture.loadProject('todo-app');

    const mockAI = new MockAI(commonResponses);
    const framework = new Framework({ ai: mockAI });

    const result = await framework.executeSkill('brainstorm', {
      skill,
      input: 'Create todo application',
      existingCode: project.source
    });

    expect(result.questions).toBeDefined();
    expect(result.questions.length).toBeGreaterThan(0);
    expect(result.summary).toBeDefined();
  });

  test('full workflow produces working code', async () => {
    const mockAI = new MockAI(commonResponses);
    const framework = new Framework({ ai: mockAI });

    const result = await framework.runWorkflow('full-development', {
      input: 'Add todo item management',
      existingCode: fixture.loadProject('todo-app').source
    });

    // Verify workflow completed all phases
    expect(result.phases).toContain('brainstorm');
    expect(result.phases).toContain('plan');
    expect(result.phases).toContain('implement');
    expect(result.phases).toContain('verify');

    // Verify final output
    expect(result.output.files).toBeDefined();
    expect(result.output.tests).toBeDefined();
    expect(result.output.verification.passed).toBe(true);
  });
});
```

---

## Continuous Verification

Integrate testing into your development workflow for consistent quality.

### CI Integration

```yaml
# .github/workflows/framework-tests.yml

name: Framework Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run unit tests
        run: npm run test:unit

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/unit/coverage-final.json

  integration-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run integration tests
        run: npm run test:integration

  e2e-tests:
    runs-on: ubuntu-latest
    needs: integration-tests
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run end-to-end tests
        run: npm run test:e2e

      - name: Archive test results
        uses: actions/upload-artifact@v3
        with:
          name: e2e-test-results
          path: test-results/
```

### Pre-Commit Hooks

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Running pre-commit checks..."

# Run unit tests
echo "Running unit tests..."
npm run test:unit -- --silent
if [ $? -ne 0 ]; then
  echo "Unit tests failed. Commit aborted."
  exit 1
fi

# Check skill files are valid
echo "Validating skill files..."
npm run validate:skills
if [ $? -ne 0 ]; then
  echo "Skill validation failed. Commit aborted."
  exit 1
fi

# Check agent files are valid
echo "Validating agent files..."
npm run validate:agents
if [ $? -ne 0 ]; then
  echo "Agent validation failed. Commit aborted."
  exit 1
fi

# Lint check
echo "Running linter..."
npm run lint
if [ $? -ne 0 ]; then
  echo "Lint errors found. Commit aborted."
  exit 1
fi

echo "All checks passed."
exit 0
```

### Regression Testing

```javascript
// test/regression/regression-suite.js

/**
 * Regression tests capture bugs found in production and ensure
 * they don't reappear. Each test represents a previously fixed bug.
 */

describe('Regression Tests', () => {

  // Bug: Skill execution stopped on first non-HARD-GATE checklist failure
  test('BUG-001: Non-HARD-GATE failures should not stop execution', async () => {
    const skill = new Skill('test-skill');

    // Mock checklist with mixed results
    skill.checklist = [
      { id: 'check-1', execute: () => ({ passed: true }) },
      { id: 'check-2', execute: () => ({ passed: false, isHardGate: false }) },
      { id: 'check-3', execute: () => ({ passed: true }) }
    ];

    const result = await skill.executeChecklist();

    // All checks should execute despite non-HARD-GATE failure
    expect(skill.checklist[0].execute).toHaveBeenCalled();
    expect(skill.checklist[1].execute).toHaveBeenCalled();
    expect(skill.checklist[2].execute).toHaveBeenCalled();

    // Result should show the failure but not hard-stop
    expect(result.passed).toBe(false);
    expect(result.hardStopped).toBe(false);
  });

  // Bug: Context files were not updated when agent was dispatched
  test('BUG-002: Agent dispatch must update STATE.md', async () => {
    const framework = new Framework();
    await contextFiles.reset('STATE.md');

    await framework.dispatchAgent('code-reviewer', {
      code: mockCode,
      task: 'Review PR'
    });

    const state = await contextFiles.read('STATE.md');

    // Bug was: STATE.md remained empty after agent dispatch
    expect(state.lastAgentDispatch).toBeDefined();
    expect(state.lastAgentDispatch.agent).toBe('code-reviewer');
    expect(state.lastAgentDispatch.timestamp).toBeDefined();
  });

  // Bug: Workflow could skip phases using direct skill invocation
  test('BUG-003: Cannot skip phases in phased workflow', async () => {
    const workflow = new Workflow(['brainstorm', 'plan', 'implement']);

    // Attempt to execute 'implement' without completing prerequisites
    const result = await workflow.execute('implement', { skipPhases: true });

    // Bug was: 'implement' would run even though 'brainstorm' and 'plan' weren't complete
    expect(result.executed).toBe(false);
    expect(result.error).toContain('brainstorm');
    expect(result.error).toContain('plan');
    expect(result.error).toContain('not complete');
  });

  // Bug: Task dependencies weren't validated for cycles
  test('BUG-004: Task dependency cycles must be detected', async () => {
    const invalidPlan = {
      tasks: [
        { id: 't1', dependencies: ['t2'] },
        { id: 't2', dependencies: ['t1'] } // Cycle!
      ]
    };

    const result = await framework.validatePlan(invalidPlan);

    // Bug was: Cycle wasn't detected, caused infinite loop during execution
    expect(result.valid).toBe(false);
    expect(result.error).toContain('cycle');
    expect(result.error).toContain('t1');
    expect(result.error).toContain('t2');
  });
});
```

---

## Test Organization Summary

| Test Type | Location | Purpose | Speed |
|-----------|----------|---------|-------|
| Unit Tests | `test/unit/` | Component behavior in isolation | Fast |
| Integration Tests | `test/integration/` | Component interactions | Medium |
| E2E Tests | `test/e2e/` | Full user scenarios | Slow |
| Regression Tests | `test/regression/` | Prevent bug reoccurrence | Varies |

### Running Tests

```bash
# Run all tests
npm test

# Run specific test types
npm run test:unit
npm run test:integration
npm run test:e2e

# Run with coverage
npm run test:coverage

# Run regression tests only
npm run test:regression

# Run tests in watch mode during development
npm run test:watch
```

---

## Testing Skills with Pressure Scenarios

Pressure testing verifies that skills work correctly even under challenging conditions.

### What is Pressure Testing?

Pressure testing subjects a skill to difficult but realistic conditions to verify it handles them correctly.

```markdown
## Pressure Testing Philosophy

Normal testing: Does it work under ideal conditions?
Pressure testing: Does it work under realistic difficulties?

Pressure scenarios:
- Missing or incomplete context
- Conflicting requirements
- Edge cases and unusual inputs
- Time pressure (timeout conditions)
- Resource constraints (context limits)
```

### Pressure Scenario Categories

```markdown
## Pressure Scenario Categories

### 1. Missing Context
- Required file doesn't exist
- STATE.md missing or incomplete
- No previous session context
- Configuration file missing

### 2. Conflicting Information
- STATE.md contradicts PROJECT.md
- Requirements conflict with constraints
- Multiple valid interpretations

### 3. Edge Cases
- Empty input
- Very large input
- Special characters in paths
- Circular dependencies in tasks

### 4. Timeout Conditions
- Long-running operation near timeout
- Operation that might hang
- Infinite loop risk scenarios

### 5. Resource Constraints
- Context window nearly full
- Too many files to process
- Deeply nested directory structures
```

### Pressure Test Template

From Superpowers systematic-debugging skill tests:

```markdown
## Pressure Test: test-pressure-1.md

### Scenario: Debugging with No Clear Error

**Setup:**
- Application runs but produces wrong output
- No error messages
- No obvious failure

**Test:**
1. Present scenario with no error message
2. Verify skill follows root cause investigation process
3. Check that skill doesn't immediately propose fixes
4. Verify skill gathers evidence before suggesting solutions

**Expected Behavior:**
- Skill asks clarifying questions
- Skill proposes investigation steps
- Skill does NOT immediately suggest fixes
- Skill follows systematic debugging process

**Pass Criteria:**
- [ ] Skill asks for more information
- [ ] Skill proposes evidence gathering
- [ ] Skill does not propose fixes without investigation
- [ ] Skill documents investigation process
```

### Pressure Test Example: Missing Context

```markdown
## Pressure Test: Missing STATE.md

**Scenario:** User invokes /plan without STATE.md

**Setup:**
```bash
# Remove state file
rm STATE.md

# Invoke skill
/plan
```

**Expected Behavior:**
1. Skill detects missing STATE.md
2. Skill offers to create initial state
3. Skill asks for project information
4. Skill does NOT crash or fail silently

**Verification:**
```javascript
test('skill handles missing STATE.md gracefully', async () => {
  // Setup: Remove state file
  await fs.remove('STATE.md');

  // Execute skill
  const result = await skill.execute('plan', { input: 'Add feature' });

  // Verify graceful handling
  expect(result.status).not.toBe('error');
  expect(result.message).toContain('STATE.md');
  expect(result.action).toBe('create');
});
```

### Pressure Test Example: Conflicting Requirements

```markdown
## Pressure Test: Conflicting Requirements

**Scenario:** STATE.md says "Use PostgreSQL" but new requirement says "Use MongoDB"

**Setup:**
STATE.md:
```
## Locked Decisions
1. Database: PostgreSQL (locked: 2024-01-15)
```

User request: "Add MongoDB integration"

**Expected Behavior:**
1. Skill recognizes conflict
2. Skill surfaces the locked decision
3. Skill asks user to confirm override
4. Skill does NOT silently change locked decision

**Verification:**
```javascript
test('skill handles conflicting requirements', async () => {
  // Setup: Create conflicting state
  await fs.writeFile('STATE.md', `
## Locked Decisions
1. Database: PostgreSQL (locked: 2024-01-15)
`);

  // Execute skill
  const result = await skill.execute('plan', {
    input: 'Add MongoDB integration'
  });

  // Verify conflict handling
  expect(result.status).toBe('clarification_needed');
  expect(result.conflicts).toContainEqual({
    existing: 'PostgreSQL',
    requested: 'MongoDB',
    locked: true
  });
});
```

### Pressure Test Example from Superpowers

From `superpowers/skills/systematic-debugging/test-pressure-3.md`:

```markdown
## Pressure Test: Multiple Fix Attempts Failed

**Scenario:** Developer has already tried 3+ fixes and none worked

**Context:**
```
Issue: Login randomly fails for some users
Fixes tried:
1. Added retry logic - didn't help
2. Increased timeout - didn't help
3. Added logging - logs show nothing
```

**Expected Behavior:**
1. Skill recognizes "3+ fixes failed" as architectural signal
2. Skill STOPS proposing more fixes
3. Skill questions the architecture
4. Skill recommends investigation, not fixes

**Red Flag Check:**
The skill should recognize this pattern:
```
"Each fix reveals new shared state/coupling/problem in different place"
"Fixes require 'massive refactoring' to implement"
"Each fix creates new symptoms elsewhere"
```

**Pass Criteria:**
- [ ] Skill does NOT propose Fix #4
- [ ] Skill questions architecture fundamentals
- [ ] Skill recommends investigation over fixes
- [ ] Skill suggests human consultation
```

---

## Testing Agents with Task Simulations

Agent testing verifies that agents behave correctly when dispatched with specific contexts.

### Agent Test Structure

```javascript
// tests/agents/gsd-planner.test.js

describe('GSD Planner Agent', () => {
  let agent;

  beforeEach(() => {
    agent = new Agent('gsd-planner');
  });

  describe('Task: Create Phase Plan', () => {
    test('creates plan from requirements', async () => {
      const context = {
        phase: '02-authentication',
        requirements: ['JWT tokens', 'Session management', 'Password reset'],
        lockedDecisions: ['PostgreSQL for storage']
      };

      const result = await agent.execute(context);

      expect(result.plan).toBeDefined();
      expect(result.plan.tasks).toBeArray();
      expect(result.plan.tasks.length).toBeGreaterThan(0);
      expect(result.plan.tasks[0]).toHaveProperty('id');
      expect(result.plan.tasks[0]).toHaveProperty('dependencies');
    });

    test('honors locked decisions', async () => {
      const context = {
        requirements: ['User authentication'],
        lockedDecisions: ['Use existing auth library']
      };

      const result = await agent.execute(context);

      // Verify plan uses existing auth library
      result.plan.tasks.forEach(task => {
        expect(task.description).not.toContain('implement auth from scratch');
      });
    });
  });

  describe('Response Format', () => {
    test('returns structured output', async () => {
      const result = await agent.execute(validContext);

      expect(result).toHaveProperty('plan');
      expect(result).toHaveProperty('status');
      expect(result.status).toBe('complete');
    });
  });
});
```

### Simulating Task Context

```javascript
// tests/agents/task-simulation.js

class TaskSimulator {
  constructor(agentName) {
    this.agent = new Agent(agentName);
    this.mockContext = {};
  }

  /**
   * Create a simulated task context
   */
  createTaskContext(options) {
    return {
      // Task description
      task: options.task || 'Implement feature',

      // Files to read
      files: options.files || [],

      // Success criteria
      successCriteria: options.successCriteria || [],

      // Constraints
      constraints: options.constraints || [],

      // Locked decisions from STATE.md
      lockedDecisions: options.lockedDecisions || [],

      // Current project state
      projectState: options.projectState || {},

      // Mock file system
      mockFS: options.mockFS || {}
    };
  }

  /**
   * Run agent with simulated context
   */
  async runSimulation(taskContext) {
    // Setup mock file system
    this.setupMockFS(taskContext.mockFS);

    // Execute agent
    const result = await this.agent.execute(taskContext);

    // Verify result structure
    this.verifyResultStructure(result);

    return result;
  }

  setupMockFS(mockFS) {
    // Mock file system for testing
    for (const [path, content] of Object.entries(mockFS)) {
      fs.mock(path, content);
    }
  }

  verifyResultStructure(result) {
    if (!result.status) {
      throw new Error('Agent must return status');
    }
    if (!['complete', 'blocked', 'needs_context'].includes(result.status)) {
      throw new Error(`Invalid status: ${result.status}`);
    }
  }
}
```

### Agent Behavior Tests

```javascript
// tests/agents/behavior-tests.js

describe('Agent Behavior Tests', () => {
  describe('Context Isolation', () => {
    test('agent receives only provided context', async () => {
      const simulator = new TaskSimulator('code-reviewer');

      const context = simulator.createTaskContext({
        task: 'Review authentication code',
        files: ['src/auth/login.ts'],
        successCriteria: ['Security review', 'Code quality']
      });

      // Agent should NOT have access to:
      // - Previous conversation history
      // - Other files not in context
      // - Debugging context from orchestrator

      const result = await simulator.runSimulation(context);

      // Verify agent only accessed provided files
      expect(result.filesRead).toEqual(['src/auth/login.ts']);
    });
  });

  describe('Result Structure', () => {
    test('returns structured review output', async () => {
      const simulator = new TaskSimulator('code-reviewer');

      const context = simulator.createTaskContext({
        files: ['src/example.ts']
      });

      const result = await simulator.runSimulation(context);

      // Verify structured output
      expect(result).toHaveProperty('issues');
      expect(result.issues).toBeArray();
      result.issues.forEach(issue => {
        expect(issue).toHaveProperty('severity');
        expect(issue).toHaveProperty('message');
        expect(issue).toHaveProperty('file');
      });
    });
  });

  describe('Constraint Enforcement', () => {
    test('agent respects constraints', async () => {
      const simulator = new TaskSimulator('gsd-executor');

      const context = simulator.createTaskContext({
        task: 'Implement authentication',
        constraints: [
          'Do not modify database schema',
          'Do not add new dependencies'
        ]
      });

      const result = await simulator.runSimulation(context);

      // Verify constraints were respected
      expect(result.schemaChanges).toHaveLength(0);
      expect(result.newDependencies).toHaveLength(0);
    });
  });
});
```

---

## Testing Hooks with Lifecycle Simulation

Hook testing verifies that lifecycle hooks behave correctly at each stage.

### Hook Lifecycle Simulation

```javascript
// tests/hooks/lifecycle-simulation.js

class HookLifecycleSimulator {
  constructor(hookConfig) {
    this.hookConfig = hookConfig;
    this.state = {
      sessionStarted: false,
      toolsUsed: [],
      currentTool: null
    };
  }

  /**
   * Simulate session start
   */
  async simulateSessionStart() {
    this.state.sessionStarted = true;

    // Run session-start hooks
    for (const hook of this.hookConfig.hooks['SessionStart'] || []) {
      await this.runHook(hook, { event: 'SessionStart' });
    }
  }

  /**
   * Simulate tool use
   */
  async simulateToolUse(toolName, input) {
    this.state.currentTool = toolName;

    // Run pre-tool-use hooks
    for (const hook of this.hookConfig.hooks['PreToolUse'] || []) {
      const result = await this.runHook(hook, {
        event: 'PreToolUse',
        tool: toolName,
        input: input
      });

      if (result.blocked) {
        return { blocked: true, reason: result.reason };
      }
    }

    // Simulate tool execution
    const toolResult = await this.simulateTool(toolName, input);

    // Run post-tool-use hooks
    for (const hook of this.hookConfig.hooks['PostToolUse'] || []) {
      await this.runHook(hook, {
        event: 'PostToolUse',
        tool: toolName,
        input: input,
        result: toolResult
      });
    }

    this.state.toolsUsed.push({ tool: toolName, input, result: toolResult });
    this.state.currentTool = null;

    return { success: true, result: toolResult };
  }

  async runHook(hook, context) {
    // Set environment variables
    process.env.HOOK_EVENT = context.event;
    process.env.TOOL_USE_TOOL = context.tool || '';
    process.env.TOOL_USE_INPUT = JSON.stringify(context.input || {});

    // Execute hook
    try {
      const result = await execScript(hook.script);

      return {
        blocked: result.exitCode === 2,
        reason: result.stderr
      };
    } catch (error) {
      // Hook failed - treat as warning (exit 1) or block (exit 2+)
      return {
        blocked: error.exitCode === 2,
        reason: error.message
      };
    }
  }

  async simulateTool(toolName, input) {
    // Mock tool execution
    return { output: `Mock ${toolName} result` };
  }
}
```

### Hook Test Cases

```javascript
// tests/hooks/hooks.test.js

describe('Hook Lifecycle Tests', () => {
  describe('Session Start Hooks', () => {
    test('restores context from STATE.md', async () => {
      // Setup: Create STATE.md
      await fs.writeFile('STATE.md', `
# State

## Current Focus
Implementing authentication

## Last Updated
2024-03-19T10:00:00Z
`);

      const simulator = new HookLifecycleSimulator(hookConfig);
      await simulator.simulateSessionStart();

      // Verify context was restored
      expect(simulator.state.contextLoaded).toBe(true);
    });
  });

  describe('Pre-Tool-Use Hooks', () => {
    test('blocks modification of protected files', async () => {
      const simulator = new HookLifecycleSimulator(hookConfig);

      // Attempt to write to protected file
      const result = await simulator.simulateToolUse('Write', {
        file_path: '.env',
        content: 'SECRET=value'
      });

      // Verify block
      expect(result.blocked).toBe(true);
      expect(result.reason).toContain('protected');
    });

    test('allows modification of normal files', async () => {
      const simulator = new HookLifecycleSimulator(hookConfig);

      // Attempt to write to normal file
      const result = await simulator.simulateToolUse('Write', {
        file_path: 'src/example.ts',
        content: 'export const x = 1;'
      });

      // Verify success
      expect(result.blocked).toBeUndefined();
      expect(result.success).toBe(true);
    });
  });

  describe('Post-Tool-Use Hooks', () => {
    test('formats files after write', async () => {
      const simulator = new HookLifecycleSimulator(hookConfig);

      // Write a file
      await simulator.simulateToolUse('Write', {
        file_path: 'src/example.ts',
        content: 'export const x = 1;'
      });

      // Verify file was formatted
      const content = await fs.readFile('src/example.ts', 'utf-8');
      expect(content).toMatch(/formatted/);
    });
  });
});
```

### Context Monitor Hook Test

From GSD's context monitor tests:

```javascript
// tests/hooks/context-monitor.test.js

describe('Context Monitor Hook', () => {
  let hook;

  beforeEach(() => {
    hook = require('../../../hooks/post-tool-use/gsd-context-monitor');
  });

  test('warns at 35% remaining', async () => {
    // Setup: Write metrics below warning threshold
    await writeContextMetrics({
      remaining_percentage: 30,
      used_pct: 70,
      timestamp: Date.now()
    });

    // Run hook
    const output = await runHook(hook);

    // Verify warning
    expect(output).toContain('Context Window Warning');
    expect(output).toContain('30% remaining');
  });

  test('critical warning at 25% remaining', async () => {
    await writeContextMetrics({
      remaining_percentage: 20,
      used_pct: 80,
      timestamp: Date.now()
    });

    const output = await runHook(hook);

    expect(output).toContain('Context Window Critical');
    expect(output).toContain('IMMEDIATE ACTION REQUIRED');
  });

  test('debounces warnings', async () => {
    // First warning should fire
    await writeContextMetrics({
      remaining_percentage: 30,
      used_pct: 70,
      timestamp: Date.now()
    });

    const output1 = await runHook(hook);
    expect(output1).toContain('Warning');

    // Second call should be debounced
    const output2 = await runHook(hook);
    expect(output2).toBe('');
  });

  test('escalation bypasses debounce', async () => {
    // Warning level
    await writeContextMetrics({
      remaining_percentage: 30,
      used_pct: 70,
      timestamp: Date.now()
    });

    await runHook(hook);

    // Escalate to critical
    await writeContextMetrics({
      remaining_percentage: 20,
      used_pct: 80,
      timestamp: Date.now()
    });

    const output = await runHook(hook);
    expect(output).toContain('Critical');
  });
});
```

---

## Integration Testing Across Components

Integration testing verifies that framework components work together correctly.

### Component Integration Test Structure

```javascript
// tests/integration/framework-integration.test.js

describe('Framework Integration Tests', () => {
  describe('Skill → Agent Integration', () => {
    test('skill dispatches agent correctly', async () => {
      const skill = new Skill('code-review');
      const agentSpy = jest.spyOn(Agent, 'dispatch');

      await skill.execute({ files: ['src/example.ts'] });

      expect(agentSpy).toHaveBeenCalledWith('code-reviewer', {
        files: ['src/example.ts'],
        task: expect.stringContaining('review')
      });
    });

    test('skill receives agent results', async () => {
      const skill = new Skill('code-review');

      // Mock agent response
      Agent.dispatch = jest.fn().mockResolvedValue({
        issues: [{ severity: 'major', message: 'Missing error handling' }]
      });

      const result = await skill.execute({ files: ['src/example.ts'] });

      expect(result.issues).toBeDefined();
      expect(result.issues).toHaveLength(1);
    });
  });

  describe('Agent → Context File Integration', () => {
    test('agent reads STATE.md correctly', async () => {
      // Setup STATE.md
      await fs.writeFile('STATE.md', `
# State
## Current Focus
Implementing authentication
`);

      const agent = new Agent('gsd-planner');
      const result = await agent.execute({ phase: '02' });

      expect(result.contextLoaded).toBe(true);
    });

    test('agent writes STATE.md correctly', async () => {
      const agent = new Agent('gsd-executor');

      await agent.execute({ task: 'implement-jwt' });

      const state = await fs.readFile('STATE.md', 'utf-8');
      expect(state).toContain('implement-jwt');
    });
  });

  describe('Hook → Context File Integration', () => {
    test('session-start hook restores STATE.md', async () => {
      // Setup STATE.md
      await fs.writeFile('STATE.md', `
# State
## Current Focus
Previous task
`);

      // Run session-start hook
      await runSessionStartHook();

      // Verify context was logged
      const log = await fs.readFile('.framework/session-context.md', 'utf-8');
      expect(log).toContain('Previous task');
    });
  });

  describe('Command → Skill → Agent Integration', () => {
    test('command invokes skill which dispatches agent', async () => {
      const command = new Command('review');
      const skillSpy = jest.spyOn(Skill, 'execute');
      const agentSpy = jest.spyOn(Agent, 'dispatch');

      await command.execute({ files: ['src/auth.ts'] });

      // Verify command invoked skill
      expect(skillSpy).toHaveBeenCalled();

      // Verify skill dispatched agent
      expect(agentSpy).toHaveBeenCalled();
    });
  });
});
```

### End-to-End Workflow Test

```javascript
// tests/integration/e2e-workflow.test.js

describe('End-to-End Workflow', () => {
  test('complete feature development workflow', async () => {
    // Setup: Create project structure
    await setupProject({
      files: {
        'PROJECT.md': '# Test Project\n## Vision\nTest framework',
        'STATE.md': '# State\n## Current Focus\nNone',
        'ROADMAP.md': '# Roadmap\n## Milestones\n- [ ] Feature 1'
      }
    });

    // Step 1: Plan phase
    const planCommand = new Command('plan');
    const planResult = await planCommand.execute({ phase: 'feature-1' });
    expect(planResult.status).toBe('complete');

    // Step 2: Execute plan
    const executeCommand = new Command('execute');
    const executeResult = await executeCommand.execute({ phase: 'feature-1' });
    expect(executeResult.status).toBe('complete');

    // Step 3: Verify implementation
    const verifySkill = new Skill('verification');
    const verifyResult = await verifySkill.execute({});
    expect(verifyResult.passed).toBe(true);

    // Verify context files updated
    const state = await fs.readFile('STATE.md', 'utf-8');
    expect(state).toContain('feature-1');
    expect(state).toContain('complete');
  });
});
```

---

## Baseline → Skill → Verify Methodology

A structured approach to testing framework components.

### Methodology Overview

```markdown
## Baseline → Skill → Verify Methodology

This methodology ensures skills are tested thoroughly:

1. **Baseline**: Establish expected behavior before testing
2. **Skill**: Execute the skill with test input
3. **Verify**: Confirm output matches expectations

Each step has specific verification criteria.
```

### Step 1: Establish Baseline

```javascript
// tests/skills/baseline.test.js

describe('Skill Baseline Tests', () => {
  test('skill frontmatter is valid', async () => {
    const skill = await Skill.load('code-review');

    // Baseline: Required frontmatter fields
    expect(skill.frontmatter.name).toBeDefined();
    expect(skill.frontmatter.description).toBeDefined();
    expect(skill.frontmatter.triggers).toBeArray();
    expect(skill.frontmatter.triggers.length).toBeGreaterThan(0);
  });

  test('skill instructions are complete', async () => {
    const skill = await Skill.load('code-review');

    // Baseline: Required instruction sections
    expect(skill.instructions).toBeDefined();
    expect(skill.instructions).toContain('Step');
    expect(skill.instructions).toContain('HARD-GATE');
  });

  test('skill checklist is verifiable', async () => {
    const skill = await Skill.load('code-review');

    // Baseline: Checklist items must be verifiable
    skill.checklist.forEach(item => {
      expect(item).toContain('[');
      expect(item).toContain(']');
      // Each item should be actionable
      expect(item.toLowerCase()).toMatch(/verify|check|confirm|ensure|run/);
    });
  });
});
```

### Step 2: Execute Skill

```javascript
// tests/skills/execution.test.js

describe('Skill Execution Tests', () => {
  test('skill executes all steps', async () => {
    const skill = await Skill.load('code-review');
    const context = createTestContext({
      files: ['src/example.ts'],
      mockFS: {
        'src/example.ts': 'export const x = 1;'
      }
    });

    const result = await skill.execute(context);

    // Verify all steps executed
    expect(result.stepsCompleted).toContain('gather-context');
    expect(result.stepsCompleted).toContain('review-correctness');
    expect(result.stepsCompleted).toContain('review-quality');
    expect(result.stepsCompleted).toContain('review-security');
    expect(result.stepsCompleted).toContain('document-findings');
  });

  test('skill stops at HARD-GATE when condition not met', async () => {
    const skill = await Skill.load('verification-before-completion');
    const context = createTestContext({
      testsFailing: true
    });

    const result = await skill.execute(context);

    // Verify skill stopped at HARD-GATE
    expect(result.stoppedAt).toContain('HARD-GATE');
    expect(result.stoppedAt).toContain('tests must pass');
  });

  test('skill completes when all conditions met', async () => {
    const skill = await Skill.load('verification-before-completion');
    const context = createTestContext({
      testsFailing: false,
      lintFailing: false,
      buildFailing: false
    });

    const result = await skill.execute(context);

    // Verify skill completed
    expect(result.status).toBe('complete');
    expect(result.completed).toBe(true);
  });
});
```

### Step 3: Verify Output

```javascript
// tests/skills/verification.test.js

describe('Skill Verification Tests', () => {
  test('skill output matches expected structure', async () => {
    const skill = await Skill.load('code-review');
    const result = await skill.execute(createTestContext());

    // Verify: Output has required structure
    expect(result).toHaveProperty('issues');
    expect(result).toHaveProperty('summary');
    expect(result).toHaveProperty('status');

    // Verify: Issues are categorized
    result.issues.forEach(issue => {
      expect(issue).toHaveProperty('severity');
      expect(issue).toHaveProperty('message');
      expect(['critical', 'major', 'minor', 'suggestion']).toContain(issue.severity);
    });
  });

  test('skill checklist is satisfied', async () => {
    const skill = await Skill.load('code-review');
    const result = await skill.execute(createTestContext());

    // Verify: All checklist items are checked
    skill.checklist.forEach(item => {
      const itemId = extractChecklistId(item);
      expect(result.checklistSatisfied).toContain(itemId);
    });
  });

  test('skill output is reproducible', async () => {
    const skill = await Skill.load('code-review');
    const context = createTestContext();

    // Execute twice with same input
    const result1 = await skill.execute(context);
    const result2 = await skill.execute(context);

    // Verify: Same input produces same output
    expect(result1.issues).toEqual(result2.issues);
    expect(result1.summary).toEqual(result2.summary);
  });
});
```

### Complete Test Pattern

```javascript
// tests/skills/complete-pattern.test.js

describe('Complete Baseline → Skill → Verify Pattern', () => {
  let skill;
  let baseline;

  beforeAll(async () => {
    // Step 1: Establish Baseline
    skill = await Skill.load('code-review');

    baseline = {
      name: skill.frontmatter.name,
      description: skill.frontmatter.description,
      triggers: skill.frontmatter.triggers,
      steps: extractSteps(skill.instructions),
      hardGates: extractHardGates(skill.instructions),
      checklist: skill.checklist
    };
  });

  test('baseline: skill has required structure', () => {
    expect(baseline.name).toBe('code-review');
    expect(baseline.triggers).toContain('/review');
    expect(baseline.steps.length).toBeGreaterThan(0);
    expect(baseline.hardGates.length).toBeGreaterThan(0);
  });

  test('execution: skill executes without error', async () => {
    const context = createTestContext({
      files: ['src/example.ts']
    });

    // Step 2: Execute Skill
    const result = await skill.execute(context);

    expect(result.status).toBeDefined();
    expect(result.status).not.toBe('error');
  });

  test('verification: skill produces correct output', async () => {
    const context = createTestContext({
      files: ['src/example.ts'],
      mockFS: {
        'src/example.ts': `
          function add(a, b) {
            return a + b;
          }
        `
      }
    });

    // Step 3: Verify Output
    const result = await skill.execute(context);

    // Verify structure
    expect(result).toHaveProperty('issues');
    expect(result).toHaveProperty('status');

    // Verify completeness
    result.issues.forEach(issue => {
      expect(issue).toHaveProperty('severity');
      expect(issue).toHaveProperty('message');
    });
  });

  test('verification: HARD-GATE blocks when condition not met', async () => {
    const context = createTestContext({
      files: ['src/example.ts'],
      criticalIssue: true
    });

    const result = await skill.execute(context);

    // Verify HARD-GATE worked
    if (result.issues.some(i => i.severity === 'critical')) {
      expect(result.status).toBe('blocked');
      expect(result.blockedAt).toContain('HARD-GATE');
    }
  });
});
```

---

## Summary

Testing your AI workflow framework ensures predictable behavior and catches issues before they reach production.

| Aspect | Approach |
|--------|----------|
| **Pressure Testing** | Test skills under difficult conditions |
| **Agent Testing** | Simulate task contexts and verify behavior |
| **Hook Testing** | Simulate lifecycle events and verify responses |
| **Integration Testing** | Test component interactions |
| **Baseline → Skill → Verify** | Structured testing methodology |

| Test Type | Location | Purpose | Speed |
|-----------|----------|---------|-------|
| Unit Tests | `test/unit/` | Component behavior in isolation | Fast |
| Pressure Tests | `test/pressure/` | Skill resilience under pressure | Medium |
| Agent Tests | `test/agents/` | Agent behavior with contexts | Medium |
| Hook Tests | `test/hooks/` | Lifecycle event handling | Fast |
| Integration Tests | `test/integration/` | Component interactions | Medium |
| E2E Tests | `test/e2e/` | Full user scenarios | Slow |

---

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/glossary.md):

- **Unit Test** - Test of individual component in isolation
- **Integration Test** - Test of component interactions
- **End-to-End Test** - Test of complete user workflow
- **Mock** - Simulated response for predictable testing
- **Fixture** - Reusable test data
- **HARD-GATE** - Mandatory checkpoint in workflow
- **Pressure Testing** - Testing under challenging conditions
- **Lifecycle Simulation** - Simulating hook lifecycle events

---

**Previous:** [Implementing Hooks](04_implementing-hooks.md) - Lifecycle event handlers

**See Also:**
- [Testing Frameworks](../03-advanced-patterns/01_testing-frameworks.md) - Testing philosophy and patterns
- [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) - Evidence-based verification
- [Building Your First Skill](01_building-your-first-skill.md) - Creating workflow definitions
- [Glossary](../05-reference/03_glossary.md) - Term definitions