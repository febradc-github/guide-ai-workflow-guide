# Platform Integration

This document covers strategies for deploying AI workflow frameworks across multiple AI coding platforms, including platform abstraction patterns, file format conversions, and installer architecture.

## Prerequisites

Before reading this document, you should understand:
- [What an AI Workflow Framework is](../01-foundations/02_what-is-ai-workflow-framework.md)
- [Core Concepts](../01-foundations/04_core-concepts.md) - Skills, agents, and hooks
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Workflow definitions
- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Platform-specific implementations

---

## Why Multi-Platform Support Matters

A well-designed AI workflow framework can run on multiple AI coding platforms, maximizing its reach and utility. Users may prefer different platforms for different reasons:

| Platform | Best For | Key Strength |
|----------|----------|--------------|
| Claude Code | Full framework support | Native skills + hooks + subagents |
| Gemini CLI | Extension-based workflows | Native skill activation tool |
| Codex | AGENTS.md workflows | Simple instruction patterns |
| Cursor | IDE-integrated workflows | .cursorrules integration |
| OpenCode | Plugin architecture | YAML-based configuration |

Supporting multiple platforms requires understanding their differences and implementing abstraction layers.

---

## Platform Comparison Matrix

### Feature Availability

| Feature | Claude Code | Gemini CLI | Codex | Cursor | OpenCode |
|---------|-------------|------------|-------|--------|----------|
| Skills directory | `.claude/skills/` | Extension manifest | AGENTS.md | `.cursor/skills/` | Plugin system |
| Skill invocation | `Skill` tool | `activate_skill` | Manual mentions | Context rules | Native skill tool |
| Agents | Full support | Limited | Limited | None | Via plugins |
| Subagents | `Task` tool | No equivalent | `spawn_agent` | None | Limited |
| Hooks | `hooks.json` | YAML config | None | Editor events | Plugin hooks |
| Auto-activation | Yes | Via extension | Via mentions | Via rules | Via plugin |
| Tool mapping | Native | Required | Required | Required | Required |

### File Format Comparison

| Platform | Skills Format | Agents Format | Hooks Format | Config Format |
|----------|---------------|---------------|--------------|---------------|
| Claude Code | Markdown + YAML frontmatter | Markdown + YAML frontmatter | `hooks.json` | `settings.json` |
| Gemini CLI | Markdown in extension | Markdown | `settings.yaml` | `extension.json` |
| Codex | Markdown with skill adapter | Markdown with role header | None | `config.toml` |
| Cursor | `.cursorrules` directives | None | None | `.cursorrules` |
| OpenCode | Markdown + YAML | Markdown + YAML | Plugin hooks | `opencode.json` |

---

## Tool Name Mapping

Different platforms use different tool names for equivalent operations. When porting frameworks, you must translate tool references.

### Claude Code to Gemini CLI

| Claude Code | Gemini CLI | Notes |
|-------------|------------|-------|
| `Read` | `read_file` | File reading |
| `Write` | `write_file` | File creation |
| `Edit` | `replace` | File modification |
| `Bash` | `run_shell_command` | Shell execution |
| `Grep` | `search_file_content` | Content search |
| `Glob` | `glob` | File pattern matching |
| `TodoWrite` | `write_todos` | Task tracking |
| `Skill` | `activate_skill` | Skill invocation |
| `WebSearch` | `google_web_search` | Web search |
| `WebFetch` | `web_fetch` | Web content fetch |
| `Task` | No equivalent | Gemini has no subagent support |

**Implementation Pattern:**

```javascript
const claudeToGeminiTools = {
  Read: 'read_file',
  Write: 'write_file',
  Edit: 'replace',
  Bash: 'run_shell_command',
  Grep: 'search_file_content',
  Glob: 'glob',
  TodoWrite: 'write_todos',
  WebSearch: 'google_web_search',
  WebFetch: 'web_fetch',
};

function convertToolName(claudeTool) {
  return claudeToGeminiTools[claudeTool] || claudeTool.toLowerCase();
}
```

### Claude Code to Codex

