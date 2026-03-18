# Implementing Hooks

This guide walks you through creating and configuring lifecycle hooks for your AI workflow framework. For the conceptual foundation, see [Hooks](../02-core-components/hooks.md).

## Prerequisites

Before reading this document, you should understand:
- [What an AI Workflow Framework is](../01-foundations/what-is-ai-workflow-framework.md)
- [Core Concepts](../01-foundations/core-concepts.md)
- [Hooks](../02-core-components/hooks.md) - Conceptual overview of hook types and patterns

---

## Hook Setup and Configuration

### Directory Structure

Create a dedicated directory for your hooks:

```
your-framework/
├── hooks/
│   ├── hooks.json              # Hook configuration
│   ├── session-start/          # Session initialization hooks
│   │   └── restore-context.sh
│   ├── pre-tool-use/           # Pre-action validation hooks
│   │   ├── git-safety.sh
│   │   └── permissions.sh
│   └── post-tool-use/          # Post-action cleanup hooks
│       └── format.sh
```

### JSON Configuration Structure

The `hooks.json` file defines which hooks run and when:

```json
{
  "hooks": {
    "session-start": [
      {
        "name": "context-restoration",
        "script": "hooks/session-start/restore-context.sh",
        "description": "Restores project context from state files",
        "enabled": true,
        "timeout": 5000
      }
    ],
    "pre-tool-use": [
      {
        "name": "git-safety",
        "script": "hooks/pre-tool-use/git-safety.sh",
        "description": "Prevents direct .git modifications",
        "enabled": true,
        "timeout": 1000
      }
    ],
    "post-tool-use": [
      {
        "name": "auto-format",
        "script": "hooks/post-tool-use/format.sh",
        "description": "Auto-formats modified files",
        "enabled": true,
        "timeout": 3000
      }
    ]
  }
}
```

**Configuration fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier for the hook |
| `script` | Yes | Path to the shell script (relative to project root) |
| `description` | Yes | Human-readable description |
| `enabled` | No | Whether hook is active (default: true) |
| `timeout` | No | Maximum execution time in milliseconds |

### Shell Script Handlers

Each hook script must be executable and follow a consistent pattern:

```bash
#!/bin/bash
# Hook scripts receive context through environment variables

# Exit codes:
# 0 = Success, allow operation to proceed
# 1 = Warning logged, allow operation
# 2 = Block operation, show message to user
# 3+ = Error, block operation

# Main logic
main() {
    # Your hook implementation here
    exit 0
}

main "$@"
```

Make scripts executable:

```bash
chmod +x hooks/session-start/restore-context.sh
chmod +x hooks/pre-tool-use/git-safety.sh
chmod +x hooks/post-tool-use/format.sh
```

### Permissions

Hook scripts run with the same permissions as the AI framework process. This means:

- Hooks can read files the AI can read
- Hooks can write files the AI can write
- Hooks can execute commands the AI can execute

**Best practice:** Run hooks with minimal necessary permissions:

```bash
# In your hook, validate permissions before proceeding
validate_permissions() {
    local file="$1"
    local action="$2"  # "read" or "write"

    case "$action" in
        "read")
            [ -r "$file" ] || { echo "Cannot read: $file"; exit 1; }
            ;;
        "write")
            [ -w "$(dirname "$file")" ] || { echo "Cannot write to: $(dirname "$file")"; exit 1; }
            ;;
    esac
}
```

---

## Session Lifecycle Hooks

### session-start: Initialization

The `session-start` hook runs once when a new AI session begins. Use it to restore context and initialize the environment.

**When to use:**
- Restoring previous session state
- Loading project configuration
- Displaying status information
- Setting up environment variables

**Example: Context Restoration Hook**

```json
{
  "hooks": {
    "session-start": [
      {
        "name": "context-restoration",
        "script": "hooks/session-start/restore-context.sh",
        "description": "Restores project context from state files"
      }
    ]
  }
}
```

```bash
#!/bin/bash
# hooks/session-start/restore-context.sh

echo "=== Restoring Session Context ==="

# Load state file
if [ -f "STATE.md" ]; then
    # Extract current milestone
    MILESTONE=$(grep -A1 "Current Milestone:" STATE.md | tail -1 | sed 's/^[[:space:]]*//')

    # Extract blockers
    BLOCKERS=$(grep -A5 "Blockers:" STATE.md | grep "^-" | head -3)

    if [ -n "$MILESTONE" ]; then
        echo "Resuming: $MILESTONE"
    fi

    if [ -n "$BLOCKERS" ]; then
        echo "Active Blockers:"
        echo "$BLOCKERS"
    fi
else
    echo "No previous state. Starting fresh session."
fi

# Load project context
if [ -f "PROJECT.md" ]; then
    echo "Project context loaded from PROJECT.md"
fi

exit 0
```

