# Zero-Context Validation Skill

**Ensure your documentation is complete enough for an LLM to implement functionality without guessing.**

## The Problem

You write documentation that looks complete. You review it and think "this is clear." But when a developer tries to use it, they get blocked by missing information:

- Where is this function defined?
- What should this method return?
- Which file should I modify?
- What's the structure of this object?

**The gap:** What's obvious to you (with context) isn't documented for others (without context).

## The Solution

**Zero-context validation** tests your documentation by having a fresh LLM agent attempt to implement functionality using ONLY the docs. No prior knowledge, no assumptions, no guessing.

If the agent gets blocked, you found documentation gaps BEFORE they waste developer time.

## How It Works

**You are the main agent with context. Blind sub-agents are your testers.**

1. **You prepare**: Define what should be implementable from your docs
2. **You spawn**: Launch blind sub-agent that can ONLY use documentation
3. **Blind agent tests**: Attempts implementation or reports gaps
4. **You judge**: Are reported gaps real blindspots in your docs?
5. **You iterate**: Fix docs based on blind agent feedback, re-test
6. **Success**: When blind agent completes without assumptions

**Key insight:** You can't objectively test your own docs - you know too much. Blind sub-agents expose what's actually missing vs. what you think is obvious.

The agent follows an **Iron Law: NO ASSUMPTIONS ALLOWED**. Missing information must be reported, not guessed.

## Real-World Impact

### Before Zero-Context Validation:
- Write API docs
- Review looks good
- Publish
- New developers get blocked
- Hours wasted asking questions or reverse-engineering

### After Zero-Context Validation:
- Write API docs
- Test with zero-context agent
- Agent reports: "Missing: base class definition, registry structure, render() return type"
- Fix gaps
- Publish complete docs
- New developers implement immediately

**Time saved:** Every hour of validation prevents 2-4 hours of developer confusion.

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

## What Makes This Skill Different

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

It's like TDD for documentation:
- Test (blind sub-agent) fails → Fix docs → Test passes → Ship

## Requirements

- Skill: `superpowers:dispatching-parallel-agents` (for launching test agents)
- Documentation to test
- Clear implementation task definition

## Success Metrics

**Good outcome:**
- Agent implements successfully with zero assumptions, OR
- Agent reports specific gaps we can fix

**Bad outcome:**
- Agent makes assumptions and invents undocumented details
- We ship incomplete docs thinking they're ready

**Goal:** Find documentation gaps BEFORE they waste developer time.

## Installation

Copy `SKILL.md` to your skills directory:
- Claude Code: `~/.claude/skills/zero-context-validation/`
- Other: Check your agent's skills documentation

## Usage

```
Use zero-context-validation skill when testing documentation completeness
```

The skill will guide you through:
1. Setting up the validation task
2. Launching a zero-context agent
3. Analyzing results (blocked = found gaps!)
4. Iterating until docs are complete

## Learn More

See `SKILL.md` for:
- Complete process details
- Common rationalizations and how to counter them
- Red flags that indicate compromised validation
- Gap reporting format
- Testing methodology

## Credits

Inspired by real-world pain from incomplete documentation and the "blind agent testing" framework for ensuring LLM-comprehensible docs.

## License

Open source - adapt and share freely.

---

**Remember:** If a fresh agent can't implement it using only your docs, your docs aren't ready. Zero-context validation finds the gaps before they waste real developer time.
