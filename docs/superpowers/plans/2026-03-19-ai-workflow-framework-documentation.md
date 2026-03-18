# AI Workflow Framework Documentation Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create comprehensive documentation teaching practitioners to build AI workflow frameworks using patterns extracted from Superpowers and GSD.

**Architecture:** Layered documentation structure with 5 parts: Foundations (concepts), Core Components (implementation details), Advanced Patterns (sophisticated coordination), Implementation Guide (hands-on tutorials), and Reference (lookup materials).

**Tech Stack:** Markdown, YAML frontmatter, shell scripts, Node.js, graphviz diagrams

---

## File Structure

### Files to Create (6 files)

| File | Purpose |
|------|---------|
| `.gitignore` | Ignore framework reference directories |
| `docs/02-core-components/05_tools-and-utilities.md` | CLI tools and helper utilities |
| `docs/03-advanced-patterns/03_platform-integration.md` | Multi-platform deployment |
| `docs/03-advanced-patterns/04_production-patterns.md` | Production deployment patterns |
| `docs/04-implementation-guide/05_building-cli-tools.md` | CLI tools tutorial |
| `docs/04-implementation-guide/06_context-file-design.md` | State machine design tutorial |

### Files to Update (17 files)

| File | Key Additions |
|------|---------------|
| `docs/01-foundations/01_prerequisites.md` | AI tool prerequisites |
| `docs/01-foundations/04_core-concepts.md` | Skill activation patterns |
| `docs/01-foundations/05_anatomy-of-a-framework.md` | Component interaction, file formats |
| `docs/02-core-components/01_skills-and-commands.md` | Platform formats, CSO, testing methodology |
| `docs/02-core-components/02_agents.md` | Dispatch patterns, context isolation |
| `docs/02-core-components/03_hooks.md` | Node.js implementation, debugging |
| `docs/02-core-components/04_context-engineering.md` | State machines, propagation |
| `docs/03-advanced-patterns/01_multi-agent-orchestration.md` | Fresh context patterns |
| `docs/03-advanced-patterns/02_verification-patterns.md` | Review loop patterns |
| `docs/04-implementation-guide/01_building-your-first-skill.md` | Complete worked example |
| `docs/04-implementation-guide/02_creating-commands.md` | @-references, argument parsing |
| `docs/04-implementation-guide/03_designing-agents.md` | Context payload, result aggregation |
| `docs/04-implementation-guide/04_implementing-hooks.md` | Node.js hooks, timeout management |
| `docs/04-implementation-guide/07_testing-your-framework.md` | Pressure scenarios |
| `docs/05-reference/01_schema-reference.md` | All schemas |
| `docs/05-reference/02_platform-adaptation.md` | Comparison table, migration guide |
| `docs/05-reference/03_glossary.md` | Cross-references |
| `docs/05-reference/04_troubleshooting.md` | Component-specific issues |

---

## Chunk 1: Foundation Files

### Task 1: Create .gitignore

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: Write .gitignore file**

```gitignore
# Reference framework directories (used as examples)
get-shit-done/
superpowers/

# OS generated files
.DS_Store
Thumbs.db

# Editor directories
.idea/
.vscode/
*.swp
*.swo

# Node modules (if any tooling added)
node_modules/
```

- [ ] **Step 2: Verify file exists**

Run: `cat .gitignore`
Expected: Content matches above

- [ ] **Step 3: Commit**

```bash
git add .gitignore
git commit -m "chore: add .gitignore to exclude reference framework directories

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 2: Create Tools and Utilities Documentation

**Files:**
- Create: `docs/02-core-components/05_tools-and-utilities.md`

- [ ] **Step 1: Write the tools and utilities documentation**

Create file with complete content covering:
- CLI tools purpose and architecture
- Shell script patterns (portability, error handling)
- Node.js helper utilities
- Validation tools
- Template systems
- Real examples from GSD (11 domain modules)

- [ ] **Step 2: Verify file exists**

Run: `ls -la docs/02-core-components/05_tools-and-utilities.md`
Expected: File exists with content

- [ ] **Step 3: Commit**

```bash
git add docs/02-core-components/05_tools-and-utilities.md
git commit -m "docs: add tools and utilities documentation

Add comprehensive coverage of CLI tools, shell scripts,
Node.js utilities, validation tools, and template systems.
Includes real examples from GSD framework.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 3: Create Platform Integration Documentation