### Context Restoration Pattern

For frameworks with rich context files, consider a structured restoration:

```bash
#!/bin/bash
# Structured context restoration

CONTEXT_FILES=(
    "PROJECT.md:Project Vision"
    "REQUIREMENTS.md:Requirements"
    "STATE.md:Current State"
    "ROADMAP.md:Progress"
)

echo "=== Loading Framework Context ==="

for file_info in "${CONTEXT_FILES[@]}"; do
    IFS=':' read -r file label <<< "$file_info"

    if [ -f "$file" ]; then
        echo "[OK] $label: $file"
    else
        echo "[SKIP] $label: $file (not found)"
    fi
done

# Export context summary for AI to read
{
    echo "# Session Context Summary"
    echo "Generated: $(date -Iseconds)"
    echo ""
    [ -f "STATE.md" ] && cat STATE.md
    [ -f "PROJECT.md" ] && head -20 PROJECT.md
} > .framework/session-context.md

echo "Context summary written to .framework/session-context.md"
exit 0
```

---

## Tool-Use Hooks

### pre-tool-use: Validation

The `pre-tool-use` hook runs before each tool invocation. Use it to validate actions before they execute.

**When to use:**
- Permission validation
- Safety guards
- Audit logging
- Blocking dangerous operations

**Example: Permission Check Hook**

```bash
#!/bin/bash
# hooks/pre-tool-use/permissions.sh

TOOL_NAME="${TOOL_USE_TOOL:-unknown}"
TOOL_INPUT="${TOOL_USE_INPUT:-}"

# Define protected paths
PROTECTED_PATHS=(
    ".env"
    ".env.local"
    "credentials/"
    "secrets/"
    "*.key"
    "*.pem"
)

# Check for protected path access
check_protected() {
    local input="$1"

    for pattern in "${PROTECTED_PATHS[@]}"; do
        if echo "$input" | grep -q "$pattern"; then
            echo "BLOCKED: Access to protected path: $pattern"
            echo "This file requires manual handling."
            exit 2
        fi
    done
}

# Only validate file operations
case "$TOOL_NAME" in
    "Read"|"Write"|"Edit")
        check_protected "$TOOL_INPUT"
        ;;
esac

exit 0
```

### post-tool-use: Cleanup

The `post-tool-use` hook runs after each tool invocation completes. Use it for cleanup and post-processing.

**When to use:**
- Auto-formatting files
- Updating state tracking
- Triggering notifications
- Cleaning temporary resources

**Example: State Update Hook**

```bash
#!/bin/bash
# hooks/post-tool-use/update-state.sh

TOOL_NAME="${TOOL_USE_TOOL:-unknown}"
TOOL_INPUT="${TOOL_USE_INPUT:-}"

# Update state after file modifications
case "$TOOL_NAME" in
    "Write"|"Edit")
        # Extract file path
        FILE_PATH=$(echo "$TOOL_INPUT" | grep -o '"file_path"[[:space:]]*:[[:space:]]*"[^"]*"' | head -1 | sed 's/.*"\([^"]*\)"$/\1/')

        if [ -n "$FILE_PATH" ] && [ -f "$FILE_PATH" ]; then
            # Update last modified in STATE.md
            TIMESTAMP=$(date -Iseconds)
            echo "File modified: $FILE_PATH at $TIMESTAMP" >> .framework/modification-log.txt
        fi
        ;;
esac

exit 0
```

---

## Safety and Permissions

### What Hooks Can Do

| Capability | Available |
|------------|-----------|
| Read files in project | Yes |
| Write files in project | Yes |
| Execute shell commands | Yes |
| Access environment variables | Yes |
| Modify AI behavior | No (can only block/approve) |
| Access network | Limited to process permissions |
| Modify system files | No (blocked by design) |

### Permission Model

Hooks operate under a deny-by-default model with explicit allowlists:

```bash
#!/bin/bash
# Permission model implementation

# Allowed operations
ALLOWED_OPERATIONS=(
    "Read"
    "Write"
    "Edit"
    "Glob"
    "Grep"
)

# Allowed paths (relative to project root)
ALLOWED_PATHS=(
    "src/"
    "docs/"
    "tests/"
    "config/"
)

# Validate operation
is_operation_allowed() {
    local op="$1"
    for allowed in "${ALLOWED_OPERATIONS[@]}"; do
        [ "$op" = "$allowed" ] && return 0
    done
    return 1
}

# Validate path
is_path_allowed() {
    local path="$1"
    for allowed in "${ALLOWED_PATHS[@]}"; do
        [[ "$path" == "$allowed"* ]] && return 0
    done
    return 1
}
```

