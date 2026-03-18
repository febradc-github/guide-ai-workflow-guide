# Creating Commands

This guide explains how to create user-triggered commands for your AI workflow framework. Commands provide convenient entry points for users to interact with your framework's capabilities.

## Prerequisites

Before reading this document, you should understand:
- [Building Your First Skill](01_building-your-first-skill.md) - Skill creation fundamentals

---

## Commands vs. Skills: When to Use Each

Understanding the distinction between commands and skills is essential for designing an effective framework.

### Skills: Reusable Workflows

**Skills** are reusable workflow definitions that define a complete process. They:
- Contain detailed instructions for multi-step workflows
- Include checklists for verification
- May have HARD-GATE checkpoints
- Are typically invoked by other skills or agents
- Focus on process enforcement

**Use skills when:**
- The workflow has multiple steps
- You need verification checkpoints
- The workflow may be called by other skills
- You need to enforce phased execution

```
Example: "test-driven-development" skill
- Contains: instructions for RED-GREEN-REFACTOR cycle
- Includes: verification steps, HARD-GATEs
- Invoked by: other development skills
```

### Commands: User Entry Points

**Commands** are user-triggered entry points into your framework. They:
- Provide shortcuts for common actions
- Accept user arguments
- Display formatted output
- May invoke one or more skills internally
- Focus on user interaction

**Use commands when:**
- Users need quick access to framework capabilities
- You want to provide convenient shortcuts
- Output needs to be formatted for display
- Arguments need validation before processing

```
Example: "/project-status" command
- Accepts: optional filter arguments
- Displays: formatted status report
- Invokes: reads context files directly
- Returns: user-friendly output
```

### Comparison Table

| Aspect | Skills | Commands |
|--------|--------|----------|
| **Purpose** | Define workflows | Provide user entry points |
| **Invocation** | By framework or other skills | By user (typed command) |
| **Content** | Process instructions, checklists | Argument handling, output formatting |
| **Output** | Workflow execution results | Formatted display for user |
| **Complexity** | Can be complex, multi-phase | Typically focused, single-purpose |

---

## Command Anatomy

Every command has four essential components:

```
Command Structure:
1. Trigger Definition
2. Argument Handling
3. Execution Flow
4. Output Format
```

### 1. Trigger Definition

The trigger defines how users invoke your command:

```
Trigger Types:
- Slash command: /project-status
- Natural language: "show project status"
- Alias: /ps (shortened form)
```

**Best Practices for Triggers:**
- Use memorable names that describe the action
- Keep commands short but descriptive
- Provide aliases for frequently used commands
- Document all available triggers

**Example Trigger Definition:**

```yaml
# Command frontmatter
name: project-status
description: Show current project state, roadmap progress, and blockers
triggers:
  - /project-status
  - /ps
  - "show project status"
  - "what's the status"
```

### 2. Argument Handling

Commands can accept arguments from users:

```
Argument Types:
- Required: must be provided
- Optional: have default values
- Flags: boolean toggles
- Variadic: accept multiple values
```

**Argument Schema:**

```yaml
arguments:
  - name: filter
    type: string
    required: false
    default: "all"
    description: "Filter status by component (all, backend, frontend, testing)"

  - name: verbose
    type: boolean
    required: false
    default: false
    description: "Show detailed information"

  - name: section
    type: array
    required: false
    default: ["state", "roadmap", "blockers"]
    description: "Which sections to display"
```

**Argument Validation:**

Always validate arguments before processing:

```
Validation Steps:
1. Check required arguments are present
2. Validate types match expected schema
3. Verify values are in allowed ranges
4. Provide clear error messages for invalid input
```

### 3. Execution Flow

The execution flow defines what happens when the command runs:

```
Execution Flow:
1. Parse and validate arguments
2. Gather required information
3. Process the information
4. Format the output
5. Return to user
```

**Example Execution Flow:**

