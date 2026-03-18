# AI Workflow Framework Documentation Design

**Date:** 2026-03-18
**Status:** Draft
**Target Audience:** Complete beginners to AI workflow frameworks

## Overview

This design document outlines a comprehensive documentation system for teaching beginner AI practitioners how to create advanced AI workflow frameworks. The documentation draws from two reference implementations:

1. **Get Shit Done (GSD)** - A spec-driven development framework with context engineering, multi-agent orchestration, and wave execution
2. **Superpowers** - An agentic skills framework with mandatory sequential phases, TDD emphasis, and evidence-based verification

## Design Principles

1. **Progressive Learning** - Each section builds on previous knowledge
2. **Concept Before Code** - Establish mental models before implementation details
3. **Real Examples** - Draw from GSD and Superpowers implementations
4. **Beginner-Friendly** - Explain every concept from scratch without assuming prior knowledge
5. **Actionable** - Every concept should have practical application guidance

## Documentation Structure

```
docs/
├── 01-foundations/
│   ├── what-is-ai-workflow-framework.md
│   ├── why-you-need-one.md
│   ├── core-concepts.md
│   └── anatomy-of-a-framework.md
├── 02-core-components/
│   ├── skills-and-commands.md
│   ├── agents.md
│   ├── hooks.md
│   └── context-engineering.md
├── 03-advanced-patterns/
│   ├── testing-frameworks.md
│   ├── multi-agent-orchestration.md
│   ├── verification-patterns.md
│   └── integration-patterns.md
├── 04-implementation-guide/
│   ├── building-your-first-skill.md
│   ├── creating-commands.md
│   ├── designing-agents.md
│   ├── implementing-hooks.md
│   └── testing-your-framework.md
├── 05-reference/
│   ├── schema-reference.md
│   ├── platform-adaptation.md
│   └── troubleshooting.md
└── README.md
```

---

## Section 1: Foundations (01-foundations/)

### what-is-ai-workflow-framework.md (~800 words)

**Purpose:** Define AI workflow frameworks and distinguish them from ad-hoc prompting.

**Topics:**
- Definition: structured context and process for AI coding agents
- The problem: "vibecoding" - inconsistent outputs from ad-hoc prompting
- Context rot: quality degradation as conversation windows fill
- Brief history: evolution from simple prompts to sophisticated frameworks
- The shift from "ask AI to do X" to "run workflow X"

**Key Concepts to Cover:**
- Context engineering vs. prompt engineering
- Why structure matters for consistency
- The cost of unstructured AI development

### why-you-need-one.md (~600 words)

**Purpose:** Motivate the reader to invest in learning frameworks.

**Topics:**
- Pain points of unstructured AI development
  - Inconsistent code quality
  - Lost context between sessions
  - Difficulty debugging AI-generated code
  - Team collaboration challenges
- Benefits frameworks provide
  - Consistency and predictability
  - Quality preservation across sessions
  - Maintainability and debugging
  - Team-wide standards
- When frameworks help vs. when they're overkill
- Real-world scenarios and outcomes

### core-concepts.md (~1000 words)

**Purpose:** Establish fundamental mental models and vocabulary.

**Topics:**
1. **Context Engineering**
   - What is context: the AI's working memory
   - Why context degrades over time
   - Managing what the AI knows across sessions

2. **Phased Workflows**
   - Why sequential phases matter
   - The brainstorm → plan → execute → verify cycle
   - Preventing premature implementation

3. **Verification Layers**
   - Evidence before assertions
   - Automated verification vs. manual review
   - The cost of unverified work

4. **Subagent Orchestration**
   - Fresh contexts for focused tasks
   - Why isolation improves quality
   - Task specialization benefits

5. **State Management**
   - Preserving decisions across sessions
   - The role of context files
   - Recovery from interrupted work

### anatomy-of-a-framework.md (~800 words)

**Purpose:** Provide a visual and structural overview of framework components.

