# Hooks

Hooks are lifecycle event handlers that run automatically at specific points in an AI workflow framework. They enable you to intercept, validate, or respond to framework actions without modifying the core workflow logic.

## Prerequisites

Before reading this document, you should understand:
- [What an AI Workflow Framework is](../01-foundations/what-is-ai-workflow-framework.md)
- [Core Concepts](../01-foundations/core-concepts.md)
- [Anatomy of a Framework](../01-foundations/anatomy-of-a-framework.md)

---

## What Are Hooks?

A **hook** is a lifecycle event handler that executes at predefined points in the framework's operation. Think of hooks as automatic triggers that run before or after specific actions, similar to git hooks or database triggers.

Hooks enable:
- **Validation** before actions occur
- **Cleanup** after actions complete
- **Initialization** when sessions start
- **Integration** with external tools and systems

### Hook Position in the Lifecycle

```
Session Start
    |
    v
[session-start hook]  <--- Initialize context, restore state
    |
    v
Tool Execution Loop
    |
    v
[pre-tool-use hook]    <--- Validate before each action
    |
    v
Tool Executes
    |
    v
[post-tool-use hook]  <--- Cleanup after each action
    |
    v
Session End
```

---

## Hook Types

### session-start: Initialization

The `session-start` hook runs when a new AI session begins. Use it to:

- Restore context from previous sessions
- Initialize environment settings
- Load project-specific configurations
- Display welcome information or status

**When it runs:** Once, at the beginning of each AI session.

**Common use cases:**
- Context restoration from STATE.md
- Environment validation
- Project status display
- Loading user preferences

```
Example: Context Restoration Hook
1. Read STATE.md for current progress
2. Read PROJECT.md for architecture context
3. Display: "Continuing from: Implementing user auth"
4. Make context available to the AI
```

### pre-tool-use: Validation Before Actions

The `pre-tool-use` hook runs before each tool invocation (file read, file write, shell command, etc.). Use it to:

- Validate permissions before actions
- Enforce safety boundaries
- Log or audit actions
- Block dangerous operations

**When it runs:** Before every tool call the AI makes.

**Common use cases:**
- Permission checks (can this file be modified?)
- Safety guards (prevent destructive operations)
- Audit logging
- Rate limiting

```
Example: Git Safety Hook
Before tool execution:
1. Check if operation modifies .git directory
2. If yes, block and warn: "Direct .git modification blocked"
3. If no, allow operation to proceed
```

### post-tool-use: Cleanup After Actions

The `post-tool-use` hook runs after each tool invocation completes. Use it to:

- Clean up temporary resources
- Format modified files
- Update state tracking
- Trigger notifications

**When it runs:** After every tool call completes (success or failure).

**Common use cases:**
- Auto-formatting modified files
- Updating state files
- Cleanup of temporary resources
- Success/failure notifications

```
Example: Auto-Format Hook
After file modification:
1. Check if file matches format patterns (*.ts, *.js, etc.)
2. Run linter/formatter: "prettier --write <file>"
3. Report any formatting issues
```

---

## Configuration Patterns

### JSON Configuration

Hooks are typically configured in a JSON file that defines which hooks run and when:

```json
{
  "hooks": {
    "session-start": [
      {
        "name": "context-restoration",
        "script": "hooks/session-start",
        "description": "Restores project context from state files"
      }
    ],
    "pre-tool-use": [
      {
        "name": "git-safety",
        "script": "hooks/pre-tool-use/git-safety.sh",
        "description": "Prevents direct .git modifications"
      },
      {
        "name": "permission-check",
        "script": "hooks/pre-tool-use/permissions.sh",
        "description": "Validates file permissions before modification"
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

### Shell Script Handlers

Each hook typically points to a shell script that performs the actual work:

```bash
#!/bin/bash
# hooks/session-start

# Context restoration on session start
# Reads state files and prepares context for the AI

STATE_FILE="STATE.md"
PROJECT_FILE="PROJECT.md"

echo "=== Session Start: Context Restoration ==="

