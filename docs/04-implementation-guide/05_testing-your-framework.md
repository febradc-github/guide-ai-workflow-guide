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

## Summary

Testing your AI workflow framework ensures predictable behavior and catches issues before they reach production.

| Aspect | Approach |
|--------|----------|
| **Unit Tests** | Mock AI responses, verify component behavior |
| **Integration Tests** | Test skill chains, agent dispatch, context updates |
| **E2E Tests** | Verify complete workflows from start to finish |
| **Mocks** | Deterministic responses for reproducible tests |
| **Fixtures** | Reusable test data for consistent scenarios |
| **CI/CD** | Automated testing on every push |
| **Pre-commit** | Fast checks before commits |
| **Regression** | Capture and prevent known bugs |

---

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/glossary.md):

- **Unit Test** - Test of individual component in isolation
- **Integration Test** - Test of component interactions
- **End-to-End Test** - Test of complete user workflow
- **Mock** - Simulated response for predictable testing
- **Fixture** - Reusable test data
- **HARD-GATE** - Mandatory checkpoint in workflow
- **Regression Test** - Test that prevents reoccurrence of known bugs

---

**Previous:** [Implementing Hooks](04_implementing-hooks.md) - Lifecycle event handlers

**See Also:**
- [Testing Frameworks](../03-advanced-patterns/01_testing-frameworks.md) - Testing philosophy and patterns
- [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) - Evidence-based verification
- [Building Your First Skill](01_building-your-first-skill.md) - Creating workflow definitions
- [Glossary](../05-reference/03_glossary.md) - Term definitions