**Topics:**
- Visual breakdown: how components interact
- Component overview:
  - Skills/Commands (workflow definitions)
  - Agents (specialized personas)
  - Hooks (lifecycle handlers)
  - Context Files (state preservation)
  - Tests (verification)
- The lifecycle of a workflow execution
- Key terminology and definitions
- Diagrams: component interaction, workflow lifecycle

---

## Section 2: Core Components (02-core-components/)

### skills-and-commands.md (~1200 words)

**Purpose:** Deep dive into skills and commands - the primary workflow definitions.

**Topics:**
- What are skills: reusable workflow definitions
- What are commands: user-triggered entry points
- Skill anatomy:
  - Frontmatter (name, description, triggers)
  - Instructions (the core workflow)
  - Checklist (verification steps)
  - Process flow (decision trees)
- How skills enforce discipline (not just suggestions)
- The "HARD-GATE" pattern: mandatory steps
- Platform-specific implementations:
  - Claude Code: skill files, Skill tool
  - Gemini CLI: activate_skill tool
  - Codex: equivalent patterns
- Examples from GSD and Superpowers:
  - brainstorming skill
  - TDD skill
  - verification-before-completion skill

### agents.md (~1000 words)

**Purpose:** Explain agents as specialized task handlers.

**Topics:**
- What are agents: specialized personas for specific tasks
- Agent vs. skill distinction:
  - Skills = workflows (process)
  - Agents = personas (perspective)
- Agent anatomy:
  - Role definition
  - Capabilities
  - Constraints
  - Available tools
- When to use agents vs. skills
  - Use skills for: repeatable workflows, process enforcement
  - Use agents for: specialized expertise, task-specific perspectives
- Subagent dispatching patterns
- Context isolation benefits
- Examples:
  - code-reviewer agent
  - test-engineer agent
  - debugger agent

### hooks.md (~800 words)

**Purpose:** Explain lifecycle event handlers and their role.

**Topics:**
- What are hooks: lifecycle event handlers
- Hook types:
  - session-start: initialization
  - pre-tool-use: validation before actions
  - post-tool-use: cleanup after actions
- Configuration patterns
  - JSON configuration
  - Shell script handlers
- Safety considerations
  - Permission boundaries
  - Error handling in hooks
- When hooks add value vs. overhead
- Examples:
  - Auto-format on save
  - Context restoration on session start
  - Git safety checks

### context-engineering.md (~1500 words)

**Purpose:** Explain the critical role of context management.

**Topics:**
- The context problem: why memory degrades
  - Token limits
  - Context window pollution
  - Information dilution
- Context files and their purposes:
  - PROJECT.md (vision and scope)
  - REQUIREMENTS.md (scoped features)
  - ROADMAP.md (progress tracking)
  - STATE.md (decisions and blockers)
  - PLAN.md (atomic tasks with XML)
  - CONTEXT.md (implementation decisions)
- When to update each file
- XML task formats for structured execution:
  - Task structure with verification
  - Dependency chains
  - Wave execution
- State preservation across sessions
- Anti-patterns to avoid:
  - Overly long context files
  - Stale information
  - Missing decisions
  - Incomplete state

---

## Section 3: Advanced Patterns (03-advanced-patterns/)

### testing-frameworks.md (~1000 words)

**Purpose:** Explain testing patterns specific to AI workflow frameworks.

**Topics:**
- Why testing AI-generated code is critical
  - AI can produce syntactically correct but logically wrong code
  - The verification gap
- Test-driven development patterns for AI workflows:
  - RED: write failing test first
  - GREEN: implement minimum to pass
  - REFACTOR: improve code quality
- How skills enforce TDD
- Unit tests, integration tests, and end-to-end verification
- Verification commands in task definitions
- The spec review loop pattern

### multi-agent-orchestration.md (~1200 words)

**Purpose:** Explain sophisticated multi-agent coordination.

**Topics:**
- When to dispatch subagents
  - Complex multi-step tasks
  - Specialized expertise needed
  - Context window management
- Wave execution:
  - Parallel execution for independent tasks
  - Sequential execution for dependent tasks
  - Dependency graph construction