# Check if state file exists
if [ -f "$STATE_FILE" ]; then
    echo "Current milestone: $(grep 'Milestone:' $STATE_FILE | head -1)"
    echo "Last updated: $(grep 'Updated:' $STATE_FILE | head -1)"
else
    echo "No state file found. Starting fresh session."
fi

# Check project context
if [ -f "$PROJECT_FILE" ]; then
    echo "Project context loaded from $PROJECT_FILE"
fi

exit 0
```

### Hook Input and Output

Hooks receive information through environment variables or standard input, and communicate results through exit codes and output:

```bash
#!/bin/bash
# hooks/pre-tool-use/git-safety.sh

# Git safety hook - blocks direct modifications to .git

TOOL_NAME="$TOOL_USE_TOOL"       # Which tool is being called
TOOL_INPUT="$TOOL_USE_INPUT"     # Tool input as JSON

# Check for .git path in file operations
if echo "$TOOL_INPUT" | grep -q '\.git'; then
    echo "BLOCKED: Direct modification of .git directory is not allowed"
    echo "Use git commands instead of direct file operations"
    exit 2  # Non-zero exit blocks the operation
fi

exit 0  # Zero exit allows the operation
```

---

## Safety Considerations

### Permission Boundaries

Hooks must respect permission boundaries to prevent unintended damage:

| Boundary | Enforcement |
|----------|-------------|
| System files | Block modifications outside project directory |
| Git internals | Block direct .git modifications |
| Environment files | Block modification of .env files |
| Credentials | Block reading/writing credential files |

**Implementation pattern:**

```bash
# Define allowed paths
ALLOWED_PATHS=("src/" "docs/" "tests/" "config/")

# Check if target path is allowed
is_allowed() {
    local path="$1"
    for allowed in "${ALLOWED_PATHS[@]}"; do
        if [[ "$path" == "$allowed"* ]]; then
            return 0
        fi
    done
    return 1
}
```

### Error Handling in Hooks

Hooks must handle errors gracefully to avoid disrupting the workflow:

```bash
#!/bin/bash
# Error handling pattern for hooks

set -e  # Exit on error

# Cleanup function for error recovery
cleanup() {
    echo "Hook error occurred, cleaning up..."
    # Remove temp files, restore state, etc.
}

trap cleanup EXIT

# Main hook logic
main() {
    # Validate inputs
    if [ -z "$TOOL_INPUT" ]; then
        echo "Warning: No tool input provided"
        exit 0  # Allow operation to continue
    fi

    # Process hook logic
    process_input "$TOOL_INPUT"
}

main "$@"
```

**Exit code conventions:**

| Code | Meaning | Behavior |
|------|---------|----------|
| 0 | Success | Allow operation to proceed |
| 1 | Warning | Log warning, allow operation |
| 2 | Block | Prevent operation, show message |
| 3+ | Error | Unexpected error, block operation |

---

## When Hooks Add Value vs. Overhead

### Hooks Add Value When

| Use Case | Value |
|----------|-------|
| Context restoration | Eliminates manual context setup each session |
| Safety guards | Prevents costly mistakes automatically |
| Auto-formatting | Ensures consistent code style without manual effort |
| Audit logging | Maintains compliance without conscious effort |
| Permission validation | Enforces rules consistently |

### Hooks Create Overhead When

| Situation | Why It's Overhead |
|------------|-------------------|
| Slow execution | Every tool call waits for hook |
| Complex logic | Debugging becomes difficult |
| Redundant checks | Hook duplicates framework behavior |
| Frequent failures | Workflow becomes frustrating |
| No clear benefit | Hook runs but provides no value |

### Decision Framework

Use hooks when:
- The benefit is clear and measurable
- The hook runs quickly (under 100ms typically)
- The logic is simple and testable
- The same check would be done manually otherwise

Avoid hooks when:
- The check is complex and slow
- The hook duplicates framework functionality
- Failure would block important work
- The same result can be achieved simpler

---

## Examples

### Auto-Format on Save Hook

This hook automatically formats modified files after they are written:

```json
// hooks.json
{
  "hooks": {
    "post-tool-use": [
      {
        "name": "auto-format",
        "script": "hooks/post-tool-use/format.sh",
        "description": "Auto-format modified files",
        "enabled": true
      }
    ]
  }
}
```

```bash
#!/bin/bash
# hooks/post-tool-use/format.sh