| Claude Code | Codex | Notes |
|-------------|-------|-------|
| `Read` | `read` | File reading |
| `Write` | `write` | File creation |
| `Edit` | `edit` | File modification |
| `Bash` | `execute` | Shell execution |
| `Grep` | `search` | Content search |
| `Glob` | `search` | Pattern matching (via search) |
| `TodoWrite` | `todo` | Task tracking |
| `Task` | `spawn_agent` | Subagent dispatch |
| `AskUserQuestion` | `request_user_input` | User input |
| `Skill` | `@mention` syntax | Skill invocation |

**Implementation Pattern:**

```javascript
const claudeToCodexTools = {
  Read: 'read',
  Write: 'write',
  Edit: 'edit',
  Bash: 'execute',
  Grep: 'search',
  Glob: 'search',
  TodoWrite: 'todo',
  Task: 'spawn_agent',
  AskUserQuestion: 'request_user_input',
};
```

### Claude Code to OpenCode

| Claude Code | OpenCode | Notes |
|-------------|----------|-------|
| `Read` | `read` | Lowercase |
| `Write` | `write` | Lowercase |
| `Edit` | `edit` | Lowercase |
| `Bash` | `bash` | Lowercase |
| `AskUserQuestion` | `question` | Renamed tool |
| `TodoWrite` | `todowrite` | Lowercase compound |
| `Skill` | `skill` | Native skill tool |
| `Task` | `@mention` | Subagent syntax |

**Implementation Pattern:**

```javascript
const claudeToOpencodeTools = {
  AskUserQuestion: 'question',
  TodoWrite: 'todowrite',
  WebFetch: 'webfetch',
  WebSearch: 'websearch',
};

function convertToOpencode(claudeTool) {
  if (claudeToOpencodeTools[claudeTool]) {
    return claudeToOpencodeTools[claudeTool];
  }
  // MCP tools keep their format
  if (claudeTool.startsWith('mcp__')) {
    return claudeTool;
  }
  // Default: lowercase
  return claudeTool.toLowerCase();
}
```

### Claude Code to GitHub Copilot

| Claude Code | GitHub Copilot | Notes |
|-------------|----------------|-------|
| `Read` | `read` | File reading |
| `Write` | `edit` | File creation/modification |
| `Edit` | `edit` | File modification |
| `Bash` | `execute` | Shell execution |
| `Grep` | `search` | Content search |
| `Glob` | `search` | Pattern matching |
| `Task` | `agent` | Subagent dispatch |
| `WebSearch` | `web` | Web search |
| `WebFetch` | `web` | Web content |
| `TodoWrite` | `todo` | Task tracking |
| `AskUserQuestion` | `ask_user` | User input |
| `Skill` | `skill` | Skill invocation |

**MCP Tool Mapping:**

```javascript
function convertToCopilot(claudeTool) {
  // MCP context7 tools get special prefix
  if (claudeTool.startsWith('mcp__context7__')) {
    return 'io.github.upstash/context7/' + claudeTool.slice('mcp__context7__'.length);
  }
  return claudeToCopilotTools[claudeTool] || claudeTool.toLowerCase();
}
```

---

## Platform-Specific File Formats

### Claude Code Format

Claude Code uses markdown files with YAML frontmatter in a `.claude/` directory.

**Directory Structure:**

```
.claude/
├── skills/
│   └── brainstorming/
│       └── SKILL.md
├── agents/
│   └── code-reviewer.md
├── commands/
│   └── feature.md
├── hooks/
│   └── hooks.json
└── settings.json
```

**Skill File (SKILL.md):**

```markdown
---
name: brainstorming
description: Explore requirements through structured questions
allowed-tools:
  - Read
  - Glob
  - Grep
  - AskUserQuestion
---

## Instructions

1. Understand the problem before proposing solutions
2. Generate at least 3 distinct approaches
3. Document trade-offs for each

## Checklist

- [ ] Problem clearly stated
- [ ] 3+ solutions generated
- [ ] Trade-offs documented
```

**Agent File:**

```markdown
---
name: code-reviewer
description: Reviews code for quality and security
tools: Read, Grep, Glob
color: blue
---

## Instructions

You are a code reviewer. Analyze code for:
- Security vulnerabilities
- Performance issues
- Code style violations
```

**Hooks Configuration (hooks.json):**

