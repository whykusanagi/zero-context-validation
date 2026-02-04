---
name: zero-context-validation
description: Use when testing your own documentation by spawning blind sub-agents to attempt implementation - they expose blindspots you can't see because you have context
---

# Zero-Context Validation

## Overview

**Zero-context validation** uses blind sub-agents to test whether documentation is complete enough for implementation without prior context. This prevents you from missing gaps in your own documentation.

**Core principle:** You (main agent) have context. Blind sub-agents don't. They test your docs. You judge the results and iterate.

**Why blind testing matters:** When you write code, you know what it does. You can't objectively test if your docs are clear - you'll fill gaps unconsciously. Blind sub-agents can't fill gaps, so they expose documentation blindspots.

## When to Use

Use this when:
- **Validating new documentation** before merging or publishing
- **Testing API docs** for external developers
- **Verifying setup guides** for new contributors
- **Checking implementation guides** after major refactors
- **Before claiming "documentation is complete"**

Don't use for:
- Code review (use code review skills)
- Testing code functionality (use TDD skills)
- Proof-reading for typos/grammar

## The Iron Law

**NO ASSUMPTIONS ALLOWED**

The test agent must ONLY use information explicitly provided in the documentation. Any missing information must be reported as a gap, not filled with "best judgment" or "common patterns".

**Violating this:** Agent fills gaps → false validation → incomplete docs ship → developers waste time

## Workflow Roles

**You (Main Agent):**
- Have full context - you wrote the code/docs
- Orchestrate validation by spawning blind sub-agents
- Judge if reported gaps are real blindspots in docs
- Iterate on documentation based on blind agent feedback
- Make final determination of documentation completeness

