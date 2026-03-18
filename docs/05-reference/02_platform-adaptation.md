# Platform Adaptation

This reference document explains how to adapt AI workflow frameworks for different AI coding platforms. Each platform has unique implementation patterns, capabilities, and limitations.

## Prerequisites

Before reading this document, you should understand:
- [What an AI Workflow Framework is](../01-foundations/what-is-ai-workflow-framework.md)
- [Core Components](../02-core-components/README.md) - Skills, agents, and hooks
- [Skills and Commands](../02-core-components/skills-and-commands.md) - Workflow definitions

---

## Claude Code Implementation

Claude Code provides native support for AI workflow frameworks through its skills system and hook configuration.

### Skills Directory Structure

Claude Code looks for skills in the `.claude/skills/` directory:

```
.claude/
├── skills/
│   ├── brainstorm.md
│   ├── plan.md
│   ├── execute.md
│   └── verify.md
├── agents/
│   ├── code-reviewer.md
│   └── test-engineer.md
└── hooks/
    └── hooks.json
```

Each skill is a markdown file with YAML frontmatter:

```markdown
---
name: brainstorm
description: Generate ideas and explore solutions
triggers:
  - "brainstorm"
  - "explore ideas"
  - "generate options"
---

## Instructions

You are in brainstorming mode. Your goal is to generate multiple
potential solutions without committing to any single approach.

## Checklist

- [ ] Problem clearly defined
- [ ] Multiple solutions generated
- [ ] Trade-offs documented
- [ ] No premature decisions made
```

### Skill Tool Invocation

Claude Code uses the `Skill` tool to invoke skills by name:

```
When the user asks to brainstorm, invoke the Skill tool:
Skill name: "brainstorm"

The skill content becomes part of the AI's context, guiding behavior.
```

**Invocation pattern:**

```markdown
To activate a skill, reference it directly:

"Use the brainstorm skill to explore options for the authentication system."

The skill's instructions, checklists, and process flow become active.
```

### Available Tools

Claude Code provides these tools for framework operations:

| Tool | Purpose | Common Use |
|------|---------|------------|
| `Read` | Read file contents | Loading context files, reviewing code |
| `Write` | Create or overwrite files | Creating new files, initial writes |
| `Edit` | Modify existing files | Updating code, fixing issues |
| `Glob` | Find files by pattern | Locating files, discovering structure |
| `Grep` | Search file contents | Finding patterns, searching code |
| `Agent` | Dispatch subagents | Specialized task handling |

**Tool usage in skills:**

```markdown
## Instructions

1. Use the Read tool to load PROJECT.md for context
2. Use Glob to find all files matching "src/**/*.ts"
3. Use Grep to search for TODO comments
4. Use Edit to make targeted changes
5. Use Agent to dispatch specialized reviewers
```

### Hook Configuration

Claude Code hooks are configured in `hooks.json`:

```json
{
  "hooks": {
    "session-start": [
      {
        "name": "context-restoration",
        "script": "hooks/session-start/restore.sh",
        "description": "Restores project context from state files"
      }
    ],
    "pre-tool-use": [
      {
        "name": "git-safety",
        "script": "hooks/pre-tool-use/git-safety.sh",
        "description": "Prevents direct .git modifications"
      }
    ],
    "post-tool-use": [
      {
        "name": "auto-format",
        "script": "hooks/post-tool-use/format.sh",
        "description": "Auto-formats modified files"
      }
    ]
  }
}
```

**Hook execution flow:**

1. Session starts: `session-start` hooks run
2. Before each tool call: `pre-tool-use` hooks run
3. Tool executes
4. After each tool call: `post-tool-use` hooks run

---

## Gemini CLI Implementation

Gemini CLI uses an extension system with skill activation through the `activate_skill` tool.

### Extension Structure

Gemini CLI requires an extension manifest:

```
.gemini/
├── extension.json
├── GEMINI.md
├── skills/
│   └── brainstorm.md
└── config/
    └── settings.yaml
```

