# AI Workflow Framework Documentation

## Introduction

This documentation teaches you how to create AI workflow frameworks for coding assistants. Whether you are building your first skill or designing sophisticated multi-agent orchestration systems, this guide provides the concepts, patterns, and practical examples you need.

AI workflow frameworks transform inconsistent, ad-hoc prompting into structured, reliable development workflows. By reading this documentation, you will learn how to build frameworks that enforce discipline, preserve context across sessions, and coordinate specialized agents for complex tasks.

## Quick Start Guide

Choose your starting point based on your experience level:

| Reader Type | Start Here |
|------------|------------|
| Complete beginner | [Prerequisites](01-foundations/01_prerequisites.md) |
| Understand basics | [Core Components](02-core-components/) |
| Ready to build | [Implementation Guide](04-implementation-guide/) |
| Need reference | [Reference Section](05-reference/) |
| Looking up a term | [Glossary](05-reference/03_glossary.md) |

- **New to frameworks?** Start with [Prerequisites](01-foundations/01_prerequisites.md) to ensure you have the required knowledge and tools.
- **Know the basics?** Jump to the [Implementation Guide](04-implementation-guide/) for hands-on tutorials.
- **Need reference material?** Go to the [Reference Section](05-reference/) for schemas, platform details, and troubleshooting.
- **Looking up a term?** Use the [Glossary](05-reference/03_glossary.md) for quick definitions.

---

## Documentation Sections

### 1. Foundations

**Location:** [01-foundations/](01-foundations/)

Core concepts and mental models that every framework developer needs to understand.

| Document | Description |
|----------|-------------|
| [Prerequisites](01-foundations/01_prerequisites.md) | What you need before starting - required knowledge, tools, and accounts |
| [What is an AI Workflow Framework?](01-foundations/02_what-is-ai-workflow-framework.md) | Definition, the problem it solves, and how it differs from ad-hoc prompting |
| [Why You Need One](01-foundations/03_why-you-need-one.md) | Benefits, pain points addressed, and when frameworks add value |
| [Core Concepts](01-foundations/04_core-concepts.md) | Fundamental mental models: context engineering, phased workflows, HARD-GATE, verification layers |
| [Anatomy of a Framework](01-foundations/05_anatomy-of-a-framework.md) | Visual breakdown of framework components and how they interact |

**Recommended Path:** Read these documents in order before moving to Core Components.

---

### 2. Core Components

**Location:** [02-core-components/](02-core-components/)

Deep dives into each framework component - what they are, how they work, and when to use them.

| Document | Description |
|----------|-------------|
| [Skills and Commands](02-core-components/01_skills-and-commands.md) | Workflow definitions and user-triggered entry points |
| [Agents](02-core-components/02_agents.md) | Specialized personas for specific tasks |
| [Hooks](02-core-components/03_hooks.md) | Lifecycle event handlers for initialization, validation, and cleanup |
| [Context Engineering](02-core-components/04_context-engineering.md) | Managing what the AI knows across sessions - the critical role of context files |

**Recommended Path:** Read these after completing Foundations. Start with Skills and Commands.

---

### 3. Advanced Patterns

**Location:** [03-advanced-patterns/](03-advanced-patterns/)

Sophisticated patterns for complex framework requirements.

| Document | Description |
|----------|-------------|
| [Testing Frameworks](03-advanced-patterns/01_testing-frameworks.md) | Testing philosophy and patterns for AI workflow frameworks |
| [Multi-Agent Orchestration](03-advanced-patterns/02_multi-agent-orchestration.md) | Sophisticated coordination of specialized agents, wave execution, and context management |
| [Verification Patterns](03-advanced-patterns/03_verification-patterns.md) | Evidence-based verification philosophies and failure handling |
| [Integration Patterns](03-advanced-patterns/04_integration-patterns.md) | Integrating frameworks with CI/CD, multiple platforms, and team workflows |

**Recommended Path:** Read these after understanding Core Components. These build on foundation knowledge.

---

### 4. Implementation Guide

**Location:** [04-implementation-guide/](04-implementation-guide/)

Hands-on tutorials for building framework components.

| Document | Description |
|----------|-------------|
| [Building Your First Skill](04-implementation-guide/01_building-your-first-skill.md) | Step-by-step guide to creating a skill from scratch |
| [Creating Commands](04-implementation-guide/02_creating-commands.md) | Guide to creating user-triggered commands |
| [Designing Agents](04-implementation-guide/03_designing-agents.md) | Creating specialized agents with clear boundaries |
| [Implementing Hooks](04-implementation-guide/04_implementing-hooks.md) | Setting up lifecycle event handlers |
| [Testing Your Framework](04-implementation-guide/05_testing-your-framework.md) | Testing strategies for framework components |

**Recommended Path:** Complete Foundations and Core Components before starting implementation. Each tutorial builds on previous concepts.

---

### 5. Reference

**Location:** [05-reference/](05-reference/)

Lookup materials for quick reference.

| Document | Description |
|----------|-------------|
| [Schema Reference](05-reference/01_schema-reference.md) | Quick reference for all schema definitions with field details |
| [Platform Adaptation](05-reference/02_platform-adaptation.md) | Platform-specific implementation details for Claude Code, Gemini CLI, Codex, and more |
| [Glossary](05-reference/03_glossary.md) | Definitions of all terminology used throughout the documentation |
| [Troubleshooting](05-reference/04_troubleshooting.md) | Common issues, solutions, and diagnostic approaches |

---

## Documentation Roadmap

For a complete learning path, read the documentation in this order:

1. **Foundations** (01-foundations/) - Establish mental models
2. **Core Components** (02-core-components/) - Understand building blocks
3. **Implementation Guide** (04-implementation-guide/) - Build your framework
4. **Advanced Patterns** (03-advanced-patterns/) - Level up your skills
5. **Reference** (05-reference/) - Consult as needed

---

## How to Contribute Improvements

We welcome contributions to improve this documentation:

- **Found an error?** Open an issue describing the problem and where you found it.
- **Have a suggestion?** Submit a pull request with your proposed changes and the reasoning behind them.
- **Questions?** Check the [Troubleshooting guide](05-reference/04_troubleshooting.md) first, then open an issue if your question is not addressed.

### Contribution Guidelines

1. Maintain the progressive learning structure - beginners should be able to follow from start to finish
2. Define technical terms at first use and add them to the glossary
3. Include practical examples where applicable
4. Keep cross-references up to date
5. Follow the existing document structure and formatting conventions

---

## Related Resources

This documentation draws from two reference implementations:

- **Get Shit Done (GSD)** - A spec-driven development framework with context engineering, multi-agent orchestration, and wave execution
- **Superpowers** - An agentic skills framework with mandatory sequential phases, TDD emphasis, and evidence-based verification

Links to these repositories are provided in relevant sections for real-world examples.