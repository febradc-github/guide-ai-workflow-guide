# What is an AI Workflow Framework?

An AI workflow framework is a structured system for organizing how AI coding assistants work. Instead of asking an AI to "just do something," you run a defined workflow that guides the AI through specific phases with verification checkpoints.

## The Problem: Vibecoding

"Vibecoding" refers to ad-hoc prompting where you ask an AI to do something without structure:

```
You: "Fix the login bug"
AI: *makes changes*
You: "Did it work?"
AI: "I think so?"
You: *tests manually*
Result: Maybe fixed, maybe broke something else
```

This approach has several problems:

| Problem | Impact |
|---------|--------|
| Inconsistent results | Same prompt produces different code each time |
| Lost context | AI forgets decisions from previous sessions |
| No verification | Changes are not tested before claiming success |
| Team friction | No shared standard for how AI should work |

### Context Rot

As conversations with AI assistants grow longer, the quality of responses degrades. This is called **context rot**:

1. The AI's context window fills with conversation history
2. Earlier instructions get diluted or forgotten
3. The AI makes decisions that contradict earlier choices
4. Code quality decreases over time

A workflow framework combats context rot by:

- Structuring what information persists across sessions
- Defining clear phases that reset or refresh context
- Using specialized agents for focused tasks

## The Evolution: From Prompts to Workflows

The history of working with AI coding assistants shows a clear progression:

| Stage | Approach | Characteristics |
|-------|----------|-----------------|
| 1. Ad-hoc prompting | "Do X" | No structure, unpredictable |
| 2. Prompt engineering | Crafted prompts | Better inputs, still ad-hoc |
| 3. Context engineering | Structured context | Persistent state, but manual |
| 4. Workflow frameworks | Defined workflows | Phases, verification, automation |

### Context Engineering vs. Prompt Engineering

**Context engineering** and **prompt engineering** are related but distinct practices:

| Aspect | Prompt Engineering | Context Engineering |
|--------|-------------------|---------------------|
| Focus | Single prompt | Session persistence |
| Timeframe | Immediate | Long-running |
| Scope | One task | Entire project |
| Question answered | "How do I ask this question better?" | "What information should the AI always have?" |
| Skill level | Basic | Advanced |

**Prompt engineering** improves individual interactions:

```markdown
Bad prompt: "Fix the bug"

Prompt engineered: "In src/auth/login.ts, the validateToken function
fails for users with special characters in their username. Fix this
by adding proper input sanitization while maintaining backward
compatibility with existing tests."
```

**Context engineering** ensures the AI has essential information across all sessions:

```markdown
# PROJECT.md (always loaded)
Architecture: Monorepo with shared packages
Testing: Jest with 80% coverage requirement
Style: TypeScript, functional components, hooks
Patterns: Repository pattern, dependency injection
```

Both are valuable, but context engineering scales to complex projects.

## The Shift: From "Ask AI" to "Run Workflow"

The fundamental shift in mindset:

```
OLD: Ask AI to do X
     -> Hope it works
     -> Manually verify
     -> Repeat if broken

NEW: Run workflow X
     -> Workflow follows defined phases
     -> Verification is built-in
     -> State is preserved
     -> Results are predictable
```

### Without Workflow Framework

```
You: "Add user dashboard"
AI: *starts coding immediately*
You: "Wait, I wanted something different"
AI: "Let me change it"
You: "Did you add tests?"
AI: "No, want me to?"
*Back-and-forth continues*
Result: Inconsistent quality, no verification, forgotten decisions
```

### With Workflow Framework

```
You: /feature user-dashboard
Framework: Running brainstorming skill...
Framework: Creating implementation plan...
Framework: HARD-GATE - Plan must be approved
[You approve plan]
Framework: Executing tasks with fresh contexts...
Framework: Running verification checks...
Framework: All tests pass. Work complete.
Result: Verified, documented, consistent
```

## HARD-GATE Pattern

A **HARD-GATE** is a mandatory checkpoint in a workflow that cannot be bypassed. The workflow literally stops if the gate conditions are not met.

```markdown
> HARD-GATE: Do NOT invoke any implementation skill until design is approved
```

This is not a suggestion - it is enforced by the framework. The AI will refuse to write implementation code until the design document passes review.

### HARD-GATE vs. Suggestions

| Type | Example | Enforcement |
|------|---------|-------------|
| Suggestion | "Consider writing tests first" | Easily skipped |
| Guideline | "Best practice: test before commit" | Advisory only |
| HARD-GATE | "Write tests BEFORE implementing" | Workflow stops otherwise |

### Why HARD-GATEs Matter

Without enforcement, best practices become optional:

```
AI: "I'll implement the feature now"
You: "Should we write tests first?"
AI: "Good idea, but I already wrote the code"
*Tests are an afterthought*
```

With HARD-GATE:

```
AI: "Starting feature workflow..."
AI: "HARD-GATE: Tests must exist before implementation"
AI: "Creating tests first..."
AI: "Tests defined. Now implementing..."
AI: "Running tests to verify..."
*Tests are built into the process*
```

## What a Framework Provides

| Capability | Without Framework | With Framework |
|------------|------------------|----------------|
| Consistency | Varies by session | Predictable patterns |
| Context preservation | Lost between sessions | Persistent state files |
| Verification | Manual testing | Automated checks |
| Team collaboration | Individual preferences | Shared standards |
| Recovery | Start over | Resume from last state |
| Quality enforcement | Ad-hoc review | Built-in checkpoints |

## Real Examples

Two production frameworks illustrate these concepts:

### Get Shit Done (GSD)

GSD is a spec-driven development framework available at github.com/gsd-build/get-shit-done. It implements:

- **Context engineering files**: PROJECT.md, REQUIREMENTS.md, STATE.md persist essential information
- **Multi-agent orchestration**: Fresh contexts for focused tasks through subagent dispatch
- **Wave execution**: Tasks execute in parallel waves based on dependency analysis
- **Six-phase workflow**: Initialize, Discuss, Plan, Execute, Verify, Complete

### Superpowers

Superpowers is an agentic skills framework available at github.com/obra/superpowers. It implements:

- **Mandatory sequential phases**: brainstorm, worktree, plan, execute, review
- **Test-driven development enforcement**: Tests must exist and pass
- **Evidence-based verification**: Nothing is claimed complete without proof
- **Subagent-driven development**: Quality isolation through fresh contexts

### Common Patterns in Both

Both frameworks share core principles:

1. **Phased execution**: Brainstorm, Plan, Execute, Verify
2. **State preservation**: Files that persist context across sessions
3. **HARD-GATE enforcement**: Mandatory checkpoints that stop the workflow
4. **Verification before completion**: Tests and checks must pass
5. **Subagent isolation**: Fresh contexts for specialized tasks

## Key Takeaway

An AI workflow framework transforms AI coding from ad-hoc, unpredictable interactions into a structured, reliable process. It is the difference between "hope it works" and "verified, documented, tested."

The framework does not replace the AI - it provides structure that makes AI output consistent, verifiable, and maintainable.

---

**Prerequisites:** None (this is the starting point)

**Next:** [Why You Need One](03_why-you-need-one.md) - The benefits and pain points explained

**See Also:**
- [Core Concepts](04_core-concepts.md) - Deep dive into the building blocks
- [Anatomy of a Framework](05_anatomy-of-a-framework.md) - Visual overview of components
- [Glossary](../05-reference/03_glossary.md) - Term definitions