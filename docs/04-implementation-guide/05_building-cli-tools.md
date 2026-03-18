# Building CLI Tools

This guide walks you through creating command-line interface tools for your AI workflow framework. CLI tools enable programmatic interaction with your framework, automate repetitive tasks, and provide essential utilities for state management.

## Prerequisites

Before reading this section, you should understand:
- [What an AI Workflow Framework is](../01-foundations/what-is-ai-workflow-framework.md)
- [Core Concepts](../01-foundations/core-concepts.md)
- [State Management](../02-core-components/state-management.md)

---

## Why CLI Tools Matter

CLI tools serve several critical functions in an AI workflow framework:

| Function | Description |
|----------|-------------|
| **State inspection** | Read current state without AI intervention |
| **State updates** | Modify state files programmatically |
| **Automation** | Script repetitive operations |
| **Validation** | Verify state consistency |
| **Integration** | Connect with external tools and CI/CD |

Without CLI tools, every state operation requires the AI to read, parse, modify, and write files manually. This is error-prone and inefficient.

### The Problem CLI Tools Solve

Consider updating state manually:

```
1. Read STATE.md file
2. Parse frontmatter for current values
3. Locate the field to update
4. Modify the value
5. Reconstruct the file with updated content
6. Write back to disk
```

With a CLI tool:

```bash
gsd-tools state update Status "Executing Phase 3"
```

The tool handles all the complexity: parsing, updating, formatting, writing.

---

## Shell Script Patterns

### Portability

Shell scripts work across Unix systems (Linux, macOS, WSL). Follow these patterns for maximum portability:

```bash
#!/bin/bash
# Use bash explicitly - not sh, which varies by system

# Set strict mode for safety
set -euo pipefail

# Use portable commands
# PREFER: sed, grep, awk, cut
# AVOID: gawk-specific features, GNU sed extensions

# Handle paths correctly
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
```

**Portability checklist:**

| Pattern | Use | Avoid |
|---------|-----|-------|
| Shebang | `#!/bin/bash` | `#!/bin/sh` |
| Arrays | Use `read -ra` for splitting | Associative arrays (bash 4+) |
| sed | `sed 's/pattern/replacement/'` | `sed -i` (use temp file) |
| find | `find . -type f -name "*.md"` | `find -print0` (not universal) |

### Error Handling

Every shell script needs robust error handling:

```bash
#!/bin/bash
set -euo pipefail

# Trap errors for cleanup
cleanup() {
    local exit_code=$?
    if [ $exit_code -ne 0 ]; then
        echo "Error: Script failed with exit code $exit_code" >&2
        # Restore any backup files
        [ -f "$BACKUP_FILE" ] && mv "$BACKUP_FILE" "$ORIGINAL_FILE"
    fi
    exit $exit_code
}
trap cleanup EXIT

# Safe file operations
safe_write() {
    local file="$1"
    local content="$2"

    # Create backup
    [ -f "$file" ] && cp "$file" "${file}.bak"

    # Write to temp file first
    local tmpfile
    tmpfile=$(mktemp)
    printf '%s' "$content" > "$tmpfile"

    # Atomic move
    mv "$tmpfile" "$file"
}

# Validate inputs
validate_args() {
    [ -z "$PHASE" ] && { echo "Error: --phase required" >&2; exit 1; }
    [ -z "$PROJECT_ROOT" ] && { echo "Error: PROJECT_ROOT not set" >&2; exit 1; }
}
```

### Exit Codes

Use consistent exit codes across all CLI tools:

```bash
# Standard exit codes
exit 0   # Success
exit 1   # General error
exit 2   # Usage error (missing args, invalid options)
exit 3   # Validation error (file not found, invalid state)
exit 4   # Permission error
exit 5   # Timeout error

# Example usage
validate_state() {
    local state_file="$1"

    if [ ! -f "$state_file" ]; then
        echo "Error: State file not found: $state_file" >&2
        exit 3
    fi

    if [ ! -r "$state_file" ]; then
        echo "Error: Cannot read state file" >&2
        exit 4
    fi
}
```

---

## Node.js CLI Architecture

While shell scripts are useful for simple operations, complex CLI tools benefit from Node.js. The following patterns are extracted from a real framework (get-shit-done).

### Project Structure