```markdown
## Execution Flow

1. **Parse Arguments**
   - Extract filter value
   - Set verbose mode
   - Determine sections to show

2. **Gather Information**
   - Read STATE.md for current progress
   - Read ROADMAP.md for milestones
   - Check for blockers in STATE.md

3. **Process Information**
   - Calculate completion percentages
   - Sort blockers by priority
   - Filter by requested component

4. **Format Output**
   - Create structured display
   - Add visual indicators (status, progress bars)
   - Include actionable recommendations
```

### 4. Output Format

Commands must return user-friendly output:

```
Output Principles:
- Clear structure with sections
- Visual indicators for status
- Actionable recommendations
- Concise but informative
```

**Example Output Format:**

```
Project Status: My Application
===============================

Current Phase: Development (Week 3)

Progress: [==========----] 65%

Milestones:
  [x] Project Setup
  [x] Core Architecture
  [~] User Authentication (In Progress)
  [ ] Dashboard Implementation
  [ ] Testing & QA

Current Focus: User Authentication
  - OAuth2 integration: 80% complete
  - Session management: In progress
  - Next: Implement refresh tokens

Blockers (2):
  1. [HIGH] API credentials pending from team
  2. [MED] Design review needed for login UI

Recommendations:
  - Follow up on API credentials
  - Schedule design review session
```

---

## User Interaction Patterns

Effective commands follow established interaction patterns for a consistent user experience.

### Argument Validation

Validate arguments early and provide clear feedback:

```markdown
## Argument Validation

**Before Processing:**
1. Check all required arguments are provided
2. Validate argument types
3. Verify argument values are valid
4. Return immediately if validation fails

**Example Error Messages:**

Invalid filter:
  Error: Unknown filter 'database'.
  Valid filters: all, backend, frontend, testing
  Usage: /project-status --filter=backend

Missing required argument:
  Error: Missing required argument 'feature-name'.
  Usage: /implement-feature <feature-name>

Type mismatch:
  Error: Argument 'verbose' must be a boolean.
  Received: "yes"
  Usage: /project-status --verbose
```

### Help Text

Every command should provide comprehensive help:

```markdown
## Help: /project-status

**Purpose:**
Display the current project status including progress, milestones, and blockers.

**Usage:**
/project-status [options]

**Arguments:**
  --filter <component>   Filter by component (all, backend, frontend, testing)
                         Default: all

  --verbose              Show detailed information
                         Default: false

  --section <name>       Show specific sections (state, roadmap, blockers)
                         Default: all sections
                         Can be used multiple times

**Examples:**
  /project-status
  /project-status --filter=backend
  /project-status --verbose --section=blockers
  /ps -v

**Related Commands:**
  /roadmap    - View full roadmap
  /blockers   - View and manage blockers
  /next       - Show next recommended task
```

### Error Messages

Write error messages that help users recover:

```markdown
## Error Message Guidelines

**Good Error Messages:**
- State what went wrong clearly
- Explain why it went wrong
- Provide a solution or next step
- Show correct usage

**Examples:**

Bad: "Error: Invalid input"
Good: "Error: The filter 'database' is not recognized.
      Valid filters are: all, backend, frontend, testing.
      Try: /project-status --filter=backend"

Bad: "File not found"
Good: "Error: Cannot read ROADMAP.md.
      The file may not exist yet. Create it with: /init-roadmap"

Bad: "Permission denied"
Good: "Error: Cannot write to STATE.md.
      The file is read-only. Check file permissions or use: /status --read-only"
```

---

## Example: Creating a `/project-status` Command

Let's create a complete example command that shows project status.

### Step 1: Define the Command Purpose

```markdown
# Command Purpose

The /project-status command provides a quick overview of:
1. Current project state (from STATE.md)
2. Roadmap progress (from ROADMAP.md)
3. Active blockers (from STATE.md)

This helps users understand project health without reading multiple files.
```

### Step 2: Create the Command File

