# AI Workflow Framework Documentation Design

**Date:** 2026-03-18
**Status:** Draft (Revised after review)
**Target Audience:** Complete beginners to AI workflow frameworks

## Overview

This design document outlines a comprehensive documentation system for teaching beginner AI practitioners how to create advanced AI workflow frameworks. The documentation draws from two reference implementations:

1. **Get Shit Done (GSD)** - A spec-driven development framework with context engineering, multi-agent orchestration, and wave execution
2. **Superpowers** - An agentic skills framework with mandatory sequential phases, TDD emphasis, and evidence-based verification

## Design Principles

1. **Progressive Learning** - Each section builds on previous knowledge
2. **Concept Before Code** - Establish mental models before implementation details
3. **Real Examples** - Draw from GSD and Superpowers implementations
4. **Beginner-Friendly** - Explain every concept from scratch, define terms at first use
5. **Actionable** - Every concept should have practical application guidance
6. **Cross-Referenced** - Each document links to prerequisites and related topics

## Target Audience Definition

**Beginner** means:
- Basic programming knowledge (any language)
- Familiarity with command line/terminal
- Understanding of git basics (clone, commit, push)
- No prior experience with AI coding assistants required
- No prior experience with workflow frameworks

**Prerequisites:**
- A computer with Node.js 18+ or Python 3.9+ installed
- Git installed and configured
- An AI coding assistant (Claude Code, Gemini CLI, Cursor, or Codex)
- A text editor or IDE

## Documentation Structure

```
docs/
├── 01-foundations/
│   ├── prerequisites.md           # NEW: What you need before starting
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
│   ├── testing-frameworks.md      # Philosophy and patterns
│   ├── multi-agent-orchestration.md
│   ├── verification-patterns.md
│   └── integration-patterns.md
├── 04-implementation-guide/
│   ├── building-your-first-skill.md
│   ├── creating-commands.md
│   ├── designing-agents.md
│   ├── implementing-hooks.md
│   └── testing-your-framework.md  # How-to: testing framework components
├── 05-reference/
│   ├── schema-reference.md
│   ├── platform-adaptation.md
│   ├── glossary.md                # NEW: Terminology definitions
│   └── troubleshooting.md
└── README.md
```

---

## Section 1: Foundations (01-foundations/)

### prerequisites.md (~400 words) **[NEW]**

**Purpose:** Set clear expectations for what readers need before starting.

**Topics:**
- Required knowledge:
  - Basic programming (variables, functions, conditionals)
  - Command line/terminal basics
  - Git fundamentals (clone, commit, push, pull)
- Required tools:
  - Node.js 18+ or Python 3.9+
  - Git
  - A text editor or IDE
  - An AI coding assistant platform
- Required accounts:
  - AI platform account (Claude, Gemini, etc.)
- How to verify your setup:
  - Check Node.js: `node --version`
  - Check Git: `git --version`
  - Quick test: clone example repository
- What you don't need:
  - Prior AI/ML experience
  - Framework development experience
  - Advanced programming skills

**Cross-References:**
- Links to platform-specific setup guides in platform-adaptation.md

### what-is-ai-workflow-framework.md (~800 words)

**Purpose:** Define AI workflow frameworks and distinguish them from ad-hoc prompting.

**Topics:**
- Definition: structured context and process for AI coding agents
- The problem: "vibecoding" - inconsistent outputs from ad-hoc prompting
- Context rot: quality degradation as conversation windows fill
- Brief history: evolution from simple prompts to sophisticated frameworks
- The shift from "ask AI to do X" to "run workflow X"

**Key Concepts to Cover:**
- Context engineering vs. prompt engineering **[DEFINE]**
- Why structure matters for consistency
- The cost of unstructured AI development

**Cross-References:**
- Links to: core-concepts.md (detailed explanations)
- Links to: glossary.md (term definitions)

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