- Task dependency management
- Context window management strategies:
  - Fresh context allocation
  - Information passing between agents
  - Result aggregation
- Agent specialization patterns:
  - Research agents
  - Planning agents
  - Execution agents
  - Verification agents
- Coordination and handoff protocols
- Examples from GSD and Superpowers

### verification-patterns.md (~1000 words)

**Purpose:** Explain evidence-based verification philosophies.

**Topics:**
- Evidence before assertions philosophy
  - Never claim success without proof
  - Verification as first-class citizen
- Verification layers:
  - Automated: tests, linters, type checks
  - Manual: code review, user acceptance
  - User acceptance: does it solve the problem?
- Common verification commands:
  - `npm test`, `cargo test`, `pytest`
  - Build commands
  - Lint and type checks
  - Integration tests
- Handling verification failures:
  - Debug agent dispatch
  - Failure analysis
  - Fix and re-verify cycle
- The spec review loop pattern
- verification-before-completion skill

### integration-patterns.md (~800 words)

**Purpose:** Explain how frameworks integrate with existing tooling.

**Topics:**
- Integrating with existing CI/CD
  - Pre-commit hooks
  - CI pipeline stages
  - Deployment verification
- Platform-specific considerations:
  - Claude Code marketplace
  - Gemini CLI extensions
  - Codex integration
- Multi-platform framework design:
  - Platform abstraction
  - Shared core, platform adapters
- Hooks integration with external tools
- Team adoption strategies:
  - Gradual rollout
  - Training and documentation
  - Measuring success

---

## Section 4: Implementation Guide (04-implementation-guide/)

### building-your-first-skill.md (~1500 words)

**Purpose:** Hands-on guide to creating a skill.

**Topics:**
- Prerequisites and setup
- Step-by-step: creating a simple skill
  1. Define the skill purpose
  2. Create the file structure
  3. Write frontmatter
  4. Write instructions
  5. Add checklist
  6. Add process flow (optional)
- Skill frontmatter and structure:
  - `name`, `description`
  - `triggers` (when to invoke)
  - `dependencies` (other skills)
- Writing clear instructions:
  - Directives vs. suggestions
  - HARD-GATE pattern
  - Process flow diagrams
- Adding checklists:
  - What to verify
  - Order matters
  - Evidence requirements
- Testing your skill
- Common mistakes to avoid

### creating-commands.md (~1000 words)

**Purpose:** Guide to creating user-triggered commands.

**Topics:**
- Command vs. skill: when to use each
- Command anatomy:
  - Trigger definition
  - Argument handling
  - Execution flow
  - Output format
- User interaction patterns:
  - Argument validation
  - Help text
  - Error messages
- Example: creating a `/project-status` command
  - Show current project state
  - Display ROADMAP progress
  - Show current blockers

### designing-agents.md (~1200 words)

**Purpose:** Guide to creating specialized agents.

**Topics:**
- Agent design principles:
  - Single responsibility
  - Clear boundaries
  - Explicit capabilities
- Role definition best practices:
  - Specific expertise
  - Perspective framing
  - Constraint expression
- Capability scoping:
  - What tools the agent can use
  - What files it can access
  - What decisions it can make
- Constraint setting:
  - What the agent should NOT do
  - Quality standards
  - Output format requirements
- Agent testing strategies
- Example: creating a "code-reviewer" agent:
  - Role: senior engineer reviewing code
  - Capabilities: read files, make suggestions
  - Constraints: no code changes, only review

### implementing-hooks.md (~800 words)

**Purpose:** Guide to creating lifecycle hooks.

**Topics:**
- Hook setup and configuration:
  - JSON configuration structure
  - Shell script handlers
  - Permissions
- Session lifecycle hooks:
  - session-start: what to initialize
  - Context restoration
- Tool-use hooks:
  - pre-tool-use: validation
  - post-tool-use: cleanup
- Safety and permissions:
  - What hooks can and cannot do
  - Permission model
- Hook testing
- Example: auto-format on save hook

