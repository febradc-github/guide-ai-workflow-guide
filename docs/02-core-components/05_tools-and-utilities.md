# Tools and Utilities

This document explains the CLI tools and utility functions that support framework operations. These tools provide the programmatic layer for state management, validation, and workflow automation.

## Prerequisites

Before reading this section, you should understand:
- [Anatomy of a Framework](../01-foundations/anatomy-of-a-framework.md) - Where tools fit in the architecture
- [Core Concepts](../01-foundations/core-concepts.md) - Understanding phased workflows
- [Skills and Commands](01_skills-and-commands.md) - How commands invoke tools

---

## Why Frameworks Need Tools

Skills and commands define **what** the framework does. Tools and utilities define **how** it does it programmatically. They serve as the programmatic interface that:

1. **Eliminates repetition** - Common operations become reusable functions
2. **Ensures consistency** - Same operation produces same result every time
3. **Enables automation** - Agents can invoke tools without human intervention
4. **Provides validation** - Quality gates that can be checked programmatically

### The Tooling Layer

```
User Input
    |
    v
+------------------+
| Skills/Commands   |  <- What to do (workflows)
+------------------+
         |
         v
+------------------+
| Tools/Utilities  |  <- How to do it (operations)
+------------------+
         |
         v
+------------------+
| Files & State    |  <- Where data lives
+------------------+
```

---

## CLI Tool Architecture

### Command Router Pattern

The main CLI tool acts as a command router, dispatching to domain-specific modules:

```javascript
// gsd-tools.cjs - Main entry point

const state = require('./lib/state.cjs');
const phase = require('./lib/phase.cjs');
const verify = require('./lib/verify.cjs');
// ... other modules

async function main() {
  const args = process.argv.slice(2);
  const command = args[0];

  switch (command) {
    case 'state':
      const subcommand = args[1];
      if (subcommand === 'load') {
        state.cmdStateLoad(cwd, raw);
      } else if (subcommand === 'update') {
        state.cmdStateUpdate(cwd, args[2], args[3]);
      }
      // ... more state commands
      break;

    case 'verify':
      const verifySubcommand = args[1];
      if (verifySubcommand === 'plan-structure') {
        verify.cmdVerifyPlanStructure(cwd, args[2], raw);
      }
      // ... more verify commands
      break;
  }
}
```

**Benefits of this pattern:**

| Benefit | Description |
|---------|-------------|
| Single entry point | All operations go through one file |
| Modular organization | Each domain has its own module |
| Consistent interface | All commands follow the same patterns |
| Easy testing | Modules can be tested independently |

### Module Organization

Organize utilities by domain:

```
bin/
├── gsd-tools.cjs          # Main CLI entry point
└── lib/
    ├── core.cjs           # Shared utilities (output, error, path handling)
    ├── state.cjs          # State management operations
    ├── phase.cjs          # Phase CRUD operations
    ├── roadmap.cjs        # Roadmap parsing and updates
    ├── verify.cjs          # Verification and validation
    ├── template.cjs       # Template filling
    ├── frontmatter.cjs    # YAML frontmatter parsing
    ├── commands.cjs       # Miscellaneous utilities
    ├── config.cjs         # Configuration management
    ├── init.cjs           # Compound context loading
    ├── milestone.cjs      # Milestone operations
    └── model-profiles.cjs # Model resolution table
```

---

## Core Utilities

Every framework needs foundational utilities that are reused across all operations.

### Output Functions

Consistent output formatting ensures tools can be consumed programmatically:

```javascript
// core.cjs - Output handling

function output(result, raw, rawValue) {
  if (raw && rawValue !== undefined) {
    // Raw mode: simple value for machine parsing
    process.stdout.write(String(rawValue));
  } else {
    // JSON mode: structured data
    const json = JSON.stringify(result, null, 2);
    // Large payloads exceed buffer limits
    if (json.length > 50000) {
      const tmpPath = path.join(require('os').tmpdir(), `gsd-${Date.now()}.json`);
      fs.writeFileSync(tmpPath, json, 'utf-8');
      process.stdout.write('@file:' + tmpPath);
    } else {
      process.stdout.write(json);
    }
  }
  process.exit(0);
}

function error(message) {
  process.stderr.write('Error: ' + message + '\n');
  process.exit(1);
}
```