```
your-framework/
bin/
  your-cli.cjs          # Main entry point
  lib/
    commands.cjs        # Command implementations
    state.cjs           # State operations
    template.cjs        # Template filling
    frontmatter.cjs     # YAML frontmatter parsing
    core.cjs            # Shared utilities
    config.cjs          # Configuration management
```

### Entry Point Pattern

The main CLI file routes commands to handlers:

```javascript
#!/usr/bin/env node

/**
 * Your CLI — CLI utility for framework operations
 *
 * Usage: your-cli <command> [args] [--raw]
 *
 * Commands:
 *   state load                  Load project config + state
 *   state update <field> <val>  Update a state field
 *   state json                  Output state as JSON
 *   template fill <type>        Fill a template
 *   config get <key>            Get config value
 */

const fs = require('fs');
const path = require('path');
const { error, output } = require('./lib/core.cjs');
const state = require('./lib/state.cjs');
const template = require('./lib/template.cjs');
const config = require('./lib/config.cjs');

async function main() {
  const args = process.argv.slice(2);

  // Optional cwd override for subagent execution
  let cwd = process.cwd();
  const cwdIdx = args.indexOf('--cwd');
  if (cwdIdx !== -1 && args[cwdIdx + 1]) {
    cwd = path.resolve(args[cwdIdx + 1]);
    args.splice(cwdIdx, 2);
  }

  // Raw output mode (for machine parsing)
  const rawIndex = args.indexOf('--raw');
  const raw = rawIndex !== -1;
  if (rawIndex !== -1) args.splice(rawIndex, 1);

  const command = args[0];

  if (!command) {
    error('Usage: your-cli <command> [args] [--raw] [--cwd <path>]\nCommands: state, template, config');
  }

  // Route to command handlers
  switch (command) {
    case 'state': {
      const subcommand = args[1];
      switch (subcommand) {
        case 'load':
          state.cmdStateLoad(cwd, raw);
          break;
        case 'update':
          state.cmdStateUpdate(cwd, args[2], args[3], raw);
          break;
        case 'json':
          state.cmdStateJson(cwd, raw);
          break;
        default:
          error(`Unknown state subcommand: ${subcommand}`);
      }
      break;
    }

    case 'template': {
      const subcommand = args[1];
      if (subcommand === 'fill') {
        const phaseIdx = args.indexOf('--phase');
        const planIdx = args.indexOf('--plan');
        template.cmdTemplateFill(cwd, args[2], {
          phase: phaseIdx !== -1 ? args[phaseIdx + 1] : null,
          plan: planIdx !== -1 ? args[planIdx + 1] : null,
        }, raw);
      } else {
        error(`Unknown template subcommand: ${subcommand}`);
      }
      break;
    }

    case 'config': {
      const subcommand = args[1];
      if (subcommand === 'get') {
        config.cmdConfigGet(cwd, args[2], raw);
      } else {
        error(`Unknown config subcommand: ${subcommand}`);
      }
      break;
    }

    default:
      error(`Unknown command: ${command}`);
  }
}

main();
```

### Command Handler Pattern

Each command module exports functions that handle specific operations:

```javascript
/**
 * State — STATE.md operations and state progression
 */

const fs = require('fs');
const path = require('path');
const { error, output, loadConfig } = require('./core.cjs');

/**
 * Load and output state file content
 */
function cmdStateLoad(cwd, raw) {
  const config = loadConfig(cwd);
  const statePath = path.join(cwd, '.planning', 'STATE.md');

  let stateRaw = '';
  try {
    stateRaw = fs.readFileSync(statePath, 'utf-8');
  } catch {
    // State file doesn't exist yet
  }

  const result = {
    config,
    state_raw: stateRaw,
    state_exists: stateRaw.length > 0,
  };

  output(result, raw);
}

/**
 * Update a field in STATE.md
 */
function cmdStateUpdate(cwd, field, value, raw) {
  if (!field || value === undefined) {
    error('field and value required for state update');
  }

  const statePath = path.join(cwd, '.planning', 'STATE.md');

  try {
    let content = fs.readFileSync(statePath, 'utf-8');

    // Try **Field:** bold format first, then plain Field: format
    const boldPattern = new RegExp(`(\\*\\*${field}:\\*\\*\\s*)(.*)`, 'i');
    const plainPattern = new RegExp(`(^${field}:\\s*)(.*)`, 'im');

    if (boldPattern.test(content)) {
      content = content.replace(boldPattern, `$1${value}`);
      writeStateMd(statePath, content, cwd);
      output({ updated: true, field, value });
    } else if (plainPattern.test(content)) {
      content = content.replace(plainPattern, `$1${value}`);
      writeStateMd(statePath, content, cwd);
      output({ updated: true, field, value });
    } else {
      output({ updated: false, reason: `Field "${field}" not found` });
    }
  } catch {
    output({ updated: false, reason: 'STATE.md not found' });
  }
}

/**
 * Write state with synchronized frontmatter
 */
function writeStateMd(statePath, content, cwd) {
  const synced = syncStateFrontmatter(content, cwd);
  fs.writeFileSync(statePath, normalizeMd(synced), 'utf-8');
}

module.exports = {
  cmdStateLoad,
  cmdStateUpdate,
  writeStateMd,
};
```