**Cross-References:**
- Links to: what-is-ai-workflow-framework.md
- Links to: anatomy-of-a-framework.md (components that solve these problems)

### core-concepts.md (~1200 words)

**Purpose:** Establish fundamental mental models and vocabulary. **[UPDATED: Define terms at first use]**

**Topics:**
1. **Context Engineering** **[DEFINE: The practice of managing what the AI knows across sessions to maintain quality and consistency]**
   - What is context: the AI's working memory
   - Why context degrades over time
   - Managing what the AI knows across sessions

2. **Phased Workflows** **[DEFINE: A sequential execution pattern where each phase must complete before the next begins]**
   - Why sequential phases matter
   - The brainstorm → plan → execute → verify cycle
   - Preventing premature implementation

3. **HARD-GATE Pattern** **[DEFINE: A mandatory checkpoint in a workflow that cannot be bypassed; the workflow stops if the gate conditions are not met]**
   - What HARD-GATE means
   - Difference between suggestions and directives
   - Examples: "Do NOT invoke any implementation skill until design is approved"

4. **Verification Layers** **[DEFINE: Multiple checkpoints for validating work at different stages: automated (tests), manual (review), user acceptance]**
   - Evidence before assertions
   - Automated verification vs. manual review
   - The cost of unverified work

5. **Subagent Orchestration** **[DEFINE: The practice of dispatching specialized agents to handle specific tasks, each with fresh context windows]**
   - Fresh contexts for focused tasks
   - Why isolation improves quality
   - Task specialization benefits

6. **State Management** **[DEFINE: Preserving decisions, progress, and context across AI sessions using structured files]**
   - Preserving decisions across sessions
   - The role of context files
   - Recovery from interrupted work

**Cross-References:**
- Each concept links to detailed coverage in later sections
- Links to glossary.md for term lookup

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
- Key terminology and definitions **[DEFINE each term at first use]**
- Diagrams: component interaction, workflow lifecycle

**Cross-References:**
- Each component links to its detailed section in 02-core-components/

---

## Section 2: Core Components (02-core-components/)

**Prerequisites Section:**
> Before reading this section, you should understand:
> - What an AI workflow framework is (what-is-ai-workflow-framework.md)
> - Core concepts (core-concepts.md)
> - Framework anatomy (anatomy-of-a-framework.md)

### skills-and-commands.md (~1200 words)

**Purpose:** Deep dive into skills and commands - the primary workflow definitions.

**Topics:**
- What are skills: reusable workflow definitions **[DEFINE at first use]**
- What are commands: user-triggered entry points **[DEFINE at first use]**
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

**Cross-References:**
- Links to: platform-adaptation.md (detailed platform info)
- Links to: glossary.md (term definitions)
- See also: agents.md (when to use agents vs. skills)

### agents.md (~1000 words)

**Purpose:** Explain agents as specialized task handlers.

**Topics:**
- What are agents: specialized personas for specific tasks **[DEFINE at first use]**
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
- Subagent dispatching **[LINK to multi-agent-orchestration.md for deep dive]**
- Context isolation benefits
- Examples:
  - code-reviewer agent
  - test-engineer agent
  - debugger agent

**Cross-References:**
- Prerequisites: skills-and-commands.md
- See also: multi-agent-orchestration.md (advanced agent patterns)
- Links to: glossary.md (subagent definition)

### hooks.md (~800 words)

**Purpose:** Explain lifecycle event handlers and their role.

**Topics:**
- What are hooks: lifecycle event handlers **[DEFINE at first use]**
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

**Cross-References:**
- See also: platform-adaptation.md (platform-specific hook setup)
- See also: integration-patterns.md (hooks with external tools)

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
  - Wave execution **[DEFINE: Executing tasks in parallel waves based on dependencies; see multi-agent-orchestration.md for full explanation]**
- State preservation across sessions
- Anti-patterns to avoid:
  - Overly long context files
  - Stale information
  - Missing decisions
  - Incomplete state