**Usage patterns:**

```bash
# JSON output (default)
$ node gsd-tools.cjs state load
{"milestone": "v1.0", "phase": "1", ...}

# Raw output (for scripts)
$ node gsd-tools.cjs find-phase 1 --raw
.planning/phases/01-setup
```

### Path Utilities

Cross-platform path handling:

```javascript
// core.cjs - Path normalization

function toPosixPath(p) {
  // Normalize Windows paths to forward slashes
  return p.split(path.sep).join('/');
}

// Usage in output
const relPath = toPosixPath(path.relative(cwd, filePath));
// Always outputs: .planning/phases/01-setup/PLAN.md
// Never: .planning\phases\01-setup\PLAN.md
```

### File Utilities

Safe file operations with error handling:

```javascript
// core.cjs - Safe file reading

function safeReadFile(filePath) {
  try {
    return fs.readFileSync(filePath, 'utf-8');
  } catch {
    return null; // Return null instead of throwing
  }
}

// Usage
const configContent = safeReadFile(configPath);
if (!configContent) {
  // File doesn't exist - handle gracefully
  return defaults;
}
```

### Git Utilities

Wrapping git commands safely:

```javascript
// core.cjs - Git operations

function execGit(cwd, args) {
  const result = spawnSync('git', args, {
    cwd,
    stdio: 'pipe',
    encoding: 'utf-8',
  });
  return {
    exitCode: result.status ?? 1,
    stdout: (result.stdout ?? '').toString().trim(),
    stderr: (result.stderr ?? '').toString().trim(),
  };
}

// Usage: Check if path is gitignored
function isGitIgnored(cwd, targetPath) {
  try {
    execSync('git check-ignore -q --no-index -- ' + targetPath, {
      cwd,
      stdio: 'pipe',
    });
    return true;
  } catch {
    return false;
  }
}
```

---

## State Management Tools

State management is central to framework operation. Tools must read, update, and query state efficiently.

### Reading State

Load state as structured JSON:

```javascript
// state.cjs - Load state

function cmdStateLoad(cwd, raw) {
  const statePath = path.join(cwd, '.planning', 'STATE.md');
  const content = safeReadFile(statePath);

  if (!content) {
    output({ error: 'STATE.md not found' }, raw);
    return;
  }

  const frontmatter = extractFrontmatter(content);
  // Also parse body sections...

  output({
    milestone: frontmatter.milestone,
    phase: frontmatter.phase,
    plan: frontmatter.plan,
    status: frontmatter.status,
    // ... more fields
  }, raw);
}
```

### Updating State

Atomic field updates with validation:

```javascript
// state.cjs - Update field

function cmdStateUpdate(cwd, field, value, raw) {
  const statePath = path.join(cwd, '.planning', 'STATE.md');
  const content = fs.readFileSync(statePath, 'utf-8');
  const fm = extractFrontmatter(content);

  // Validate field is allowed
  const allowedFields = ['phase', 'plan', 'status', 'milestone'];
  if (!allowedFields.includes(field)) {
    error(`Cannot update field: ${field}`);
    return;
  }

  fm[field] = value;

  const newContent = spliceFrontmatter(content, fm);
  fs.writeFileSync(statePath, normalizeMd(newContent), 'utf-8');

  output({ updated: true, field, value }, raw);
}
```

### State Snapshot

Full state parsing for context loading:

```javascript
// state.cjs - Structured snapshot

function cmdStateSnapshot(cwd, raw) {
  // Parse everything into a structured format
  // Used by init commands for workflow context

  return {
    position: { phase, plan, milestone },
    decisions: parseDecisions(content),
    blockers: parseBlockers(content),
    metrics: parseMetrics(content),
    sessionLog: parseSessionLog(content),
  };
}
```

---

## Validation Tools

Validation tools ensure data integrity and catch issues early.

### Plan Structure Validation

Verify plan files have required elements:

```javascript
// verify.cjs - Plan structure check

function cmdVerifyPlanStructure(cwd, filePath, raw) {
  const content = safeReadFile(filePath);
  const fm = extractFrontmatter(content);
  const errors = [];
  const warnings = [];

  // Check required frontmatter
  const required = ['phase', 'plan', 'type', 'wave', 'depends_on', 'files_modified'];
  for (const field of required) {
    if (fm[field] === undefined) {
      errors.push(`Missing required field: ${field}`);
    }
  }

  // Parse and validate task elements
  const taskPattern = /<task[^>]*>([\s\S]*?)<\/task>/g;
  const tasks = [];
  let taskMatch;

  while ((taskMatch = taskPattern.exec(content)) !== null) {
    const taskContent = taskMatch[1];
    const nameMatch = taskContent.match(/<name>([\s\S]*?)<\/name>/);
    const taskName = nameMatch ? nameMatch[1].trim() : 'unnamed';

    if (!nameMatch) errors.push('Task missing <name> element');
    if (!/<action>/.test(taskContent)) errors.push(`Task '${taskName}' missing <action>`);
    if (!/<verify>/.test(taskContent)) warnings.push(`Task '${taskName}' missing <verify>`);

    tasks.push({ name: taskName });
  }

  if (tasks.length === 0) warnings.push('No <task> elements found');

  output({
    valid: errors.length === 0,
    errors,
    warnings,
    task_count: tasks.length,
  }, raw, errors.length === 0 ? 'valid' : 'invalid');
}
```

### Phase Completeness Check

Verify all plans have corresponding summaries:

```javascript
// verify.cjs - Phase completeness

function cmdVerifyPhaseCompleteness(cwd, phase, raw) {
  const phaseInfo = findPhaseInternal(cwd, phase);
  const phaseDir = path.join(cwd, phaseInfo.directory);
  const files = fs.readdirSync(phaseDir);

  const plans = files.filter(f => f.endsWith('-PLAN.md'));
  const summaries = files.filter(f => f.endsWith('-SUMMARY.md'));

  const planIds = new Set(plans.map(p => p.replace('-PLAN.md', '')));
  const summaryIds = new Set(summaries.map(s => s.replace('-SUMMARY.md', '')));

  const incomplete = [...planIds].filter(id => !summaryIds.has(id));
  const orphans = [...summaryIds].filter(id => !planIds.has(id));

  output({
    complete: incomplete.length === 0,
    plan_count: plans.length,
    summary_count: summaries.length,
    incomplete_plans: incomplete,
    orphan_summaries: orphans,
  }, raw);
}
```

### Health Check

Comprehensive project integrity check:

```javascript
// verify.cjs - Health validation

function cmdValidateHealth(cwd, options, raw) {
  const errors = [];
  const warnings = [];
  const repairs = [];

  // Check 1: .planning/ exists
  if (!fs.existsSync(path.join(cwd, '.planning'))) {
    errors.push({
      code: 'E001',
      message: '.planning/ directory not found',
      fix: 'Run /new-project to initialize',
    });
  }

  // Check 2: PROJECT.md exists with required sections
  const projectPath = path.join(cwd, '.planning', 'PROJECT.md');
  if (fs.existsSync(projectPath)) {
    const content = fs.readFileSync(projectPath, 'utf-8');
    if (!content.includes('## What This Is')) {
      warnings.push({ message: 'PROJECT.md missing section: What This Is' });
    }
  }

  // Check 3: STATE.md references valid phases
  // Check 4: config.json valid
  // Check 5: Phase directory naming
  // ... more checks

  // Perform repairs if requested
  if (options.repair && repairs.length > 0) {
    for (const repair of repairs) {
      // Execute repair logic
    }
  }

  output({
    status: errors.length > 0 ? 'broken' : warnings.length > 0 ? 'degraded' : 'healthy',
    errors,
    warnings,
    repairs_performed: repairs,
  }, raw);
}
```

---

## Template System

Templates ensure consistent document structure across the framework.

### Template Selection

Automatically select appropriate template based on content:

```javascript
// template.cjs - Template selection

function cmdTemplateSelect(cwd, planPath, raw) {
  const content = fs.readFileSync(planPath, 'utf-8');

  // Analyze content
  const taskCount = (content.match(/###\s*Task\s*\d+/g) || []).length;
  const hasDecisions = /decision/gi.test(content);
  const fileMentions = (content.match(/`([^`]+\.[a-zA-Z]+)`/g) || []).length;

  let template = 'templates/summary-standard.md';
  let type = 'standard';

  if (taskCount <= 2 && fileMentions <= 3 && !hasDecisions) {
    template = 'templates/summary-minimal.md';
    type = 'minimal';
  } else if (hasDecisions || fileCount > 6 || taskCount > 5) {
    template = 'templates/summary-complex.md';
    type = 'complex';
  }

  output({ template, type, taskCount, fileCount, hasDecisions }, raw);
}
```

### Template Filling

Generate pre-filled documents from templates:

```javascript
// template.cjs - Template filling