**Files:**
- Create: `docs/03-advanced-patterns/03_platform-integration.md`

- [ ] **Step 1: Write the platform integration documentation**

Create file with complete content covering:
- Multi-platform deployment strategies
- Platform abstraction patterns
- Platform-specific file formats for Claude Code, Gemini CLI, Codex, Cursor, OpenCode
- Tool name mapping across platforms
- Hook event name mapping
- Installer architecture patterns from GSD

- [ ] **Step 2: Verify file exists**

Run: `ls -la docs/03-advanced-patterns/03_platform-integration.md`
Expected: File exists with content

- [ ] **Step 3: Commit**

```bash
git add docs/03-advanced-patterns/03_platform-integration.md
git commit -m "docs: add platform integration documentation

Add comprehensive coverage of multi-platform deployment,
platform abstraction patterns, and installer architecture.
Includes platform-specific file formats and tool mappings.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 4: Create Production Patterns Documentation

**Files:**
- Create: `docs/03-advanced-patterns/04_production-patterns.md`

- [ ] **Step 1: Write the production patterns documentation**

Create file with complete content covering:
- Framework distribution patterns
- Plugin marketplace integration
- Version management and updates
- User settings and configuration
- Error handling and debugging in production
- Real-world deployment examples from both frameworks

- [ ] **Step 2: Verify file exists**

Run: `ls -la docs/03-advanced-patterns/04_production-patterns.md`
Expected: File exists with content

- [ ] **Step 3: Commit**

```bash
git add docs/03-advanced-patterns/04_production-patterns.md
git commit -m "docs: add production patterns documentation

Add comprehensive coverage of framework distribution,
plugin marketplaces, version management, and production
error handling. Includes real-world examples.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 5: Create Building CLI Tools Tutorial

**Files:**
- Create: `docs/04-implementation-guide/05_building-cli-tools.md`

- [ ] **Step 1: Write the CLI tools tutorial**

Create file with complete content covering:
- Why CLI tools matter for frameworks
- Shell script patterns (portability, error handling)
- Node.js CLI architecture (commander/yargs patterns)
- State management from CLI
- Template filling systems
- Cross-platform considerations
- Complete worked example

- [ ] **Step 2: Verify file exists**

Run: `ls -la docs/04-implementation-guide/05_building-cli-tools.md`
Expected: File exists with content

- [ ] **Step 3: Commit**

```bash
git add docs/04-implementation-guide/05_building-cli-tools.md
git commit -m "docs: add building CLI tools implementation guide

Add step-by-step tutorial for building CLI tools including
shell scripts, Node.js architecture, and cross-platform
considerations with complete worked example.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 6: Create Context File Design Tutorial

**Files:**
- Create: `docs/04-implementation-guide/06_context-file-design.md`

- [ ] **Step 1: Write the context file design tutorial**

Create file with complete content covering:
- File-based state machine design
- State file structure (YAML frontmatter + markdown body)
- Propagation patterns
- Size limits and degradation thresholds
- Naming conventions and organization
- Context file lifecycle
- Complete worked example

- [ ] **Step 2: Verify file exists**

Run: `ls -la docs/04-implementation-guide/06_context-file-design.md`
Expected: File exists with content

- [ ] **Step 3: Commit**

```bash
git add docs/04-implementation-guide/06_context-file-design.md
git commit -m "docs: add context file design implementation guide

Add step-by-step tutorial for designing context files
including state machines, propagation patterns, and
lifecycle management with complete worked example.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

## Chunk 2: Update Existing Files

### Task 7: Update Prerequisites Documentation

**Files:**
- Modify: `docs/01-foundations/01_prerequisites.md`

- [ ] **Step 1: Add AI tool prerequisites section**

Add detailed content covering:
- Required AI assistant familiarity (prompting, sessions)
- Required tools (Claude Code, Cursor, or similar)
- Platform-specific requirements
- Recommended Git, markdown, YAML knowledge

- [ ] **Step 2: Verify content added**