FILE_PATH="$TOOL_USE_FILE_PATH"

# Only format specific file types
case "$FILE_PATH" in
    *.ts|*.js|*.tsx|*.jsx)
        prettier --write "$FILE_PATH" 2>/dev/null
        echo "Formatted: $FILE_PATH"
        ;;
    *.py)
        black "$FILE_PATH" 2>/dev/null
        echo "Formatted: $FILE_PATH"
        ;;
    *.go)
        gofmt -w "$FILE_PATH" 2>/dev/null
        echo "Formatted: $FILE_PATH"
        ;;
esac

exit 0
```

### Context Restoration on Session Start

This hook loads previous session state when a new session begins:

```json
// hooks.json
{
  "hooks": {
    "session-start": [
      {
        "name": "context-restoration",
        "script": "hooks/session-start/restore-context.sh",
        "description": "Restore project context from state files"
      }
    ]
  }
}
```

```bash
#!/bin/bash
# hooks/session-start/restore-context.sh

echo "=== Restoring Session Context ==="

# Read state file
if [ -f "STATE.md" ]; then
    CURRENT_MILESTONE=$(grep -A1 "Current Milestone:" STATE.md | tail -1)
    echo "Resuming: $CURRENT_MILESTONE"

    BLOCKERS=$(grep -A5 "Blockers:" STATE.md | grep "^-" | head -3)
    if [ -n "$BLOCKERS" ]; then
        echo "Active Blockers:"
        echo "$BLOCKERS"
    fi
else
    echo "No previous state found. Starting fresh."
fi

# Read project context
if [ -f "PROJECT.md" ]; then
    echo "Project context loaded from PROJECT.md"
fi

echo "=== Context Restoration Complete ==="
exit 0
```

### Git Safety Checks Hook

This hook prevents direct modifications to the .git directory:

```json
// hooks.json
{
  "hooks": {
    "pre-tool-use": [
      {
        "name": "git-safety",
        "script": "hooks/pre-tool-use/git-safety.sh",
        "description": "Prevent direct .git modifications"
      }
    ]
  }
}
```

```bash
#!/bin/bash
# hooks/pre-tool-use/git-safety.sh

TOOL_INPUT="$TOOL_USE_INPUT"

# Parse file path from JSON input
FILE_PATH=$(echo "$TOOL_INPUT" | grep -o '"file_path"[[:space:]]*:[[:space:]]*"[^"]*"' | head -1 | sed 's/.*"file_path"[[:space:]]*:[[:space:]]*"\([^"]*\)".*/\1/')

# Block .git directory modifications
if [[ "$FILE_PATH" == *.git* ]] || [[ "$FILE_PATH" == *".git/"* ]]; then
    echo "BLOCKED: Direct modification of .git directory"
    echo ""
    echo "Reason: Modifying .git directly can corrupt the repository"
    echo "Solution: Use git commands for version control operations"
    exit 2
fi

# Block force operations on git-related files
if [[ "$FILE_PATH" == *.gitignore* ]] || [[ "$FILE_PATH" == *.gitmodules* ]]; then
    echo "WARNING: Modifying git configuration file"
    echo "Ensure this is intentional and won't affect team workflows"
fi

exit 0
```

---

## Best Practices

### Keep Hooks Fast

Hooks run on every relevant event. Slow hooks slow down the entire workflow:

```bash
# BAD: Slow hook that runs full test suite
npm test  # This takes seconds/minutes

# GOOD: Fast validation
eslint --max-warnings=0 "$FILE_PATH"  # This takes milliseconds
```

### Make Hooks Fail-Safe

Hooks should fail gracefully without blocking work unnecessarily:

```bash
# GOOD: Continue on non-critical failure
if ! command -v prettier &>/dev/null; then
    echo "Warning: prettier not found, skipping format"
    exit 0
fi
```

### Log Hook Activity

For debugging and auditing, log hook activity:

```bash
LOG_FILE=".framework/hooks.log"