**Cross-References:**
- Prerequisites: core-concepts.md (context engineering definition)
- See also: multi-agent-orchestration.md (wave execution deep dive)
- Links to: schema-reference.md (context file schemas)

---

## Section 3: Advanced Patterns (03-advanced-patterns/)

**Prerequisites Section:**
> Before reading this section, you should understand:
> - Core components (02-core-components/)
> - When to use skills, agents, and hooks

### testing-frameworks.md (~1000 words)

**Purpose:** Explain testing philosophy and patterns for AI workflow frameworks.

**Note:** This document covers **testing philosophy and patterns**. For hands-on testing of your framework components, see `testing-your-framework.md` in the implementation guide.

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
- The spec review loop pattern **[DEFINE: A verification pattern where specs are reviewed by subagents, issues fixed, and re-dispatched until approved]**

**Cross-References:**
- See also: testing-your-framework.md (hands-on testing guide)
- See also: verification-patterns.md (verification philosophy)

### multi-agent-orchestration.md (~1200 words)

**Purpose:** Explain sophisticated multi-agent coordination.

**Topics:**
- When to dispatch subagents **[LINK to agents.md for subagent basics]**
  - Complex multi-step tasks
  - Specialized expertise needed
  - Context window management
- Wave execution **[DEEP DIVE: Full explanation of wave execution patterns]**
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

**Cross-References:**
- Prerequisites: agents.md, context-engineering.md (wave execution mentioned)
- See also: verification-patterns.md (verification agents)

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
- The spec review loop pattern **[LINK to testing-frameworks.md for full pattern]**
- verification-before-completion skill

**Cross-References:**
- See also: testing-frameworks.md (TDD patterns)
- See also: troubleshooting.md (verification failure diagnosis)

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

**Cross-References:**
- See also: hooks.md (hook basics)
- See also: platform-adaptation.md (platform details)

---

## Section 4: Implementation Guide (04-implementation-guide/)

**Prerequisites Section:**
> Before reading this section, you should understand:
> - All foundations (01-foundations/)
> - All core components (02-core-components/)
> - Your chosen platform's specifics (platform-adaptation.md)

### building-your-first-skill.md (~1500 words)

**Purpose:** Hands-on guide to creating a skill.

**Topics:**
- Prerequisites and setup
- Repository structure: where files go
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

**Cross-References:**
- Links to: schema-reference.md (skill schema)
- See also: creating-commands.md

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

**Cross-References:**
- Prerequisites: building-your-first-skill.md
- Links to: schema-reference.md (command schema)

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

**Cross-References:**
- Prerequisites: building-your-first-skill.md
- See also: multi-agent-orchestration.md (advanced patterns)
- Links to: schema-reference.md (agent schema)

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

**Cross-References:**
- Links to: schema-reference.md (hook schema)
- See also: integration-patterns.md (hooks with external tools)

### testing-your-framework.md (~1000 words)

**Purpose:** Guide to testing framework components.

**Note:** This document covers **how to test your framework**. For testing philosophy and patterns, see `testing-frameworks.md` in advanced patterns.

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

**Cross-References:**
- Prerequisites: building-your-first-skill.md, designing-agents.md
- See also: testing-frameworks.md (testing philosophy)

---

## Section 5: Reference (05-reference/)

### schema-reference.md (~1000 words) **[EXPANDED]**

**Purpose:** Quick reference for all schema definitions with full field details.

**Topics:**
- Skill schema:
  - Required frontmatter fields (with descriptions)
  - Required sections (with explanations)
  - Optional fields (with defaults)
  - Example skill file
- Command schema:
  - Argument types (with examples)
  - Return values
  - Error handling
  - Example command file
- Agent schema:
  - Role definition
  - Capabilities
  - Constraints
  - Example agent file
- Hook schema:
  - Event types (with trigger conditions)
  - Configuration fields
  - Example hook configuration