```markdown
---
name: project-status
description: Show current project state, roadmap progress, and blockers
version: 1.0.0
triggers:
  - /project-status
  - /ps
  - "show project status"
arguments:
  - name: filter
    type: string
    required: false
    default: "all"
    allowed: ["all", "backend", "frontend", "testing"]
    description: Filter status by component

  - name: verbose
    type: boolean
    required: false
    default: false
    description: Show detailed information

  - name: section
    type: array
    required: false
    default: ["state", "roadmap", "blockers"]
    description: Which sections to display
---

# Project Status Command

## Overview

This command displays the current project status by reading context files and presenting a formatted summary.

## Execution Steps

### 1. Parse Arguments

```
Read user arguments:
- Extract filter value (default: "all")
- Set verbose flag (default: false)
- Parse sections array (default: all sections)
```

### 2. Validate Arguments

```
IF filter not in allowed values:
  RETURN error with valid options

IF section contains invalid value:
  RETURN error with valid sections
```

### 3. Read Context Files

```
Read STATE.md:
  - Extract current phase
  - Extract progress percentage
  - Extract blockers list
  - Extract last updated timestamp

Read ROADMAP.md:
  - Extract milestone list
  - Calculate completion percentage
  - Identify current milestone
```

### 4. Process Information

```
Apply filter:
  - If filter specified, show only relevant sections
  - Calculate component-specific progress

Calculate progress:
  - Count completed milestones
  - Determine overall percentage
  - Identify current focus
```

### 5. Format Output

```
Create formatted output:
  - Header with project name
  - Current phase and date
  - Progress bar visualization
  - Milestone checklist
  - Current focus details
  - Blockers list with priority
  - Recommendations
```

### 6. Return to User

```
Display formatted output to user
Include suggestions for next actions
```

## Output Format

```
Project Status: <Project Name>
================================

Current Phase: <Phase Name>

Progress: [==========----] <Percentage>%

Milestones:
  [x] <Completed Milestone>
  [x] <Completed Milestone>
  [~] <In-Progress Milestone> (In Progress)
  [ ] <Pending Milestone>

Current Focus: <Focus Area>
  - <Detail 1>
  - <Detail 2>
  - Next: <Next Step>

Blockers (<count>):
  1. [<priority>] <Blocker description>
  2. [<priority>] <Blocker description>

Recommendations:
  - <Recommendation 1>
  - <Recommendation 2>

Last Updated: <timestamp>
```

## Error Handling

### STATE.md Not Found

```
Error: STATE.md file not found.
The project may not be initialized.

To initialize the project:
  /init-project

Or create STATE.md manually with:
  /create-state
```

### ROADMAP.md Not Found

```
Warning: ROADMAP.md file not found.
Progress information unavailable.

To create a roadmap:
  /init-roadmap
```

### Empty State

```
No active blockers found.
Project appears to be on track.

Current Status: <Status from STATE.md>
Next Recommended Action: <Suggestion>
```

## Integration Notes

This command integrates with:
- **STATE.md** - Reads current state and blockers
- **ROADMAP.md** - Reads milestone progress
- **Context Engineering** - Depends on well-maintained context files

## Related Commands

- `/init-project` - Initialize project context files
- `/roadmap` - View and manage roadmap
- `/blockers` - Manage blockers directly
- `/next` - Get next recommended task
```

### Step 3: Test the Command

```markdown
## Testing Your Command

### Test Cases

1. **Basic Invocation**
   ```
   Input: /project-status
   Expected: Full status display
   ```

2. **With Filter**
   ```
   Input: /project-status --filter=backend
   Expected: Status filtered to backend components
   ```

3. **Verbose Mode**
   ```
   Input: /project-status --verbose
   Expected: Detailed status with additional information
   ```

4. **Specific Sections**
   ```
   Input: /project-status --section=blockers
   Expected: Only blockers section displayed
   ```

5. **Error Cases**
   ```
   Input: /project-status --filter=invalid
   Expected: Error message with valid options

   Input: /project-status (with no STATE.md)
   Expected: Error message with initialization suggestion
   ```

### Verification Checklist

- [ ] Command triggers correctly with all aliases
- [ ] Arguments are parsed and validated
- [ ] Context files are read correctly
- [ ] Output is formatted and readable
- [ ] Error messages are helpful
- [ ] Help text is comprehensive
```

