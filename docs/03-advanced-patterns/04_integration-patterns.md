# Integration Patterns

This document explains how to integrate AI workflow frameworks with existing development tooling, platforms, and team workflows.

## Prerequisites

Before reading this document, you should understand:
- [What an AI Workflow Framework is](../01-foundations/what-is-ai-workflow-framework.md)
- [Core Concepts](../01-foundations/core-concepts.md)
- [Hooks](../02-core-components/hooks.md) - Lifecycle event handlers
- [Skills and Commands](../02-core-components/skills-and-commands.md) - Workflow definitions

---

## Integrating with Existing CI/CD

AI workflow frameworks integrate naturally with continuous integration and continuous deployment pipelines. The key is positioning framework components at appropriate stages.

### Pre-Commit Hooks

Pre-commit hooks run before code is committed, catching issues early:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: framework-validate
        name: Validate framework files
        entry: ./scripts/validate-framework.sh
        language: script
        files: '(skills|agents|hooks)/.*\.(md|json)$'
        pass_filenames: false

      - id: context-check
        name: Verify context files
        entry: ./scripts/check-context.sh
        language: script
        files: '(STATE|PLAN|PROJECT)\.md$'
        pass_filenames: false
```

**Validation script example:**

```bash
#!/bin/bash
# scripts/validate-framework.sh

echo "Validating framework files..."

# Check skill files for required sections
for skill in skills/**/*.md; do
    if ! grep -q "## Instructions" "$skill"; then
        echo "ERROR: $skill missing Instructions section"
        exit 1
    fi
    if ! grep -q "## Checklist" "$skill"; then
        echo "ERROR: $skill missing Checklist section"
        exit 1
    fi
done

# Check hook configuration
if [ -f "hooks/hooks.json" ]; then
    if ! jq empty hooks/hooks.json 2>/dev/null; then
        echo "ERROR: hooks/hooks.json is not valid JSON"
        exit 1
    fi
fi

echo "Framework validation passed"
exit 0
```

### CI Pipeline Stages

Integrate framework verification into CI pipelines:

```yaml
# .github/workflows/ai-framework.yml
name: AI Framework Verification

