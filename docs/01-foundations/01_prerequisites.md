# Prerequisites

**Before you begin:** This document outlines everything you need to get started with AI workflow frameworks. No prior AI or framework experience is required.

---

## Required Knowledge

This guide assumes you have basic familiarity with:

### Traditional Programming Knowledge

| Concept | What You Should Know | Example |
|---------|---------------------|---------|
| **Basic programming** | Variables, functions, conditionals, loops | Writing a simple function in any language |
| **Command line/terminal** | Navigating directories, running commands | `cd my-project`, `npm install` |
| **Git fundamentals** | Clone, commit, push, pull, branching | `git clone <repo>`, `git commit -m "message"` |

If any of these concepts are new, we recommend completing a brief tutorial before continuing. Many free resources exist for:
- [Git basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [Command line basics](https://ubuntu.com/tutorials/command-line-for-beginners)

### AI Assistant Familiarity

Building workflow frameworks requires working effectively with AI assistants. You should understand:

| Concept | What You Should Know | Why It Matters |
|---------|---------------------|----------------|
| **Prompting fundamentals** | How to write clear, specific instructions | Skills are essentially structured prompts |
| **Session management** | How AI conversations work across sessions | Context persistence is core to frameworks |
| **Iterative refinement** | How to guide AI toward desired outputs | Skills need testing and iteration |
| **Context limits** | Understanding token limits and context windows | Drives many framework design decisions |

**New to AI assistants?** Start with:
- Your AI platform's documentation on effective prompting
- Experimenting with your chosen AI assistant before building frameworks
- Understanding how your AI handles multi-turn conversations

### File Format Knowledge

Framework components use specific file formats. Familiarity with these helps:

| Format | Where It's Used | What to Know |
|--------|-----------------|--------------|
| **Markdown** | Skills, agents, context files, documentation | Basic syntax, headers, lists, code blocks |
| **YAML** | Frontmatter metadata in skills/agents | Key-value pairs, lists, nested structures |
| **JSON** | Hook configurations, settings files | Objects, arrays, key-value pairs |
| **Shell scripts** | Hook implementations (optional) | Basic scripting, exit codes, stdin/stdout |
| **JavaScript** | Advanced hooks (optional) | Node.js basics for complex hook logic |

You don't need to be an expert in all formats. The basics are sufficient, and we explain conventions throughout this guide.

---

## Required Tools

Ensure you have the following installed and configured:

### Runtime Environment

You need at least one of:

| Tool | Minimum Version | Verification Command |
|------|-----------------|---------------------|
| **Node.js** | 18.0.0+ | `node --version` |
| **Python** | 3.9+ | `python --version` or `python3 --version` |

### Version Control

| Tool | Purpose | Verification Command |
|------|---------|---------------------|
| **Git** | Source control and repository management | `git --version` |

### AI Coding Assistant

You need access to at least one AI coding assistant platform. Each platform has different capabilities for framework implementation:

| Platform | Account Required | Framework Support | Key Features |
|----------|------------------|-------------------|--------------|
| **Claude Code** | Anthropic account | Full support | Skills, agents, hooks, subagents |
| **Gemini CLI** | Google account | Full support | Skills, agents, hooks |
| **Cursor** | Cursor account | Partial support | Custom instructions, rules |
| **Codex** | OpenAI account | Partial support | AGENTS.md pattern |
| **OpenCode** | None required | Partial support | Custom instructions |

**Recommended for learning:** Claude Code or Gemini CLI offer the most complete framework support, making them ideal for learning the concepts in this guide.

**Platform-Specific Requirements:**

| Platform | Installation | Configuration |
|----------|-------------|---------------|
| **Claude Code** | `npm install -g @anthropic-ai/claude-code` | `~/.claude/settings.json` |
| **Gemini CLI** | `npm install -g @anthropic-ai/gemini-cli` | `~/.gemini/settings.json` |
| **Cursor** | Download from cursor.sh | `.cursorrules` file in project |
| **Codex** | API access or compatible IDE | `.agents/AGENTS.md` file |

See [Platform Adaptation](../05-reference/02_platform-adaptation.md) for detailed setup instructions for each platform.

### Platform-Specific Requirements

Each AI platform has specific requirements for framework integration:

#### Claude Code

**Features used:**
- Skills: Stored in `~/.claude/skills/` or `.claude/skills/` in project
- Hooks: Node.js scripts configured in `settings.json`
- Commands: Triggered via `/command-name` syntax

**Requirements:**
- Node.js 18+ (for hooks)
- Claude Code CLI installed
- Anthropic API access

**Best for:** Most complete framework support, including subagent dispatch

#### Gemini CLI

**Features used:**
- Skills: Extension configuration with `activate_skill` tool
- Hooks: AfterTool event handlers
- Commands: Custom slash commands

**Requirements:**
- Gemini CLI installed
- Google account with Gemini access

**Best for:** Google ecosystem integration

#### Cursor

**Features used:**
- Rules: `.cursor/rules` directory for skill-like instructions
- Context files: Loaded via Cursor's context system

**Requirements:**
- Cursor IDE installed
- Understanding of Cursor's rule system

**Best for:** IDE-integrated workflows

#### Codex

**Features used:**
- AGENTS.md: Project-level instructions
- Instructions directory: `.agents/instructions/` for skills

**Requirements:**
- Codex CLI or API access
- OpenAI account

**Best for:** OpenAI model integration

### Development Environment

A text editor or IDE of your choice. Popular options include:
- VS Code
- JetBrains IDEs
- Sublime Text
- Vim/Neovim

---

## Required Accounts

| Account Type | Purpose |
|--------------|---------|
| **AI Platform Account** | Access to your chosen AI coding assistant (Claude, Gemini, Cursor, or Codex) |
| **Git Provider** (optional) | GitHub, GitLab, or similar for storing your framework |

---

## Setup Verification

Run these commands to verify your setup:

```bash
# Check Node.js (expected: v18.0.0 or higher)
node --version

# Check Python (expected: 3.9 or higher)
python --version
# or
python3 --version

# Check Git (expected: 2.x)
git --version
```

### Quick Test

Clone an example repository to verify your Git setup:

```bash
# Clone a sample framework repository
git clone https://github.com/gsd-build/get-shit-done.git

# Navigate into the directory
cd get-shit-done

# Verify you can read files
ls -la
```

If all commands complete without errors, your environment is ready.

---

## What You Don't Need

This guide is designed for beginners. You do **not** need:

| Not Required | Why It's Okay |
|--------------|---------------|
| **AI/ML experience** | Frameworks abstract complexity; we teach concepts from scratch |
| **Framework development experience** | This guide starts with fundamentals |
| **Advanced programming skills** | Basic coding knowledge is sufficient |
| **Specific language expertise** | Examples use common patterns; concepts transfer across languages |
| **Deep Git knowledge** | Basic clone/commit/push is enough; advanced Git is covered as needed |

---

## How to Use This Documentation

### For Beginners

If you're new to AI workflow frameworks, read documents in this order:

1. **Prerequisites** (this document) - Ensure you're ready to start
2. [What is an AI Workflow Framework?](02_what-is-ai-workflow-framework.md) - Understand the fundamentals
3. [Why You Need One](03_why-you-need-one.md) - Learn the benefits
4. [Core Concepts](04_core-concepts.md) - Build your mental model
5. [Anatomy of a Framework](05_anatomy-of-a-framework.md) - See how components fit together
6. Continue to [Core Components](../02-core-components/01_skills-and-commands.md) - Learn the building blocks

### For Experienced Users

If you have some framework experience, jump to relevant sections:

| Goal | Start Here |
|------|------------|
| Build your first skill | [Building Your First Skill](../04-implementation-guide/01_building-your-first-skill.md) |
| Create custom agents | [Designing Agents](../04-implementation-guide/03_designing-agents.md) |
| Implement hooks | [Implementing Hooks](../04-implementation-guide/04_implementing-hooks.md) |
| Platform-specific setup | [Platform Adaptation](../05-reference/02_platform-adaptation.md) |
| Look up a term | [Glossary](../05-reference/03_glossary.md) |
| Troubleshoot issues | [Troubleshooting](../05-reference/04_troubleshooting.md) |

### Cross-Reference Conventions

Throughout this documentation, you will encounter:

| Convention | Meaning |
|------------|---------|
| **Bold text** | Important concepts or definitions; often linked to the [Glossary](../05-reference/03_glossary.md) |
| `Inline code` | Commands, file names, or code snippets |
| [Link text](file.md) | Related topics for deeper understanding |
| > Callout boxes | Important notes, warnings, or tips |

Technical terms are defined at first use and collected in the [Glossary](../05-reference/03_glossary.md) for quick reference.

---

## Next Steps

Once you've verified your setup, continue to [What is an AI Workflow Framework?](02_what-is-ai-workflow-framework.md) to understand what you'll be building.

For platform-specific setup instructions, see [Platform Adaptation](../05-reference/02_platform-adaptation.md).

---

## See Also

- [Platform Adaptation](../05-reference/02_platform-adaptation.md) - Detailed setup for each AI platform
- [Glossary](../05-reference/03_glossary.md) - Term definitions
- [Troubleshooting](../05-reference/04_troubleshooting.md) - Common setup issues and solutions