**Extension manifest (extension.json):**

```json
{
  "name": "workflow-framework",
  "version": "1.0.0",
  "description": "AI workflow framework for structured development",
  "skills": [
    {
      "name": "brainstorm",
      "trigger": "when user asks to brainstorm or explore ideas",
      "file": "skills/brainstorm.md"
    },
    {
      "name": "plan",
      "trigger": "when user asks to plan or create a plan",
      "file": "skills/plan.md"
    }
  ],
  "hooks": "config/settings.yaml"
}
```

### GEMINI.md File

The `GEMINI.md` file serves as the primary extension instructions file, similar to Claude Code's skills:

```markdown
# Workflow Framework Extension

## Overview

This extension provides structured workflow patterns for software development.

## Available Skills

- brainstorm: Generate ideas and explore solutions
- plan: Create structured implementation plans
- execute: Implement planned work
- verify: Validate completed work

## Usage

To activate a skill, use: activate_skill("skill-name")

Example: activate_skill("brainstorm")
```

### activate_skill Tool

Gemini CLI uses `activate_skill` to load skill context:

```markdown
To use a skill:

1. Call activate_skill with the skill name
2. The skill's instructions become part of context
3. Follow the skill's workflow

Example activation:

activate_skill("brainstorm")

This loads the brainstorm skill's instructions and checklists.
```

### Available Tools

Gemini CLI provides similar tools with some platform-specific differences:

| Tool | Purpose | Notes |
|------|---------|-------|
| `read_file` | Read file contents | Equivalent to Claude's Read |
| `write_file` | Create files | Equivalent to Claude's Write |
| `edit_file` | Modify files | Equivalent to Claude's Edit |
| `list_files` | Find files | Similar to Glob |
| `search_files` | Search contents | Similar to Grep |
| `run_command` | Execute shell | For running tests, builds |

### Configuration

Gemini CLI uses YAML for settings:

```yaml
# config/settings.yaml
framework:
  context_files:
    - PROJECT.md
    - STATE.md
    - PLAN.md

hooks:
  enabled: true
  timeout: 5000
  log_level: info
```

---

## Codex Implementation

Codex uses an AGENTS.md file for workflow definitions, with some limitations compared to Claude Code.

### Equivalent Patterns (AGENTS.md)

Codex uses `AGENTS.md` or `INSTRUCTIONS.md` for defining behaviors:

```
.codex/
├── AGENTS.md
├── instructions/
│   ├── brainstorm.md
│   └── plan.md
└── tools/
    └── validate.py
```

**AGENTS.md example:**

```markdown
# Workflow Agents

## Brainstorm Agent

When asked to brainstorm or explore ideas:

1. Do NOT commit to any single solution
2. Generate at least 3 different approaches
3. Document trade-offs for each
4. Ask clarifying questions before diving deep

## Plan Agent

When asked to plan or create an implementation plan:

1. Read PROJECT.md for context
2. Identify all affected components
3. Create ordered task list with dependencies
4. Include verification commands for each task
```

### Limitations Compared to Claude Code

| Feature | Claude Code | Codex | Workaround |
|---------|-------------|-------|------------|
| Skill invocation | Automatic via Skill tool | Manual activation required | Use explicit instructions |
| Hook system | Native hooks.json | Limited/None | Use external scripts |
| Subagent dispatch | Agent tool available | Limited agent support | Use single-context workflows |
| Context files | Native support | Manual loading required | Include in AGENTS.md |

### Workarounds for Codex Limitations

**Skill activation workaround:**

Since Codex lacks automatic skill activation, use explicit instruction patterns:

```markdown
# In AGENTS.md

## Workflow Activation

When the user mentions any workflow name (brainstorm, plan, execute, verify):

1. Read the corresponding file from .codex/instructions/{workflow}.md
2. Follow those instructions exclusively for that task
3. Complete all checklist items before finishing
```

**Hook workaround:**

Use external scripts for validation:

```bash
#!/bin/bash
# scripts/pre-commit-validate.sh

# Run before commits to enforce workflow patterns
npm run validate-context
npm run check-state-freshness
```

---

## OpenCode Implementation

OpenCode provides a plugin-based architecture for framework extensions.

### Installation Instructions

1. Create the framework directory structure:

```bash
mkdir -p .opencode/skills
mkdir -p .opencode/hooks
mkdir -p .opencode/agents
```

2. Create the extension manifest:

```bash
touch .opencode/extension.yaml
```

3. Configure the extension:

```yaml
# .opencode/extension.yaml
name: workflow-framework
version: 1.0.0
entrypoint: skills/

skills:
  - name: brainstorm
    file: skills/brainstorm.md
    trigger: "brainstorm|explore ideas|generate options"

  - name: plan
    file: skills/plan.md
    trigger: "plan|create plan|implementation plan"

hooks:
  session_start: hooks/session-start.sh
  pre_action: hooks/pre-action.sh
  post_action: hooks/post-action.sh
```

### Configuration Format

OpenCode uses YAML with the following structure:

```yaml
# .opencode/config.yaml
framework:
  enabled: true

  context:
    project_file: PROJECT.md
    state_file: STATE.md
    plan_file: PLAN.md

  validation:
    require_context: true
    check_state_freshness: true
    max_state_age_hours: 24

  agents:
    - name: code-reviewer
      file: agents/code-reviewer.md
      triggers:
        - "review code"
        - "code review"

    - name: test-engineer
      file: agents/test-engineer.md
      triggers:
        - "write tests"
        - "test coverage"
```

---

## Cursor Plugin Implementation

Cursor uses `.cursorrules` files for defining framework behaviors.

### Configuration (.cursorrules)

The `.cursorrules` file in the project root defines workflow behaviors:

```markdown
# .cursorrules

## Workflow Framework

### Context Loading

Always read these files at session start:
- PROJECT.md - Vision and scope
- STATE.md - Current progress
- PLAN.md - Active tasks

### Skill Activation

When user asks to brainstorm:
- Follow patterns in .cursor/skills/brainstorm.md
- Generate multiple options before deciding
- Document trade-offs

When user asks to plan:
- Follow patterns in .cursor/skills/plan.md
- Create ordered task list
- Define verification for each task

### Code Review Behavior

When reviewing code:
- Check for test coverage
- Verify against PROJECT.md constraints
- Flag security concerns
- Suggest improvements with rationale
```

### Integration Points

Cursor integrates framework concepts through:

| Integration | Implementation |
|-------------|----------------|
| Context files | Auto-loaded via .cursorrules |
| Skills | .cursor/skills/ directory |
| Agents | Defined in .cursorrules behaviors |
| Hooks | Limited to editor events |

**Directory structure:**

```
.cursor/
├── rules/
│   └── workflow.md
├── skills/
│   ├── brainstorm.md
│   └── plan.md
└── prompts/
    └── code-review.md
```

**Rule file example:**

```markdown
# .cursor/rules/workflow.md

## Session Start

1. Read PROJECT.md, STATE.md, PLAN.md
2. Display current milestone from ROADMAP.md
3. Show any blockers from STATE.md

## Before File Changes

1. Check if file is in allowed paths
2. Verify no .git directory modification
3. Run relevant tests after changes
```

---

## Cross-Platform Design Patterns

For frameworks targeting multiple platforms, use an abstraction approach.

### Platform Abstraction Approach

Design a shared core with platform-specific adapters:

```
framework/
├── core/
│   ├── skills/
│   │   ├── brainstorm.core.md
│   │   └── plan.core.md
│   ├── agents/
│   │   └── code-reviewer.core.md
│   └── hooks/
│       └── common.sh
├── platforms/
│   ├── claude-code/
│   │   ├── adapter.py
│   │   └── templates/
│   ├── gemini/
│   │   ├── adapter.py
│   │   └── templates/
│   └── cursor/
│       ├── adapter.py
│       └── templates/
└── build.py
```

### Shared Core Logic

Core files contain platform-agnostic content:

```markdown
# core/skills/brainstorm.core.md

## Purpose
Generate multiple potential solutions without premature commitment.

## Instructions
1. Understand the problem completely before generating solutions
2. Produce at least 3 distinct approaches
3. Document trade-offs for each option
4. Avoid selecting a solution during brainstorming
5. Save results to STATE.md

## Checklist
- [ ] Problem clearly stated
- [ ] 3+ solutions generated
- [ ] Trade-offs documented
- [ ] No premature decisions
```

### Adapter Pattern for Platform-Specific Features

Adapters transform core content to platform format:

```python
# platforms/claude-code/adapter.py

class ClaudeCodeAdapter:
    """Converts core framework to Claude Code format."""

    SKILL_FRONTMATTER = """
---
name: {name}
description: {description}
triggers:
{triggers}
---
"""

    def convert_skill(self, core_skill: dict) -> str:
        """Convert core skill to Claude Code format."""
        triggers_yaml = "\n".join(
            f'  - "{t}"' for t in core_skill["triggers"]
        )

        frontmatter = self.SKILL_FRONTMATTER.format(
            name=core_skill["name"],
            description=core_skill["description"],
            triggers=triggers_yaml
        )

        return frontmatter + core_skill["content"]

    def convert_hooks(self, core_hooks: dict) -> dict:
        """Convert hook configuration to Claude Code format."""
        return {
            "hooks": {
                "session-start": core_hooks.get("on_start", []),
                "pre-tool-use": core_hooks.get("before_action", []),
                "post-tool-use": core_hooks.get("after_action", [])
            }
        }
```

```python
# platforms/gemini/adapter.py

class GeminiAdapter:
    """Converts core framework to Gemini CLI format."""

    def convert_skill(self, core_skill: dict) -> dict:
        """Convert core skill to Gemini extension format."""
        return {
            "name": core_skill["name"],
            "trigger": self._build_trigger(core_skill["triggers"]),
            "file": f"skills/{core_skill['name']}.md"
        }

    def convert_hooks(self, core_hooks: dict) -> str:
        """Convert hooks to Gemini YAML format."""
        import yaml
        return yaml.dump({
            "hooks": {
                "enabled": True,
                "session_start": core_hooks.get("on_start", []),
                "pre_action": core_hooks.get("before_action", []),
                "post_action": core_hooks.get("after_action", [])
            }
        })
```

### Conditional Feature Detection

Handle platform-specific capabilities gracefully:

```python
# core/shared/feature_detection.py

class PlatformCapabilities:
    """Detect and adapt to platform capabilities."""

    def __init__(self, platform: str):
        self.platform = platform
        self._capabilities = self._detect_capabilities()

    def _detect_capabilities(self) -> dict:
        """Define platform capabilities."""
        capabilities = {
            "claude-code": {
                "skills": True,
                "hooks": True,
                "subagents": True,
                "auto_skill_activation": True,
            },
            "gemini": {
                "skills": True,
                "hooks": True,
                "subagents": False,
                "auto_skill_activation": False,
            },
            "codex": {
                "skills": False,  # Uses AGENTS.md
                "hooks": False,
                "subagents": False,
                "auto_skill_activation": False,
            },
            "cursor": {
                "skills": True,
                "hooks": False,
                "subagents": False,
                "auto_skill_activation": False,
            }
        }
        return capabilities.get(self.platform, {})

    def has_feature(self, feature: str) -> bool:
        """Check if platform supports a feature."""
        return self._capabilities.get(feature, False)

    def get_workaround(self, feature: str) -> str:
        """Get workaround for missing feature."""
        workarounds = {
            "subagents": "Use sequential execution in single context",
            "hooks": "Use external scripts or pre-commit hooks",
            "auto_skill_activation": "Include skill instructions in AGENTS.md",
        }
        return workarounds.get(feature, "No workaround available")
```

---

## Platform-Specific Limitations and Workarounds

### What Works Differently on Each Platform

