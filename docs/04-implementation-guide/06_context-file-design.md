# Context File Design

This guide explains how to design and implement context files for AI workflow frameworks. Context files are the stateful backbone that enables persistent, resumable workflows across sessions.

## Prerequisites

Before reading this section, you should understand:
- [What an AI Workflow Framework is](../01-foundations/what-is-ai-workflow-framework.md)
- [Core Concepts](../01-foundations/core-concepts.md)
- [State Management](../02-core-components/state-management.md)

---

## Overview

Context files solve a fundamental problem: AI sessions have no memory. Each session starts fresh, unaware of previous work. Context files bridge this gap by providing:

| Capability | Without Context Files | With Context Files |
|-----------|----------------------|-------------------|
| Session continuity | AI must be re-taught everything | Instant context restoration |
| State tracking | Manual progress notes | Automatic state persistence |
| Decision history | Lost between sessions | Accumulated knowledge |
| Workflow resumption | Start from scratch | Continue exactly where you left off |

---

## File-Based State Machine Design

Context files implement a state machine where each file represents a state and transitions happen through file modifications.

### State Machine Model

```
                    ┌──────────────────────────────────────┐
                    │                                      │
                    ▼                                      │
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    │
│ Planning│───▶│ Ready   │───▶│Executing│───▶│Complete │────┘
└─────────┘    └─────────┘    └─────────┘    └─────────┘
     │              │               │              │
     │              │               │              │
     ▼              ▼               ▼              ▼
 ROADMAP.md    STATE.md      PLAN.md       SUMMARY.md
 PROJECT.md                  CONTEXT.md     STATE.md
```

### File Types and Purposes

| File | Purpose | Read By | Written By |
|------|---------|---------|------------|
| `STATE.md` | Current position, accumulated context | All agents | State CLI, completion hooks |
| `PROJECT.md` | Long-term project memory | All agents | User, rare updates |
| `ROADMAP.md` | Phase definitions and progress | Planners | Phase transitions |
| `CONTEXT.md` | Phase-specific decisions | Researchers, planners | User discussion |
| `PLAN.md` | Task breakdown | Executors | Planners |
| `SUMMARY.md` | Completed work record | Reviewers, state | Executors |

### State Transitions

Each workflow phase corresponds to state transitions:

```javascript
// State transition definitions
const TRANSITIONS = {
  'new-project': {
    creates: ['PROJECT.md', 'ROADMAP.md', 'STATE.md'],
    next_state: 'ready-to-plan',
  },
  'plan-phase': {
    reads: ['PROJECT.md', 'ROADMAP.md', 'STATE.md', 'CONTEXT.md'],
    creates: ['PLAN.md'],
    next_state: 'ready-to-execute',
  },
  'execute-phase': {
    reads: ['PROJECT.md', 'STATE.md', 'PLAN.md'],
    creates: ['SUMMARY.md'],
    next_state: 'verifying',
  },
  'verify-phase': {
    reads: ['PLAN.md', 'SUMMARY.md'],
    creates: ['VERIFICATION.md'],
    next_state: 'complete',
  },
  'complete-phase': {
    reads: ['SUMMARY.md', 'VERIFICATION.md'],
    updates: ['STATE.md', 'ROADMAP.md'],
    next_state: 'ready-to-plan',
  },
};
```

---

## State File Structure: YAML Frontmatter + Markdown Body

Context files use a hybrid structure: machine-readable frontmatter followed by human-readable markdown.

### Anatomy of a Context File

```markdown
---
# YAML Frontmatter (machine-readable)
phase: "03-auth-feature"
plan: "02"
type: execute
wave: 1
depends_on: ["01-setup-database"]
files_modified: []
autonomous: true
created: 2025-03-19
status: ready
---

# Phase 3 Plan 2: User Authentication (Human-readable)

## Objective
Implement user authentication with email/password and OAuth providers.

## Context
@.planning/PROJECT.md
@.planning/STATE.md

## Tasks
... (markdown content for humans)
```

### Why This Structure?

**Frontmatter** provides:
- Structured metadata for programmatic access
- Quick filtering (find all plans in wave 1)
- Consistent fields across file types

**Markdown body** provides:
- Human-readable documentation
- Rich formatting (lists, tables, code blocks)
- Easy editing without special tools

### Frontmatter Schema