```json
{
  "hooks": {
    "session-start": [
      {
        "name": "restore-context",
        "script": "hooks/session-start/restore.sh"
      }
    ],
    "pre-tool-use": [
      {
        "name": "git-safety",
        "script": "hooks/pre-tool-use/git-safety.sh",
        "timeout": 5000
      }
    ],
    "post-tool-use": [
      {
        "name": "auto-format",
        "script": "hooks/post-tool-use/format.sh"
      }
    ]
  }
}
```

### Gemini CLI Format

Gemini CLI uses an extension system with an `extension.json` manifest.

**Directory Structure:**

```
.gemini/
├── extension.json
├── GEMINI.md
├── skills/
│   └── brainstorming.md
├── agents/
│   └── code-reviewer.md
└── config/
    └── settings.yaml
```

**Extension Manifest (extension.json):**

```json
{
  "name": "workflow-framework",
  "version": "1.0.0",
  "description": "AI workflow framework for structured development",
  "skills": [
    {
      "name": "brainstorming",
      "trigger": "when user asks to brainstorm or explore ideas",
      "file": "skills/brainstorming.md"
    }
  ],
  "hooks": "config/settings.yaml"
}
```

**GEMINI.md (Primary Extension File):**

```markdown
# Workflow Framework Extension

## Overview

This extension provides structured workflow patterns for software development.

## Available Skills

- brainstorming: Generate ideas and explore solutions
- planning: Create structured implementation plans
- execution: Implement planned work
- verification: Validate completed work

## Usage

To activate a skill, use: activate_skill("skill-name")

Example: activate_skill("brainstorming")
```

**Settings (settings.yaml):**

```yaml
framework:
  context_files:
    - PROJECT.md
    - STATE.md

hooks:
  enabled: true
  timeout: 5000
  log_level: info
```

### Codex Format

Codex uses AGENTS.md for workflow definitions and TOML for configuration.

**Directory Structure:**

```
.codex/
├── AGENTS.md
├── config.toml
├── instructions/
│   └── brainstorming.md
└── agents/
    └── gsd-planner.toml
```

**Skill File with Adapter:**

```markdown
---
name: "brainstorming"
description: "Explore requirements through structured questions"
metadata:
  short-description: "Generate ideas and explore solutions"
---

<codex_skill_adapter>
## A. Skill Invocation
- This skill is invoked by mentioning `$brainstorming`.
- Treat all user text after `$brainstorming` as `{{GSD_ARGS}}`.
- If no arguments are present, treat `{{GSD_ARGS}}` as empty.

## B. AskUserQuestion Mapping
GSD workflows use `AskUserQuestion` (Claude Code). Map to Codex `request_user_input`:
- `header` -> `header`
- `question` -> `question`
- Options as `"Label" — description` -> `{label: "Label", description: "description"}`

## C. Task() to spawn_agent Mapping
- `Task(subagent_type="X", prompt="Y")` -> `spawn_agent(agent_type="X", message="Y")`
</codex_skill_adapter>

## Instructions

1. Understand the problem before proposing solutions
2. Generate at least 3 distinct approaches
3. Document trade-offs for each
```

**Agent Configuration (config.toml):**

```toml
# GSD Agent Configuration
[agents.gsd-planner]
description = "Planning agent for structured development"
config_file = "agents/gsd-planner.toml"

# Per-agent TOML (agents/gsd-planner.toml)
sandbox_mode = "workspace-write"
developer_instructions = '''
You are a planning agent. Create detailed implementation plans.
'''
```

### OpenCode Format

OpenCode uses a plugin system with YAML or JSON configuration.

**Directory Structure:**

```
.opencode/
├── opencode.json
├── skills/
│   └── brainstorming/
│       └── SKILL.md
└── agents/
    └── code-reviewer.md
```

**Configuration (opencode.json):**

```json
{
  "plugin": ["workflow-framework@git+https://github.com/org/framework.git"]
}
```

**Plugin Manifest (extension.yaml):**

```yaml
name: workflow-framework
version: 1.0.0
entrypoint: skills/

skills:
  - name: brainstorming
    file: skills/brainstorming/SKILL.md
    trigger: "brainstorm|explore ideas|generate options"

agents:
  - name: code-reviewer
    file: agents/code-reviewer.md
    triggers:
      - "review code"
      - "code review"
```

**Skill Invocation:**

OpenCode provides a native `skill` tool:

```
use skill tool to list skills
use skill tool to load brainstorming
```

### Cursor Format

Cursor uses `.cursorrules` files for framework behaviors.