| Feature | Claude Code | Gemini | Codex | Cursor |
|---------|-------------|--------|-------|--------|
| Native skills | Full | Partial | Limited | Partial |
| Hook system | Full | Partial | None | None |
| Subagents | Full | Limited | None | None |
| Auto activation | Yes | Manual | Manual | Manual |
| Context loading | Auto | Manual | Manual | Semi-auto |

### Handling Missing Features

**Missing subagent support:**

Use sequential execution in single context:

```markdown
# For platforms without subagent support

## Sequential Review Process

Instead of dispatching multiple agents in parallel:

1. Execute code review skill first
2. Then execute security review skill
3. Then execute test coverage check
4. Aggregate results manually
```

**Missing hook system:**

Use external automation:

```yaml
# .github/workflows/framework-hooks.yml
name: Framework Hooks

on:
  push:
    paths:
      - 'src/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run framework validation
        run: ./scripts/validate-state.sh
      - name: Check context freshness
        run: ./scripts/check-context.sh
```

**Missing auto-activation:**

Include skill triggers in main instructions:

```markdown
# AGENTS.md (for Codex)

## Skill Activation

When user requests contain keywords:

- "brainstorm" or "explore ideas": Follow .codex/instructions/brainstorm.md
- "plan" or "create plan": Follow .codex/instructions/plan.md
- "execute" or "implement": Follow .codex/instructions/execute.md
- "verify" or "validate": Follow .codex/instructions/verify.md
```

---

## Platform Comparison Table

This comprehensive comparison helps you choose the right platform and understand capability differences.

### Feature Comparison Matrix

| Feature | Claude Code | Gemini CLI | Codex | Cursor | OpenCode |
|---------|-------------|------------|-------|--------|----------|
| **Skills System** | Full native | Extension | AGENTS.md | .cursorrules | Plugin |
| **Skill Activation** | Automatic | Manual | Manual | Semi-auto | Configurable |
| **Hook System** | Full JSON | Partial YAML | None | None | Full YAML |
| **Subagent Support** | Full | Limited | None | None | Limited |
| **Context Files** | Auto-load | Manual | Manual | Semi-auto | Manual |
| **Tool Access** | Full | Subset | Subset | Subset | Configurable |
| **MCP Integration** | Yes | Yes | No | No | Varies |
| **CLI Support** | Yes | Yes | Yes | No | Varies |

### Skill System Comparison

| Aspect | Claude Code | Gemini CLI | Codex | Cursor |
|--------|-------------|------------|-------|--------|
| **File Location** | `.claude/skills/` | `.gemini/skills/` | `.codex/instructions/` | `.cursor/skills/` |
| **Frontmatter** | YAML | YAML | None | Markdown |
| **Trigger Detection** | Skill tool | `activate_skill` | Keyword matching | Pattern matching |
| **Dependencies** | Supported | Supported | Manual | Manual |
| **Versioning** | Native | Extension version | Manual | Manual |

### Hook System Comparison

| Hook Type | Claude Code | Gemini CLI | Codex | Cursor |
|-----------|-------------|-------------|-------|--------|
| **Session Start** | Native | YAML config | None | None |
| **Pre-tool-use** | Native | Partial | None | None |
| **Post-tool-use** | Native | Partial | None | None |
| **Session End** | Native | Partial | None | None |
| **Custom Events** | Supported | Limited | None | None |

### Example: Hook Configuration Differences

**Claude Code hooks.json:**
```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "command": "${PLUGIN_ROOT}/hooks/session-start",
            "async": false
          }
        ]
      }
    ]
  }
}
```

**Gemini CLI settings.yaml:**
```yaml
hooks:
  session_start:
    - script: hooks/session-start.sh
      timeout: 5000
      enabled: true
```

**Cursor (no native hooks - uses external tools):**
```yaml
# Must use .github/workflows for automation
# Or pre-commit hooks
name: Framework Hooks
on: [push]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/validate-state.sh
```

---

## Platform Migration Guide

When moving a framework between platforms, follow these migration strategies.