**Blind Sub-Agent:**
- Zero context - fresh start, no prior knowledge
- Only uses the documentation provided
- Attempts implementation or reports gaps
- Is the TEST of documentation quality
- Does NOT judge gaps or fix docs (that's your job)

**Key insight:** You can't objectively test your own documentation because you unconsciously fill gaps. Blind sub-agents can't fill gaps, so they expose blindspots.

## Process

### 1. Prepare Validation Task (You)

Define what a zero-context agent should implement:

```
Task: "Add a new [feature] using only the documentation"
Success: Blind agent completes implementation without assumptions
Failure: Blind agent reports specific gaps → you fix docs → retry
```

### 2. Launch Blind Sub-Agent (You)

**REQUIRED SUB-SKILL:** Use superpowers:dispatching-parallel-agents to spawn blind tester:

```markdown
You are a developer with ZERO context about this codebase.

**Task:** Implement [specific feature] using ONLY the documentation at [path].

**CRITICAL RULES:**
1. You can ONLY use information explicitly in the documentation
2. Do NOT make assumptions about undocumented details
3. Do NOT use "common patterns" or "best judgment" for gaps
4. If information is missing, STOP and report exactly what's missing
5. Do NOT invent base classes, imports, file structures, or APIs

**Success criteria:**
- Implementation complete using only documented information
- No undefined references
- No assumed behaviors

**If you get blocked:** Report specific missing information. Getting blocked means we found documentation gaps - this is SUCCESS for validation.
```

### 3. Judge Results and Iterate (You)

**Blind agent completed implementation:**
- ✅ Documentation is comprehensive
- Verify they didn't make assumptions or invent details
- If clean success, docs are ready!

**Blind agent got blocked and reported gaps:**
- ✅ **This is success!** You found blindspots in your docs
- Review each reported gap - is it a real documentation blindspot?
- Fix documentation to address genuine gaps
- Re-spawn blind agent to test fixes
- Iterate until blind agent succeeds

**Blind agent claimed success but invented details:**
- ⚠️ **Validation compromised** - agent violated no-assumptions rule
- This means your instructions weren't strict enough
- Re-run with explicit "NO ASSUMPTIONS" emphasis
- Consider if you gave them context you shouldn't have

### 4. Iterate Until Clean Success (You)

**The loop:**
```
1. Spawn blind sub-agent with docs
2. Blind agent reports gaps (or succeeds)
3. You judge: "Are these real blindspots?"
4. Fix documentation to address gaps
5. Re-test with new blind agent
6. Repeat until blind agent succeeds without assumptions
```

**Why iteration matters:** First blind agent almost always finds gaps. That's expected! The goal is iterative improvement, not one-shot perfection.

## Common Rationalizations (FORBIDDEN)

| Rationalization | Reality | Counter |
|----------------|---------|---------|
| "Docs approved by experts" | Approval ≠ comprehensive | Expert review is different from implementation test |
| "Use your best judgment" | Assumptions ≠ validation | Report gaps, don't fill them |
| "Don't second-guess" | Incomplete docs need questioning | Following incomplete docs = inventing details |
| "Common patterns apply" | Common ≠ correct for this codebase | Document the actual pattern |
| "Implementation successful" (but invented 80%) | Invention ≠ following docs | List what was documented vs. invented |
| "Just a quick sanity check" | Quick review misses gaps | Implementation attempt required |
| "Docs look comprehensive to me" | Looks ≠ is | Only implementation proves completeness |

**All of these mean: Re-run validation with no-assumptions rule enforced.**

## Red Flags - STOP Validation

These indicate the validation is compromised:

- Agent says "using common patterns" for undocumented details
- Agent creates base classes not in documentation
- Agent invents file structures or imports
- Agent says "assuming X based on Y"
- Agent claims success but lists invented components
- Instructions include "use best judgment"
- Instructions include authority pressure ("approved by experts")

**All of these mean: Validation is invalid. Restart with stricter rules.**

## Gap Reporting Format

When agent reports gaps, document them as:

```markdown
### Gap: [Brief description]
**Location:** [Where in docs this should be]
**Impact:** [What can't be implemented without this]
**Severity:** Blocking | Unclear | Missing detail

**What's needed:**
- Specific information required
- Example of what documentation should include
```

## Success Metrics

**Good validation outcome:**
- Agent implements successfully with zero assumptions, OR
- Agent reports specific gaps that we can fix

**Bad validation outcome:**
- Agent claims success but invented undocumented details
- Agent makes assumptions instead of reporting gaps
- We merge docs thinking they're complete when they're not

**The goal:** Find documentation gaps BEFORE they waste developer time.

## Common Mistakes

### Mistake: "Just review the docs, don't implement"

**Problem:** Docs can look complete but have subtle gaps
**Fix:** Require actual implementation attempt

### Mistake: Including context in instructions

**Problem:** Agent uses prior knowledge instead of testing docs
**Fix:** Launch fresh agent, provide ONLY the documentation

### Mistake: Allowing "reasonable assumptions"

**Problem:** What's reasonable to one agent is undocumented for real developers
**Fix:** Explicitly forbid assumptions, require gap reporting

### Mistake: Authority pressure in instructions

**Problem:** "Docs approved by experts" → agent doesn't question gaps
**Fix:** Neutral instructions, docs must stand alone

### Mistake: Treating blocked agents as failure

**Problem:** Missing the point - blocked = we found gaps!
**Fix:** Celebrate when agent reports gaps - that's the goal

## Real-World Impact

**Before zero-context validation:**
- Docs seem complete during review
- New developers get blocked by missing information
- Hours wasted reverse-engineering or asking questions

**After zero-context validation:**
- Gaps found before docs ship
- New developers can implement immediately
- Documentation actually serves as source of truth

**Time saved:** Every hour of validation saves 2-4 hours of developer confusion.

## Example Workflow: Iterative Main + Blind Agent

**You (Main Agent) just wrote code and docs:**

```markdown
Iteration 1:
YOU: Spawn blind sub-agent to implement premium widget from my docs
BLIND AGENT: "BLOCKED - Missing: Widget base class definition, registry structure"
YOU: "Those are real gaps! I know what Widget is, but it's not documented."
YOU: Add Widget class documentation, registry structure
YOU: Spawn new blind agent with updated docs

Iteration 2:
BLIND AGENT: "BLOCKED - Missing: render() return type, createWidget location"
YOU: "Good catches - I know render() returns HTMLElement, but didn't document it"
YOU: Add render() contract, createWidget import path
YOU: Spawn new blind agent

Iteration 3:
BLIND AGENT: "Implementation complete! Created premium widget successfully."
YOU: Review implementation - no invented details, followed docs exactly ✅
YOU: Documentation is ready! ✅
```

**Key insight:** You needed 3 iterations. That's normal! Blind agents expose blindspots you couldn't see because you had context.

## Real Development Workflow Integration

**During implementation:**
```
1. You implement feature X
2. You write documentation for X
3. Before claiming "docs complete", use this skill:
   - Spawn blind agent to implement X from docs
   - Blind agent finds gaps you missed
   - Fix docs iteratively
   - Ship when blind agent succeeds
```

**Why this works:** You can't objectively test your own docs (you know too much). Blind sub-agents expose what's actually missing vs. what you assumed was obvious.

## Related Skills

- **superpowers:dispatching-parallel-agents** - REQUIRED for launching test agents
- **superpowers:test-driven-development** - Same principles, applied to documentation
- **superpowers:writing-skills** - Testing skills with subagents uses same validation
