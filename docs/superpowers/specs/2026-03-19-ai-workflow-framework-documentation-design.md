# AI Workflow Framework Documentation Design

**Date:** 2026-03-19
**Status:** Design Approved
**Target Audience:** AI tool users (Claude Code, Cursor, etc.) who want to build structured workflows

---

## Executive Summary

This document outlines a comprehensive documentation redesign for teaching practitioners how to create AI workflow frameworks. The documentation uses two production frameworks—Superpowers and Get Shit Done (GSD)—as reference implementations to extract universal patterns that readers can apply to build their own frameworks.

**Key Goals:**
1. Teach practitioners to build sophisticated AI workflow frameworks
2. Provide detailed implementation sections for all components (agents, skills, hooks, commands, tools)
3. Cover technical details: markdown, YAML, shell scripts, JavaScript
4. Use layered approach: concepts first, then implementation details

---

## Reference Frameworks Analysis

### Superpowers (Skills-Based Framework)

**Architecture:**
- 12 skills covering brainstorming, planning, execution, debugging, TDD, verification
- Skills invoke other skills in sequence (brainstorm → plan → execute → review)
- HARD-GATEs enforce mandatory checkpoints
- Platform adaptation for Claude Code, Gemini CLI, Codex, Cursor, OpenCode
- Hook system for session lifecycle events
- TDD emphasis with RED-GREEN-REFACTOR cycle

**Key Patterns:**
- Mandatory sequential phases with HARD-GATE enforcement
- Skill activation via description matching (CSO - Claude Search Optimization)
- Subagent-driven development with fresh context windows
- Spec review loop for quality assurance
- Process flows using graphviz diagrams

**File Structure:**
```
superpowers/
├── skills/*/SKILL.md           # Skill definitions with YAML frontmatter
├── commands/*.md              # Command entry points
├── agents/*.md                # Specialized agent definitions
├── hooks/hooks.json           # Hook configuration
├── hooks/run-hook.cmd         # Hook implementations
└── GEMINI.md                  # Platform adaptation file
```

### Get Shit Done (GSD) (Spec-Driven Framework)

**Architecture:**
- 37 commands, 41 workflows, 15 agents
- Context engineering with persistent state files (PROJECT.md, STATE.md, REQUIREMENTS.md, ROADMAP.md)
- Multi-agent orchestration with wave execution
- Six-phase workflow: Initialize → Discuss → Plan → Execute → Verify → Complete
- CLI tools layer (gsd-tools.cjs) with 11 domain modules
- Runtime abstraction for 6 platforms

**Key Patterns:**
- Spec-driven development with approval gates
- Wave execution for parallel task processing
- Context propagation between agents via structured files
- Thin orchestrators that spawn specialized agents
- File-based state machines

**File Structure:**
```
get-shit-done/
├── commands/gsd/*.md          # User-facing commands (37 total)
├── agents/*.md                # Specialized agents (15 total)
├── get-shit-done/workflows/*.md  # Workflow orchestration (41 total)
├── get-shit-done/bin/gsd-tools.cjs  # CLI utility
├── get-shit-done/bin/lib/*.cjs     # Domain modules (11 total)
├── get-shit-done/references/*.md   # Shared knowledge docs
├── get-shit-done/templates/        # Planning artifact templates
└── hooks/                      # Runtime hooks
```

---

## Shared Patterns (What to Extract)

Both frameworks share these universal patterns:

1. **Phased Execution:** Sequential phases with gates
2. **HARD-GATE Enforcement:** Mandatory checkpoints that stop execution
3. **Context Preservation:** State files that persist across sessions
4. **Agent Specialization:** Focused personas with defined capabilities
5. **Skill/Command Distinction:** User entry points vs workflow definitions
6. **Verification Before Completion:** Evidence required for claims
7. **Platform Abstraction:** Multi-platform deployment strategies

---

## Documentation Structure

### Part 1: Foundations (01-foundations/)

**Purpose:** Establish mental models and core concepts

