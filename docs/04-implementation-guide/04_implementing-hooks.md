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

## Summary

Implementing hooks requires:

1. **Configuration** - Define hooks in `hooks.json` with name, script path, and settings
2. **Shell scripts** - Create executable scripts for each hook type
3. **Permissions** - Respect file system boundaries and security constraints
4. **Error handling** - Fail gracefully without blocking work unnecessarily
5. **Testing** - Verify hooks work correctly before deploying

| Hook Type | Purpose | Key Considerations |
|-----------|---------|-------------------|
| session-start | Initialize context | Fast, restore state efficiently |
| pre-tool-use | Validate actions | Block dangerous operations |
| post-tool-use | Cleanup/format | Don't slow down workflow |

---

## See Also

- [Schema Reference](../05-reference/01_schema-reference.md) - Hook configuration schema
- [Integration Patterns](../03-advanced-patterns/04_integration-patterns.md) - Using hooks with external tools
- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Platform-specific hook setup
- [Glossary](../05-reference/03_glossary.md) - Term definitions

**Previous:** [Testing Your Framework](05_testing-your-framework.md)

**Next:** [Platform Adaptation](../05-reference/02_platform-adaptation.md)