### Migration Path Overview

```
Source Platform → Target Platform
     ↓                ↓
[Analyze Features] → [Map Capabilities]
     ↓                ↓
[Identify Gaps] → [Create Workarounds]
     ↓                ↓
[Test Migration] → [Document Differences]
```

### Claude Code to Gemini CLI

**Skill Migration:**
1. Move skills from `.claude/skills/` to `.gemini/skills/`
2. Create `extension.json` manifest file
3. Update trigger patterns for manual activation
4. Create `GEMINI.md` with skill overview

```json
// extension.json
{
  "name": "workflow-framework",
  "version": "1.0.0",
  "skills": [
    {
      "name": "brainstorm",
      "trigger": "when user asks to brainstorm",
      "file": "skills/brainstorm.md"
    }
  ]
}
```

**Hook Migration:**
- Convert `hooks.json` to YAML format
- Reduce hook complexity (Gemini has limited hook support)
- Consider external automation for missing hooks

**Agent Migration:**
- Gemini CLI lacks full subagent support
- Convert agents to sequential skill execution
- Use single-context workflows instead of parallel agents

### Gemini CLI to Claude Code

**Migration Steps:**
1. Create `.claude/skills/` directory
2. Convert extension.json skills to individual skill files
3. Add YAML frontmatter to each skill file
4. Create `hooks.json` from settings.yaml
5. Update skill triggers to automatic patterns

**Tool Differences:**
| Gemini Tool | Claude Code Equivalent |
|-------------|------------------------|
| `read_file` | `Read` |
| `write_file` | `Write` |
| `edit_file` | `Edit` |
| `list_files` | `Glob` |
| `search_files` | `Grep` |
| `run_command` | `Bash` |

### Codex to Claude Code

**Migration Steps:**
1. Extract sections from `AGENTS.md` into separate skill files
2. Create `.claude/skills/` directory structure
3. Add frontmatter to each extracted skill
4. Implement hooks that were previously manual scripts
5. Update instructions to use Skill tool invocation

**AGENTS.md Extraction Example:**

Before (Codex AGENTS.md):
```markdown
# Workflow Agents

## Brainstorm Agent
When asked to brainstorm:
1. Generate multiple solutions
2. Document trade-offs
3. Ask clarifying questions
```

After (Claude Code skill):
```markdown
---
name: brainstorm
description: Generate ideas and explore solutions
triggers:
  - "brainstorm"
  - "explore ideas"
---

# Brainstorm

## Instructions
1. Generate multiple solutions
2. Document trade-offs
3. Ask clarifying questions
```

### Cursor to Claude Code

**Migration Steps:**
1. Convert `.cursorrules` patterns to skill files
2. Move `.cursor/skills/` content to `.claude/skills/`
3. Create proper hooks.json for automation
4. Implement subagent patterns where Cursor used single-agent approaches
5. Update file references and paths

---

## Platform-Specific Implementation Details

### Claude Code Specifics

**Skill Invocation:**
```markdown
The Skill tool automatically loads skill content when triggered:

1. User message matches trigger pattern
2. Framework calls Skill tool with skill name
3. Skill instructions become part of context
4. AI follows skill workflow
```

**Available Tools:**
| Tool | Purpose |
|------|---------|
| `Read` | Read file contents |
| `Write` | Create new files |
| `Edit` | Modify existing files |
| `Glob` | Find files by pattern |
| `Grep` | Search file contents |
| `Bash` | Execute shell commands |
| `Agent` | Dispatch subagents |
| `WebFetch` | Fetch web content |
| `WebSearch` | Search the web |
| `NotebookEdit` | Edit Jupyter notebooks |
| `Task` | Create/update tasks |

**Context Restoration Pattern:**
```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "command": "cat PROJECT.md STATE.md ROADMAP.md"
          }
        ]
      }
    ]
  }
}
```

### Gemini CLI Specifics