function cmdTemplateFill(cwd, templateType, options, raw) {
  const phaseInfo = findPhaseInternal(cwd, options.phase);
  const today = new Date().toISOString().split('T')[0];

  let frontmatter, body, fileName;

  switch (templateType) {
    case 'summary':
      frontmatter = {
        phase: options.phase,
        plan: options.plan,
        subsystem: '[primary category]',
        tags: [],
        provides: [],
        'key-decisions': [],
        duration: '[X]min',
        completed: today,
      };
      body = generateSummaryBody(options);
      fileName = `${options.phase}-${options.plan}-SUMMARY.md`;
      break;

    case 'plan':
      frontmatter = {
        phase: options.phase,
        plan: options.plan,
        type: options.type || 'execute',
        wave: options.wave || 1,
        depends_on: [],
        files_modified: [],
        must_haves: { truths: [], artifacts: [], key_links: [] },
      };
      body = generatePlanBody(options);
      fileName = `${options.phase}-${options.plan}-PLAN.md`;
      break;
  }

  const content = `---\n${reconstructFrontmatter(frontmatter)}\n---\n\n${body}\n`;
  const outPath = path.join(cwd, phaseInfo.directory, fileName);

  fs.writeFileSync(outPath, normalizeMd(content), 'utf-8');
  output({ created: true, path: outPath }, raw);
}
```

---

## Frontmatter Parsing

YAML frontmatter is the standard for metadata in framework files.

### Extraction

Parse YAML frontmatter into structured objects:

```javascript
// frontmatter.cjs - Parsing

