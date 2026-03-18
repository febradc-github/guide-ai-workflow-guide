# Production Patterns

This document covers patterns for distributing, deploying, and maintaining AI workflow frameworks in production environments.

## Prerequisites

Before reading this document, you should understand:
- [Core Concepts](../01-foundations/core-concepts.md) - Framework fundamentals
- [Anatomy of a Framework](../01-foundations/anatomy-of-a-framework.md) - Component structure
- [Skills and Commands](../02-core-components/skills-and-commands.md) - Workflow definitions
- [Hooks](../02-core-components/hooks.md) - Lifecycle management

---

## Framework Distribution

When your framework is ready for broader use, you need a distribution strategy that makes it easy for users to install, update, and configure.

### Distribution Methods

| Method | Best For | Example |
|--------|----------|---------|
| **npm package** | JavaScript/TypeScript frameworks | `npm install my-framework` |
| **GitHub repository** | Open source frameworks, direct cloning | `git clone https://github.com/user/framework` |
| **Plugin marketplace** | Discoverable plugins | Superpowers marketplace |
| **Local directory** | Internal team frameworks | Copy to `.claude/` directory |

### npm Package Distribution

For JavaScript-based frameworks, npm provides versioning, dependency management, and easy installation:

**package.json structure:**

```json
{
  "name": "my-ai-framework",
  "version": "1.2.0",
  "description": "AI workflow framework for development teams",
  "main": ".claude/settings.json",
  "files": [
    ".claude/",
    "skills/",
    "agents/",
    "hooks/",
    "templates/",
    "bin/"
  ],
  "bin": {
    "my-framework-install": "./bin/install.js"
  },
  "keywords": [
    "ai",
    "workflow",
    "framework",
    "claude"
  ],
  "repository": {
    "type": "git",
    "url": "https://github.com/org/my-ai-framework"
  },
  "license": "MIT"
}
```

**Installation via npx:**

```bash
# Install globally
npx my-ai-framework@latest --global

# Install locally to current project
npx my-ai-framework@latest --local

# Install specific version
npx my-ai-framework@1.2.0 --global
```

### Installer Script Pattern

A dedicated installer script handles cross-platform setup, configuration merging, and dependency installation.

**Key installer responsibilities:**

```javascript
// bin/install.js - Core responsibilities

// 1. Platform detection
const isWindows = process.platform === 'win32';
const isWSL = detectWSL();

// 2. Runtime selection
const runtimes = detectRuntimes(['claude', 'opencode', 'gemini', 'codex', 'copilot']);

// 3. Configuration directory resolution
function getConfigDir(runtime, isGlobal) {
  // Priority: --config-dir flag > ENV var > default location
  if (explicitConfigDir) return expandTilde(explicitConfigDir);
  if (process.env.CLAUDE_CONFIG_DIR) return expandTilde(process.env.CLAUDE_CONFIG_DIR);
  return path.join(os.homedir(), '.claude');
}

// 4. File installation with backup
function installWithBackup(source, target) {
  if (fs.existsSync(target)) {
    fs.copyFileSync(target, target + '.backup');
  }
  fs.copyFileSync(source, target);
}

// 5. Configuration merging (not overwriting)
function mergeConfig(existing, newConfig) {
  return { ...newConfig, ...existing };
}
```

---

## Plugin Marketplace Integration

A plugin marketplace enables discovery, versioning, and dependency management for framework components.

### Marketplace Manifest Format

The marketplace.json describes available plugins:

```json
{
  "name": "my-framework-marketplace",
  "description": "Official marketplace for MyFramework plugins",
  "owner": {
    "name": "Framework Author",
    "email": "author@example.com"
  },
  "plugins": [
    {
      "name": "core-skills",
      "description": "Core skills library: TDD, debugging, code review",
      "version": "2.0.0",
      "source": "./plugins/core-skills",
      "author": {
        "name": "Author Name",
        "email": "author@example.com"
      },
      "dependencies": [],
      "compatibility": {
        "runtime": ">=1.0.0"
      }
    },
    {
      "name": "testing-tools",
      "description": "Advanced testing patterns and utilities",
      "version": "1.5.0",
      "source": "./plugins/testing-tools",
      "dependencies": ["core-skills@>=2.0.0"],
      "compatibility": {
        "runtime": ">=1.0.0"
      }
    }
  ]
}
```