- Context file schemas:
  - PROJECT.md structure (with field descriptions)
  - REQUIREMENTS.md structure (with field descriptions)
  - ROADMAP.md structure (with field descriptions)
  - STATE.md structure (with field descriptions)
  - PLAN.md structure (with field descriptions)
  - Example files
- XML task format reference (with examples)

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

### glossary.md (~600 words) **[NEW]**

**Purpose:** Define all terminology used throughout the documentation.

**Entries (alphabetical):**
- **Agent**: A specialized persona for specific tasks, distinct from skills which define workflows
- **Checklist**: A verification step in a skill that must be completed before proceeding
- **Command**: A user-triggered entry point into a workflow
- **Context Engineering**: The practice of managing what the AI knows across sessions
- **Context File**: A structured file preserving state across AI sessions
- **Context Window**: The AI's working memory with token limits
- **Frontmatter**: YAML/JSON metadata at the top of a skill file defining its properties
- **HARD-GATE**: A mandatory checkpoint that cannot be bypassed
- **Hook**: A lifecycle event handler that runs at specific points
- **Process Flow**: A decision tree in a skill showing the execution path
- **Skill**: A reusable workflow definition with structured instructions and verification
- **Subagent**: An agent dispatched by another agent to handle a specific task
- **Verification Layer**: A checkpoint for validating work (automated, manual, user acceptance)
- **Wave Execution**: Executing tasks in parallel waves based on dependency analysis

**Cross-References:**
- Each entry links to the detailed explanation in the main documentation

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
  - "I'm new to AI frameworks" → start at prerequisites.md, then foundations
  - "I know basics, want to build" → jump to implementation guide
  - "I need reference" → go to reference section
  - "I need to look up a term" → go to glossary.md
- Links to all documentation files
- How to contribute improvements

---

## Success Criteria

1. A complete beginner can read from start to finish and build a working framework
2. An intermediate user can jump to specific topics for reference
3. Each section is self-contained with prerequisites clearly stated
4. All technical terms are defined at first use and in the glossary
5. Real examples from GSD and Superpowers are used throughout
6. Implementation sections have working code examples
7. Reference sections provide quick lookup for experienced users
8. Cross-references connect related topics throughout

---

## Dependencies

- Access to GSD repository for examples: https://github.com/gsd-build/get-shit-done
- Access to Superpowers repository for examples: https://github.com/obra/superpowers
- Understanding of AI coding assistant platforms (Claude Code, Gemini CLI, etc.)

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Documentation becomes outdated as frameworks evolve | Version the documentation, note which versions it applies to |
| Examples don't match current implementations | Link to live repositories, use stable examples |
| Platform-specific details vary significantly | Abstract common patterns, platform-specific sections for details |
| Beginner explanations are too verbose | Progressive depth allows skipping for experienced readers |
| Technical jargon confuses beginners | Define all terms at first use, maintain glossary |
| Cross-references break during edits | Use relative file paths, validate links in CI |

## Cross-Reference Plan

Each document will include:
1. **Prerequisites** section at the top (what to read first)
2. **See also** section at the bottom (related topics)
3. **Links** to glossary for technical terms
4. **Links** to schema-reference.md for file format details

Example:
```markdown
## Prerequisites

Before reading this document, you should understand:
- [What an AI workflow framework is](what-is-ai-workflow-framework.md)
- [Core concepts](core-concepts.md)

## See Also

- [Designing Agents](designing-agents.md) - When to use agents vs. skills
- [Multi-Agent Orchestration](multi-agent-orchestration.md) - Advanced agent patterns
```

## Next Steps

1. Create documentation directory structure
2. Write 01-foundations/prerequisites.md
3. Write 01-foundations/ remaining files
4. Write 02-core-components/ files
5. Write 03-advanced-patterns/ files
6. Write 04-implementation-guide/ files
7. Write 05-reference/ files (including glossary.md)
8. Write README.md navigation
9. Review and iterate based on user feedback
10. Validate all cross-references