```yaml
# Common fields (all files)
created: ISO-8601 date
updated: ISO-8601 date
status: draft | ready | in_progress | complete | blocked

# STATE.md specific
current_phase: string (e.g., "03")
current_plan: string (e.g., "02")
total_plans: integer
progress: object { percent: number, completed: number, total: number }

# PLAN.md specific
phase: string (phase ID)
plan: string (plan number)
type: execute | research | design | review
wave: integer
depends_on: array of plan IDs
autonomous: boolean
must_haves:
  truths: array
  artifacts: array
  key_links: array

# SUMMARY.md specific
duration: string (e.g., "45min")
tasks_completed: integer
files_modified: array
key_decisions: array
```

### Parsing Frontmatter

```javascript
/**
 * Extract frontmatter from file content
 */
function extractFrontmatter(content) {
  const frontmatter = {};
  const match = content.match(/^---\r?\n([\s\S]+?)\r?\n---/);
  if (!match) return frontmatter;

  const yaml = match[1];
  const lines = yaml.split(/\r?\n/);

  let currentKey = null;
  let currentObj = null;
  let currentArray = null;

  for (const line of lines) {
    if (line.trim() === '') continue;

    // Calculate indentation level
    const indent = line.match(/^(\s*)/)[1].length;

    // Key: value pattern
    const keyMatch = line.match(/^(\s*)([a-zA-Z0-9_-]+):\s*(.*)/);
    if (keyMatch) {
      const key = keyMatch[2];
      const value = keyMatch[3].trim();

      if (value === '' || value === '[') {
        // Nested object or array
        frontmatter[key] = value === '[' ? [] : {};
        currentKey = key;
        currentObj = frontmatter[key];
        currentArray = value === '[' ? [] : null;
      } else if (value.startsWith('[') && value.endsWith(']')) {
        // Inline array
        frontmatter[key] = value.slice(1, -1)
          .split(',')
          .map(s => s.trim().replace(/^["']|["']$/g, ''))
          .filter(Boolean);
        currentKey = null;
      } else {
        // Simple value
        frontmatter[key] = value.replace(/^["']|["']$/g, '');
        currentKey = null;
      }
    } else if (line.trim().startsWith('- ')) {
      // Array item
      const itemValue = line.trim().slice(2).replace(/^["']|["']$/g, '');
      if (Array.isArray(currentObj)) {
        currentObj.push(itemValue);
      } else if (currentKey && Array.isArray(frontmatter[currentKey])) {
        frontmatter[currentKey].push(itemValue);
      }
    }
  }

  return frontmatter;
}
```

### Reconstructing Frontmatter

```javascript
/**
 * Reconstruct YAML frontmatter from object
 */
function reconstructFrontmatter(obj) {
  const lines = [];

  for (const [key, value] of Object.entries(obj)) {
    if (value === null || value === undefined) continue;

    if (Array.isArray(value)) {
      if (value.length === 0) {
        lines.push(`${key}: []`);
      } else if (value.every(v => typeof v === 'string') &&
                 value.length <= 3 &&
                 value.join(', ').length < 60) {
        // Compact inline array for small arrays
        lines.push(`${key}: [${value.join(', ')}]`);
      } else {
        // Multi-line array
        lines.push(`${key}:`);
        for (const item of value) {
          lines.push(`  - ${item}`);
        }
      }
    } else if (typeof value === 'object') {
      // Nested object
      lines.push(`${key}:`);
      for (const [subkey, subval] of Object.entries(value)) {
        if (subval !== null && subval !== undefined) {
          if (Array.isArray(subval)) {
            lines.push(`  ${subkey}: [${subval.join(', ')}]`);
          } else {
            lines.push(`  ${subkey}: ${subval}`);
          }
        }
      }
    } else {
      // Simple value
      const sv = String(value);
      if (sv.includes(':') || sv.includes('#')) {
        lines.push(`${key}: "${sv}"`);
      } else {
        lines.push(`${key}: ${sv}`);
      }
    }
  }

  return lines.join('\n');
}

/**
 * Create complete file content with frontmatter
 */
function createFileContent(frontmatter, body) {
  const yaml = reconstructFrontmatter(frontmatter);
  return `---\n${yaml}\n---\n\n${body}\n`;
}
```

---

## Propagation Patterns

Context files propagate information through workflows using explicit references and read sequences.

### Reference Pattern: @-File Inclusion

Files reference each other using `@` notation:

```markdown
## Context
@.planning/PROJECT.md
@.planning/ROADMAP.md
@.planning/STATE.md
@.planning/phases/03-auth/02-CONTEXT.md
```

Agents expand these references to include context:

```javascript
/**
 * Expand @-file references in content
 */
function expandReferences(content, cwd) {
  const refPattern = /@([^\s\n]+)/g;
  const expanded = content.replace(refPattern, (match, refPath) => {
    const fullPath = path.join(cwd, refPath);
    if (fs.existsSync(fullPath)) {
      const refContent = fs.readFileSync(fullPath, 'utf-8');
      // Extract key sections, not full file
      const summary = summarizeContext(refContent);
      return `--- BEGIN ${refPath} ---\n${summary}\n--- END ${refPath} ---`;
    }
    return `--- FILE NOT FOUND: ${refPath} ---`;
  });
  return expanded;
}

function summarizeContext(content) {
  // Extract frontmatter and first few sections
  const lines = content.split('\n');
  const sections = [];
  let inFrontmatter = false;
  let sectionCount = 0;

  for (const line of lines) {
    if (line === '---') {
      inFrontmatter = !inFrontmatter;
      continue;
    }
    if (line.startsWith('## ')) {
      sectionCount++;
      if (sectionCount > 3) break; // Limit sections
    }
    sections.push(line);
  }

  return sections.join('\n');
}
```

### Read Sequences

Each workflow defines a read sequence that determines which files the AI reads first:

```javascript
const READ_SEQUENCES = {
  'new-project': [
    'STATE.md',         // Check if already initialized
    // Then prompt user for requirements
  ],

  'plan-phase': [
    'STATE.md',         // Current position
    'PROJECT.md',      // Project requirements
    'ROADMAP.md',      // Phase definitions
    'CONTEXT.md',      // Phase decisions
    'phases/*/SUMMARY.md',  // Previous work
  ],

  'execute-phase': [
    'STATE.md',        // Current position
    'PROJECT.md',      // Requirements reference
    'PLAN.md',         // Current tasks
    'CONTEXT.md',      // Decisions context
  ],

  'verify-phase': [
    'PLAN.md',         // What was planned
    'SUMMARY.md',      // What was done
    'VERIFICATION.md', // Verification checklist
  ],
};
```

### State Update Propagation

When state changes, dependent files must be updated:

```javascript
/**
 * Propagate state changes to dependent files
 */
function propagateStateChange(cwd, change) {
  const statePath = path.join(cwd, '.planning', 'STATE.md');
  let content = fs.readFileSync(statePath, 'utf-8');

  // Update state fields
  switch (change.type) {
    case 'phase-complete':
      content = stateReplaceField(content, 'Current Phase', change.nextPhase);
      content = stateReplaceField(content, 'Current Plan', '1');
      content = stateReplaceField(content, 'Status', 'Ready to plan');
      break;

    case 'plan-complete':
      content = stateReplaceField(content, 'Current Plan', change.nextPlan);
      if (change.nextPlan > change.totalPlans) {
        content = stateReplaceField(content, 'Status', 'Phase complete');
      }
      break;

    case 'blocker-add':
      content = addBlocker(content, change.blocker);
      break;

    case 'decision-add':
      content = addDecision(content, change.decision);
      // Also update PROJECT.md for long-term storage
      updateProjectDecisions(cwd, change.decision);
      break;
  }

  // Sync frontmatter
  const synced = syncStateFrontmatter(content, cwd);
  fs.writeFileSync(statePath, normalizeMd(synced), 'utf-8');
}
```

---

## Size Limits and Degradation Thresholds

Context files must stay manageable. Large files overwhelm AI context windows.

### Recommended Size Limits

| File Type | Recommended Max | Hard Max | What to Trim |
|-----------|-----------------|----------|--------------|
| `STATE.md` | 100 lines | 200 lines | Old decisions, resolved blockers |
| `PROJECT.md` | 500 lines | 1000 lines | Detailed history, archived decisions |
| `ROADMAP.md` | 200 lines | 500 lines | Completed phases (archive them) |
| `CONTEXT.md` | 200 lines | 400 lines | Deferred ideas, verbose explanations |
| `PLAN.md` | 200 lines | 400 lines | Verbose descriptions |
| `SUMMARY.md` | 150 lines | 300 lines | Verbose explanations |

### Degradation Strategy