### Error Handling Best Practices

```bash
#!/bin/bash
# Robust error handling pattern

set -euo pipefail

# Cleanup function
cleanup() {
    local exit_code=$?
    if [ $exit_code -ne 0 ]; then
        echo "Hook failed with exit code: $exit_code"
        # Log failure for debugging
        echo "[$(date -Iseconds)] Hook failure: $0" >> .framework/hook-errors.log
    fi
}

trap cleanup EXIT

# Graceful degradation
safe_execute() {
    local cmd="$1"
    shift

    if ! command -v "$cmd" &>/dev/null; then
        echo "Warning: $cmd not found, skipping"
        return 0
    fi

    "$cmd" "$@" || {
        echo "Warning: $cmd failed, continuing"
        return 0
    }
}

# Main logic
main() {
    safe_execute prettier --check "$FILE_PATH"
    exit 0
}

main "$@"
```

---

## Hook Testing

### Test Structure

Create a test suite for your hooks:

```
hooks/
└── tests/
    ├── test-session-start.sh
    ├── test-pre-tool-use.sh
    └── test-post-tool-use.sh
```

### Testing Framework

```bash
#!/bin/bash
# hooks/tests/test-git-safety.sh

# Test framework
tests_run=0
tests_passed=0
tests_failed=0

assert_equals() {
    local expected="$1"
    local actual="$2"
    local message="$3"

    ((tests_run++))

    if [ "$expected" = "$actual" ]; then
        ((tests_passed++))
        echo "PASS: $message"
    else
        ((tests_failed++))
        echo "FAIL: $message"
        echo "  Expected: $expected"
        echo "  Actual:   $actual"
    fi
}

# Test: Block .git directory access
test_block_git_directory() {
    export TOOL_USE_TOOL="Write"
    export TOOL_USE_INPUT='{"file_path": ".git/config"}'

    ./hooks/pre-tool-use/git-safety.sh
    local exit_code=$?

    assert_equals "2" "$exit_code" "Git safety blocks .git directory"
}

# Test: Allow normal file access
test_allow_normal_file() {
    export TOOL_USE_TOOL="Write"
    export TOOL_USE_INPUT='{"file_path": "src/index.ts"}'

    ./hooks/pre-tool-use/git-safety.sh
    local exit_code=$?

    assert_equals "0" "$exit_code" "Git safety allows normal files"
}

# Run tests
echo "=== Testing git-safety hook ==="
test_block_git_directory
test_allow_normal_file

echo ""
echo "Tests: $tests_run, Passed: $tests_passed, Failed: $tests_failed"
[ $tests_failed -eq 0 ]
```

### Running Hook Tests

```bash
# Run all hook tests
for test_file in hooks/tests/test-*.sh; do
    echo "Running: $test_file"
    "$test_file" || echo "FAILED: $test_file"
done
```

---

## Complete Example: Auto-Format on Save Hook

This example creates a complete auto-format hook that runs after file modifications.

### Step 1: Create Configuration

```json
// hooks/hooks.json
{
  "hooks": {
    "post-tool-use": [
      {
        "name": "auto-format",
        "script": "hooks/post-tool-use/format.sh",
        "description": "Auto-formats modified files using project config",
        "enabled": true,
        "timeout": 3000
      }
    ]
  }
}
```

### Step 2: Create the Hook Script

```bash
#!/bin/bash
# hooks/post-tool-use/format.sh

set -euo pipefail

TOOL_NAME="${TOOL_USE_TOOL:-unknown}"
TOOL_INPUT="${TOOL_USE_INPUT:-}"

# Exit early if not a file write operation
case "$TOOL_NAME" in
    "Write"|"Edit") ;;
    *) exit 0 ;;
esac

# Extract file path from input
FILE_PATH=$(echo "$TOOL_INPUT" | grep -o '"file_path"[[:space:]]*:[[:space:]]*"[^"]*"' | head -1 | sed 's/.*"\([^"]*\)"$/\1/')

# Skip if no file path found
[ -z "$FILE_PATH" ] && exit 0

# Skip if file does not exist (may have been deleted)
[ ! -f "$FILE_PATH" ] && exit 0

# Format based on file extension
format_file() {
    local file="$1"

    case "$file" in
        *.ts|*.tsx|*.js|*.jsx|*.json|*.md)
            if command -v prettier &>/dev/null; then
                prettier --write "$file" 2>/dev/null && echo "Formatted (prettier): $file"
            fi
            ;;
        *.py)
            if command -v black &>/dev/null; then
                black "$file" 2>/dev/null && echo "Formatted (black): $file"
            elif command -v autopep8 &>/dev/null; then
                autopep8 --in-place "$file" && echo "Formatted (autopep8): $file"
            fi
            ;;
        *.go)
            if command -v gofmt &>/dev/null; then
                gofmt -w "$file" && echo "Formatted (gofmt): $file"
            fi
            ;;
        *.rs)
            if command -v rustfmt &>/dev/null; then
                rustfmt "$file" && echo "Formatted (rustfmt): $file"
            fi
            ;;
    esac
}

# Run formatter
format_file "$FILE_PATH"

exit 0
```