**Directory Structure:**

```
.cursor/
├── rules/
│   └── workflow.md
├── skills/
│   └── brainstorming.md
└── prompts/
    └── code-review.md

.cursorrules
```

**Main Rules File (.cursorrules):**

```markdown
# Workflow Framework

## Context Loading

Always read these files at session start:
- PROJECT.md - Vision and scope
- STATE.md - Current progress
- PLAN.md - Active tasks

## Skill Activation

When user asks to brainstorm:
- Follow patterns in .cursor/skills/brainstorming.md
- Generate multiple options before deciding
- Document trade-offs

When user asks to plan:
- Follow patterns in .cursor/skills/plan.md
- Create ordered task list
- Define verification for each task
```

---

## Hook Event Name Mapping

Different platforms expose different hook events. Here is how events map across platforms.

| Event Type | Claude Code | Gemini CLI | Codex | OpenCode |
|------------|-------------|------------|-------|----------|
| Session start | `session-start` | `session_start` | None | `on_start` |
| Before tool use | `pre-tool-use` | `pre_action` | None | `pre_action` |
| After tool use | `post-tool-use` | `post_action` | None | `post_action` |
| Session end | `session-end` | `session_end` | None | `on_end` |
| Before commit | `pre-commit` | None | None | `pre_commit` |

**Claude Code Hooks:**

```json
{
  "hooks": {
    "session-start": [...],
    "pre-tool-use": [...],
    "post-tool-use": [...],
    "session-end": [...]
  }
}
```

**Gemini CLI Hooks:**

```yaml
hooks:
  session_start:
    - script: scripts/on-start.sh
  pre_action:
    - script: scripts/pre-action.sh
  post_action:
    - script: scripts/post-action.sh
```

**OpenCode Hooks:**

```yaml
hooks:
  session_start: hooks/session-start.sh
  pre_action: hooks/pre-action.sh
  post_action: hooks/post-action.sh
```

---

## Installer Architecture Patterns

When building cross-platform frameworks, you need an installer that handles platform-specific setup. This section covers patterns from production frameworks like Get Shit Done (GSD).

### Runtime Detection

An installer must detect which platform it is installing for:

```javascript
// Parse command-line arguments for platform selection
const args = process.argv.slice(2);
const hasClaude = args.includes('--claude');
const hasGemini = args.includes('--gemini');
const hasCodex = args.includes('--codex');
const hasOpenCode = args.includes('--opencode');
const hasCopilot = args.includes('--copilot');
const hasAll = args.includes('--all');

let selectedRuntimes = [];
if (hasAll) {
  selectedRuntimes = ['claude', 'gemini', 'codex', 'opencode', 'copilot'];
} else {
  if (hasClaude) selectedRuntimes.push('claude');
  if (hasGemini) selectedRuntimes.push('gemini');
  if (hasCodex) selectedRuntimes.push('codex');
  if (hasOpenCode) selectedRuntimes.push('opencode');
  if (hasCopilot) selectedRuntimes.push('copilot');
}
```

### Config Directory Resolution

Each platform stores configuration in different locations:

```javascript
function getGlobalDir(runtime, explicitDir = null) {
  // Check for explicit config directory override
  if (explicitDir) {
    return expandTilde(explicitDir);
  }

  switch (runtime) {
    case 'opencode':
      // OpenCode follows XDG Base Directory spec
      if (process.env.OPENCODE_CONFIG_DIR) {
        return expandTilde(process.env.OPENCODE_CONFIG_DIR);
      }
      if (process.env.XDG_CONFIG_HOME) {
        return path.join(expandTilde(process.env.XDG_CONFIG_HOME), 'opencode');
      }
      return path.join(os.homedir(), '.config', 'opencode');

    case 'gemini':
      if (process.env.GEMINI_CONFIG_DIR) {
        return expandTilde(process.env.GEMINI_CONFIG_DIR);
      }
      return path.join(os.homedir(), '.gemini');

    case 'codex':
      if (process.env.CODEX_HOME) {
        return expandTilde(process.env.CODEX_HOME);
      }
      return path.join(os.homedir(), '.codex');

    case 'copilot':
      if (process.env.COPILOT_CONFIG_DIR) {
        return expandTilde(process.env.COPILOT_CONFIG_DIR);
      }
      return path.join(os.homedir(), '.copilot');

    default: // claude
      if (process.env.CLAUDE_CONFIG_DIR) {
        return expandTilde(process.env.CLAUDE_CONFIG_DIR);
      }
      return path.join(os.homedir(), '.claude');
  }
}
```