log_hook() {
    local hook_name="$1"
    local message="$2"
    echo "[$(date -Iseconds)] [$hook_name] $message" >> "$LOG_FILE"
}
```

### Test Hooks Independently

Write tests for your hooks to ensure they work correctly:

```bash
# Test that git-safety hook blocks .git modifications
test_git_safety_blocks_git_dir() {
    export TOOL_USE_INPUT='{"file_path": ".git/config"}'

    ./hooks/pre-tool-use/git-safety.sh
    result=$?

    if [ $result -eq 2 ]; then
        echo "PASS: Git safety hook blocks .git directory"
    else
        echo "FAIL: Expected exit code 2, got $result"
    fi
}
```

---

## Node.js Hook Implementation

For complex hook logic, Node.js provides more capabilities than shell scripts: file I/O, JSON parsing, API calls, and complex conditionals.

### stdin/stdout Communication Pattern

Hooks receive input through stdin and communicate results through stdout:

```javascript
#!/usr/bin/env node
// Hook receives JSON via stdin
let input = '';

process.stdin.setEncoding('utf8');
process.stdin.on('data', chunk => input += chunk);
process.stdin.on('end', () => {
    try {
        const data = JSON.parse(input);
        // Process data...

        // Output result via stdout
        const result = { /* ... */ };
        process.stdout.write(JSON.stringify(result));
    } catch (e) {
        // Silent fail - don't break tool execution
        process.exit(0);
    }
});
```

**Key points:**
- Read input from stdin (JSON format)
- Write output to stdout
- Exit with code 0 for success, non-zero for block/warn
- Never throw unhandled exceptions

### Timeout Management

Hooks must complete quickly. Use timeouts to prevent hanging:

```javascript
#!/usr/bin/env node
// Timeout guard: exit silently if stdin doesn't arrive
const STDIN_TIMEOUT = 3000; // 3 seconds

const stdinTimeout = setTimeout(() => process.exit(0), STDIN_TIMEOUT);

let input = '';
process.stdin.setEncoding('utf8');
process.stdin.on('data', chunk => input += chunk);
process.stdin.on('end', () => {
    clearTimeout(stdinTimeout);
    // Process input...
});
```

**Why timeouts matter:**
- Windows/Git Bash may have pipe issues
- Large outputs can cause slow piping
- Platform may kill process after timeout
- Better to exit silently than hang

### Input Data Structure

Hooks receive structured data:

```javascript
// Input structure varies by hook type
const data = {
    // Session information
    session_id: 'abc123',
    workspace: { current_dir: '/path/to/project' },

    // Tool use data (for pre-tool-use / post-tool-use)
    tool_name: 'Write',
    tool_input: { file_path: '/src/file.ts', content: '...' },

    // Context window data (for statusline hooks)
    model: { display_name: 'Claude' },
    context_window: { remaining_percentage: 65 }
};
```

### Real Example: Statusline Hook (gsd-statusline.js)

From the Get Shit Done framework, this hook displays context usage in the statusline:

```javascript
#!/usr/bin/env node
// Shows: model | current task | directory | context usage

const fs = require('fs');
const path = require('path');

let input = '';
const stdinTimeout = setTimeout(() => process.exit(0), 3000);

process.stdin.setEncoding('utf8');
process.stdin.on('data', chunk => input += chunk);
process.stdin.on('end', () => {
    clearTimeout(stdinTimeout);
    try {
        const data = JSON.parse(input);
        const model = data.model?.display_name || 'Claude';
        const remaining = data.context_window?.remaining_percentage;

        // Build context usage display
        let ctx = '';
        if (remaining != null) {
            const used = Math.round(100 - remaining);
            const filled = Math.floor(used / 10);
            const bar = '█'.repeat(filled) + '░'.repeat(10 - filled);

            // Color based on usage
            if (used < 50) {
                ctx = ` \x1b[32m${bar} ${used}%\x1b[0m`;  // Green
            } else if (used < 65) {
                ctx = ` \x1b[33m${bar} ${used}%\x1b[0m`;  // Yellow
            } else {
                ctx = ` \x1b[31m${bar} ${used}%\x1b[0m`;  // Red
            }
        }

        // Output statusline
        process.stdout.write(`${model} │ ${path.basename(process.cwd())}${ctx}`);
    } catch (e) {
        // Silent fail
        process.exit(0);
    }
});
```

### Real Example: Context Monitor Hook (gsd-context-monitor.js)

This hook monitors context usage and injects warnings when context is low:

```javascript
#!/usr/bin/env node
// PostToolUse hook - reads context metrics and injects warnings