### Argument Parsing

For complex CLIs, consider using a library like `commander` or `yargs`. For simpler tools, manual parsing works well:

```javascript
/**
 * Parse CLI arguments with flags and positional values
 */
function parseArgs(args) {
  const options = {
    // Flag defaults
    phase: null,
    plan: null,
    name: null,
    raw: false,
    help: false,
  };

  const positional = [];

  for (let i = 0; i < args.length; i++) {
    const arg = args[i];

    if (arg === '--help' || arg === '-h') {
      options.help = true;
    } else if (arg === '--raw') {
      options.raw = true;
    } else if (arg === '--phase' && args[i + 1]) {
      options.phase = args[++i];
    } else if (arg === '--plan' && args[i + 1]) {
      options.plan = args[++i];
    } else if (arg === '--name' && args[i + 1]) {
      options.name = args[++i];
    } else if (!arg.startsWith('-')) {
      positional.push(arg);
    }
  }

  return { options, positional };
}

// Usage
const { options, positional } = parseArgs(process.argv.slice(2));
const command = positional[0];
const subcommand = positional[1];
```

---

## State Management from CLI

### Reading State

CLI tools must read state reliably:

```javascript
/**
 * Extract field value from STATE.md content
 * Supports both **Field:** and Field: formats
 */
function stateExtractField(content, fieldName) {
  const escaped = fieldName.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');

  // Try **Field:** bold format first
  const boldPattern = new RegExp(`\\*\\*${escaped}:\\*\\*\\s*(.+)`, 'i');
  const boldMatch = content.match(boldPattern);
  if (boldMatch) return boldMatch[1].trim();

  // Fall back to plain Field: format
  const plainPattern = new RegExp(`^${escaped}:\\s*(.+)`, 'im');
  const plainMatch = content.match(plainPattern);
  return plainMatch ? plainMatch[1].trim() : null;
}

/**
 * Get current phase from state
 */
function getCurrentPhase(cwd) {
  const statePath = path.join(cwd, '.planning', 'STATE.md');
  if (!fs.existsSync(statePath)) return null;

  const content = fs.readFileSync(statePath, 'utf-8');
  return {
    phase: stateExtractField(content, 'Current Phase'),
    plan: stateExtractField(content, 'Current Plan'),
    status: stateExtractField(content, 'Status'),
  };
}
```

### Writing State

State writes must preserve frontmatter and markdown formatting:

```javascript
/**
 * Replace a field value in state content
 */
function stateReplaceField(content, fieldName, newValue) {
  const escaped = fieldName.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');

  // Try **Field:** bold format first, then plain Field: format
  const boldPattern = new RegExp(`(\\*\\*${escaped}:\\*\\*\\s*)(.*)`, 'i');
  if (boldPattern.test(content)) {
    return content.replace(boldPattern, `$1${newValue}`);
  }

  const plainPattern = new RegExp(`(^${escaped}:\\s*)(.*)`, 'im');
  if (plainPattern.test(content)) {
    return content.replace(plainPattern, `$1${newValue}`);
  }

  return null; // Field not found
}

/**
 * Advance to next plan in current phase
 */
function cmdStateAdvancePlan(cwd, raw) {
  const statePath = path.join(cwd, '.planning', 'STATE.md');
  if (!fs.existsSync(statePath)) {
    output({ error: 'STATE.md not found' }, raw);
    return;
  }

  let content = fs.readFileSync(statePath, 'utf-8');
  const currentPlan = parseInt(stateExtractField(content, 'Current Plan'), 10);
  const totalPlans = parseInt(stateExtractField(content, 'Total Plans in Phase'), 10);

  if (isNaN(currentPlan) || isNaN(totalPlans)) {
    output({ error: 'Cannot parse plan counts' }, raw);
    return;
  }

  if (currentPlan >= totalPlans) {
    // Phase complete
    const result = stateReplaceField(content, 'Status', 'Phase complete');
    if (result) content = result;
    writeStateMd(statePath, content, cwd);
    output({ advanced: false, reason: 'last_plan', status: 'complete' }, raw);
  } else {
    // Advance to next plan
    const newPlan = currentPlan + 1;
    content = stateReplaceField(content, 'Current Plan', String(newPlan)) || content;
    content = stateReplaceField(content, 'Status', 'Ready to execute') || content;
    writeStateMd(statePath, content, cwd);
    output({ advanced: true, current_plan: newPlan }, raw, 'true');
  }
}
```