| File | Content |
|------|---------|
| `01_prerequisites.md` | Required knowledge, tools, accounts |
| `02_what-is-ai-workflow-framework.md` | Definition, problem statement, evolution from prompting |
| `03_why-you-need-one.md` | Benefits, pain points addressed |
| `04_core-concepts.md` | HARD-GATEs, phased workflows, verification layers, context engineering |
| `05_anatomy-of-a-framework.md` | Visual overview, component interaction, file formats |

**Enhancements:**
- Add skill activation patterns explanation
- Add file format overview (markdown, YAML, shell scripts, JS)
- Add component interaction diagrams
- Add "How Components Work Together" section

### Part 2: Core Components (02-core-components/)

**Purpose:** Deep dive into each component with implementation details

| File | Content |
|------|---------|
| `01_skills-and-commands.md` | Skill/command anatomy, HARD-GATEs, process flows, testing |
| `02_agents.md` | Agent definition, dispatch patterns, context isolation, specialization types |
| `03_hooks.md` | Hook types, JSON config, shell/JS implementation, debugging |
| `04_context-engineering.md` | State files, propagation, state machines, window management |
| `05_tools-and-utilities.md` | **NEW:** CLI tools, shell scripts, Node.js utilities, validation |

**Key Additions:**
- Platform-specific skill formats
- CSO patterns for skill activation
- Agent dispatch patterns with context payload construction
- Hook implementation in shell scripts and Node.js
- File-based state machine patterns
- CLI tool architecture (11 domain modules from GSD)

### Part 3: Advanced Patterns (03-advanced-patterns/)

**Purpose:** Sophisticated coordination and production concerns

| File | Content |
|------|---------|
| `01_multi-agent-orchestration.md` | Wave execution, dependency graphs, context management |
| `02_verification-patterns.md` | Evidence-based verification, review loops, automated gates |
| `03_platform-integration.md` | **NEW:** Multi-platform deployment, abstraction patterns |
| `04_production-patterns.md` | **NEW:** Distribution, versioning, error handling, deployment |

**Key Additions:**
- Spec review loop patterns from Superpowers
- Two-stage review (spec compliance, then code quality)
- Platform-specific file formats (Claude Code, Gemini CLI, Codex, Cursor, OpenCode)
- Tool name and hook event mapping across platforms
- Installer architecture patterns
- Plugin marketplace integration
- Version management and updates

### Part 4: Implementation Guide (04-implementation-guide/)

**Purpose:** Hands-on step-by-step tutorials

| File | Content |
|------|---------|
| `01_building-your-first-skill.md` | Create skill directory, YAML frontmatter, instructions, process flows |
| `02_creating-commands.md` | Command structure, argument parsing, skill orchestration, @-references |
| `03_designing-agents.md` | Agent frontmatter, role definition, dispatch, result aggregation |
| `04_implementing-hooks.md` | JSON config, shell/JS implementation, stdin/stdout, error handling |
| `05_building-cli-tools.md` | **NEW:** Shell patterns, Node.js CLI, state management, cross-platform |
| `06_context-file-design.md` | **NEW:** State machine design, propagation, size limits, lifecycle |
| `07_testing-your-framework.md` | Pressure scenarios, task simulations, integration testing |

**Key Additions:**
- Skill testing methodology: baseline → write skill → verify
- Command argument-hint and allowed-tools patterns
- Agent context payload construction
- Node.js hook implementation with timeout management
- CLI tool architecture with domain modules
- State file structure (YAML frontmatter + markdown body)
- Complete worked examples throughout

### Part 5: Reference (05-reference/)

**Purpose:** Lookup materials for quick reference

| File | Content |
|------|---------|
| `01_schema-reference.md` | All frontmatter schemas, context file schemas, YAML patterns |
| `02_platform-adaptation.md` | Platform-specific details, migration guide, comparison table |
| `03_glossary.md` | All terminology definitions with cross-references |
| `04_troubleshooting.md` | Common issues and solutions for all components |

**Key Additions:**
- Complete command file schema
- Context file schemas (PROJECT.md, STATE.md, etc.)
- Platform comparison table
- Migration guide between platforms
- Skill activation troubleshooting
- Agent dispatch troubleshooting