Run: `grep -c "AI tool" docs/01-foundations/01_prerequisites.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/01-foundations/01_prerequisites.md
git commit -m "docs: enhance prerequisites with AI tool requirements

Add detailed AI assistant prerequisites including platform
requirements and recommended knowledge.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 8: Update Core Concepts Documentation

**Files:**
- Modify: `docs/01-foundations/04_core-concepts.md`

- [ ] **Step 1: Add skill activation patterns section**

Add detailed content covering:
- How skills trigger automatically
- Description matching (CSO patterns)
- Skill priority when multiple apply

- [ ] **Step 2: Verify content added**

Run: `grep -c "activation" docs/01-foundations/04_core-concepts.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/01-foundations/04_core-concepts.md
git commit -m "docs: add skill activation patterns to core concepts

Add detailed explanation of automatic skill activation
and description matching patterns.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 9: Update Anatomy of a Framework Documentation

**Files:**
- Modify: `docs/01-foundations/05_anatomy-of-a-framework.md`

- [ ] **Step 1: Add component interaction and file format sections**

Add detailed content covering:
- Component interaction diagrams
- File format overview (markdown, YAML, shell, JS)
- "How Components Work Together" section

- [ ] **Step 2: Verify content added**

Run: `grep -c "component interaction" docs/01-foundations/05_anatomy-of-a-framework.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/01-foundations/05_anatomy-of-a-framework.md
git commit -m "docs: add component interaction and file formats to anatomy

Add component interaction diagrams and file format overview
showing how markdown, YAML, shell scripts, and JS work together.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 10: Update Skills and Commands Documentation

**Files:**
- Modify: `docs/02-core-components/01_skills-and-commands.md`

- [ ] **Step 1: Add platform formats, CSO, and testing methodology sections**

Add detailed content covering:
- Platform-specific skill formats (Claude Code, Gemini CLI, Codex)
- CSO (Claude Search Optimization) patterns
- Skill testing methodology (RED-GREEN-REFACTOR for docs)
- Real examples from Superpowers

- [ ] **Step 2: Verify content added**

Run: `grep -c "CSO\|Claude Search Optimization" docs/02-core-components/01_skills-and-commands.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/02-core-components/01_skills-and-commands.md
git commit -m "docs: add platform formats and CSO patterns to skills documentation

Add platform-specific skill formats, Claude Search Optimization
patterns, and skill testing methodology.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 11: Update Agents Documentation

**Files:**
- Modify: `docs/02-core-components/02_agents.md`

- [ ] **Step 1: Add dispatch patterns and context isolation sections**

Add detailed content covering:
- Agent dispatch patterns from both frameworks
- Context isolation patterns (fresh context allocation)
- Agent specialization types with examples
- Real examples (gsd-planner, code-reviewer)

- [ ] **Step 2: Verify content added**

Run: `grep -c "dispatch\|context isolation" docs/02-core-components/02_agents.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/02-core-components/02_agents.md
git commit -m "docs: add dispatch patterns and context isolation to agents

Add agent dispatch patterns, context isolation details,
and real examples from both frameworks.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 12: Update Hooks Documentation

**Files:**
- Modify: `docs/02-core-components/03_hooks.md`

- [ ] **Step 1: Add Node.js implementation and debugging sections**

Add detailed content covering:
- Node.js hook implementation patterns
- stdin/stdout communication
- Timeout management
- Hook debugging and testing
- Real examples (gsd-statusline.js, gsd-context-monitor.js)

- [ ] **Step 2: Verify content added**

Run: `grep -c "Node.js\|timeout" docs/02-core-components/03_hooks.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/02-core-components/03_hooks.md
git commit -m "docs: add Node.js hook implementation to hooks documentation

Add Node.js hook patterns, timeout management, and
real examples from GSD framework.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 13: Update Context Engineering Documentation

**Files:**
- Modify: `docs/02-core-components/04_context-engineering.md`

- [ ] **Step 1: Add state machines and propagation sections**

Add detailed content covering:
- File-based state machine patterns
- Context propagation between agents
- Size limits and quality degradation thresholds
- Real examples from GSD

- [ ] **Step 2: Verify content added**

Run: `grep -c "state machine\|propagation" docs/02-core-components/04_context-engineering.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/02-core-components/04_context-engineering.md
git commit -m "docs: add state machines and propagation to context engineering

Add file-based state machine patterns, context propagation
details, and quality degradation thresholds.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

## Chunk 3: Update Advanced Patterns and Implementation Guide

### Task 14: Update Multi-Agent Orchestration Documentation

**Files:**
- Modify: `docs/03-advanced-patterns/01_multi-agent-orchestration.md`

- [ ] **Step 1: Add fresh context patterns section**

Add detailed content covering:
- Fresh context allocation patterns from both frameworks
- Coordination agent patterns
- Handoff protocols with structured summaries

- [ ] **Step 2: Verify content added**

Run: `grep -c "fresh context" docs/03-advanced-patterns/01_multi-agent-orchestration.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/03-advanced-patterns/01_multi-agent-orchestration.md
git commit -m "docs: add fresh context patterns to multi-agent orchestration