function extractFrontmatter(content) {
  const frontmatter = {};
  const match = content.match(/^---\r?\n([\s\S]+?)\r?\n---/);

  if (!match) return frontmatter;

  const yaml = match[1];
  const lines = yaml.split(/\r?\n/);

  // Track nested objects with stack
  let stack = [{ obj: frontmatter, key: null, indent: -1 }];

  for (const line of lines) {
    if (line.trim() === '') continue;

    // Calculate indentation
    const indent = line.match(/^(\s*)/)[1].length;

    // Pop stack to appropriate level
    while (stack.length > 1 && indent <= stack[stack.length - 1].indent) {
      stack.pop();
    }

    const current = stack[stack.length - 1];

    // Parse key: value
    const keyMatch = line.match(/^(\s*)([a-zA-Z0-9_-]+):\s*(.*)/);
    if (keyMatch) {
      const key = keyMatch[2];
      const value = keyMatch[3].trim();

      if (value === '' || value === '[') {
        // Nested object or array
        current.obj[key] = value === '[' ? [] : {};
        stack.push({ obj: current.obj[key], key: null, indent });
      } else if (value.startsWith('[') && value.endsWith(']')) {
        // Inline array
        current.obj[key] = value.slice(1, -1).split(',').map(s => s.trim());
      } else {
        // Simple value
        current.obj[key] = value.replace(/^["']|["']$/g, '');
      }
    } else if (line.trim().startsWith('- ')) {
      // Array item
      const itemValue = line.trim().slice(2);
      if (Array.isArray(current.obj)) {
        current.obj.push(itemValue);
      }
    }
  }

  return frontmatter;
}
```

### Serialization

Reconstruct YAML from objects:

```javascript
// frontmatter.cjs - Serialization

function reconstructFrontmatter(obj) {
  const lines = [];

  for (const [key, value] of Object.entries(obj)) {
    if (value === null || value === undefined) continue;

    if (Array.isArray(value)) {
      if (value.every(v => typeof v === 'string') && value.length <= 3) {
        // Inline short arrays
        lines.push(`${key}: [${value.join(', ')}]`);
      } else {
        // Multi-line arrays
        lines.push(`${key}:`);
        for (const item of value) {
          lines.push(`  - ${item}`);
        }
      }
    } else if (typeof value === 'object') {
      // Nested objects
      lines.push(`${key}:`);
      for (const [subkey, subval] of Object.entries(value)) {
        lines.push(`  ${subkey}: ${subval}`);
      }
    } else {
      // Simple values
      lines.push(`${key}: ${value}`);
    }
  }

  return lines.join('\n');
}
```

### Splicing

Update frontmatter in place:

```javascript
// frontmatter.cjs - Splicing

function spliceFrontmatter(content, newObj) {
  const yamlStr = reconstructFrontmatter(newObj);
  const match = content.match(/^---\r?\n[\s\S]+?\r?\n---/);

  if (match) {
    // Replace existing frontmatter
    return `---\n${yamlStr}\n---` + content.slice(match[0].length);
  }

  // Add new frontmatter
  return `---\n${yamlStr}\n---\n\n` + content;
}
```

---

## Phase Management Tools

Phases are the primary organizational unit in framework projects.

### Phase Discovery

Find phase directories by number:

```javascript
// core.cjs - Phase lookup

function findPhaseInternal(cwd, phase) {
  const phasesDir = path.join(cwd, '.planning', 'phases');
  const normalized = normalizePhaseName(phase); // "01" from "1" or "01"

  // Search current phases
  const entries = fs.readdirSync(phasesDir, { withFileTypes: true });
  const dirs = entries.filter(e => e.isDirectory()).map(e => e.name);

  const match = dirs.find(d => d.startsWith(normalized));
  if (!match) return null;

  // Parse phase info
  const dirMatch = match.match(/^(\d+[A-Z]?(?:\.\d+)*)-?(.*)/);
  const phaseNumber = dirMatch ? dirMatch[1] : normalized;
  const phaseName = dirMatch && dirMatch[2] ? dirMatch[2] : null;
  const phaseSlug = phaseName ? phaseName.toLowerCase().replace(/[^a-z0-9]+/g, '-') : null;

  return {
    found: true,
    directory: `.planning/phases/${match}`,
    phase_number: phaseNumber,
    phase_name: phaseName,
    phase_slug: phaseSlug,
    plans: files.filter(f => f.endsWith('-PLAN.md')),
    summaries: files.filter(f => f.endsWith('-SUMMARY.md')),
  };
}
```

### Phase Number Comparison

Handle complex phase numbering:

```javascript
// core.cjs - Phase comparison

function comparePhaseNum(a, b) {
  // Parse phase numbers: 01, 01A, 01.1, 01A.2
  const pa = String(a).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);
  const pb = String(b).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);

  if (!pa || !pb) return String(a).localeCompare(String(b));

  // Compare integer part
  const intDiff = parseInt(pa[1], 10) - parseInt(pb[1], 10);
  if (intDiff !== 0) return intDiff;

  // Compare letter: no letter < letter
  const la = (pa[2] || '').toUpperCase();
  const lb = (pb[2] || '').toUpperCase();
  if (la !== lb) {
    if (!la) return -1;
    if (!lb) return 1;
    return la < lb ? -1 : 1;
  }

  // Compare decimal segments: 01A.1 < 01A.2
  const aDecParts = pa[3] ? pa[3].slice(1).split('.').map(p => parseInt(p, 10)) : [];
  const bDecParts = pb[3] ? pb[3].slice(1).split('.').map(p => parseInt(p, 10)) : [];

  for (let i = 0; i < Math.max(aDecParts.length, bDecParts.length); i++) {
    const av = aDecParts[i] || 0;
    const bv = bDecParts[i] || 0;
    if (av !== bv) return av - bv;
  }

  return 0;
}
```

---

## Command Utilities

Miscellaneous utilities that support commands.

### Slug Generation

Create URL-safe identifiers:

```javascript
// commands.cjs - Slug generation

function cmdGenerateSlug(text, raw) {
  const slug = text
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '');

  output({ slug }, raw, slug);
}

// Usage
// Input: "User Authentication Flow"
// Output: "user-authentication-flow"
```

### Progress Rendering

Display project status:

```javascript
// commands.cjs - Progress display