When files exceed limits, apply systematic degradation:

```javascript
const SIZE_LIMITS = {
  'STATE.md': { soft: 100, hard: 200 },
  'PROJECT.md': { soft: 500, hard: 1000 },
  'ROADMAP.md': { soft: 200, hard: 500 },
  'CONTEXT.md': { soft: 200, hard: 400 },
  'PLAN.md': { soft: 200, hard: 400 },
  'SUMMARY.md': { soft: 150, hard: 300 },
};

function trimFile(content, fileType) {
  const limits = SIZE_LIMITS[fileType];
  const lines = content.split('\n');

  if (lines.length <= limits.soft) return content;

  // Soft limit: warn but allow
  if (lines.length <= limits.hard) {
    console.warn(`${fileType} approaching size limit (${lines.length}/${limits.hard} lines)`);
    return content;
  }

  // Hard limit: apply trimming strategy
  console.warn(`${fileType} exceeds hard limit, applying degradation`);

  switch (fileType) {
    case 'STATE.md':
      return trimState(content, limits.soft);

    case 'PROJECT.md':
      return trimProject(content, limits.soft);

    case 'ROADMAP.md':
      return trimRoadmap(content, limits.soft);

    default:
      return trimGeneric(content, limits.soft);
  }
}

function trimState(content, targetLines) {
  let lines = content.split('\n');

  // Remove resolved blockers
  lines = removeSection(lines, '### Blockers', /None/);

  // Keep only 5 most recent decisions
  lines = limitSection(lines, '### Decisions', 5);

  // Remove old session continuity
  lines = removeSection(lines, '## Session Continuity');

  return lines.join('\n');
}

function trimProject(content, targetLines) {
  let lines = content.split('\n');

  // Archive decisions older than 30 days
  lines = archiveOldDecisions(lines, 30);

  // Summarize long requirement lists
  lines = summarizeListSection(lines, '## Requirements', 10);

  return lines.join('\n');
}

function trimRoadmap(content, targetLines) {
  // Move completed phases to archive
  // This requires creating a MILESTONES.md for history
  let lines = content.split('\n');

  // Find completed phases
  const completedPhases = extractCompletedPhases(lines);

  // Remove completed phase sections
  for (const phase of completedPhases) {
    lines = removePhaseSection(lines, phase);
  }

  return lines.join('\n');
}
```

### Content Prioritization

When trimming, preserve content in priority order:

**STATE.md priorities:**
1. Current position (phase, plan, status)
2. Active blockers
3. Recent decisions (last 5)
4. Session continuity

**PROJECT.md priorities:**
1. Core value statement
2. Active requirements
3. Key decisions table
4. Tech stack
5. History (lowest priority)

**CONTEXT.md priorities:**
1. Phase boundary
2. Implementation decisions
3. Canonical references
4. Specific ideas
5. Deferred ideas (lowest priority)

---

## Naming Conventions and Organization

### Directory Structure

```
.planning/
├── PROJECT.md           # Long-term project memory
├── ROADMAP.md           # Phase definitions and progress
├── STATE.md             # Current position and context
├── MILESTONES.md        # Shipped milestone history
├── config.json          # Framework configuration
├── WAITING.json         # Decision point signal (optional)
│
├── phases/              # Phase-specific files
│   ├── 01-setup/
│   │   ├── 01-PLAN.md
│   │   ├── 01-SUMMARY.md
│   │   ├── 01-CONTEXT.md
│   │   └── 01-VERIFICATION.md
│   ├── 02-core-feature/
│   │   ├── 01-PLAN.md
│   │   ├── 01-SUMMARY.md
│   │   └── 02-PLAN.md
│   └── 03-auth/
│       └── ...
│
├── todos/               # Captured ideas
│   ├── pending/
│   │   ├── idea-1.md
│   │   └── idea-2.md
│   └── completed/
│       └── done-1.md
│
└── milestones/          # Archived phases
    └── v1.0-phases/
        └── ...
```

### File Naming Patterns

| File Type | Pattern | Example |
|-----------|---------|---------|
| Plan | `{phase}-{plan}-PLAN.md` | `03-02-PLAN.md` |
| Summary | `{phase}-{plan}-SUMMARY.md` | `03-02-SUMMARY.md` |
| Context | `{phase}-CONTEXT.md` | `03-CONTEXT.md` |
| Verification | `{phase}-VERIFICATION.md` | `03-VERIFICATION.md` |
| Research | `{phase}-{plan}-RESEARCH.md` | `03-02-RESEARCH.md` |
| Todo | `{slug}.md` | `add-dark-mode.md` |