const fs = require('fs');
const os = require('os');
const path = require('path');

const WARNING_THRESHOLD = 35;  // remaining <= 35%
const CRITICAL_THRESHOLD = 25; // remaining <= 25%
const DEBOUNCE_CALLS = 5;      // min tool uses between warnings

let input = '';
const stdinTimeout = setTimeout(() => process.exit(0), 10000);

process.stdin.setEncoding('utf8');
process.stdin.on('data', chunk => input += chunk);
process.stdin.on('end', () => {
    clearTimeout(stdinTimeout);
    try {
        const data = JSON.parse(input);
        const sessionId = data.session_id;

        // Read metrics from statusline bridge file
        const metricsPath = path.join(os.tmpdir(), `claude-ctx-${sessionId}.json`);
        if (!fs.existsSync(metricsPath)) process.exit(0);

        const metrics = JSON.parse(fs.readFileSync(metricsPath, 'utf8'));
        const remaining = metrics.remaining_percentage;

        // No warning needed
        if (remaining > WARNING_THRESHOLD) process.exit(0);

        // Build warning message
        const isCritical = remaining <= CRITICAL_THRESHOLD;
        const message = isCritical
            ? `CONTEXT CRITICAL: Usage at ${100-remaining}%. Inform user before starting new work.`
            : `CONTEXT WARNING: Usage at ${100-remaining}%. Avoid complex operations.`;

        // Output as additional context (agent sees this)
        const output = {
            hookSpecificOutput: {
                hookEventName: "PostToolUse",
                additionalContext: message
            }
        };

        process.stdout.write(JSON.stringify(output));
    } catch (e) {
        process.exit(0); // Silent fail
    }
});
```

### Hook Debugging

**Testing hooks manually:**

```bash
# Test with mock input
echo '{"session_id": "test", "context_window": {"remaining_percentage": 30}}' | node hooks/gsd-context-monitor.js

# Check exit code
echo "Exit code: $?"

# View output
# Should see warning message if context is low
```

**Debug logging:**

```javascript
// Add debug logging (remove in production)
const DEBUG = process.env.DEBUG_HOOKS === 'true';

function debug(...args) {
    if (DEBUG) console.error('[DEBUG]', ...args);
}

debug('Input received:', input);
debug('Processing context metrics');
```

**Common issues:**

| Issue | Cause | Solution |
|-------|-------|----------|
| Hook hangs | stdin not closing | Add timeout guard |
| Hook crashes | JSON parse error | Wrap in try/catch |
| No output | Silent failure | Check exit code, add debug logging |
| Wrong format | Missing hookSpecificOutput | Use correct output structure |

---

## Summary

Hooks are powerful lifecycle event handlers that enable automation, validation, and integration throughout an AI workflow framework:

| Hook Type | When It Runs | Primary Use |
|-----------|--------------|-------------|
| session-start | Beginning of session | Context restoration, initialization |
| pre-tool-use | Before each tool call | Validation, safety checks |
| post-tool-use | After each tool call | Cleanup, formatting |

When used appropriately, hooks reduce manual effort and enforce consistency. When overused, they create overhead and complexity.

---

## See Also

- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Platform-specific hook configuration
- [Integration Patterns](../03-advanced-patterns/04_integration-patterns.md) - Using hooks with external tools
- [Schema Reference](../05-reference/01_schema-reference.md) - Hook configuration schema
- [Glossary](../05-reference/03_glossary.md) - Term definitions

**Next:** [Context Engineering](04_context-engineering.md) - Managing what the AI knows across sessions