### Plugin Manifest Format

Each plugin has its own manifest describing metadata:

```json
{
  "name": "core-skills",
  "description": "Core skills library for development workflows",
  "version": "2.0.0",
  "author": {
    "name": "Author Name",
    "email": "author@example.com"
  },
  "homepage": "https://github.com/org/framework",
  "repository": "https://github.com/org/framework",
  "license": "MIT",
  "keywords": ["skills", "tdd", "debugging", "workflows"],
  "dependencies": [],
  "compatibility": {
    "runtime": ">=1.0.0",
    "platforms": ["darwin", "linux", "win32"]
  },
  "installation": {
    "files": [
      { "src": "skills/", "dest": ".claude/skills/" },
      { "src": "agents/", "dest": ".claude/agents/" },
      { "src": "hooks/", "dest": ".claude/hooks/" }
    ],
    "configMerges": [
      { "src": "settings.json", "dest": ".claude/settings.json" }
    ]
  }
}
```

### Plugin Discovery Flow

```
User requests plugin
        |
        v
Marketplace queried
        |
        v
Plugin manifest validated
        |
        v
Dependencies resolved
        |
        v
Files downloaded/extracted
        |
        v
Configuration merged
        |
        v
Installation verified
```

---

## Version Management

Proper version management ensures users can upgrade safely and roll back if needed.

### Semantic Versioning for Frameworks

Frameworks should follow semantic versioning (MAJOR.MINOR.PATCH):

| Version Part | Changes | Breaking? |
|--------------|---------|-----------|
| **MAJOR** | Breaking changes to skills, agents, hooks | Yes |
| **MINOR** | New skills, agents, non-breaking hook changes | No |
| **PATCH** | Bug fixes, documentation, minor improvements | No |

**Version bump examples:**

```markdown
# MAJOR: Breaking changes
- Skill renamed or removed
- Hook signature changed
- Required context file format changed
- Agent behavior fundamentally altered

# MINOR: New features
- New skill added
- New agent introduced
- New hook point added
- Optional configuration added

# PATCH: Bug fixes
- Skill instruction clarification
- Hook bug fix
- Documentation improvement
- Error message improvement
```

### Changelog Management