### Step 3: Create Tests

```bash
#!/bin/bash
# hooks/tests/test-format.sh

# Test: Format TypeScript file
test_format_typescript() {
    export TOOL_USE_TOOL="Write"
    export TOOL_USE_INPUT='{"file_path": "src/test.ts"}'

    # Create test file with bad formatting
    echo "const  x   =    1;" > src/test.ts

    ./hooks/post-tool-use/format.sh

    if command -v prettier &>/dev/null; then
        local content
        content=$(cat src/test.ts)
        [ "$content" = "const x = 1;" ] && echo "PASS: TypeScript formatted"
    else
        echo "SKIP: prettier not installed"
    fi

    rm -f src/test.ts
}

# Test: Skip non-file operations
test_skip_non_file() {
    export TOOL_USE_TOOL="Grep"
    export TOOL_USE_INPUT='{"pattern": "test"}'

    # Should exit immediately without processing
    ./hooks/post-tool-use/format.sh
    local exit_code=$?

    [ "$exit_code" = "0" ] && echo "PASS: Skipped non-file operation"
}

echo "=== Testing format hook ==="
test_format_typescript
test_skip_non_file
```

---

## Node.js Hook Implementation

While shell scripts are simple, Node.js hooks offer more power for complex operations.

### Why Use Node.js Hooks?

```markdown
## Node.js vs Shell Scripts

| Feature | Shell | Node.js |
|---------|-------|---------|
| Simple file operations | ✅ Good | ✅ Good |
| Complex logic | ❌ Limited | ✅ Excellent |
| Cross-platform | ❌ Platform-specific | ✅ Portable |
| JSON processing | ❌ Requires jq | ✅ Native |
| Error handling | ❌ Basic | ✅ Robust |
| Async operations | ❌ Complex | ✅ Native |
| Dependencies | ❌ External tools | ✅ npm packages |
```

### Node.js Hook Structure

```javascript
#!/usr/bin/env node
// hooks/post-tool-use/context-monitor.js

// Exit codes:
// 0 = Success, allow operation to proceed
// 1 = Warning logged, allow operation
// 2 = Block operation, show message to user
// 3+ = Error, block operation

const fs = require('fs');
const path = require('path');

async function main() {
  try {
    // Read hook input from stdin
    const input = await readStdin();

    // Parse tool use information
    const toolName = process.env.TOOL_USE_TOOL || 'unknown';
    const toolInput = JSON.parse(input);

    // Hook logic here
    await processHook(toolName, toolInput);

    // Success exit
    process.exit(0);
  } catch (error) {
    console.error(`Hook error: ${error.message}`);
    process.exit(1);
  }
}

async function processHook(toolName, toolInput) {
  // Hook-specific logic
  if (toolName === 'Write' || toolName === 'Edit') {
    await checkFileModifications(toolInput);
  }
}

async function checkFileModifications(toolInput) {
  const filePath = toolInput.file_path;

  // Check for protected files
  if (isProtected(filePath)) {
    console.error(`BLOCKED: Cannot modify protected file: ${filePath}`);
    process.exit(2);
  }
}

function isProtected(filePath) {
  const protectedPatterns = [
    '.env',
    '.env.local',
    'credentials/',
    'secrets/',
  ];

  return protectedPatterns.some(pattern =>
    filePath.includes(pattern)
  );
}

function readStdin() {
  return new Promise((resolve, reject) => {
    let data = '';
    process.stdin.on('data', chunk => data += chunk);
    process.stdin.on('end', () => resolve(data));
    process.stdin.on('error', reject);
  });
}

main();
```

### Real Example: Context Monitor from GSD

From GSD's context window monitor:

```javascript
#!/usr/bin/env node
// hooks/post-tool-use/gsd-context-monitor.js

/**
 * Context Window Monitor
 *
 * A post-tool hook that warns the agent when context window usage is high.
 *
 * How it works:
 * 1. Statusline hook writes context metrics to /tmp/claude-ctx-{session}.json
 * 2. After each tool use, this monitor reads those metrics
 * 3. When remaining context drops below thresholds, injects warning
 * 4. The agent receives the warning and can act accordingly
 */

const fs = require('fs');
const path = require('path');
const os = require('os');

const THRESHOLDS = {
  NORMAL: 35,     // Above this: no warning
  WARNING: 25,    // Above this: warning
  CRITICAL: 0     // Below WARNING: critical
};

const DEBOUNCE_COUNT = 5;

async function main() {
  try {
    // Read context metrics from bridge file
    const metrics = readContextMetrics();

    if (!metrics) {
      // No metrics available (fresh session, subagent)
      process.exit(0);
    }

    // Check if metrics are stale
    if (isStale(metrics)) {
      process.exit(0);
    }

    // Check context level and warn if needed
    const warning = generateWarning(metrics);

    if (warning) {
      console.log(warning);
    }

    process.exit(0);
  } catch (error) {
    // Silent failure - don't break the agent
    process.exit(0);
  }
}

function readContextMetrics() {
  const sessionId = process.env.CLAUDE_SESSION_ID;
  const bridgePath = path.join(os.tmpdir(), `claude-ctx-${sessionId}.json`);

  if (!fs.existsSync(bridgePath)) {
    return null;
  }

  try {
    const content = fs.readFileSync(bridgePath, 'utf-8');
    return JSON.parse(content);
  } catch {
    return null;
  }
}

function isStale(metrics) {
  const now = Math.floor(Date.now() / 1000);
  const age = now - metrics.timestamp;

  // Stale if older than 60 seconds
  return age > 60;
}

function generateWarning(metrics) {
  const remaining = metrics.remaining_percentage;
  const used = metrics.used_pct;

  // Check debounce
  if (!shouldWarn(metrics)) {
    return null;
  }

  if (remaining <= THRESHOLDS.WARNING && remaining > THRESHOLDS.CRITICAL) {
    return generateWarningMessage(remaining, used);
  }

  if (remaining <= THRESHOLDS.CRITICAL) {
    return generateCriticalMessage(remaining, used);
  }

  return null;
}

let lastWarningCount = 0;
let lastSeverity = 'normal';

function shouldWarn(metrics) {
  const remaining = metrics.remaining_percentage;
  const currentSeverity = remaining <= THRESHOLDS.CRITICAL ? 'critical' :
                          remaining <= THRESHOLDS.WARNING ? 'warning' : 'normal';

  // Escalation bypasses debounce
  if (currentSeverity !== lastSeverity &&
      (currentSeverity === 'critical' ||
       (lastSeverity === 'warning' && currentSeverity === 'critical'))) {
    lastSeverity = currentSeverity;
    lastWarningCount = 0;
    return true;
  }

  // Debounce: require 5 tool uses between warnings
  lastWarningCount++;
  if (lastWarningCount >= DEBOUNCE_COUNT) {
    lastWarningCount = 0;
    return true;
  }

  return false;
}

function generateWarningMessage(remaining, used) {
  return `
⚠️  Context Window Warning: ${remaining}% remaining (${used}% used)

Consider:
- Wrapping up current task
- Avoiding starting complex new work
- Using /gsd:pause-work to save state
`.trim();
}

function generateCriticalMessage(remaining, used) {
  return `
🚨 Context Window Critical: ${remaining}% remaining (${used}% used)

IMMEDIATE ACTION REQUIRED:
- STOP current work
- Save state with /gsd:pause-work
- Start a fresh session
`.trim();
}

main();
```

---

## stdin/stdout Communication Patterns

Hooks communicate with the AI framework through stdin/stdout.

### Input Pattern: Reading Tool Context

```javascript
// Reading tool context from stdin

async function readToolContext() {
  return new Promise((resolve, reject) => {
    let data = '';

    process.stdin.setEncoding('utf8');

    process.stdin.on('data', (chunk) => {
      data += chunk;
    });

    process.stdin.on('end', () => {
      try {
        const context = JSON.parse(data);
        resolve(context);
      } catch (error) {
        // Not JSON, return raw data
        resolve({ raw: data });
      }
    });

    process.stdin.on('error', (error) => {
      reject(error);
    });
  });
}
```

### Environment Variables for Context

```javascript
// Accessing environment variables

const toolName = process.env.TOOL_USE_TOOL || 'unknown';
const sessionId = process.env.CLAUDE_SESSION_ID || '';
const filePath = process.env.FILE || '';
const projectRoot = process.env.PROJECT_ROOT || process.cwd();

// Hook-specific configuration
const hookName = process.env.HOOK_NAME || '';
const hookType = process.env.HOOK_TYPE || ''; // PreToolUse, PostToolUse, etc.
```