function cmdProgressRender(cwd, format, raw) {
  const phasesDir = path.join(cwd, '.planning', 'phases');
  const phases = [];

  // Scan phase directories
  const entries = fs.readdirSync(phasesDir, { withFileTypes: true });
  const dirs = entries.filter(e => e.isDirectory()).map(e => e.name);

  for (const dir of dirs) {
    const files = fs.readdirSync(path.join(phasesDir, dir));
    const plans = files.filter(f => f.endsWith('-PLAN.md')).length;
    const summaries = files.filter(f => f.endsWith('-SUMMARY.md')).length;

    let status;
    if (plans === 0) status = 'Pending';
    else if (summaries >= plans) status = 'Complete';
    else if (summaries > 0) status = 'In Progress';
    else status = 'Planned';

    phases.push({
      number: dir.match(/^(\d+)/)?.[1],
      name: dir.split('-').slice(1).join(' '),
      plans,
      summaries,
      status,
    });
  }

  if (format === 'table') {
    // Render markdown table
    let out = '| Phase | Name | Plans | Status |\n';
    out += '|-------|------|-------|--------|\n';
    for (const p of phases) {
      out += `| ${p.number} | ${p.name} | ${p.summaries}/${p.plans} | ${p.status} |\n`;
    }
    output({ rendered: out }, raw, out);
  } else {
    output({ phases }, raw);
  }
}
```

---

## Real Examples from GSD

The GSD framework provides a comprehensive reference implementation with 11 domain modules:

### Core Module Pattern

Each module follows a consistent pattern:

```javascript
// Module structure example (lib/state.cjs)

const fs = require('fs');
const path = require('path');
const { output, error, normalizeMd } = require('./core.cjs');

// Internal helper functions
function parseStateFile(content) { /* ... */ }
function serializeState(state) { /* ... */ }

// Command functions (exported)
function cmdStateLoad(cwd, raw) { /* ... */ }
function cmdStateUpdate(cwd, field, value, raw) { /* ... */ }
function cmdStateSnapshot(cwd, raw) { /* ... */ }

module.exports = {
  cmdStateLoad,
  cmdStateUpdate,
  cmdStateSnapshot,
  // ... other exports
};
```

### GSD Module Inventory

| Module | Purpose | Key Functions |
|--------|---------|---------------|
| `core.cjs` | Shared utilities | `output()`, `error()`, `normalizeMd()`, `execGit()` |
| `state.cjs` | State management | `cmdStateLoad()`, `cmdStateUpdate()`, `cmdStateSnapshot()` |
| `phase.cjs` | Phase operations | `cmdFindPhase()`, `cmdPhaseAdd()`, `cmdPhaseRemove()` |
| `roadmap.cjs` | Roadmap parsing | `cmdRoadmapAnalyze()`, `cmdRoadmapGetPhase()` |
| `verify.cjs` | Validation | `cmdValidateHealth()`, `cmdVerifyPlanStructure()` |
| `template.cjs` | Templates | `cmdTemplateSelect()`, `cmdTemplateFill()` |
| `frontmatter.cjs` | YAML handling | `extractFrontmatter()`, `spliceFrontmatter()` |
| `commands.cjs` | Misc utilities | `cmdGenerateSlug()`, `cmdProgressRender()`, `cmdWebsearch()` |
| `config.cjs` | Configuration | `cmdConfigGet()`, `cmdConfigSet()` |
| `init.cjs` | Context loading | `cmdInitExecutePhase()`, `cmdInitNewProject()` |
| `milestone.cjs` | Milestones | `cmdMilestoneComplete()` |

---

## Shell Script Integration

While Node.js handles complex operations, shell scripts provide the command-line interface.

### Portability Patterns

Write shell scripts that work across platforms:

```bash
#!/bin/bash
# Portable patterns for framework tools

# Use portable options
set -euo pipefail 2>/dev/null || set -e  # Bash/mksh vs sh

# Portable path handling
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Check for dependencies
command -v node >/dev/null 2>&1 || {
  echo "Error: Node.js is required but not installed."
  exit 1
}

# Invoke Node.js tools
node "$SCRIPT_DIR/lib/main.cjs" "$@"
```

### Error Handling

Robust error handling in shell:

```bash
#!/bin/bash
set -e  # Exit on error

# Trap errors for cleanup
cleanup() {
  echo "Error occurred, cleaning up..."
  # Remove temp files, restore state, etc.
}

trap cleanup EXIT