### Phase Directory Names

```javascript
/**
 * Normalize phase number for consistent naming
 */
function normalizePhaseName(phase) {
  const match = String(phase).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);
  if (!match) return phase;

  const padded = match[1].padStart(2, '0');
  const letter = match[2] ? match[2].toUpperCase() : '';
  const decimal = match[3] || '';

  return padded + letter + decimal;
}

// Examples:
// normalizePhaseName('3')      → '03'
// normalizePhaseName('12')     → '12'
// normalizePhaseName('3A')     → '03A'
// normalizePhaseName('3.1')    → '03.1'
```

### Slug Generation

```javascript
/**
 * Generate URL-safe slug from text
 */
function generateSlug(text) {
  if (!text) return null;
  return text
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '');
}

// Examples:
// generateSlug('User Authentication')  → 'user-authentication'
// generateSlug('API: Rate Limiting')  → 'api-rate-limiting'
// generateSlug('Fix #123')            → 'fix-123'
```

---

## Context File Lifecycle

### Creation

Files are created at specific workflow points:

```
Project Start
    │
    ├── PROJECT.md (created by init)
    ├── ROADMAP.md (created by init)
    └── STATE.md (created by init)

Phase Start
    │
    └── CONTEXT.md (created by user discussion)

Plan Creation
    │
    └── NN-PLAN.md (created by planner)

Execution Start
    │
    └── NN-RESEARCH.md (optional, created by researcher)

Execution Complete
    │
    └── NN-SUMMARY.md (created by executor)

Phase Complete
    │
    └── NN-VERIFICATION.md (created by verifier)
```

### Updates

Files are updated at specific triggers:

```javascript
const UPDATE_TRIGGERS = {
  'STATE.md': {
    'plan-complete': ['Current Plan', 'Status', 'Last Activity'],
    'phase-complete': ['Current Phase', 'Status', 'Progress'],
    'blocker-found': ['Blockers section'],
    'blocker-resolved': ['Blockers section'],
    'decision-made': ['Decisions section'],
  },

  'PROJECT.md': {
    'decision-made': ['Key Decisions table'],
    'requirement-clarified': ['Requirements section'],
    'tech-stack-change': ['Tech Stack section'],
  },

  'ROADMAP.md': {
    'phase-complete': ['Phase checkbox', 'Progress table'],
    'phase-added': ['Phase list'],
  },
};
```

### Archival

Completed phases should be archived to prevent ROADMAP.md bloat:

```javascript
/**
 * Archive completed phases to milestones directory
 */
function archiveCompletedPhases(cwd, milestoneVersion) {
  const phasesDir = path.join(cwd, '.planning', 'phases');
  const milestonesDir = path.join(cwd, '.planning', 'milestones');
  const archiveDir = path.join(milestonesDir, `${milestoneVersion}-phases`);

  // Create archive directory
  fs.mkdirSync(archiveDir, { recursive: true });

  // Get current milestone phases from ROADMAP.md
  const roadmapPath = path.join(cwd, '.planning', 'ROADMAP.md');
  const roadmap = fs.readFileSync(roadmapPath, 'utf-8');
  const completedPhases = extractCompletedPhases(roadmap);

  // Move completed phase directories
  for (const phase of completedPhases) {
    const phaseDir = path.join(phasesDir, phase);
    if (fs.existsSync(phaseDir)) {
      fs.renameSync(phaseDir, path.join(archiveDir, phase));
    }
  }

  // Update ROADMAP.md to remove archived phases
  const updatedRoadmap = removeArchivedPhases(roadmap, completedPhases);
  fs.writeFileSync(roadmapPath, normalizeMd(updatedRoadmap), 'utf-8');
}
```

### Reading Order

Files should be read in a specific order to build context incrementally:

```javascript
/**
 * Get ordered read sequence for a workflow
 */
function getReadSequence(workflow, cwd) {
  const sequences = {
    'init': [
      'STATE.md',           // Check if already initialized
    ],
    'plan': [
      'STATE.md',          // Current position
      'PROJECT.md',        // Project requirements
      'ROADMAP.md',        // Phase definitions
      'phases/*/CONTEXT.md', // Phase decisions
    ],
    'execute': [
      'STATE.md',          // Current position
      'PROJECT.md',        // Requirements reference
      'phases/*/PLAN.md',  // Current tasks
      'phases/*/CONTEXT.md', // Decisions
    ],
    'verify': [
      'phases/*/PLAN.md',  // What was planned
      'phases/*/SUMMARY.md', // What was done
    ],
    'resume': [
      'STATE.md',          // Last position
      '.continue-here*.md', // Resume instructions if exists
      'PROJECT.md',        // Project context
    ],
  };

  return sequences[workflow] || sequences['resume'];
}

/**
 * Read files in sequence and accumulate context
 */
async function readContextFiles(cwd, sequence) {
  const context = {};

  for (const pattern of sequence) {
    const files = await glob(pattern, { cwd });

    for (const file of files) {
      const filePath = path.join(cwd, file);
      if (fs.existsSync(filePath)) {
        const content = fs.readFileSync(filePath, 'utf-8');
        const frontmatter = extractFrontmatter(content);
        const key = path.basename(file, '.md').toLowerCase();
        context[key] = {
          path: file,
          frontmatter,
          content,
        };
      }
    }
  }

  return context;
}
```

---

## Complete Worked Example: State File

Let's build a complete STATE.md implementation.

### Step 1: Define the Template

Create a template with all required sections:

```markdown
# Project State

## Project Reference

See: .planning/PROJECT.md (updated [date])

**Core value:** [One-liner describing the project's core value]
**Current focus:** [Current phase name]

## Current Position

Phase: [X] of [Y] ([Phase name])
Plan: [A] of [B] in current phase
Status: [Ready to plan / Planning / Ready to execute / In progress / Phase complete]
Last activity: [YYYY-MM-DD] — [What happened]

Progress: [░░░░░░░░░░] 0%

## Performance Metrics

**Velocity:**
- Total plans completed: [N]
- Average duration: [X] min

**By Phase:**
| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| - | - | - | - |

## Accumulated Context

### Decisions

Recent decisions affecting current work:
- [Phase X]: [Decision summary]

### Pending Todos

None yet.

### Blockers/Concerns

None.

## Session Continuity

Last session: [YYYY-MM-DD HH:MM]
Stopped at: [Description of last completed action]
Resume file: [Path or "None"]
```

### Step 2: Implement State Operations