---

## Best Practices

### Command Design

1. **Single Responsibility**: Each command should do one thing well
2. **Consistent Naming**: Use verb-noun pattern (`/show-status`, `/add-task`)
3. **Provide Aliases**: Short forms for frequently used commands
4. **Comprehensive Help**: Every command should have `--help` support

### User Experience

1. **Fail Gracefully**: Provide helpful error messages, not just errors
2. **Show Progress**: For long-running commands, show progress indicators
3. **Suggest Actions**: When something fails, suggest what to do next
4. **Be Predictable**: Consistent output format across commands

### Integration

1. **Leverage Existing Files**: Read from context files rather than storing separately
2. **Update State**: Commands that change state should update STATE.md
3. **Chain Commands**: Allow commands to invoke other commands when appropriate
4. **Document Dependencies**: Clearly state which files a command needs

---

## Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| **Too many arguments** | Commands become hard to use | Limit to 3-4 arguments, use flags |
| **Unclear error messages** | Users don't know how to fix issues | Provide specific guidance |
| **Missing help text** | Users must guess usage | Always include `--help` |
| **Inconsistent output** | Hard to parse or read | Use standard formatting |
| **Side effects hidden** | Users surprised by changes | Clearly state what changes |
| **No validation** | Commands fail mysteriously | Validate arguments before processing |

---

## Command File Structure

Commands have a structured format with YAML frontmatter and execution instructions.

### Complete Command Structure

```yaml
---
name: command-name                        # Unique identifier
description: Brief description            # One-line summary
argument-hint: "[arg1] [arg2] [--flag]"   # Usage hint shown to users
agent: agent-name                         # Agent to dispatch (optional)
allowed-tools:                            # Tools this command can use
  - Read
  - Write
  - Bash
---

<objective>
Clear statement of what the command accomplishes.
</objective>

<execution_context>
@~/.claude/framework/workflows/command.md
@~/.claude/framework/references/patterns.md
</execution_context>

<context>
$ARGUMENTS

Additional context about arguments and behavior.
</context>

<process>
Step-by-step execution instructions.
</process>
```

### Real Example from GSD: plan-phase Command

From `get-shit-done/commands/gsd/plan-phase.md`:

```yaml
---
name: gsd:plan-phase
description: Create detailed phase plan (PLAN.md) with verification loop
argument-hint: "[phase] [--auto] [--research] [--skip-research] [--gaps] [--skip-verify] [--prd <file>]"
agent: gsd-planner
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - Task
  - WebFetch
  - mcp__context7__*
---
<objective>
Create executable phase prompts (PLAN.md files) for a roadmap phase with integrated research and verification.

**Default flow:** Research (if needed) → Plan → Verify → Done

**Orchestrator role:** Parse arguments, validate phase, research domain (unless skipped), spawn gsd-planner, verify with gsd-plan-checker, iterate until pass or max iterations, present results.
</objective>

<execution_context>
@~/.claude/get-shit-done/workflows/plan-phase.md
@~/.claude/get-shit-done/references/ui-brand.md
</execution_context>

<context>
Phase number: $ARGUMENTS (optional — auto-detects next unplanned phase if omitted)

**Flags:**
- `--research` — Force re-research even if RESEARCH.md exists
- `--skip-research` — Skip research, go straight to planning
- `--gaps` — Gap closure mode (reads VERIFICATION.md, skips research)
- `--skip-verify` — Skip verification loop
- `--prd <file>` — Use a PRD/acceptance criteria file instead of discuss-phase

Normalize phase input in step 2 before any directory lookups.
</context>

<process>
Execute the plan-phase workflow from @~/.claude/get-shit-done/workflows/plan-phase.md end-to-end.
Preserve all workflow gates (validation, research, planning, verification loop, routing).
</process>
```