### testing-your-framework.md (~1000 words)

**Purpose:** Guide to testing framework components.

**Topics:**
- Framework testing strategies:
  - Unit testing skills
  - Integration testing workflows
  - End-to-end testing
- Unit testing skills and commands:
  - Mock AI responses
  - Verify workflow execution
  - Checklist validation
- Integration testing workflows:
  - Multi-skill interactions
  - Agent dispatch
  - Context file updates
- Mock patterns for AI responses
- Test fixtures and examples
- Continuous verification:
  - CI integration
  - Pre-commit hooks
  - Regression testing

---

## Section 5: Reference (05-reference/)

### schema-reference.md (~800 words)

**Purpose:** Quick reference for all schema definitions.

**Topics:**
- Skill schema:
  - Required frontmatter fields
  - Required sections
  - Optional fields
- Command schema:
  - Argument types
  - Return values
  - Error handling
- Agent schema:
  - Role definition
  - Capabilities
  - Constraints
- Hook schema:
  - Event types
  - Configuration fields
- Context file schemas:
  - PROJECT.md structure
  - REQUIREMENTS.md structure
  - ROADMAP.md structure
  - STATE.md structure
  - PLAN.md structure
- XML task format reference

### platform-adaptation.md (~1000 words)

**Purpose:** Platform-specific implementation details.

**Topics:**
- Claude Code implementation:
  - Skills directory structure
  - Skill tool invocation
  - Available tools
- Gemini CLI implementation:
  - Extension structure
  - activate_skill tool
  - Available tools
- Codex implementation:
  - Equivalent patterns
  - Limitations
- OpenCode implementation:
  - Installation
  - Configuration
- Cursor plugin implementation:
  - Configuration
  - Integration points
- Cross-platform design patterns:
  - Platform abstraction
  - Shared core
  - Adapter pattern
- Platform-specific limitations and workarounds

### troubleshooting.md (~800 words)

**Purpose:** Common issues and solutions.

**Topics:**
- Common issues and solutions:
  - Skill not triggering
  - Context not preserved
  - Subagent coordination failures
  - Verification failures
  - Performance issues
- Skill not triggering:
  - Trigger patterns
  - Naming conflicts
  - Platform differences
- Context not preserved across sessions:
  - File locations
  - Format issues
  - Stale context
- Subagent coordination failures:
  - Task definition issues
  - Dependency cycles
  - Resource limits
- Verification failures:
  - Environment issues
  - Missing dependencies
  - Flaky tests
- Debug logging and diagnostics

### README.md (index/navigation)

**Purpose:** Entry point and navigation.

**Topics:**
- Quick start guide
- Navigation guide for different reader paths:
  - "I'm new to AI frameworks" → start at foundations
  - "I know basics, want to build" → jump to implementation guide
  - "I need reference" → go to reference section
- Links to all documentation files
- How to contribute improvements

---

## Success Criteria

1. A complete beginner can read from start to finish and build a working framework
2. An intermediate user can jump to specific topics for reference
3. Each section is self-contained with prerequisites clearly stated
4. Real examples from GSD and Superpowers are used throughout
5. Implementation sections have working code examples
6. Reference sections provide quick lookup for experienced users

---

## Dependencies

- Access to GSD repository for examples
- Access to Superpowers repository for examples
- Understanding of AI coding assistant platforms (Claude Code, Gemini CLI, etc.)

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Documentation becomes outdated as frameworks evolve | Version the documentation, note which versions it applies to |
| Examples don't match current implementations | Link to live repositories, use stable examples |
| Platform-specific details vary significantly | Abstract common patterns, platform-specific sections for details |
| Beginner explanations are too verbose | Progressive depth allows skipping for experienced readers |

## Next Steps

1. Create documentation directory structure
2. Write 01-foundations/ files
3. Write 02-core-components/ files
4. Write 03-advanced-patterns/ files
5. Write 04-implementation-guide/ files
6. Write 05-reference/ files
7. Write README.md navigation
8. Review and iterate based on user feedback