### Frontmatter Synchronization

State files use YAML frontmatter for machine-readable metadata:

```javascript
/**
 * Build frontmatter object from STATE.md content
 */
function buildStateFrontmatter(bodyContent, cwd) {
  const currentPhase = stateExtractField(bodyContent, 'Current Phase');
  const currentPlan = stateExtractField(bodyContent, 'Current Plan');
  const status = stateExtractField(bodyContent, 'Status');

  let progressPercent = null;
  const progressRaw = stateExtractField(bodyContent, 'Progress');
  if (progressRaw) {
    const pctMatch = progressRaw.match(/(\d+)%/);
    if (pctMatch) progressPercent = parseInt(pctMatch[1], 10);
  }

  // Normalize status
  let normalizedStatus = status || 'unknown';
  const statusLower = (status || '').toLowerCase();
  if (statusLower.includes('paused')) {
    normalizedStatus = 'paused';
  } else if (statusLower.includes('executing')) {
    normalizedStatus = 'executing';
  } else if (statusLower.includes('planning')) {
    normalizedStatus = 'planning';
  }

  return {
    gsd_state_version: '1.0',
    current_phase: currentPhase,
    current_plan: currentPlan,
    status: normalizedStatus,
    progress: {
      percent: progressPercent,
    },
    last_updated: new Date().toISOString(),
  };
}

/**
 * Synchronize frontmatter with body content
 */
function syncStateFrontmatter(content, cwd) {
  const body = stripFrontmatter(content);
  const fm = buildStateFrontmatter(body, cwd);
  const yamlStr = reconstructFrontmatter(fm);
  return `---\n${yamlStr}\n---\n\n${body}`;
}

function stripFrontmatter(content) {
  return content.replace(/^---\n[\s\S]*?\n---\n*/, '');
}

function reconstructFrontmatter(obj) {
  const lines = [];
  for (const [key, value] of Object.entries(obj)) {
    if (value === null || value === undefined) continue;
    if (typeof value === 'object') {
      lines.push(`${key}:`);
      for (const [subkey, subval] of Object.entries(value)) {
        if (subval !== null && subval !== undefined) {
          lines.push(`  ${subkey}: ${subval}`);
        }
      }
    } else {
      lines.push(`${key}: ${value}`);
    }
  }
  return lines.join('\n');
}
```

---

## Template Filling Systems

Templates provide structured starting points for common files. A template filling system takes a template and fills in dynamic values.

### Template Structure

Templates use YAML frontmatter plus markdown body:

```markdown
---
phase: "[phase_id]"
plan: "[plan_num]"
type: execute
wave: 1
depends_on: []
files_modified: []
autonomous: true
---

# Phase [phase] Plan [plan]: [Title]

## Objective
- **What:** [What this plan builds]
- **Why:** [Why it matters]
- **Output:** [Concrete deliverable]

## Context
@.planning/PROJECT.md
@.planning/ROADMAP.md
@.planning/STATE.md

## Tasks
[Task template goes here]
```

### Template Filling Implementation