```javascript
/**
 * State — STATE.md operations module
 */

const fs = require('fs');
const path = require('path');

class StateManager {
  constructor(projectRoot) {
    this.projectRoot = projectRoot;
    this.statePath = path.join(projectRoot, '.planning', 'STATE.md');
  }

  /**
   * Load current state
   */
  load() {
    if (!fs.existsSync(this.statePath)) {
      return this.createDefault();
    }

    const content = fs.readFileSync(this.statePath, 'utf-8');
    return {
      frontmatter: extractFrontmatter(content),
      body: stripFrontmatter(content),
      raw: content,
    };
  }

  /**
   * Create default state
   */
  createDefault() {
    const today = new Date().toISOString().split('T')[0];
    return {
      frontmatter: {
        version: '1.0',
        current_phase: '1',
        current_plan: '1',
        status: 'ready',
        progress: { percent: 0, completed: 0, total: 0 },
        last_updated: today,
      },
      body: this.defaultBody(today),
      raw: null,
    };
  }

  /**
   * Get field value
   */
  getField(state, fieldName) {
    // Check frontmatter first
    if (state.frontmatter[fieldName] !== undefined) {
      return state.frontmatter[fieldName];
    }
    // Then check body
    return this.bodyExtractField(state.body, fieldName);
  }

  /**
   * Set field value
   */
  setField(state, fieldName, value) {
    // Update frontmatter
    state.frontmatter[fieldName] = value;
    state.frontmatter.last_updated = new Date().toISOString();

    // Update body
    state.body = this.bodyReplaceField(state.body, fieldName, value);

    return state;
  }

  /**
   * Add decision to accumulated context
   */
  addDecision(state, decision) {
    const entry = `- [Phase ${state.frontmatter.current_phase}]: ${decision}`;
    const sectionPattern = /(###?\s*Decisions\s*\n)([\s\S]*?)(?=\n###?|\n##[^#]|$)/i;

    state.body = state.body.replace(sectionPattern, (match, header, content) => {
      const updated = content.replace(/None yet\.?\s*\n?/gi, '');
      return `${header}${updated.trimEnd()}\n${entry}\n`;
    });

    state.frontmatter.last_updated = new Date().toISOString();
    return state;
  }

  /**
   * Add blocker
   */
  addBlocker(state, blocker) {
    const entry = `- ${blocker}`;
    const sectionPattern = /(###?\s*Blockers?\s*\n)([\s\S]*?)(?=\n###?|\n##[^#]|$)/i;

    state.body = state.body.replace(sectionPattern, (match, header, content) => {
      const updated = content.replace(/None\.?\s*\n?/gi, '');
      return `${header}${updated.trimEnd()}\n${entry}\n`;
    });

    state.frontmatter.last_updated = new Date().toISOString();
    return state;
  }

  /**
   * Resolve blocker
   */
  resolveBlocker(state, blockerText) {
    const sectionPattern = /(###?\s*Blockers?\s*\n)([\s\S]*?)(?=\n###?|\n##[^#]|$)/i;

    state.body = state.body.replace(sectionPattern, (match, header, content) => {
      const lines = content.split('\n');
      const filtered = lines.filter(line => {
        if (!line.startsWith('- ')) return true;
        return !line.toLowerCase().includes(blockerText.toLowerCase());
      });
      let newBody = filtered.join('\n');
      if (!newBody.includes('- ')) {
        newBody = 'None.\n';
      }
      return `${header}${newBody}`;
    });

    state.frontmatter.last_updated = new Date().toISOString();
    return state;
  }

  /**
   * Update progress bar
   */
  updateProgress(state, completed, total) {
    const percent = total > 0 ? Math.round((completed / total) * 100) : 0;
    const barWidth = 10;
    const filled = Math.round(percent / 100 * barWidth);
    const bar = '\u2588'.repeat(filled) + '\u2591'.repeat(barWidth - filled);
    const progressStr = `[${bar}] ${percent}%`;

    state.body = this.bodyReplaceField(state.body, 'Progress', progressStr);
    state.frontmatter.progress = { percent, completed, total };
    state.frontmatter.last_updated = new Date().toISOString();

    return state;
  }

  /**
   * Save state to file
   */
  save(state) {
    const yaml = reconstructFrontmatter(state.frontmatter);
    const content = `---\n${yaml}\n---\n\n${state.body}`;
    fs.writeFileSync(this.statePath, normalizeMd(content), 'utf-8');
    return state;
  }

  /**
   * Extract field from body
   */
  bodyExtractField(body, fieldName) {
    const escaped = fieldName.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
    const boldPattern = new RegExp(`\\*\\*${escaped}:\\*\\*\\s*(.+)`, 'i');
    const match = body.match(boldPattern);
    return match ? match[1].trim() : null;
  }

  /**
   * Replace field in body
   */
  bodyReplaceField(body, fieldName, value) {
    const escaped = fieldName.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
    const boldPattern = new RegExp(`(\\*\\*${escaped}:\\*\\*\\s*).*`, 'i');
    if (boldPattern.test(body)) {
      return body.replace(boldPattern, `$1${value}`);
    }
    const plainPattern = new RegExp(`(^${escaped}:\\s*).*`, 'im');
    if (plainPattern.test(body)) {
      return body.replace(plainPattern, `$1${value}`);
    }
    return body;
  }

  /**
   * Default body template
   */
  defaultBody(date) {
    return `# Project State

## Project Reference

See: .planning/PROJECT.md (updated ${date})

**Core value:** [One-liner from PROJECT.md]
**Current focus:** Phase 1

## Current Position

Phase: 1 of ? (Setup)
Plan: 1 of ?
Status: Ready to plan
Last activity: ${date} — Project initialized

Progress: [░░░░░░░░░░] 0%

## Performance Metrics

**Velocity:**
- Total plans completed: 0
- Average duration: -
- Total execution time: 0 hours

**By Phase:**
| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| - | - | - | - |

## Accumulated Context

### Decisions

None yet.

### Pending Todos

None yet.

### Blockers/Concerns

None.

## Session Continuity