Maintain a CHANGELOG.md following [Keep a Changelog](https://keepachangelog.com/) format:

```markdown
# Changelog

All notable changes to this framework will be documented in this file.

## [2.1.0] - 2026-03-19

### Added
- New skill: `code-review` for automated code review workflows
- Agent: `security-scanner` for vulnerability detection
- Hook: `pre-commit-validation` for framework file validation

### Changed
- `tdd` skill now supports additional test frameworks
- `debug` agent has improved diagnostic patterns

### Fixed
- Hook installation now correctly handles WSL environments
- Agent dispatch resolves relative paths correctly on Windows

### Deprecated
- `old-debug` skill will be removed in v3.0.0

## [2.0.0] - 2026-02-15

### Breaking Changes
- Renamed `test-skill` to `tdd-skill` for clarity
- Moved hooks from `.claude/hooks/` to `.claude/framework/hooks/`
```

### Version Compatibility Checking

Include version checks in your framework:

```javascript
// Version compatibility check
function checkCompatibility(installedVersion, requiredVersion) {
  const installed = parseVersion(installedVersion);
  const required = parseVersion(requiredVersion);

  // Major version must match
  if (installed.major !== required.major) {
    return {
      compatible: false,
      reason: `Major version mismatch: ${installedVersion} vs ${requiredVersion}`
    };
  }

  // Installed minor must be >= required minor
  if (installed.minor < required.minor) {
    return {
      compatible: false,
      reason: `Version too old: ${installedVersion} < ${requiredVersion}`
    };
  }

  return { compatible: true };
}
```

---

## User Settings and Configuration

User configuration should be separate from framework defaults, allowing upgrades without overwriting customizations.

### Configuration Layering

```
Framework Defaults (shipped with framework)
        |
        v
User Global Config (~/.claude/settings.json)
        |
        v
Project Local Config (.claude/settings.json)
        |
        v
Final Merged Configuration
```

### Configuration Merge Strategy

```javascript
// Deep merge preserving user settings
function mergeConfig(framework, global, local) {
  return {
    ...framework,           // Base defaults
    ...global,              // Global overrides
    ...local,               // Local overrides
    // Special handling for nested objects
    skills: {
      ...framework.skills,
      ...global?.skills,
      ...local?.skills
    },
    hooks: {
      ...framework.hooks,
      ...global?.hooks,
      ...local?.hooks
    }
  };
}
```

### Settings File Structure

```json
{
  "framework": "my-ai-framework",
  "version": "2.1.0",
  "profiles": {
    "default": {
      "model": "claude-3-5-sonnet-20241022",
      "verification": "strict"
    },
    "fast": {
      "model": "claude-3-5-haiku-20241022",
      "verification": "relaxed"
    }
  },
  "skills": {
    "enabled": ["tdd", "debug", "code-review"],
    "disabled": ["deprecated-skill"]
  },
  "hooks": {
    "SessionStart": "session-start.js",
    "PreToolUse": "pre-tool-use.js",
    "Stop": "session-end.js"
  },
  "contextEngineering": {
    "maxContextSize": 200000,
    "priorityFiles": ["PROJECT.md", "STATE.md"]
  }
}
```

### User Preferences Pattern

Allow users to set preferences that persist across sessions:

```markdown
<!-- .claude/settings.json -->
{
  "preferences": {
    "commitStyle": "conventional",
    "testFramework": "jest",
    "language": "typescript",
    "editor": "vscode",
    "workflow": "tdd-first"
  }
}
```

These preferences inform skill behavior:

```markdown
# In skill definition

## Check User Preferences

Before proceeding, check `.claude/settings.json` for user preferences:

1. If `preferences.commitStyle` is "conventional", use conventional commit format
2. If `preferences.testFramework` is "jest", use Jest commands
3. If `preferences.language` is "typescript", include type checking steps
```

---

## Error Handling and Debugging in Production

Production frameworks must handle errors gracefully and provide actionable debugging information.

### Error Classification

| Error Type | Handling Strategy | User Communication |
|------------|-------------------|-------------------|
| **Configuration Error** | Fail fast with clear message | "Configuration error: skill 'xyz' not found" |
| **Runtime Error** | Log and continue if possible | "Skill execution failed, see logs" |
| **User Input Error** | Request correction | "Invalid input, expected: X, got: Y" |
| **System Error** | Graceful degradation | "System resource unavailable, retrying..." |
| **Dependency Error** | Install prompt | "Missing dependency: run 'npm install xyz'" |

### Structured Error Messages

```javascript
// Error format for framework errors
class FrameworkError extends Error {
  constructor(type, message, context = {}) {
    super(message);
    this.type = type;
    this.context = context;
    this.timestamp = new Date().toISOString();
  }

  toJSON() {
    return {
      type: this.type,
      message: this.message,
      context: this.context,
      timestamp: this.timestamp,
      stack: this.stack
    };
  }
}

// Usage
throw new FrameworkError(
  'SKILL_NOT_FOUND',
  `Skill '${skillName}' not found`,
  { availableSkills: Object.keys(skills) }
);
```

### Debug Logging Pattern

```javascript
// Framework debug logger
const DEBUG = process.env.FRAMEWORK_DEBUG === 'true';

function debug(category, message, data = {}) {
  if (!DEBUG) return;

  const timestamp = new Date().toISOString();
  console.error(`[${timestamp}] [${category}] ${message}`, JSON.stringify(data));
}

// Usage throughout framework
debug('skill', 'Executing skill', { skill: 'tdd', phase: 'red' });
debug('agent', 'Dispatching agent', { agent: 'debugger', taskId: '123' });
debug('hook', 'Hook triggered', { hook: 'SessionStart', runtime: 'claude' });
```

### Recovery Strategies

```markdown
## Error Recovery Pattern

When an error occurs:

1. **Classify the error**
   - Is it recoverable?
   - Does it require user intervention?
   - Is it a transient failure?

2. **Attempt recovery**
   - Retry with exponential backoff (transient)
   - Fall back to simpler approach (capability limitation)
   - Ask user for clarification (input error)

3. **Escalate if unrecoverable**
   - Log full context
   - Provide actionable message to user
   - Suggest next steps

4. **Update context**
   - Record error in STATE.md
   - Note attempted recovery
   - Preserve debugging information
```

### Session Recovery

Frameworks should support session recovery after errors:

```markdown
## Session Recovery

If a session is interrupted:

1. **Check for saved state**
   - Look for `.planning/SESSION_STATE.json`
   - Check for in-progress tasks in STATE.md

2. **Resume from last checkpoint**
   - Identify last completed phase
   - Re-load context from saved files
   - Continue from next step

3. **Handle orphaned work**
   - Check for uncommitted changes
   - Verify test status
   - Clean up partial artifacts
```

---

## Real-World Deployment Examples

### Example 1: Superpowers Framework

The Superpowers framework demonstrates production-ready patterns:

**Marketplace Structure:**

```json
{
  "name": "superpowers-dev",
  "description": "Development marketplace for Superpowers core skills library",
  "owner": {
    "name": "Jesse Vincent",
    "email": "jesse@fsck.com"
  },
  "plugins": [
    {
      "name": "superpowers",
      "description": "Core skills library for Claude Code: TDD, debugging, collaboration patterns",
      "version": "5.0.5",
      "source": "./",
      "author": {
        "name": "Jesse Vincent",
        "email": "jesse@fsck.com"
      }
    }
  ]
}
```

**Plugin Manifest:**

```json
{
  "name": "superpowers",
  "description": "Core skills library for Claude Code: TDD, debugging, collaboration patterns",
  "version": "5.0.5",
  "author": {
    "name": "Jesse Vincent",
    "email": "jesse@fsck.com"
  },
  "homepage": "https://github.com/obra/superpowers",
  "repository": "https://github.com/obra/superpowers",
  "license": "MIT",
  "keywords": ["skills", "tdd", "debugging", "collaboration", "workflows"]
}
```

**Key Production Features:**

| Feature | Implementation |
|---------|----------------|
| Multi-runtime support | Installs to Claude, OpenCode, Gemini, Codex, Copilot, Antigravity |
| Cross-platform paths | Handles Windows, macOS, Linux, WSL |
| Configuration merging | Preserves user settings during updates |
| Version tracking | Maintains installed version for update checks |
| Attribution settings | Respects user commit attribution preferences |

### Example 2: Get-Shit-Done (GSD) Framework

GSD demonstrates advanced production patterns:

**Multi-Runtime Installation:**

```javascript
// Install to multiple runtimes from single command
const runtimes = ['claude', 'opencode', 'gemini', 'codex', 'copilot', 'antigravity'];

runtimes.forEach(runtime => {
  const configDir = getGlobalDir(runtime, explicitConfigDir);
  installRuntimeFiles(runtime, configDir);
  configureHooks(runtime, configDir);
  mergeSettings(runtime, configDir);
});
```

**Changelog-Driven Versioning:**

```markdown
## [1.26.0] - 2026-03-18

### Added
- Developer profiling pipeline — `/gsd:profile-user` analyzes session history
- `/gsd:ship` command — PR creation from verified phase work
- `/gsd:next` command — Automatic workflow advancement

### Changed
- Test suite consolidated: runtime converters deduplicated
- Added test coverage for model-profiles, templates

### Fixed
- Agent suggests non-existent commands — replaced with real commands
- PROJECT.md drift and phase completion counter accuracy
```

**Installation Features:**

| Feature | Description |
|---------|-------------|
| Runtime detection | Automatically detects installed AI runtimes |
| Config directory resolution | Follows XDG spec, respects env vars |
| WSL detection | Handles Windows/WSL path issues |
| Backup before update | Preserves existing configuration |
| Uninstall support | Clean removal of all framework files |

### Example 3: Enterprise Deployment

For enterprise deployment, frameworks need additional considerations:

**Centralized Distribution:**

```json
{
  "name": "enterprise-framework",
  "version": "1.0.0",
  "distribution": {
    "type": "internal-registry",
    "registry": "https://npm.enterprise.com",
    "access": "restricted"
  },
  "compliance": {
    "audit": true,
    "dataClassification": "internal",
    "approval": "security-team"
  }
}
```

**Enterprise Features:**

| Feature | Purpose |
|---------|---------|
| Private registry | Hosted on internal npm registry |
| Audit logging | All actions logged for compliance |
| Role-based access | Different plugins for different teams |
| Centralized config | Corporate standards in shared config |
| Update policy | Controlled rollout of updates |

---

## Update Management

Managing framework updates requires balancing stability with access to new features.

### Update Check Pattern

```javascript
// Check for updates on session start
async function checkForUpdates(currentVersion) {
  try {
    const latest = await fetchLatestVersion();
    if (semver.gt(latest.version, currentVersion)) {
      return {
        updateAvailable: true,
        current: currentVersion,
        latest: latest.version,
        changelog: latest.changelog,
        breaking: semver.major(latest.version) > semver.major(currentVersion)
      };
    }
    return { updateAvailable: false };
  } catch (error) {
    // Fail silently - don't block session on update check failure
    return { updateAvailable: false, error: error.message };
  }
}
```

### Update Notification

```markdown
## Update Available

Your framework version: 2.0.5
Latest version: 2.1.0

Changes:
- New skill: code-review
- Improved debug agent patterns
- Fixed Windows path handling

To update: npx my-framework@latest --global

This is a MINOR update. No breaking changes.
```

### Breaking Change Handling

```markdown
## Breaking Change Warning

Your framework version: 2.0.5
Latest version: 3.0.0

This is a MAJOR update with breaking changes:
- Skill 'old-debug' removed, use 'debug' instead
- Hook signature for 'PreToolUse' changed
- Context file format updated

Before updating:
1. Read migration guide: docs/migration/v2-to-v3.md
2. Run compatibility check: npx my-framework check-compat
3. Update your custom skills to new format

To update: npx my-framework@latest --global --major
```

---

## Summary

Production patterns ensure frameworks are maintainable, updatable, and reliable:

| Area | Key Practices |
|------|---------------|
| **Distribution** | npm packages, installers, marketplace integration |
| **Versioning** | Semantic versioning, changelog maintenance, compatibility checks |
| **Configuration** | Layered settings, merge strategies, user preferences |
| **Error Handling** | Classification, recovery, structured messages, logging |
| **Updates** | Update checks, notifications, breaking change handling |

These patterns combine to create frameworks that scale from individual developers to enterprise teams.

---

## See Also

- [Integration Patterns](04_integration-patterns.md) - CI/CD integration patterns
- [Platform Integration](03_platform-integration.md) - Multi-platform deployment
- [Testing Your Framework](../04-implementation-guide/05_testing-your-framework.md) - Framework testing
- [Troubleshooting](../05-reference/04_troubleshooting.md) - Production debugging

---

**Previous:** [Integration Patterns](04_integration-patterns.md)

**Next:** [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md)