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

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/glossary.md):

- **Agent** - A specialized persona for specific tasks
- **Role** - The agent's identity and perspective
- **Capabilities** - What the agent can do
- **Constraints** - What the agent cannot do
- **Subagent** - An agent dispatched by another agent

---

## See Also

- [Agents](../02-core-components/02_agents.md) - Deep dive on agent concepts
- [Multi-Agent Orchestration](../03-advanced-patterns/02_multi-agent-orchestration.md) - Advanced agent patterns
- [Schema Reference](../05-reference/01_schema-reference.md) - Agent schema specification
- [Building Your First Skill](01_building-your-first-skill.md) - Skill creation fundamentals
- [Glossary](../05-reference/03_glossary.md) - Term definitions

---

**Previous:** [Creating Commands](02_creating-commands.md) - User-triggered entry points

**Next:** [Implementing Hooks](04_implementing-hooks.md) - Lifecycle event handlers