### Content Conversion Pipeline

Installers transform source files to platform-specific formats:

```javascript
// Convert Claude Code skill to platform format
function convertSkill(content, targetPlatform, skillName, isGlobal = false) {
  switch (targetPlatform) {
    case 'gemini':
      return convertClaudeToGeminiSkill(content, skillName);

    case 'codex':
      return convertClaudeCommandToCodexSkill(content, skillName);

    case 'opencode':
      // OpenCode uses same format as Claude Code
      return content;

    case 'copilot':
      return convertClaudeCommandToCopilotSkill(content, skillName, isGlobal);

    default:
      return content;
  }
}

// Convert Claude Code agent to platform format
function convertAgent(content, targetPlatform, isGlobal = false) {
  switch (targetPlatform) {
    case 'gemini':
      return convertClaudeAgentToGeminiAgent(content);

    case 'codex':
      return convertClaudeAgentToCodexAgent(content);

    case 'copilot':
      return convertClaudeAgentToCopilotAgent(content, isGlobal);

    default:
      return content;
  }
}
```

### Path Replacement

Content often contains platform-specific paths that need replacement:

```javascript
// Claude Code paths to target platform paths
function convertPaths(content, targetPlatform, isGlobal = false) {
  let converted = content;

  switch (targetPlatform) {
    case 'copilot':
      if (isGlobal) {
        converted = converted.replace(/\$HOME\/\.claude\//g, '$HOME/.copilot/');
        converted = converted.replace(/~\/\.claude\//g, '~/.copilot/');
      } else {
        converted = converted.replace(/\$HOME\/\.claude\//g, '.github/');
        converted = converted.replace(/~\/\.claude\//g, '.github/');
      }
      converted = converted.replace(/\.\/\.claude\//g, './.github/');
      converted = converted.replace(/\.claude\//g, '.github/');
      break;

    case 'gemini':
      if (isGlobal) {
        converted = converted.replace(/\$HOME\/\.claude\//g, '$HOME/.gemini/');
        converted = converted.replace(/~\/\.claude\//g, '~/.gemini/');
      } else {
        converted = converted.replace(/\$HOME\/\.claude\//g, '.gemini/');
        converted = converted.replace(/~\/\.claude\//g, '.gemini/');
      }
      break;

    // Add other platforms as needed
  }

  return converted;
}
```

### Symlink vs Copy Strategy

Different platforms require different installation strategies:

**Claude Code (Symlink):**

```bash
# Clone repository
git clone https://github.com/org/framework.git ~/.claude/framework

# Create skills symlink
ln -s ~/.claude/framework/skills ~/.claude/skills/framework
```

**Codex (Symlink):**

```bash
# Clone repository
git clone https://github.com/org/framework.git ~/.codex/framework

# Create skills symlink
mkdir -p ~/.agents/skills
ln -s ~/.codex/framework/skills ~/.agents/skills/framework
```

**OpenCode (Plugin):**

```json
{
  "plugin": ["framework@git+https://github.com/org/framework.git"]
}
```

### Idempotent Updates

Installers should handle repeated runs gracefully:

```javascript
// Merge GSD configuration into existing config
function mergeCodexConfig(configPath, gsdBlock) {
  const GSD_MARKER = '# GSD Agent Configuration — managed by installer';

  // Case 1: No config.toml — create fresh
  if (!fs.existsSync(configPath)) {
    fs.writeFileSync(configPath, gsdBlock + '\n');
    return;
  }

  const existing = fs.readFileSync(configPath, 'utf8');
  const markerIndex = existing.indexOf(GSD_MARKER);

  // Case 2: Has GSD marker — replace the block
  if (markerIndex !== -1) {
    const before = existing.substring(0, markerIndex).trimEnd();
    fs.writeFileSync(configPath, before + '\n\n' + gsdBlock + '\n');
    return;
  }

  // Case 3: No marker — append GSD block
  fs.writeFileSync(configPath, existing.trimEnd() + '\n\n' + gsdBlock + '\n');
}
```

---

## Multi-Platform Deployment Strategies