Last session: ${date}
Stopped at: Project initialized
Resume file: None
`;
  }
}

// Helper functions
function extractFrontmatter(content) {
  const frontmatter = {};
  const match = content.match(/^---\r?\n([\s\S]+?)\r?\n---/);
  if (!match) return frontmatter;

  const yaml = match[1];
  for (const line of yaml.split(/\r?\n/)) {
    const keyMatch = line.match(/^([a-zA-Z0-9_-]+):\s*(.*)/);
    if (keyMatch) {
      const value = keyMatch[2].trim();
      frontmatter[keyMatch[1]] = value.startsWith('[')
        ? value.slice(1, -1).split(',').map(s => s.trim())
        : value;
    }
  }
  return frontmatter;
}

function stripFrontmatter(content) {
  return content.replace(/^---\n[\s\S]*?\n---\n*/, '');
}

function reconstructFrontmatter(obj) {
  const lines = [];
  for (const [key, value] of Object.entries(obj)) {
    if (value === null || value === undefined) continue;
    if (typeof value === 'object' && !Array.isArray(value)) {
      lines.push(`${key}:`);
      for (const [k, v] of Object.entries(value)) {
        if (v !== null && v !== undefined) lines.push(`  ${k}: ${v}`);
      }
    } else {
      lines.push(`${key}: ${Array.isArray(value) ? `[${value.join(', ')}]` : value}`);
    }
  }
  return lines.join('\n');
}

function normalizeMd(content) {
  return content.replace(/\r\n/g, '\n').replace(/\n{3,}/g, '\n\n').replace(/\n*$/, '\n');
}

module.exports = { StateManager };
```

### Step 3: Using the State Manager

```javascript
const { StateManager } = require('./lib/state.cjs');

const state = new StateManager('/path/to/project');

// Load current state
const current = state.load();

// Get field
const phase = state.getField(current, 'current_phase');
console.log(`Current phase: ${phase}`);

// Update field
state.setField(current, 'Status', 'Executing Phase 3');

// Add decision
state.addDecision(current, 'Using SQLite for local caching');

// Add blocker
state.addBlocker(current, 'Waiting for API key from ops team');

// Update progress
state.updateProgress(current, 5, 12);

// Save changes
state.save(current);
```

### Step 4: State File Example

After several operations, STATE.md might look like:

```markdown
---
version: 1.0
current_phase: "03"
current_plan: "02"
status: executing
progress:
  percent: 42
  completed: 5
  total: 12
last_updated: 2025-03-19T14:30:00Z
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2025-03-19)

**Core value:** Fast, reliable file synchronization with conflict resolution
**Current focus:** Phase 3 — Authentication

## Current Position

Phase: 3 of 5 (Authentication)
Plan: 2 of 4 in current phase
Status: Executing
Last activity: 2025-03-19 — Started OAuth integration

Progress: [████░░░░░░] 42%

## Performance Metrics

**Velocity:**
- Total plans completed: 5
- Average duration: 18 min

**By Phase:**
| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| 01-setup | 2 | 34min | 17min |
| 02-core | 3 | 56min | 19min |

## Accumulated Context

### Decisions

- [Phase 01]: Using SQLite for local caching
- [Phase 02]: Conflict resolution via operational transforms
- [Phase 02]: Background sync every 30 seconds

### Pending Todos

- Consider compression for large files
- Review security audit results

### Blockers/Concerns

- Waiting for API key from ops team

## Session Continuity

Last session: 2025-03-19T14:00:00Z
Stopped at: OAuth provider integration started
Resume file: None
```

---

## Key Takeaways

1. **Context files are state machines** - Each file represents a state, transitions happen through modifications.

2. **YAML frontmatter + Markdown body** - Machine-readable metadata with human-readable documentation.

3. **Reference pattern with @-notation** - Files reference each other explicitly for context propagation.

4. **Size limits matter** - Keep STATE.md under 100 lines, PROJECT.md under 500 lines.

5. **Consistent naming is critical** - Use normalized phase numbers and slugs for predictable file paths.

6. **Read sequences build context** - Define which files to read in what order for each workflow.

7. **Sync frontmatter with body** - Keep machine-readable metadata in sync with human-readable content.

8. **Archive completed phases** - Prevent ROADMAP.md bloat by moving completed phases to milestones.

---

## See Also

- [State Management](../02-core-components/state-management.md) - State file concepts
- [Building CLI Tools](05_building-cli-tools.md) - Programmatic state operations
- [Schema Reference](../05-reference/01_schema-reference.md) - File format specifications
- [Verification Patterns](../03-advanced-patterns/03_verification-patterns.md) - Ensuring state consistency