on:
  push:
    paths:
      - 'skills/**'
      - 'agents/**'
      - 'hooks/**'
      - 'CONTEXT.md'
      - 'STATE.md'
      - 'PLAN.md'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate schemas
        run: |
          npm install -g ajv-cli
          ajv validate -s schemas/skill.schema.json -d "skills/**/*.md"

      - name: Check context files
        run: ./scripts/verify-context.sh

      - name: Run hook tests
        run: |
          chmod +x hooks/tests/*.sh
          for test in hooks/tests/*.sh; do
            "$test" || exit 1
          done
```

### Deployment Verification

Add framework-specific checks to deployment pipelines:

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Verify framework readiness
        run: |
          # Check that STATE.md reflects complete work
          if grep -q "Status: In Progress" STATE.md; then
            echo "ERROR: Incomplete work in STATE.md"
            exit 1
          fi

          # Verify all tests pass
          npm test

      - name: Deploy
        run: ./deploy.sh
```

---

## Platform-Specific Considerations

Each AI platform has unique integration patterns. Understanding these differences enables effective cross-platform framework design.

### Claude Code Integration

Claude Code uses a skills directory with markdown files:

```
.claude/
├── skills/
│   ├── brainstorm.md
│   ├── plan.md
│   └── execute.md
├── agents/
│   └── code-reviewer.md
└── hooks/
    └── hooks.json
```

**Claude Code-specific patterns:**

- Skills are discovered automatically in `.claude/skills/`
- The `Skill` tool activates skills by name
- Hooks use `hooks.json` for configuration
- Context files (PROJECT.md, STATE.md) should be in project root

**Configuration example:**

```json
// .claude/hooks/hooks.json
{
  "hooks": {
    "session-start": [
      {
        "name": "load-context",
        "script": "hooks/session-start/load-context.sh"
      }
    ],
    "post-tool-use": [
      {
        "name": "update-state",
        "script": "hooks/post-tool-use/update-state.sh",
        "timeout": 5000
      }
    ]
  }
}
```

### Gemini CLI Integration

Gemini CLI uses an extension system with skill activation:

```
.gemini/
├── extension.json
├── skills/
│   └── brainstorm.md
└── config/
    └── hooks.yaml
```

**Gemini CLI-specific patterns:**

- Skills activated via `activate_skill` tool
- Extension manifest defines available skills
- Configuration uses YAML format
- Skills must declare triggers explicitly

**Extension manifest:**

```json
// .gemini/extension.json
{
  "name": "workflow-framework",
  "version": "1.0.0",
  "skills": [
    {
      "name": "brainstorm",
      "trigger": "when user asks to brainstorm or plan",
      "file": "skills/brainstorm.md"
    }
  ],
  "hooks": "config/hooks.yaml"
}
```

### Codex Integration

Codex uses instructions and tools for workflow enforcement:

```
.codex/
├── instructions.md
├── tools/
│   └── workflow-validator.py
└── config.yaml
```

**Codex-specific patterns:**

- Instructions file defines workflow behavior
- Custom tools can validate framework components
- Configuration specifies enforcement rules

---

## Multi-Platform Framework Design

For frameworks targeting multiple platforms, use an abstraction layer pattern.

### Platform Abstraction

Create a shared core with platform adapters:

```
framework/
├── core/
│   ├── skills/
│   │   ├── brainstorm.core.md      # Platform-agnostic skill definition
│   │   └── plan.core.md
│   ├── agents/
│   │   └── code-reviewer.core.md
│   └── shared/
│       ├── context-templates/
│       └── validation-scripts/
├── platforms/
│   ├── claude-code/
│   │   ├── adapter.py              # Converts core to Claude Code format
│   │   └── templates/
│   ├── gemini/
│   │   ├── adapter.py
│   │   └── templates/
│   └── codex/
│       ├── adapter.py
│       └── templates/
└── build.py                         # Generates platform-specific files
```

**Adapter pattern example:**

```python
# platforms/claude-code/adapter.py

class ClaudeCodeAdapter:
    """Converts core framework to Claude Code format."""

    def convert_skill(self, core_skill_path: str, output_dir: str):
        """Convert a core skill to Claude Code format."""
        skill = self.load_core_skill(core_skill_path)

        # Claude Code skills have specific frontmatter requirements
        frontmatter = {
            "name": skill.name,
            "description": skill.description,
            "triggers": skill.triggers
        }

        # Write to Claude Code skill format
        output_path = f"{output_dir}/{skill.name}.md"
        with open(output_path, 'w') as f:
            f.write(self.format_frontmatter(frontmatter))
            f.write(skill.content)

    def convert_hooks(self, core_hooks: dict) -> dict:
        """Convert hook configuration to Claude Code format."""
        return {
            "hooks": {
                "session-start": core_hooks.get("on_session_start", []),
                "pre-tool-use": core_hooks.get("before_tool", []),
                "post-tool-use": core_hooks.get("after_tool", [])
            }
        }
```

### Shared Core Principles

Design the shared core to be platform-agnostic:

| Component | Shared Core | Platform Adapter |
|-----------|-------------|------------------|
| Skill content | Platform-agnostic instructions | File format, frontmatter |
| Hook logic | Shell scripts, validation | Configuration format |
| Context files | Markdown structure | File locations |
| Agents | Role definitions | Tool availability mappings |

---

## Hooks Integration with External Tools

Hooks can integrate with external development tools for enhanced automation.

### Linter Integration

Automatically run linters on modified files:

```bash
#!/bin/bash
# hooks/post-tool-use/lint.sh

FILE_PATH="$TOOL_USE_FILE_PATH"

case "$FILE_PATH" in
    *.ts|*.tsx)
        npx eslint "$FILE_PATH" --fix 2>/dev/null
        npx prettier --write "$FILE_PATH" 2>/dev/null
        ;;
    *.py)
        black "$FILE_PATH" 2>/dev/null
        ruff check --fix "$FILE_PATH" 2>/dev/null
        ;;
    *.go)
        gofmt -w "$FILE_PATH" 2>/dev/null
        ;;
esac

exit 0
```

### Test Runner Integration

Run relevant tests after code changes:

```bash
#!/bin/bash
# hooks/post-tool-use/test-related.sh

FILE_PATH="$TOOL_USE_FILE_PATH"

# Extract module from file path
MODULE=$(dirname "$FILE_PATH" | cut -d'/' -f1)

# Run tests for affected module
if [ -d "tests/$MODULE" ]; then
    echo "Running tests for $MODULE..."
    npm test -- --testPathPattern="$MODULE" 2>/dev/null
fi

exit 0
```

### Issue Tracker Integration

Update issue trackers based on context file changes:

```bash
#!/bin/bash
# hooks/post-tool-use/sync-issues.sh

# Extract issue references from STATE.md
ISSUES=$(grep -oE '#[0-9]+' STATE.md | sort -u)

for issue in $ISSUES; do
    ISSUE_NUM=${issue#\#}

    # Get current status
    STATUS=$(grep -A5 "$issue" STATE.md | grep "Status:" | head -1 | cut -d':' -f2 | xargs)

    # Update issue via API
    curl -s -X POST \
        "https://api.github.com/repos/$REPO/issues/$ISSUE_NUM/comments" \
        -H "Authorization: token $GITHUB_TOKEN" \
        -d "{\"body\": \"Framework status: $STATUS\"}" \
        2>/dev/null
done

exit 0
```

---

## Team Adoption Strategies

Successful framework adoption requires planning, training, and measurement.

### Gradual Rollout

Introduce the framework in phases:

| Phase | Focus | Duration | Success Criteria |
|-------|-------|----------|-------------------|
| **Phase 1** | Single workflow (e.g., brainstorm) | 1-2 weeks | Team understands one skill |
| **Phase 2** | Core workflows (plan, execute) | 2-4 weeks | Team uses skills daily |
| **Phase 3** | Agents and hooks | 2-4 weeks | Automation in place |
| **Phase 4** | Advanced patterns | Ongoing | Full framework adoption |

**Phase 1 implementation:**

```markdown
# Onboarding: Start with one skill

Week 1:
- Introduce brainstorm.md skill
- Practice with low-stakes tasks
- Focus on understanding the pattern

Week 2:
- Review usage patterns
- Address questions and confusion
- Gather feedback for improvements
```

### Training and Documentation

Create team-specific resources:

1. **Quick reference cards** - One-page summaries of common workflows
2. **Video walkthroughs** - 5-minute demos of key workflows
3. **Office hours** - Weekly Q&A sessions for adoption support
4. **Example repository** - Reference implementation team can explore

**Documentation checklist:**

- [ ] Getting started guide for new team members
- [ ] Workflow decision tree (when to use which skill)
- [ ] Troubleshooting common issues
- [ ] Platform-specific setup instructions

### Measuring Success

Track adoption with metrics:

| Metric | How to Measure | Target |
|--------|----------------|--------|
| **Usage frequency** | Hook execution logs | Daily use by 80% of team |
| **Consistency** | Code review patterns | 90% follow framework patterns |
| **Quality** | Bug rates, rework | 50% reduction in AI-caused bugs |
| **Velocity** | Time from request to completion | Maintained or improved |
| **Recovery** | Context restoration success | 95% successful resumptions |

**Measurement script:**

```bash
#!/bin/bash
# scripts/measure-adoption.sh

echo "=== Framework Adoption Metrics ==="

# Count skill invocations (last 7 days)
SKILL_COUNT=$(find .framework/logs -name "*.log" -mtime -7 -exec grep -l "skill invoked" {} \; | wc -l)
echo "Skill invocations (7 days): $SKILL_COUNT"

# Count context file updates
CONTEXT_UPDATES=$(git log --oneline --since="7 days ago" -- "STATE.md PLAN.md" | wc -l)
echo "Context file updates (7 days): $CONTEXT_UPDATES"

# Check hook success rate
HOOK_SUCCESS=$(grep -r "exit 0" .framework/logs 2>/dev/null | wc -l)
HOOK_TOTAL=$(grep -r "exit" .framework/logs 2>/dev/null | wc -l)
if [ $HOOK_TOTAL -gt 0 ]; then
    SUCCESS_RATE=$((HOOK_SUCCESS * 100 / HOOK_TOTAL))
    echo "Hook success rate: ${SUCCESS_RATE}%"
fi
```

---

## Summary

Integration patterns connect AI workflow frameworks to your existing development ecosystem:

| Integration Type | Purpose | Key Consideration |
|------------------|---------|-------------------|
| CI/CD | Automated validation | Stage placement, failure handling |
| Pre-commit | Early issue detection | Speed, accuracy |
| Deployment | Release confidence | Verification gates |
| Platform-specific | Tool compatibility | Adapter patterns |
| External tools | Enhanced automation | API access, rate limits |
| Team adoption | Successful rollout | Gradual introduction, measurement |

---

## See Also

- [Hooks](../02-core-components/03_hooks.md) - Hook basics and configuration
- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Detailed platform implementation guides
- [Skills and Commands](../02-core-components/01_skills-and-commands.md) - Workflow definitions
- [Troubleshooting](../05-reference/04_troubleshooting.md) - Common integration issues

**Next:** [Verification Patterns](03_verification-patterns.md) - Evidence-based verification philosophies