### Output Pattern: Returning Results

```javascript
// Returning results to framework

// Success (exit 0)
console.log('Hook completed successfully');
process.exit(0);

// Warning (exit 1)
console.log('Warning: Non-critical issue detected');
process.exit(1);

// Block with message (exit 2)
console.error('BLOCKED: This operation is not allowed');
process.exit(2);

// Error (exit 3+)
console.error('Error: Unexpected failure');
process.exit(3);
```

### Output Format for Blocking

```javascript
// When blocking an operation, use stderr for message

function blockOperation(reason, details) {
  console.error(`BLOCKED: ${reason}`);

  if (details) {
    console.error('');
    console.error('Details:');
    console.error(details);
  }

  console.error('');
  console.error('This operation cannot proceed.');
  console.error('Please address the issue and try again.');

  process.exit(2);
}
```

---

## Timeout Management

Hooks must complete quickly to avoid blocking the AI framework.

### Timeout Configuration

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "name": "context-monitor",
        "script": "hooks/post-tool-use/context-monitor.js",
        "timeout": 3000
      }
    ]
  }
}
```

### Timeout Handling in Code

```javascript
// Implementing timeout protection

const TIMEOUT_MS = 3000; // Must match or be less than config

async function main() {
  // Set overall timeout
  const timeout = setTimeout(() => {
    console.error('Hook timeout exceeded');
    process.exit(1);
  }, TIMEOUT_MS - 100); // Slightly less to allow cleanup

  try {
    await runHook();
    clearTimeout(timeout);
    process.exit(0);
  } catch (error) {
    clearTimeout(timeout);
    console.error(`Hook failed: ${error.message}`);
    process.exit(1);
  }
}
```

### Fast Path Optimization

```javascript
// Optimize for fast completion

async function runHook() {
  // 1. Check if hook applies (fast path)
  const toolName = process.env.TOOL_USE_TOOL;

  if (!shouldProcess(toolName)) {
    // Fast exit - don't do unnecessary work
    process.exit(0);
  }

  // 2. Read only necessary input
  const input = await readStdin();

  // 3. Do minimal work
  const result = processInput(input);

  // 4. Output result
  if (result.warning) {
    console.log(result.warning);
  }

  process.exit(0);
}

function shouldProcess(toolName) {
  // Only process file modification tools
  const processableTools = ['Write', 'Edit'];
  return processableTools.includes(toolName);
}
```

---

## Error Handling and Silent Failures

Hooks should fail gracefully without breaking the AI framework.

### Error Handling Best Practices

```javascript
// Comprehensive error handling

async function main() {
  try {
    await runHook();
    process.exit(0);
  } catch (error) {
    // Log error for debugging
    if (process.env.HOOK_DEBUG === 'true') {
      console.error(`Hook error: ${error.message}`);
      console.error(error.stack);
    }

    // Silent failure - don't break the framework
    process.exit(0);
  }
}
```

### Silent Failure Pattern

```javascript
// Silent failure - graceful degradation

async function checkFile(filePath) {
  try {
    const stats = await fs.promises.stat(filePath);
    return stats;
  } catch (error) {
    // File doesn't exist or can't access - silent fail
    return null;
  }
}

async function processFile(filePath) {
  const stats = await checkFile(filePath);

  if (!stats) {
    // File not accessible - skip processing
    // Don't throw, don't block
    return { skipped: true, reason: 'File not accessible' };
  }

  // Process file
  return processAccessibleFile(filePath, stats);
}
```

### When to Block vs Warn

```javascript
// Block vs Warn decision logic

function handleViolation(violation) {
  switch (violation.severity) {
    case 'critical':
      // Block: Security issue, data loss risk
      return blockOperation(violation.message);

    case 'warning':
      // Warn: Best practice violation
      console.log(`Warning: ${violation.message}`);
      return process.exit(0);

    case 'info':
      // Info: Suggestion, not blocking
      console.log(`Suggestion: ${violation.message}`);
      return process.exit(0);

    default:
      // Unknown severity - fail safe
      return process.exit(0);
  }
}
```

### Error Recovery Pattern

```javascript
// Error recovery with fallbacks

async function processWithFallback(input) {
  // Try primary method
  try {
    return await processPrimary(input);
  } catch (primaryError) {
    // Log primary failure
    logDebug('Primary method failed, trying fallback');

    // Try fallback method
    try {
      return await processFallback(input);
    } catch (fallbackError) {
      // All methods failed - silent exit
      logDebug('All methods failed');
      return null;
    }
  }
}