Add fresh context allocation and handoff protocols
from both Superpowers and GSD frameworks.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 15: Update Verification Patterns Documentation

**Files:**
- Modify: `docs/03-advanced-patterns/02_verification-patterns.md`

- [ ] **Step 1: Add review loop patterns section**

Add detailed content covering:
- Spec review loop patterns from Superpowers
- Two-stage review (spec compliance, then code quality)
- Automated vs human verification gates

- [ ] **Step 2: Verify content added**

Run: `grep -c "review loop\|two-stage" docs/03-advanced-patterns/02_verification-patterns.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/03-advanced-patterns/02_verification-patterns.md
git commit -m "docs: add review loop patterns to verification documentation

Add spec review loop and two-stage review patterns
from Superpowers framework.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 16: Update Building First Skill Tutorial

**Files:**
- Modify: `docs/04-implementation-guide/01_building-your-first-skill.md`

- [ ] **Step 1: Add complete worked example**

Add detailed content covering:
- Step-by-step skill creation with real code
- YAML frontmatter in detail
- Writing effective HARD-GATEs
- Creating process flow diagrams
- Skill testing walkthrough

- [ ] **Step 2: Verify content added**

Run: `grep -c "worked example\|HARD-GATE" docs/04-implementation-guide/01_building-your-first-skill.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/04-implementation-guide/01_building-your-first-skill.md
git commit -m "docs: add complete worked example to first skill tutorial

Add step-by-step skill creation with YAML frontmatter,
HARD-GATEs, process flows, and testing walkthrough.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 17: Update Creating Commands Tutorial

**Files:**
- Modify: `docs/04-implementation-guide/02_creating-commands.md`

- [ ] **Step 1: Add @-references and argument parsing sections**

Add detailed content covering:
- Command file structure (argument-hint, allowed-tools)
- Argument parsing and validation
- Skill orchestration from commands
- @-reference patterns for loading context
- Real examples from both frameworks

- [ ] **Step 2: Verify content added**

Run: `grep -c "@-reference\|argument-hint" docs/04-implementation-guide/02_creating-commands.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/04-implementation-guide/02_creating-commands.md
git commit -m "docs: add @-references and argument parsing to commands tutorial

Add command structure, argument handling, and skill
orchestration patterns with real examples.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 18: Update Designing Agents Tutorial

**Files:**
- Modify: `docs/04-implementation-guide/03_designing-agents.md`

- [ ] **Step 1: Add context payload and result aggregation sections**

Add detailed content covering:
- Agent frontmatter in detail
- Context payload construction
- Result aggregation patterns
- Real worked examples (gsd-planner, code-reviewer)

- [ ] **Step 2: Verify content added**

Run: `grep -c "context payload\|result aggregation" docs/04-implementation-guide/03_designing-agents.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/04-implementation-guide/03_designing-agents.md
git commit -m "docs: add context payload and result aggregation to agents tutorial

Add agent frontmatter details, context payload construction,
and result aggregation with worked examples.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 19: Update Implementing Hooks Tutorial

**Files:**
- Modify: `docs/04-implementation-guide/04_implementing-hooks.md`

- [ ] **Step 1: Add Node.js hooks and timeout management sections**

Add detailed content covering:
- Node.js hook implementation
- stdin/stdout communication patterns
- Timeout management
- Error handling and silent failures
- Real worked examples (statusline, context-monitor)

- [ ] **Step 2: Verify content added**