### Frontmatter Fields in Detail

#### argument-hint

```yaml
argument-hint: "[phase] [--auto] [--research]"
```

- Shows users how to invoke the command
- Uses standard CLI conventions:
  - `[arg]` for optional arguments
  - `<arg>` for required arguments
  - `--flag` for options
- Displayed in help and usage messages

#### agent (Optional)

```yaml
agent: gsd-planner
```

- Specifies which agent handles this command
- When set, command dispatches to agent
- Agent receives curated context, not conversation history

#### allowed-tools

```yaml
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
```

- Restricts which tools the command can use
- Security and scope control
- If omitted, inherits platform defaults

---

## Argument Parsing and Validation

Commands receive user input through arguments. Proper parsing and validation is essential.

### Argument Access

Arguments are typically accessed through `$ARGUMENTS` variable:

```markdown
<context>
$ARGUMENTS

Parse the arguments to determine:
- Phase number (optional, auto-detect if omitted)
- Flags (--auto, --research, --skip-research, --gaps, --skip-verify)
- File paths (--prd <file>)
</context>
```

### Argument Parsing Pattern

```markdown
## Argument Parsing

### Step 1: Extract Arguments

```bash
# Extract phase number (first argument if numeric)
PHASE=$(echo "$ARGUMENTS" | grep -oE '^[0-9]+' || echo "")

# Extract flags
AUTO_MODE=$(echo "$ARGUMENTS" | grep -c '\-\-auto' || echo "0")
RESEARCH=$(echo "$ARGUMENTS" | grep -c '\-\-research' || echo "0")
SKIP_RESEARCH=$(echo "$ARGUMENTS" | grep -c '\-\-skip-research' || echo "0")
GAPS_MODE=$(echo "$ARGUMENTS" | grep -c '\-\-gaps' || echo "0")
SKIP_VERIFY=$(echo "$ARGUMENTS" | grep -c '\-\-skip-verify' || echo "0")

# Extract file path for --prd
PRD_FILE=$(echo "$ARGUMENTS" | grep -oE '\-\-prd [^ ]+' | cut -d' ' -f2 || echo "")
```

### Step 2: Validate Combinations

```bash
# Validate flag combinations
if [ "$RESEARCH" -eq 1 ] && [ "$SKIP_RESEARCH" -eq 1 ]; then
    echo "ERROR: Cannot use both --research and --skip-research"
    exit 1
fi

# Validate phase exists if specified
if [ -n "$PHASE" ]; then
    if [ ! -d ".planning/phases/$PHASE" ]; then
        echo "ERROR: Phase $PHASE does not exist"
        exit 1
    fi
fi
```

### Step 3: Apply Defaults

```bash
# Auto-detect next phase if not specified
if [ -z "$PHASE" ]; then
    PHASE=$(find .planning/phases -name "PLAN.md" -exec dirname {} \; | sort -V | tail -1 | xargs basename)
fi
```
```

### Validation Best Practices

```markdown
## Validation Best Practices

### Do Validate Early

Validate arguments at the start of execution:

<objective>
Create plan for specified phase.
</objective>

<process>
**Step 1: Validate Arguments**
- Check phase exists
- Check flag combinations
- Validate file paths
- Exit with error message if invalid

**Step 2: Load Context**
[Continue with execution]
</process>

### Don't Validate Later

Waiting to validate causes confusion:

<objective>
Create plan for specified phase.
</objective>

<process>
**Step 1: Load Context**
**Step 2: Read Files**
**Step 3: Validate Phase Exists** ← Too late! User already waited
</process>

### Provide Clear Error Messages

```markdown
Error: Phase '5' does not exist.