function logDebug(message) {
  if (process.env.HOOK_DEBUG === 'true') {
    console.error(`[DEBUG] ${message}`);
  }
}
```

---

## Real Worked Examples

### Example 1: Statusline Hook (GSD)

From GSD's statusline integration:

```javascript
#!/usr/bin/env node
// hooks/statusline/gsd-statusline.js

/**
 * GSD Statusline Hook
 *
 * Updates statusline to show GSD context and progress.
 * Writes context metrics to bridge file for context-monitor.
 */

const fs = require('fs');
const path = require('path');
const os = require('os');

async function main() {
  try {
    // Read GSD state
    const state = readGSDState();

    if (!state) {
      // Not a GSD project - show default statusline
      process.exit(0);
    }

    // Generate statusline
    const statusline = generateStatusline(state);

    // Output statusline
    console.log(statusline);

    // Write metrics to bridge file for context-monitor
    writeContextMetrics(state);

    process.exit(0);
  } catch (error) {
    // Silent failure
    process.exit(0);
  }
}

function readGSDState() {
  const statePath = path.join(process.cwd(), '.planning', 'STATE.md');

  if (!fs.existsSync(statePath)) {
    return null;
  }

  const content = fs.readFileSync(statePath, 'utf-8');

  return {
    phase: extractField(content, 'Current Phase'),
    plan: extractField(content, 'Current Plan'),
    progress: extractField(content, 'Progress'),
    blockers: extractField(content, 'Blockers'),
    lastUpdated: extractField(content, 'Last Updated'),
  };
}

function extractField(content, fieldName) {
  const regex = new RegExp(`${fieldName}:\\s*(.+)`, 'i');
  const match = content.match(regex);
  return match ? match[1].trim() : '';
}

function generateStatusline(state) {
  const parts = [];

  // Phase
  if (state.phase) {
    parts.push(`📁 ${state.phase}`);
  }

  // Plan
  if (state.plan) {
    parts.push(`📋 ${state.plan}`);
  }

  // Progress
  if (state.progress) {
    parts.push(`📊 ${state.progress}`);
  }

  // Blockers
  if (state.blockers) {
    parts.push(`⚠️ ${state.blockers.split('\n').length} blockers`);
  }

  return parts.join(' | ') || 'GSD Ready';
}

function writeContextMetrics(state) {
  const sessionId = process.env.CLAUDE_SESSION_ID || 'default';
  const bridgePath = path.join(os.tmpdir(), `claude-ctx-${sessionId}.json`);

  // Calculate context usage (simplified)
  const metrics = {
    session_id: sessionId,
    remaining_percentage: estimateRemainingContext(state),
    used_pct: estimateUsedContext(state),
    timestamp: Math.floor(Date.now() / 1000),
  };

  fs.writeFileSync(bridgePath, JSON.stringify(metrics));
}

function estimateRemainingContext(state) {
  // Simplified estimation
  // Real implementation would track actual token usage
  return 50; // Placeholder
}

function estimateUsedContext(state) {
  // Simplified estimation
  return 50; // Placeholder
}

main();
```

### Example 2: Auto-Format Hook

```javascript
#!/usr/bin/env node
// hooks/post-tool-use/auto-format.js

/**
 * Auto-Format Hook
 *
 * Automatically formats files after Write/Edit operations.
 * Uses project's configured formatter (prettier, black, etc).
 */

const { execSync } = require('child_process');
const fs = require('fs');
const path = require('path');

async function main() {
  try {
    const toolName = process.env.TOOL_USE_TOOL || '';

    // Only process file write operations
    if (toolName !== 'Write' && toolName !== 'Edit') {
      process.exit(0);
    }

    // Read stdin for file path
    const input = await readStdin();
    const filePath = extractFilePath(input);

    if (!filePath || !fs.existsSync(filePath)) {
      process.exit(0);
    }

    // Format based on file extension
    const formatted = await formatFile(filePath);

    if (formatted) {
      console.log(`Formatted: ${filePath}`);
    }

    process.exit(0);
  } catch (error) {
    // Silent failure - don't block operations
    process.exit(0);
  }
}

async function formatFile(filePath) {
  const ext = path.extname(filePath);

  switch (ext) {
    case '.ts':
    case '.tsx':
    case '.js':
    case '.jsx':
    case '.json':
    case '.md':
      return await formatWithPrettier(filePath);

    case '.py':
      return await formatWithBlack(filePath);

    case '.go':
      return await formatWithGoFmt(filePath);

    case '.rs':
      return await formatWithRustfmt(filePath);

    default:
      return false;
  }
}