**Extension Manifest Structure:**
```json
{
  "name": "workflow-framework",
  "version": "1.0.0",
  "description": "AI workflow framework",
  "skills": [
    {
      "name": "skill-name",
      "trigger": "activation condition",
      "file": "skills/skill-name.md"
    }
  ],
  "agents": [
    {
      "name": "agent-name",
      "trigger": "dispatch condition",
      "file": "agents/agent-name.md"
    }
  ],
  "hooks": "config/settings.yaml",
  "context_files": ["PROJECT.md", "STATE.md"]
}
```

**Manual Skill Activation:**
```markdown
Skills in Gemini CLI require explicit activation:

User: "Use the brainstorm skill to explore options"
AI: Invokes activate_skill("brainstorm")

The skill content is then loaded into context.
```

### Cursor Specifics

**.cursorrules Pattern:**
```markdown
# .cursorrules

## Context Files
Always read at session start:
- PROJECT.md - Vision and scope
- STATE.md - Current progress
- PLAN.md - Active tasks

## Skill Activation
When user says "brainstorm":
1. Read .cursor/skills/brainstorm.md
2. Follow workflow instructions
3. Generate multiple options

## Agent Behaviors
When reviewing code:
- Check for test coverage
- Verify against PROJECT.md constraints
- Flag security concerns
```

**Limitations Workarounds:**
1. No native hooks - use pre-commit hooks or CI/CD
2. No subagents - use sequential execution
3. Manual context loading - include in .cursorrules

### OpenCode Specifics

**Extension Configuration:**
```yaml
# .opencode/extension.yaml
name: workflow-framework
version: 1.0.0
entrypoint: skills/

skills:
  - name: brainstorm
    file: skills/brainstorm.md
    trigger: "brainstorm|explore ideas|generate options"

agents:
  - name: code-reviewer
    file: agents/code-reviewer.md
    triggers:
      - "review code"
      - "code review"

hooks:
  session_start: hooks/session-start.sh
  pre_action: hooks/pre-action.sh
  post_action: hooks/post-action.sh
```

**Configuration Management:**
```yaml
# .opencode/config.yaml
framework:
  enabled: true

  context:
    project_file: PROJECT.md
    state_file: STATE.md
    plan_file: PLAN.md

  validation:
    require_context: true
    check_state_freshness: true
    max_state_age_hours: 24
```

---

## Cross-Platform Compatibility Checklist

When developing frameworks for multiple platforms, verify:

### Core Features
- [ ] Skills defined in platform-agnostic format
- [ ] Triggers work across all target platforms
- [ ] Context files load correctly on each platform
- [ ] Instructions are platform-neutral

### Hooks and Automation
- [ ] Critical hooks have fallback implementations
- [ ] Pre-commit hooks cover essential validation
- [ ] CI/CD can replace missing platform hooks

### Agent Patterns
- [ ] Workflows work with single-agent fallback
- [ ] Sequential execution produces same results
- [ ] Parallel execution is optional, not required

### Testing
- [ ] Framework tested on all target platforms
- [ ] Edge cases covered for each platform
- [ ] Documentation includes platform-specific notes

---

## Summary

| Platform | Best For | Key Feature | Main Limitation |
|----------|----------|-------------|-----------------|
| Claude Code | Full framework support | Native skills + hooks | Platform-specific |
| Gemini CLI | Extension-based workflows | activate_skill tool | Manual activation |
| Codex | Basic workflow guidance | AGENTS.md pattern | Limited automation |
| Cursor | IDE-integrated workflows | .cursorrules | No hooks system |
| OpenCode | Plugin architecture | YAML configuration | Requires setup |

Choose platforms based on your framework complexity and automation needs. For cross-platform frameworks, design for the lowest common denominator and use adapters for platform-specific features.

---

## See Also

- [Integration Patterns](../03-advanced-patterns/04_integration-patterns.md) - CI/CD and external tool integration
- [Hooks](../02-core-components/03_hooks.md) - Hook configuration details
- [Troubleshooting](04_troubleshooting.md) - Platform-specific issues
- [Glossary](03_glossary.md) - Term definitions