```javascript
/**
 * Fill a template with provided values
 */
function cmdTemplateFill(cwd, templateType, options, raw) {
  if (!templateType) {
    error('template type required: summary, plan, or verification');
  }
  if (!options.phase) {
    error('--phase required');
  }

  const phaseInfo = findPhaseInternal(cwd, options.phase);
  if (!phaseInfo || !phaseInfo.found) {
    output({ error: 'Phase not found', phase: options.phase }, raw);
    return;
  }

  const padded = normalizePhaseName(options.phase);
  const today = new Date().toISOString().split('T')[0];
  const phaseName = options.name || phaseInfo.phase_name || 'Unnamed';
  const phaseSlug = phaseInfo.phase_slug || generateSlug(phaseName);
  const phaseId = `${padded}-${phaseSlug}`;
  const planNum = (options.plan || '01').padStart(2, '0');
  const fields = options.fields || {};

  let frontmatter, body, fileName;

  switch (templateType) {
    case 'summary': {
      frontmatter = {
        phase: phaseId,
        plan: planNum,
        subsystem: '[primary category]',
        tags: [],
        duration: '[X]min',
        completed: today,
        ...fields,
      };
      body = buildSummaryBody(phaseName, options.phase, planNum);
      fileName = `${padded}-${planNum}-SUMMARY.md`;
      break;
    }

    case 'plan': {
      const planType = options.type || 'execute';
      frontmatter = {
        phase: phaseId,
        plan: planNum,
        type: planType,
        wave: parseInt(options.wave) || 1,
        depends_on: [],
        files_modified: [],
        autonomous: true,
        ...fields,
      };
      body = buildPlanBody(phaseName, options.phase, planNum);
      fileName = `${padded}-${planNum}-PLAN.md`;
      break;
    }

    default:
      error(`Unknown template type: ${templateType}`);
  }

  const fullContent = `---\n${reconstructFrontmatter(frontmatter)}\n---\n\n${body}\n`;
  const outPath = path.join(cwd, phaseInfo.directory, fileName);

  if (fs.existsSync(outPath)) {
    output({ error: 'File already exists', path: path.relative(cwd, outPath) }, raw);
    return;
  }

  fs.writeFileSync(outPath, normalizeMd(fullContent), 'utf-8');
  const relPath = path.relative(cwd, outPath).replace(/\\/g, '/');
  output({ created: true, path: relPath, template: templateType }, raw, relPath);
}

function buildSummaryBody(phaseName, phaseNum, planNum) {
  return [
    `# Phase ${phaseNum}: ${phaseName} Summary`,
    '',
    '**[Substantive one-liner describing outcome]**',
    '',
    '## Performance',
    '- **Duration:** [time]',
    '- **Tasks:** [count completed]',
    '- **Files modified:** [count]',
    '',
    '## Accomplishments',
    '- [Key outcome 1]',
    '- [Key outcome 2]',
    '',
    '## Files Created/Modified',
    '- `path/to/file.ts` - What it does',
    '',
    '## Decisions & Deviations',
    '[Key decisions or "None - followed plan as specified"]',
  ].join('\n');
}

function buildPlanBody(phaseName, phaseNum, planNum) {
  return [
    `# Phase ${phaseNum} Plan ${planNum}: [Title]`,
    '',
    '## Objective',
    '- **What:** [What this plan builds]',
    '- **Why:** [Why it matters for the phase goal]',
    '- **Output:** [Concrete deliverable]',
    '',
    '## Context',
    '@.planning/PROJECT.md',
    '@.planning/ROADMAP.md',
    '@.planning/STATE.md',
    '',
    '## Tasks',
    '',
    '<task type="code">',
    '  <name>[Task name]</name>',
    '  <files>[file paths]</files>',
    '  <action>[What to do]</action>',
    '  <verify>[How to verify]</verify>',
    '</task>',
    '',
    '## Verification',
    '[How to verify this plan achieved its objective]',
  ].join('\n');
}
```

---

## Cross-Platform Considerations

### Path Handling

Always use `path.join()` and `path.resolve()` instead of string concatenation:

```javascript
const path = require('path');

// BAD: Platform-specific separators
const badPath = cwd + '/.planning/' + 'STATE.md';

// GOOD: Platform-agnostic
const goodPath = path.join(cwd, '.planning', 'STATE.md');

// For output to users or external tools, normalize to forward slashes
function toPosixPath(p) {
  return p.split(path.sep).join('/');
}
```

### Line Endings

Handle both LF and CRLF line endings:

```javascript
// Normalize line endings for consistent processing
function normalizeContent(content) {
  return content.replace(/\r\n/g, '\n');
}