async function formatWithPrettier(filePath) {
  try {
    if (!commandExists('prettier')) {
      return false;
    }

    execSync(`prettier --write "${filePath}"`, {
      stdio: 'pipe',
      timeout: 3000,
    });

    return true;
  } catch (error) {
    return false;
  }
}

async function formatWithBlack(filePath) {
  try {
    if (!commandExists('black')) {
      return false;
    }

    execSync(`black "${filePath}"`, {
      stdio: 'pipe',
      timeout: 3000,
    });

    return true;
  } catch (error) {
    return false;
  }
}

function commandExists(command) {
  try {
    execSync(`which ${command}`, { stdio: 'pipe' });
    return true;
  } catch {
    return false;
  }
}

function extractFilePath(input) {
  try {
    const parsed = JSON.parse(input);
    return parsed.file_path || parsed.path || '';
  } catch {
    // Try regex extraction from raw input
    const match = input.match(/"file_path"\s*:\s*"([^"]+)"/);
    return match ? match[1] : '';
  }
}

function readStdin() {
  return new Promise((resolve) => {
    let data = '';
    process.stdin.on('data', chunk => data += chunk);
    process.stdin.on('end', () => resolve(data));
  });
}

main();
```

### Example 3: Git Safety Hook

```javascript
#!/usr/bin/env node
// hooks/pre-tool-use/git-safety.js

/**
 * Git Safety Hook
 *
 * Prevents direct modifications to .git directory.
 * Blocks operations that could corrupt git state.
 */

const BLOCKED_PATTERNS = [
  /^\.git\//,
  /^\.git$/,
  /\.git\/config$/,
  /\.git\/HEAD$/,
  /\.git\/refs\//,
];

const ALLOWED_OPERATIONS = {
  Read: true,  // Reading .git is okay
};

async function main() {
  try {
    const toolName = process.env.TOOL_USE_TOOL || '';
    const input = await readStdin();
    const filePath = extractFilePath(input);

    // Allow reads
    if (ALLOWED_OPERATIONS[toolName]) {
      process.exit(0);
    }

    // Check if path matches blocked pattern
    const isBlocked = BLOCKED_PATTERNS.some(pattern =>
      pattern.test(filePath)
    );

    if (isBlocked) {
      blockOperation(
        `Direct modification of .git directory is not allowed`,
        `Path: ${filePath}\n\n` +
        `The .git directory contains repository state.\n` +
        `Use git commands instead of direct file modification.`
      );
    }

    process.exit(0);
  } catch (error) {
    // Silent failure - default allow
    process.exit(0);
  }
}

function blockOperation(reason, details) {
  console.error(`BLOCKED: ${reason}`);
  console.error('');
  console.error(details);
  process.exit(2);
}

function extractFilePath(input) {
  try {
    const parsed = JSON.parse(input);
    return parsed.file_path || parsed.path || '';
  } catch {
    const match = input.match(/"file_path"\s*:\s*"([^"]+)"/);
    return match ? match[1] : '';
  }
}

function readStdin() {
  return new Promise((resolve) => {
    let data = '';
    process.stdin.on('data', chunk => data += chunk);
    process.stdin.on('end', () => resolve(data));
  });
}

main();
```

---

## Summary

Implementing hooks requires:

1. **Configuration** - Define hooks in `hooks.json` with name, script path, and settings
2. **Node.js scripts** - Create executable scripts for complex operations
3. **stdin/stdout** - Communicate with framework through standard streams
4. **Timeout management** - Complete quickly to avoid blocking
5. **Error handling** - Fail gracefully without breaking the framework
6. **Testing** - Verify hooks work correctly before deploying

| Hook Type | Purpose | Key Considerations |
|-----------|---------|-------------------|
| session-start | Initialize context | Fast, restore state efficiently |
| pre-tool-use | Validate actions | Block dangerous operations |
| post-tool-use | Cleanup/format | Don't slow down workflow |

| Language | Use When | Key Benefits |
|----------|----------|--------------|
| Shell | Simple operations, file manipulation | Fast, no dependencies |
| Node.js | Complex logic, JSON processing, async | Cross-platform, rich ecosystem |

---

## See Also

- [Schema Reference](../05-reference/01_schema-reference.md) - Hook configuration schema
- [Integration Patterns](../03-advanced-patterns/04_integration-patterns.md) - Using hooks with external tools
- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Platform-specific hook setup
- [Glossary](../05-reference/03_glossary.md) - Term definitions

**Previous:** [Testing Your Framework](05_testing-your-framework.md)

**Next:** [Platform Adaptation](../05-reference/02_platform-adaptation.md)