Run: `grep -c "Node.js\|timeout" docs/04-implementation-guide/04_implementing-hooks.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/04-implementation-guide/04_implementing-hooks.md
git commit -m "docs: add Node.js hooks and timeout management to hooks tutorial

Add Node.js implementation patterns, timeout handling,
and worked examples from GSD framework.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 20: Update Testing Framework Tutorial

**Files:**
- Modify: `docs/04-implementation-guide/07_testing-your-framework.md`

- [ ] **Step 1: Add pressure scenarios section**

Add detailed content covering:
- Testing skills with pressure scenarios
- Testing agents with task simulations
- Testing hooks with lifecycle simulation
- Integration testing across components
- Baseline → skill → verify methodology

- [ ] **Step 2: Verify content added**

Run: `grep -c "pressure scenario\|baseline" docs/04-implementation-guide/07_testing-your-framework.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/04-implementation-guide/07_testing-your-framework.md
git commit -m "docs: add pressure scenarios to testing tutorial

Add pressure scenario testing, task simulations, and
baseline → skill → verify methodology.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

## Chunk 4: Update Reference Documentation

### Task 21: Update Schema Reference

**Files:**
- Modify: `docs/05-reference/01_schema-reference.md`

- [ ] **Step 1: Add all schemas section**

Add detailed content covering:
- Complete skill frontmatter schema
- Complete agent frontmatter schema
- Complete hook configuration schema
- Complete command file schema
- Context file schemas (PROJECT.md, STATE.md, etc.)
- YAML in markdown patterns
- All field definitions with examples

- [ ] **Step 2: Verify content added**

Run: `grep -c "schema\|frontmatter" docs/05-reference/01_schema-reference.md`
Expected: Count > 5

- [ ] **Step 3: Commit**

```bash
git add docs/05-reference/01_schema-reference.md
git commit -m "docs: add complete schemas to schema reference

Add all frontmatter schemas, hook configuration schema,
and context file schemas with field definitions.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 22: Update Platform Adaptation Reference

**Files:**
- Modify: `docs/05-reference/02_platform-adaptation.md`

- [ ] **Step 1: Add comparison table and migration guide**

Add detailed content covering:
- Complete platform comparison table
- Migration guide between platforms
- Platform-specific implementation details

- [ ] **Step 2: Verify content added**

Run: `grep -c "comparison table\|migration" docs/05-reference/02_platform-adaptation.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/05-reference/02_platform-adaptation.md
git commit -m "docs: add comparison table and migration guide to platform adaptation

Add complete platform comparison table and migration
guide between Claude Code, Gemini CLI, Codex, etc.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 23: Update Glossary

**Files:**
- Modify: `docs/05-reference/03_glossary.md`

- [ ] **Step 1: Add cross-references to all terms**

Add cross-references linking each term to its detailed explanation in other docs.

- [ ] **Step 2: Verify content added**

Run: `grep -c "See also\|→" docs/05-reference/03_glossary.md`
Expected: Count > 5

- [ ] **Step 3: Commit**

```bash
git add docs/05-reference/03_glossary.md
git commit -m "docs: add cross-references to glossary

Add cross-references linking each term to its
detailed explanation in other documentation.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

### Task 24: Update Troubleshooting

**Files:**
- Modify: `docs/05-reference/04_troubleshooting.md`

- [ ] **Step 1: Add component-specific troubleshooting sections**

Add detailed content covering:
- Skill not activating issues
- Agent not dispatching issues
- Hook not firing issues
- Context file issues
- Platform-specific problems

- [ ] **Step 2: Verify content added**

Run: `grep -c "not activating\|not dispatching\|not firing" docs/05-reference/04_troubleshooting.md`
Expected: Count > 0

- [ ] **Step 3: Commit**

```bash
git add docs/05-reference/04_troubleshooting.md
git commit -m "docs: add component-specific troubleshooting

Add troubleshooting for skills, agents, hooks, context
files, and platform-specific issues.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

## Final Verification

### Task 25: Verify All Files Created and Updated

- [ ] **Step 1: List all created files**

Run: `ls -la .gitignore docs/02-core-components/05_tools-and-utilities.md docs/03-advanced-patterns/03_platform-integration.md docs/03-advanced-patterns/04_production-patterns.md docs/04-implementation-guide/05_building-cli-tools.md docs/04-implementation-guide/06_context-file-design.md`
Expected: All 6 files exist

- [ ] **Step 2: Run git status**

Run: `git status`
Expected: Clean working tree (all changes committed)

- [ ] **Step 3: Run git log**

Run: `git log --oneline -30`
Expected: All 24+ commits visible

---

**Total Tasks:** 25
**Total Commits:** 25
**Estimated Time:** 2-3 hours with subagents, 4-6 hours without