// Split lines consistently
const lines = content.split(/\r?\n/);
```

### Large Output Handling

AI tools have output buffer limits. Handle large outputs gracefully:

```javascript
function output(result, raw, rawValue) {
  if (raw && rawValue !== undefined) {
    process.stdout.write(String(rawValue));
  } else {
    const json = JSON.stringify(result, null, 2);
    // Large payloads exceed buffer (~50KB)
    if (json.length > 50000) {
      const tmpPath = path.join(require('os').tmpdir(), `output-${Date.now()}.json`);
      fs.writeFileSync(tmpPath, json, 'utf-8');
      process.stdout.write('@file:' + tmpPath);
    } else {
      process.stdout.write(json);
    }
  }
  process.exit(0);
}
```

---

## Complete Worked Example: State CLI Tool

Let's build a complete CLI tool for state management.

### Step 1: Project Setup

```bash
mkdir state-cli
cd state-cli
npm init -y
```

Create the directory structure:

```
state-cli/
  bin/
    state-cli.cjs
  lib/
    core.cjs
    state.cjs
    frontmatter.cjs
  package.json
```

### Step 2: Core Utilities

Create `bin/lib/core.cjs`:

```javascript
/**
 * Core — Shared utilities for state CLI
 */

const fs = require('fs');
const path = require('path');

/**
 * Normalize path to use forward slashes
 */
function toPosixPath(p) {
  return p.split(path.sep).join('/');
}

/**
 * Output result as JSON or raw value
 * Handles large payloads by writing to temp file
 */
function output(result, raw, rawValue) {
  if (raw && rawValue !== undefined) {
    process.stdout.write(String(rawValue));
  } else {
    const json = JSON.stringify(result, null, 2);
    if (json.length > 50000) {
      const tmpPath = path.join(require('os').tmpdir(), `state-cli-${Date.now()}.json`);
      fs.writeFileSync(tmpPath, json, 'utf-8');
      process.stdout.write('@file:' + tmpPath);
    } else {
      process.stdout.write(json);
    }
  }
  process.exit(0);
}

/**
 * Output error and exit
 */
function error(message) {
  process.stderr.write('Error: ' + message + '\n');
  process.exit(1);
}

/**
 * Load project configuration
 */
function loadConfig(cwd) {
  const configPath = path.join(cwd, 'config.json');
  const defaults = {
    model_profile: 'balanced',
    commit_docs: true,
  };

  try {
    const raw = fs.readFileSync(configPath, 'utf-8');
    return { ...defaults, ...JSON.parse(raw) };
  } catch {
    return defaults;
  }
}

/**
 * Normalize markdown for consistent formatting
 */
function normalizeMd(content) {
  if (!content || typeof content !== 'string') return content;

  let text = content.replace(/\r\n/g, '\n');
  text = text.replace(/\n{3,}/g, '\n\n');
  text = text.replace(/\n*$/, '\n');

  return text;
}

module.exports = {
  output,
  error,
  loadConfig,
  normalizeMd,
  toPosixPath,
};
```

### Step 3: Frontmatter Handling

Create `bin/lib/frontmatter.cjs`:

```javascript
/**
 * Frontmatter — YAML frontmatter parsing and reconstruction
 */