### Strategy 1: Single Source with Adapters

Maintain one canonical source and generate platform-specific outputs:

```
framework/
├── core/                    # Platform-agnostic definitions
│   ├── skills/
│   │   ├── brainstorming.core.md
│   │   └── planning.core.md
│   └── agents/
│       └── code-reviewer.core.md
├── platforms/
│   ├── claude-code/
│   │   └── adapter.js
│   ├── gemini/
│   │   └── adapter.js
│   └── codex/
│       └── adapter.js
└── build.js                # Generates platform outputs
```

**Build script:**

```javascript
// build.js
const platforms = ['claude-code', 'gemini', 'codex'];

for (const platform of platforms) {
  const adapter = require(`./platforms/${platform}/adapter.js`);

  // Convert skills
  for (const skill of coreSkills) {
    const output = adapter.convertSkill(skill);
    fs.writeFileSync(`dist/${platform}/skills/${skill.name}.md`, output);
  }

  // Convert agents
  for (const agent of coreAgents) {
    const output = adapter.convertAgent(agent);
    fs.writeFileSync(`dist/${platform}/agents/${agent.name}.md`, output);
  }
}
```

### Strategy 2: Platform-Native Branches

Maintain separate branches for each platform:

```
main                    # Claude Code (primary)
├── gemini-branch       # Gemini CLI adaptations
├── codex-branch        # Codex adaptations
└── opencode-branch     # OpenCode adaptations
```

Use merge workflows to keep platforms synchronized with core changes.

### Strategy 3: Symlinked Core with Platform Overlays

Share core files via symlinks, overlay platform-specific files:

```
.claude/
├── skills/
│   └── brainstorming -> ../../core/skills/brainstorming
├── agents/
│   └── code-reviewer -> ../../core/agents/code-reviewer
└── hooks/
    └── hooks.json      # Platform-specific

.gemini/
├── skills/
│   └── brainstorming -> ../../core/skills/brainstorming
├── GEMINI.md           # Platform-specific manifest
└── config/
    └── settings.yaml   # Platform-specific
```

---

## Platform Capabilities Detection

When running on unknown platforms, detect capabilities to adapt behavior:

```javascript
class PlatformCapabilities {
  constructor(platform) {
    this.platform = platform;
    this._capabilities = this._detectCapabilities();
  }

  _detectCapabilities() {
    const capabilities = {
      'claude-code': {
        skills: true,
        hooks: true,
        subagents: true,
        autoSkillActivation: true,
        toolMapping: 'native',
      },
      'gemini': {
        skills: true,
        hooks: true,
        subagents: false,
        autoSkillActivation: false,
        toolMapping: 'required',
      },
      'codex': {
        skills: false,      // Uses AGENTS.md pattern
        hooks: false,
        subagents: true,     // spawn_agent available
        autoSkillActivation: false,
        toolMapping: 'required',
      },
      'cursor': {
        skills: true,
        hooks: false,
        subagents: false,
        autoSkillActivation: false,
        toolMapping: 'required',
      },
      'opencode': {
        skills: true,
        hooks: true,
        subagents: false,
        autoSkillActivation: true,
        toolMapping: 'required',
      },
    };
    return capabilities[this.platform] || {};
  }

  hasFeature(feature) {
    return this._capabilities[feature] || false;
  }

  getWorkaround(feature) {
    const workarounds = {
      subagents: 'Use sequential execution in single context',
      hooks: 'Use external scripts or pre-commit hooks',
      autoSkillActivation: 'Include skill triggers in main instructions',
    };
    return workarounds[feature] || 'No workaround available';
  }
}
```

---

## Key Takeaways

1. **Tool names differ across platforms** - Always map tool references when porting frameworks
2. **File formats vary** - Understand each platform's expected structure
3. **Hook events are platform-specific** - Map events carefully for cross-platform support
4. **Installers handle complexity** - Build robust installers that detect platforms and convert content
5. **Test on all target platforms** - Verify tool mapping and file generation for each platform

---

## See Also

- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Detailed platform setup guides
- [Integration Patterns](04_integration-patterns.md) - CI/CD integration
- [Testing Your Framework](../04-implementation-guide/05_testing-your-framework.md) - Cross-platform testing
- [Glossary](../05-reference/03_glossary.md) - Term definitions