Available phases:
  - Phase 1: Setup (planned)
  - Phase 2: Authentication (planned)
  - Phase 3: Dashboard (in progress)

Usage: /gsd:plan-phase [phase]
       /gsd:plan-phase 2
       /gsd:plan-phase --research
```

### Handle Edge Cases

```markdown
## Edge Case Handling

### No Arguments Provided
- Auto-detect next phase
- Use default flags
- Continue execution

### Invalid Phase Number
- Check if phase exists
- List available phases
- Exit with helpful message

### Conflicting Flags
- Detect flag conflicts
- Explain why conflict exists
- Suggest correct usage

### Missing Prerequisites
- Check required files exist
- Provide initialization commands
- Exit gracefully
```
```

---

## @-Reference Patterns for Loading Context

The `@` symbol provides a way to reference and load external context files into the prompt context.

### Basic @-Reference Syntax

```markdown
<execution_context>
@~/.claude/framework/workflows/main.md
@~/.claude/framework/references/patterns.md
</execution_context>
```

- `@` signals a file reference
- `~` expands to user's home directory
- Relative paths are from project root
- Multiple references load in order

### Reference Types

```markdown
## Reference Types

### Absolute Path Reference
@/absolute/path/to/file.md

### Home Directory Reference
@~/.claude/config.md

### Project Relative Reference
@.claude/skills/my-skill/SKILL.md

### Framework Relative Reference (from skill location)
@./references/helper.md
@./templates/task.md
```

### Real Examples from GSD

From `get-shit-done/commands/gsd/plan-phase.md`:

```markdown
<execution_context>
@~/.claude/get-shit-done/workflows/plan-phase.md
@~/.claude/get-shit-done/references/ui-brand.md
</execution_context>
```

This loads:
1. The plan-phase workflow file
2. The UI brand reference file

Both files are loaded into context, providing complete instructions without repetition.

### From GSD Executor Agent

From `get-shit-done/agents/gsd-executor.md`:

```markdown
<project_context>
Before executing, discover project context:

**Project instructions:** Read `./CLAUDE.md` if it exists in the working directory.

**Project skills:** Check `.claude/skills/` or `.agents/skills/` directory if either exists:
1. List available skills (subdirectories)
2. Read `SKILL.md` for each skill (lightweight index ~130 lines)
3. Load specific `rules/*.md` files as needed during implementation
4. Do NOT load full `AGENTS.md` files (100KB+ context cost)
5. Follow skill rules relevant to your current task
</project_context>
```

### @-Reference Best Practices

```markdown
## @-Reference Best Practices

### DO: Load Workflow Files
<execution_context>
@~/.claude/framework/workflows/feature.md
</execution_context>

Keeps command files clean, separates workflow from command definition.

### DO: Load Reference Materials
<execution_context>
@./references/api-patterns.md
@./templates/response-format.md
</execution_context>

Loads supporting materials only when needed.

### DON'T: Over-Reference
<execution_context>
@./large-file-1.md
@./large-file-2.md
@./large-file-3.md
</execution_context>

Each reference adds context cost. Reference only what's needed.

### DON'T: Reference Same Content Multiple Times
<execution_context>
@./patterns.md
</execution_context>

<process>
@./patterns.md  <!-- Duplicate! -->
</process>

Load once, use throughout.

### DO: Use Relative Paths Appropriately
<execution_context>
@./workflows/current.md    <!-- Relative to skill location -->
@~/.claude/global.md       <!-- Global, user-specific -->
</execution_context>
```

---

## Skill Orchestration from Commands

Commands often orchestrate multiple skills or coordinate complex workflows.

### Simple Command → Skill Invocation

```yaml
---
name: test
description: Run project tests
triggers:
  - /test
---

<process>
Run the verification-before-completion skill to execute tests.

1. Invoke skill: verification-before-completion
2. Pass test command: npm test
3. Report results to user
</process>
```

### Command Orchestrating Multiple Skills

```yaml
---
name: release
description: Prepare and execute a release
triggers:
  - /release
---

<process>
## Release Process

1. **Verify Tests Pass**
   - Invoke: verification-before-completion skill
   - Gate: All tests must pass

2. **Update Version**
   - Invoke: update-version skill
   - Gate: Version must be valid

3. **Generate Changelog**
   - Invoke: generate-changelog skill
   - Gate: Changelog must be generated

4. **Create Release**
   - Invoke: create-release skill
   - Gate: Release must be created

5. **Announce Release**
   - Invoke: announce-release skill
</process>
```

### Real Example: GSD Workflow Orchestration

From GSD, commands orchestrate agents which orchestrate skills:

```markdown
## GSD Command Hierarchy

gsd:plan-phase (command)
    |
    +-- Validates arguments
    +-- Loads execution context
    +-- Dispatches to:
        |
        +-- gsd-planner (agent)
            |
            +-- Reads project context
            +-- Invokes research if needed
            +-- Creates PLAN.md
            +-- Dispatches gsd-plan-checker for verification
            +-- Iterates until pass

## Workflow Loading via @-Reference

The command loads workflow via @-reference:

<execution_context>
@~/.claude/get-shit-done/workflows/plan-phase.md
</execution_context>

The workflow file contains the complete orchestration logic.
```

---

## Real Examples from Both Frameworks

### GSD Command: execute-phase

From `get-shit-done/commands/gsd/execute-phase.md`:

```yaml
---
name: gsd:execute-phase
description: Execute all plans for a phase with automatic deviation handling
argument-hint: "[phase] [--skip-checkpoint] [--auto]"
agent: gsd-executor
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
---

<role>
You are a GSD executor agent. Execute PLAN.md files atomically.
</role>

<process>
## Execution Flow

1. Load project state
2. Load plan file
3. Execute tasks in order
4. Handle deviations per rules
5. Create SUMMARY.md
6. Update STATE.md
</process>
```

### Superpowers Command: code-review

From `superpowers/skills/requesting-code-review/SKILL.md`:

```yaml
---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging
---

# Requesting Code Review

## When to Request Review

**Mandatory:**
- After each task in subagent-driven development
- After completing major feature
- Before merge to main

## How to Request

**1. Get git SHAs:**
```bash
BASE_SHA=$(git rev-parse HEAD~1)
HEAD_SHA=$(git rev-parse HEAD)
```

**2. Dispatch code-reviewer subagent:**

Use Task tool with superpowers:code-reviewer type.

**3. Act on feedback:**
- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
```

### Command Template Summary

```markdown
## Command Template

---
name: [command-name]
description: [one-line description]
argument-hint: [usage hint]
agent: [agent-name]  # optional
allowed-tools:       # optional
  - [tool-1]
  - [tool-2]
---

<objective>
[What this command accomplishes]
</objective>

<execution_context>
@[path/to/workflow.md]
@[path/to/reference.md]
</execution_context>

<context>
$ARGUMENTS

[Argument details and flags]
</context>

<process>
[Step-by-step execution]
</process>
```

---

## Key Terms

All terms in this document are defined in the [Glossary](../05-reference/glossary.md):

- **Command** - A user-triggered entry point into a workflow
- **Skill** - A reusable workflow definition with structured instructions
- **Trigger** - The pattern that activates a command
- **Argument** - User-provided input to a command
- **Validation** - Checking that arguments are valid before processing
- **@-reference** - File reference pattern for loading context

---

## See Also

- [Building Your First Skill](01_building-your-first-skill.md) - Skill creation fundamentals
- [Schema Reference](../05-reference/01_schema-reference.md) - Command schema specification
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Deep dive on skills and commands
- [Context Engineering](../02-core-components/04_context-engineering.md) - Understanding context files
- [Glossary](../05-reference/03_glossary.md) - Term definitions

---

**Next:** [Designing Agents](03_designing-agents.md) - Creating specialized task handlers