function extractFrontmatter(content) {
  const frontmatter = {};
  const match = content.match(/^---\r?\n([\s\S]+?)\r?\n---/);
  if (!match) return frontmatter;

  const yaml = match[1];
  const lines = yaml.split(/\r?\n/);

  let currentKey = null;
  let currentArray = null;

  for (const line of lines) {
    if (line.trim() === '') continue;

    const keyMatch = line.match(/^([a-zA-Z0-9_-]+):\s*(.*)/);
    if (keyMatch) {
      const key = keyMatch[1];
      const value = keyMatch[2].trim();

      if (value === '' || value === '[') {
        frontmatter[key] = value === '[' ? [] : {};
        currentKey = key;
        currentArray = value === '[' ? [] : null;
      } else if (value.startsWith('[') && value.endsWith(']')) {
        frontmatter[key] = value.slice(1, -1).split(',').map(s => s.trim()).filter(Boolean);
        currentKey = null;
      } else {
        frontmatter[key] = value.replace(/^["']|["']$/g, '');
        currentKey = null;
      }
    } else if (line.trim().startsWith('- ') && currentArray) {
      currentArray.push(line.trim().slice(2));
    }
  }

  return frontmatter;
}

function reconstructFrontmatter(obj) {
  const lines = [];
  for (const [key, value] of Object.entries(obj)) {
    if (value === null || value === undefined) continue;
    if (Array.isArray(value)) {
      if (value.length === 0) {
        lines.push(`${key}: []`);
      } else {
        lines.push(`${key}: [${value.join(', ')}]`);
      }
    } else if (typeof value === 'object') {
      lines.push(`${key}:`);
      for (const [subkey, subval] of Object.entries(value)) {
        if (subval !== null && subval !== undefined) {
          lines.push(`  ${subkey}: ${subval}`);
        }
      }
    } else {
      lines.push(`${key}: ${value}`);
    }
  }
  return lines.join('\n');
}

module.exports = {
  extractFrontmatter,
  reconstructFrontmatter,
};
```

### Step 4: State Operations

Create `bin/lib/state.cjs`:

```javascript
/**
 * State — STATE.md operations
 */

const fs = require('fs');
const path = require('path');
const { output, error, normalizeMd } = require('./core.cjs');
const { reconstructFrontmatter } = require('./frontmatter.cjs');

/**
 * Extract field value from STATE.md content
 */
function stateExtractField(content, fieldName) {
  const escaped = fieldName.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  const boldPattern = new RegExp(`\\*\\*${escaped}:\\*\\*\\s*(.+)`, 'i');
  const boldMatch = content.match(boldPattern);
  if (boldMatch) return boldMatch[1].trim();
  const plainPattern = new RegExp(`^${escaped}:\\s*(.+)`, 'im');
  return plainPattern.test(content) ? content.match(plainPattern)[1].trim() : null;
}

/**
 * Replace field value in content
 */
function stateReplaceField(content, fieldName, newValue) {
  const escaped = fieldName.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  const boldPattern = new RegExp(`(\\*\\*${escaped}:\\*\\*\\s*)(.*)`, 'i');
  if (boldPattern.test(content)) {
    return content.replace(boldPattern, `$1${newValue}`);
  }
  const plainPattern = new RegExp(`(^${escaped}:\\s*)(.*)`, 'im');
  if (plainPattern.test(content)) {
    return content.replace(plainPattern, `$1${newValue}`);
  }
  return null;
}

/**
 * Write state with synchronized frontmatter
 */
function writeStateMd(statePath, content) {
  const body = stripFrontmatter(content);
  const fm = buildStateFrontmatter(body);
  const yamlStr = reconstructFrontmatter(fm);
  const full = `---\n${yamlStr}\n---\n\n${body}`;
  fs.writeFileSync(statePath, normalizeMd(full), 'utf-8');
}

function stripFrontmatter(content) {
  return content.replace(/^---\n[\s\S]*?\n---\n*/, '');
}

function buildStateFrontmatter(body) {
  return {
    version: '1.0',
    current_phase: stateExtractField(body, 'Current Phase') || '1',
    current_plan: stateExtractField(body, 'Current Plan') || '1',
    status: stateExtractField(body, 'Status') || 'ready',
    last_updated: new Date().toISOString(),
  };
}

/**
 * Command: Load state
 */
function cmdStateLoad(cwd, raw) {
  const statePath = path.join(cwd, '.planning', 'STATE.md');
  try {
    const content = fs.readFileSync(statePath, 'utf-8');
    output({ state_raw: content, exists: true }, raw);
  } catch {
    output({ state_raw: '', exists: false }, raw, '');
  }
}

/**
 * Command: Get state field
 */
function cmdStateGet(cwd, section, raw) {
  const statePath = path.join(cwd, '.planning', 'STATE.md');
  try {
    const content = fs.readFileSync(statePath, 'utf-8');
    if (!section) {
      output({ content }, raw);
      return;
    }
    const value = stateExtractField(content, section);
    if (value) {
      output({ [section]: value }, raw, value);
    } else {
      output({ error: `Field "${section}" not found` }, raw);
    }
  } catch {
    error('STATE.md not found');
  }
}

/**
 * Command: Update state field
 */
function cmdStateUpdate(cwd, field, value, raw) {
  if (!field || value === undefined) {
    error('field and value required for state update');
  }

  const statePath = path.join(cwd, '.planning', 'STATE.md');
  try {
    let content = fs.readFileSync(statePath, 'utf-8');
    const result = stateReplaceField(content, field, value);
    if (result) {
      content = result;
      writeStateMd(statePath, content);
      output({ updated: true, field, value }, raw, 'true');
    } else {
      output({ updated: false, reason: `Field "${field}" not found` }, raw, 'false');
    }
  } catch {
    output({ updated: false, reason: 'STATE.md not found' }, raw);
  }
}

/**
 * Command: Output state as JSON
 */
function cmdStateJson(cwd, raw) {
  const statePath = path.join(cwd, '.planning', 'STATE.md');
  if (!fs.existsSync(statePath)) {
    output({ error: 'STATE.md not found' }, raw);
    return;
  }

  const content = fs.readFileSync(statePath, 'utf-8');
  const fm = buildStateFrontmatter(stripFrontmatter(content));
  output(fm, raw, JSON.stringify(fm, null, 2));
}

module.exports = {
  cmdStateLoad,
  cmdStateGet,
  cmdStateUpdate,
  cmdStateJson,
  stateExtractField,
  stateReplaceField,
  writeStateMd,
};
```

### Step 5: Main CLI Entry Point

Create `bin/state-cli.cjs`:

```javascript
#!/usr/bin/env node

/**
 * State CLI — State management for AI workflow frameworks
 *
 * Usage: node state-cli.cjs <command> [args] [--raw] [--cwd <path>]
 *
 * Commands:
 *   state load              Load state file
 *   state get [field]       Get state field value
 *   state update <f> <v>    Update state field
 *   state json              Output state as JSON
 */

const path = require('path');
const { error } = require('./lib/core.cjs');
const state = require('./lib/state.cjs');

async function main() {
  const args = process.argv.slice(2);

  // Parse --cwd option
  let cwd = process.cwd();
  const cwdIdx = args.indexOf('--cwd');
  if (cwdIdx !== -1 && args[cwdIdx + 1]) {
    cwd = path.resolve(args[cwdIdx + 1]);
    args.splice(cwdIdx, 2);
  }

  // Parse --raw option
  const rawIdx = args.indexOf('--raw');
  const raw = rawIdx !== -1;
  if (rawIdx !== -1) args.splice(rawIdx, 1);

  const command = args[0];

  if (!command) {
    console.log(`State CLI — State management for AI workflow frameworks

Usage: state-cli <command> [args] [--raw] [--cwd <path>]

Commands:
  state load              Load state file
  state get [field]       Get state field value
  state update <f> <v>    Update state field
  state json              Output state as JSON

Options:
  --cwd <path>    Working directory (default: current directory)
  --raw            Output raw values instead of JSON`);
    process.exit(0);
  }

  switch (command) {
    case 'state': {
      const subcommand = args[1];
      switch (subcommand) {
        case 'load':
          state.cmdStateLoad(cwd, raw);
          break;
        case 'get':
          state.cmdStateGet(cwd, args[2], raw);
          break;
        case 'update':
          state.cmdStateUpdate(cwd, args[2], args[3], raw);
          break;
        case 'json':
          state.cmdStateJson(cwd, raw);
          break;
        default:
          error(`Unknown state subcommand: ${subcommand}`);
      }
      break;
    }

    default:
      error(`Unknown command: ${command}`);
  }
}

main();
```

### Step 6: Test the CLI

Create a test STATE.md:

```markdown
---
version: 1.0
current_phase: "3"
current_plan: "2"
status: executing
---

# Project State

## Current Position

**Current Phase:** 3
**Current Plan:** 2
**Status:** Executing

**Last Activity:** 2025-03-19 — Phase 3 execution started
```

Test commands:

```bash
# Get current phase
node bin/state-cli.cjs state get "Current Phase" --raw
# Output: 3

# Update status
node bin/state-cli.cjs state update Status "Ready to plan"
# Output: {"updated":true,"field":"Status","value":"Ready to plan"}

# Get state as JSON
node bin/state-cli.cjs state json
# Output: {"version":"1.0","current_phase":"3","current_plan":"2",...}
```

---

## Key Takeaways

1. **CLI tools automate repetitive operations** - State updates, template filling, and configuration management all benefit from programmatic access.

2. **Use shell scripts for simple operations** - Portability, error handling, and exit codes are essential.

3. **Use Node.js for complex operations** - Better parsing, type handling, and library ecosystem.

4. **Separate concerns into modules** - Core utilities, state operations, template handling each get their own file.

5. **Handle large outputs gracefully** - Write to temp files when exceeding buffer limits.

6. **Normalize paths for cross-platform support** - Use `path.join()` and convert to forward slashes for output.

7. **Synchronize frontmatter with content** - Keep machine-readable metadata in sync with human-readable markdown.

---

## See Also

- [Context File Design](06_context-file-design.md) - Structure and design of context files
- [State Management](../02-core-components/state-management.md) - State file concepts
- [Schema Reference](../05-reference/01_schema-reference.md) - File format specifications