---

## Technical Details Coverage

### Markdown Patterns
- SKILL.md structure (frontmatter, instructions, checklist, process flow)
- Agent role definition format
- Workflow orchestration files
- Context file formats (YAML + markdown)

### YAML Frontmatter
- Skill frontmatter: name, description, triggers, dependencies
- Agent frontmatter: name, description, tools, color, hooks
- Command frontmatter: name, description, argument-hint, allowed-tools
- Hook configuration: event types, matchers, commands

### Shell Scripts
- Hook implementation patterns
- Cross-platform portability
- Error handling and silent failures
- Timeout management

### JavaScript/Node.js
- CLI tool architecture (commander/yargs)
- Domain module organization
- State file reading/writing
- Template filling systems
- Cross-platform considerations

---

## Implementation Order

1. **Foundations Enhancement** - Update existing files with new content
2. **Core Components Expansion** - Add new file, enhance existing files
3. **Advanced Patterns Addition** - Add two new files, enhance existing
4. **Implementation Guide Creation** - Add three new files, enhance existing
5. **Reference Completion** - Expand all files with new content
6. **Create .gitignore** - Ignore framework directories

---

## Files to Create

| File | Action |
|------|--------|
| `docs/superpowers/specs/2026-03-19-ai-workflow-framework-documentation-design.md` | CREATE (this file) |
| `docs/02-core-components/05_tools-and-utilities.md` | CREATE |
| `docs/03-advanced-patterns/03_platform-integration.md` | CREATE |
| `docs/03-advanced-patterns/04_production-patterns.md` | CREATE |
| `docs/04-implementation-guide/05_building-cli-tools.md` | CREATE |
| `docs/04-implementation-guide/06_context-file-design.md` | CREATE |
| `.gitignore` | CREATE |

## Files to Update

| File | Enhancements |
|------|-------------|
| `docs/01-foundations/01_prerequisites.md` | Add AI tool prerequisites |
| `docs/01-foundations/04_core-concepts.md` | Add skill activation patterns |
| `docs/01-foundations/05_anatomy-of-a-framework.md` | Add component interaction diagrams |
| `docs/02-core-components/01_skills-and-commands.md` | Add platform formats, CSO, testing methodology |
| `docs/02-core-components/02_agents.md` | Add dispatch patterns, context isolation |
| `docs/02-core-components/03_hooks.md` | Add Node.js implementation, debugging |
| `docs/02-core-components/04_context-engineering.md` | Add state machines, propagation |
| `docs/03-advanced-patterns/01_multi-agent-orchestration.md` | Add fresh context patterns |
| `docs/03-advanced-patterns/02_verification-patterns.md` | Add review loop patterns |
| `docs/04-implementation-guide/01_building-your-first-skill.md` | Add complete worked example |
| `docs/04-implementation-guide/02_creating-commands.md` | Add @-references, argument parsing |
| `docs/04-implementation-guide/03_designing-agents.md` | Add context payload, result aggregation |
| `docs/04-implementation-guide/04_implementing-hooks.md` | Add Node.js hooks, timeout management |
| `docs/04-implementation-guide/07_testing-your-framework.md` | Add pressure scenarios |
| `docs/05-reference/01_schema-reference.md` | Add all schemas |
| `docs/05-reference/02_platform-adaptation.md` | Add comparison table, migration guide |
| `docs/05-reference/03_glossary.md` | Add cross-references |
| `docs/05-reference/04_troubleshooting.md` | Add component-specific issues |

---

## Success Criteria

1. A practitioner can build a working skill after reading the Implementation Guide
2. A practitioner can design agent dispatch patterns after reading Core Components
3. A practitioner can implement hooks for lifecycle events after reading Advanced Patterns
4. A practitioner can create CLI tools for their framework after reading Implementation Guide
5. All code examples are extracted from working frameworks (Superpowers, GSD)
6. Documentation is detailed enough for beginners but comprehensive enough for experts
7. All platform-specific implementations are documented with examples

---

## Approval

This design has been approved by the user for implementation.