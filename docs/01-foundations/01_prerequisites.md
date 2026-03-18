# Prerequisites

**Before you begin:** This document outlines everything you need to get started with AI workflow frameworks. No prior AI or framework experience is required.

---

## Required Knowledge

This guide assumes you have basic familiarity with:

| Concept | What You Should Know | Example |
|---------|---------------------|---------|
| **Basic programming** | Variables, functions, conditionals, loops | Writing a simple function in any language |
| **Command line/terminal** | Navigating directories, running commands | `cd my-project`, `npm install` |
| **Git fundamentals** | Clone, commit, push, pull | `git clone <repo>`, `git commit -m "message"` |

If any of these concepts are new, we recommend completing a brief tutorial before continuing. Many free resources exist for:
- [Git basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [Command line basics](https://ubuntu.com/tutorials/command-line-for-beginners)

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

You need access to at least one AI coding assistant platform:

| Platform | Account Required | Setup Guide |
|----------|------------------|-------------|
| **Claude Code** | Anthropic account | See [platform-adaptation.md](../05-reference/platform-adaptation.md#claude-code) |
| **Gemini CLI** | Google account | See [platform-adaptation.md](../05-reference/platform-adaptation.md#gemini-cli) |
| **Cursor** | Cursor account | See [platform-adaptation.md](../05-reference/platform-adaptation.md#cursor) |
| **Codex** | OpenAI account | See [platform-adaptation.md](../05-reference/platform-adaptation.md#codex) |
| **OpenCode** | None required | See [platform-adaptation.md](../05-reference/platform-adaptation.md#opencode) |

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