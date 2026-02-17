<div align="center">

# Zero-Context Validation

**Test documentation completeness using blind sub-agents before shipping**

[![TDD Validated](https://img.shields.io/badge/TDD-Validated-brightgreen?style=flat-square)](https://github.com/whykusanagi/zero-context-validation)
[![Compliance](https://img.shields.io/badge/Claude%20Skills-Compliant-blue?style=flat-square)](https://github.com/anthropics/skills)
[![Token Efficient](https://img.shields.io/badge/Token%20Count-500%20words-orange?style=flat-square)](skills/zero-context-validation/SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

*Prevent documentation gaps from wasting developer time*

[Get Started](#-get-started) • [How It Works](#how-it-works) • [Examples](skills/zero-context-validation/examples.md) • [Workflow](skills/zero-context-validation/workflow.md)

</div>

---

## 🚀 Get Started

**Prerequisites:**
- [ ] Claude Code or compatible AI agent
- [ ] `superpowers:dispatching-parallel-agents` skill installed
- [ ] Documentation you want to validate

**Quick Install:**
```bash
# Option 1: Install from official marketplace (recommended)
/plugin install zero-context-validation@claude-plugins-official

# Option 2: Install directly from GitHub
/plugin install github:whykusanagi/zero-context-validation

# Option 3: Manual installation
git clone https://github.com/whykusanagi/zero-context-validation.git \
  ~/.claude/plugins/whykusanagi/zero-context-validation
```

**Bootstrap Checklist:**
1. ✅ Install plugin using one of the methods above
2. ✅ Prepare documentation to test
3. ✅ Define clear implementation task
4. ✅ Invoke `/zero-context-validation` skill when testing documentation completeness

---

> **Built by [whykusanagi](https://whykusanagi.xyz)** - VTuber, AI developer, and content creator exploring the intersection of AI agents, documentation quality, and developer experience. Watch AI coding sessions and skill development live on [Twitch](https://twitch.tv/whykusanagi).

---

## The Problem

**You write documentation that looks complete.** You review it and think "this is clear." But when a developer tries to use it, they get blocked:

- Where is this function defined?
- What should this method return?
- Which file should I modify?
- What's the structure of this object?

**The gap:** What's obvious to you (with context) isn't documented for others (without context).

---

## The Solution

> ### 🛡️ Guardrail Experience Pillars
>
> **Zero-Context Validation** tests your documentation by spawning blind sub-agents that attempt implementation using ONLY the docs. No prior knowledge, no assumptions, no guessing.
>
> - **🔍 Blind Agent Testing** - Fresh agents expose blindspots you can't see
> - **🚫 No Assumptions** - Missing info must be reported, not guessed
> - **🔄 Iterative Improvement** - Fix gaps until agents succeed cleanly
> - **⏱️ Time Savings** - Find gaps before they waste developer time

If the agent gets blocked, you found documentation gaps BEFORE they waste developer time.

**Time Investment:** 1 hour validation saves 2-4 hours of developer confusion.

---

## How It Works

**You are the main agent with context. Blind sub-agents are your testers.**

```mermaid
graph TD
    A[Write Documentation] --> B[Spawn Blind Sub-Agent]
    B --> C{Agent Attempts Implementation}
    C -->|Success, No Assumptions| D[✅ Documentation Complete]
    C -->|Reports Gaps| E[Fix Documentation]
    C -->|Makes Assumptions| F[Strengthen No-Assumptions Rule]
    E --> B
    F --> B

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#9f9,stroke:#333,stroke-width:2px
    style E fill:#ff9,stroke:#333,stroke-width:2px
    style F fill:#f99,stroke:#333,stroke-width:2px
```

### The Process

1. **You prepare**: Define what should be implementable from your docs
2. **You spawn**: Launch blind sub-agent that can ONLY use documentation
3. **Blind agent tests**: Attempts implementation or reports gaps
4. **You judge**: Are reported gaps real blindspots in your docs?
5. **You iterate**: Fix docs based on blind agent feedback, re-test
6. **Success**: When blind agent completes without assumptions

**Key insight:** You can't objectively test your own docs - you know too much. Blind sub-agents expose what's actually missing vs. what you think is obvious.

---

## 📦 Feature Catalog

### Core Components

**Main Skill ([SKILL.md](skills/zero-context-validation/SKILL.md))**
- 500-word reference guide (token efficient)
- Quick Reference table for common situations
- Iron Law enforcement (no assumptions allowed)
- Rationalization table countering common excuses
- Red flags detection for compromised validation

**Detailed Examples ([examples.md](skills/zero-context-validation/examples.md))**
- Multi-iteration workflow (3 iterations typical)
- Success vs. failure scenarios
- Gap reporting format templates
- Real development integration patterns

**Visual Workflow ([workflow.md](skills/zero-context-validation/workflow.md))**
- ASCII diagram of main agent + blind sub-agent loop
- Concrete 3-iteration example
- Integration with development workflow

### Usage Hints

```markdown
# Invoke the skill when validating documentation
Use zero-context-validation skill when testing documentation completeness

# The skill guides you through:
1. Setting up the validation task
2. Launching a zero-context agent
3. Analyzing results (blocked = found gaps!)
4. Iterating until docs are complete
```

---

<details>
<summary><strong>📋 Operational Guidance</strong></summary>

## When to Use

- ✅ Before publishing API documentation
- ✅ After major refactors that change workflows
- ✅ When creating developer onboarding guides
- ✅ Before merging PR with new developer documentation
- ✅ When external developers will use your docs
- ✅ After receiving feedback that docs are "unclear"

## Key Principles

**The Iron Law:** No assumptions allowed. Gaps must be reported, not filled.

**Getting blocked is success:** When the agent can't proceed, we found gaps before they wasted real developer time.

**Pressure resistance:** The skill guards against time pressure, authority pressure, and "use your best judgment" traps that cause agents to skip proper validation.

## Success Metrics

**Good outcome:**
- Agent implements successfully with zero assumptions, OR
- Agent reports specific gaps we can fix

**Bad outcome:**
- Agent makes assumptions and invents undocumented details
- We ship incomplete docs thinking they're ready

**Goal:** Find documentation gaps BEFORE they waste developer time.

## Example Workflow

**Iterative Main Agent + Blind Sub-Agent Loop:**

```markdown
YOU (main agent): Just implemented new Widget API, wrote docs

Iteration 1:
YOU: Spawn blind sub-agent to add premium widget from my docs
BLIND AGENT: "BLOCKED - Missing base class definition"
YOU: "That's a real blindspot! I know Widget but didn't document it."
YOU: Add Widget documentation

Iteration 2:
YOU: Spawn new blind agent with updated docs
BLIND AGENT: "BLOCKED - Missing render() return type"
YOU: "Good catch! I know it returns HTMLElement, forgot to document"
YOU: Add render() contract documentation

Iteration 3:
YOU: Spawn new blind agent
BLIND AGENT: "Implementation complete using only docs!"
YOU: Review - no assumptions made ✅
YOU: Ship documentation ✅
```

**Key takeaway:** Blind agents expose blindspots you couldn't see because you had context. Multiple iterations are normal and expected!

</details>

<details>
<summary><strong>🔧 Troubleshooting</strong></summary>

## Common Issues

| Problem | Solution |
|---------|----------|
| Agent makes assumptions despite skill | Strengthen "no assumptions" instruction, re-test |
| Agent succeeds but invented details | Review implementation, strengthen rules, re-test |
| Authority pressure causes compliance | Remove authority language from instructions |
| Time pressure skips validation | Emphasize validation over speed |
| Can't tell if gaps are real | They probably are - you have context bias |

## Red Flags

If you see these, validation is compromised:
- "Using common patterns" for undocumented details
- Creating base classes not in docs
- Inventing file structures/imports
- "Assuming X based on Y"
- Success claimed but invented components

**Action:** Restart validation with stricter no-assumptions rule.

</details>

---

## 🎯 What Makes This Different

**Traditional approach:**
- You review your own documentation
- It looks complete to you (because you have context)
- You unconsciously fill gaps while reading
- Blindspots ship to production

**Zero-context validation approach:**
- You spawn blind sub-agents to test your docs
- They have zero context - can't fill gaps unconsciously
- They expose actual blindspots in documentation
- You iterate until blind agents succeed
- Only then are docs truly complete

**Why this works:**
- You know too much to objectively test your own docs
- Blind sub-agents don't know anything, so gaps are obvious to them
- Iterative testing exposes blindspots before they waste developer time

It's like **TDD for documentation**: Test (blind sub-agent) fails → Fix docs → Test passes → Ship

---

## 📞 Support & Contact

**Issues & Feedback:**
- [Open an issue](https://github.com/whykusanagi/zero-context-validation/issues) for bugs or feature requests
- [View existing discussions](https://github.com/whykusanagi/zero-context-validation/discussions)

**Contributing:**
- Fork the repository
- Submit pull requests with improvements
- Follow TDD methodology for skill changes (see [writing-skills](https://github.com/anthropics/skills))

**Connect with whykusanagi:**
- 🌐 [Website](https://whykusanagi.xyz)
- 📺 [Twitch](https://twitch.tv/whykusanagi) - AI coding streams & skill development
- 🎥 [YouTube](https://youtube.com/@whykusanagi)
- 🐦 [Twitter/X](https://twitter.com/whykusanagi)
- 💬 [Discord](https://discord.gg/uCG766xfnB)
- 🎨 [TikTok](https://www.tiktok.com/@whykusanagi)

**Related Resources:**
- [Anthropic Skills Specification](https://github.com/anthropics/skills)
- [Claude Code Documentation](https://code.claude.com/docs)
- [Agent Skills Marketplace](https://skillsmp.com/)

---

## 📜 License

MIT License - Copyright (c) 2026 whykusanagi

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED. See the [LICENSE](LICENSE) file for full details.

---

<div align="center">

**🚀 Ready to validate your documentation?**

Install the plugin and spawn your first blind sub-agent to find gaps before they waste developer time.

```bash
/plugin install zero-context-validation@claude-plugins-official
```

[Install Now](#-get-started) • [View Examples](skills/zero-context-validation/examples.md) • [Read Full Spec](skills/zero-context-validation/SKILL.md)

---

### Created by whykusanagi

[🌐 Website](https://whykusanagi.xyz) • [📺 Twitch](https://twitch.tv/whykusanagi) • [🎥 YouTube](https://youtube.com/@whykusanagi) • [🐦 Twitter](https://twitter.com/whykusanagi) • [💬 Discord](https://discord.gg/uCG766xfnB)

*Tested with TDD methodology • Validated under pressure • Ready for production*

</div>