# Main logic
main() {
  # Validate inputs
  if [[ -z "${1:-}" ]]; then
    echo "Usage: $0 <phase>"
    exit 1
  fi

  # Run tool with error checking
  result=$(node gsd-tools.cjs find-phase "$1") || {
    echo "Error: Phase not found"
    exit 1
  }

  echo "Found: $result"
}

main "$@"
```

---

## Validation Patterns

### Input Validation

Always validate inputs before processing:

```javascript
function cmdPhaseAdd(cwd, description, raw) {
  // Validate required parameters
  if (!description) {
    error('description required for phase add');
    return;
  }

  // Validate description length
  if (description.length > 200) {
    error('description must be 200 characters or less');
    return;
  }

  // Proceed with validated input
  // ...
}
```

### File Existence Checks

```javascript
function safeOperation(filePath) {
  if (!fs.existsSync(filePath)) {
    output({ error: 'File not found', path: filePath }, raw);
    return;
  }

  // Proceed with operation
}
```

### Gitignore Handling

```javascript
function shouldCommit(cwd) {
  const config = loadConfig(cwd);

  // Check config
  if (!config.commit_docs) {
    return { commit: false, reason: 'commit_docs_disabled' };
  }

  // Check if .planning is gitignored
  if (isGitIgnored(cwd, '.planning')) {
    return { commit: false, reason: 'gitignored' };
  }

  return { commit: true };
}
```

---

## Best Practices

### 1. Consistent Output Format

Always return structured JSON:

```javascript
// Good
output({ phase: '01', status: 'complete', plans: 5 }, raw);

// Bad
console.log('Phase 01 is complete');
```

### 2. Raw Mode for Scripts

Support raw output for shell integration:

```javascript
function cmdFindPhase(cwd, phase, raw) {
  const result = findPhaseInternal(cwd, phase);

  // JSON for programs, simple value for scripts
  output(result, raw, result?.directory);
}

// Shell usage
PHASE_DIR=$(node gsd-tools.cjs find-phase 1 --raw)
```

### 3. Graceful Degradation

Handle missing data gracefully:

```javascript
function getMilestoneInfo(cwd) {
  try {
    const roadmap = fs.readFileSync(path.join(cwd, '.planning', 'ROADMAP.md'), 'utf-8');
    const match = roadmap.match(/v(\d+\.\d+)/);
    return { version: match ? match[0] : 'v1.0' };
  } catch {
    return { version: 'v1.0' }; // Default
  }
}
```

### 4. Large Payload Handling

Write large outputs to temp files:

```javascript
function output(result, raw, rawValue) {
  const json = JSON.stringify(result, null, 2);

  if (json.length > 50000) {
    // Too large for stdout
    const tmpPath = path.join(require('os').tmpdir(), `gsd-${Date.now()}.json`);
    fs.writeFileSync(tmpPath, json, 'utf-8');
    process.stdout.write('@file:' + tmpPath);
  } else {
    process.stdout.write(json);
  }
}
```

### 5. Markdown Normalization

Ensure generated markdown is IDE-friendly:

```javascript
function normalizeMd(content) {
  // MD022: Blank lines around headings
  // MD031: Blank lines around code blocks
  // MD032: Blank lines around lists
  // MD047: File ends with newline

  let text = content.replace(/\r\n/g, '\n');
  // ... normalization logic
  text = text.replace(/\n{3,}/g, '\n\n');
  text = text.replace(/\n*$/, '\n');
  return text;
}
```

---

## Key Takeaways

| Pattern | Description | Benefit |
|---------|-------------|---------|
| Command router | Single entry point dispatching to modules | Maintainability, testability |
| Raw mode | Simple output for scripts | Shell integration |
| Structured output | JSON for all results | Programmatic consumption |
| Graceful defaults | Fallback values when data missing | Robustness |
| Large payload handling | Temp files for big data | Buffer overflow prevention |
| Markdown normalization | IDE-friendly formatting | Developer experience |

Tools and utilities are the foundation that enables skills and commands to work reliably. They handle the "how" of framework operations while skills define the "what" of workflows.

---

## See Also

- [Skills and Commands](01_skills-and-commands.md) - How commands invoke tools
- [Hooks](03_hooks.md) - Lifecycle event handlers that use tools
- [Schema Reference](../05-reference/01_schema-reference.md) - Data structures for context files
- [Glossary](../05-reference/03_glossary.md) - Term definitions