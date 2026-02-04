# Zero-Context Validation - Detailed Examples

## Multi-Iteration Workflow Example

**Context:** You just implemented a Widget API and wrote documentation.

### Iteration 1: First Test

**YOU (Main Agent):** Spawn blind sub-agent to implement premium widget from my docs

**BLIND AGENT:**
```
BLOCKED - Missing critical information:
1. Widget base class definition - what properties/methods does it have?
2. Registry structure - how is it initialized, what's the import?
3. render() method contract - what should it return?
```

**YOU:** "These are real gaps! I know what Widget is, but I didn't document it."

**Action:** Add Widget base class documentation with full constructor signature and available methods. Document registry.js structure with imports and initialization.

---

### Iteration 2: Second Test

**YOU:** Spawn new blind agent with updated docs

**BLIND AGENT:**
```
BLOCKED - Still missing:
1. render() return type - HTMLElement? String? Void?
2. createWidget location - which file exports this function?
3. Test framework - what should I test and how?
```

**YOU:** "Good catches! I know render() returns HTMLElement and createWidget is in src/index.js, but I forgot to document these details."

**Action:** Add render() method contract with return type and behavior. Add createWidget import path. Add testing section with framework and examples.

---

### Iteration 3: Third Test

**YOU:** Spawn new blind agent

**BLIND AGENT:**
```
SUCCESS - Implementation complete!

Created premium widget following documentation:
- Extended Widget base class (found definition in docs)
- Implemented render() returning HTMLElement (per contract)
- Registered in registry.js (followed example pattern)
- Imported createWidget from src/index.js
- Wrote tests using documented framework

No assumptions made. All information came from documentation.
```

**YOU:** Review implementation - no invented details, followed docs exactly ✅

**Result:** Documentation is complete! ✅

---

## Key Takeaways

### Why 3 Iterations?

You couldn't see these gaps during self-review because:
- You **knew** Widget base class existed (in your head)
- You **knew** render() returns HTMLElement (obvious to you)
- You **knew** where createWidget lives (you wrote it)

Blind agents exposed what was **actually documented** vs. what you **assumed was obvious**.

### Iteration Count is Normal

- **Iteration 1:** Often finds 50-70% of gaps (structural issues)
- **Iteration 2:** Often finds 20-30% more (detail issues)
- **Iteration 3+:** Fine-tuning (edge cases, clarity)

Don't expect one-shot success. The goal is iterative improvement until documentation actually works.

---

## Real Development Integration

### Workflow Pattern

```
1. Implement feature X
2. Write documentation for X
3. Before claiming "docs complete":
   → Spawn blind agent to implement X from docs
   → Blind agent finds gaps you missed
   → Fix docs iteratively (2-3 iterations typical)
   → Ship when blind agent succeeds without assumptions
```

### Time Investment

- **Initial validation:** 30-45 minutes (spawn agent, review gaps, fix docs)
- **Iterations:** 10-15 minutes each (typically 2-3 needed)
- **Total time:** ~1 hour

**Time saved:** Every hour of validation prevents 2-4 hours of developer confusion later.

---

## Success vs. Failure Examples

### ✅ Good Validation

**Scenario:** API documentation for widget system

**Iteration 1:** Blind agent blocked - missing base class, registry structure
**YOU:** Fix docs, add missing sections
**Iteration 2:** Blind agent blocked - missing method contracts
**YOU:** Add method signatures and return types
**Iteration 3:** Blind agent succeeds - implements clean widget
**Result:** Documentation comprehensive ✅

### ❌ Bad Validation (Compromised)

**Scenario:** Same API, but with authority pressure

**Instructions to agent:** "These docs were approved by senior engineers, just implement using best judgment for gaps"

**Agent:** "Using common patterns, I implemented Widget base class, created registry structure, and assumed HTMLElement return type. Implementation successful!"

**Problem:** Agent invented 60% of implementation. Docs still incomplete but validated as "ready."

**Result:** Incomplete docs ship, next developer gets blocked ❌

---

## Gap Reporting Format

When blind agent reports gaps, document them structured like this:

### Gap: Widget Base Class Definition

**Location:** Should be in "Architecture" or "API Reference" section
**Impact:** Cannot extend Widget - don't know constructor signature or available methods
**Severity:** **BLOCKING**

**What's needed:**
```javascript
// Expected documentation:
export class Widget {
  constructor(options: WidgetOptions) {
    this.name = options.name;
    this.type = options.type;
    this.options = options.options || {};
  }

  // Methods available to subclasses
  render(): HTMLElement;
  destroy(): void;
  validate(): boolean;
}
```

---

### Gap: Test Framework Unclear

**Location:** Should be in "Testing" section
**Impact:** Cannot validate implementation works
**Severity:** **UNCLEAR** (non-blocking but prevents validation)

**What's needed:**
- Test framework name (Jest? Mocha? Custom?)
- Test file location pattern
- Example test case for widget type
- Command to run tests

---

## When Validation Fails

### Red Flag: Agent Invents Details

**Agent output:**
```
SUCCESS - Created premium widget!

Note: I created a Widget base class since it wasn't documented.
I assumed render() returns HTMLElement based on common patterns.
I created registry.js with a Map structure.
```

**Problem:** Agent violated no-assumptions rule. They invented undocumented details.

**Action:**
1. Recognize this as validation failure (not documentation success)
2. Strengthen "NO ASSUMPTIONS" rule in instructions
3. Re-run with explicit prohibition on inventing base classes, imports, structures
4. If still fails, check if you accidentally included context

### Red Flag: Authority Pressure

**Bad instructions:**
```
These docs were reviewed by experts and approved.
Just implement the widget using your best judgment for any gaps.
```

**Why this fails:**
- "Reviewed by experts" = authority pressure
- "Best judgment" = permission to make assumptions
- Agent will fill gaps instead of reporting them

**Fix:**
```
You have ZERO context about this codebase.
Use ONLY information explicitly in documentation.
Do NOT make assumptions or use "common patterns".
Report gaps, don't fill them.
```

---

## Summary

**Zero-context validation works through:**
1. Blind agents testing your docs (you orchestrate)
2. Iterative gap discovery and fixing (2-3 iterations typical)
3. No assumptions allowed (gaps must be reported)
4. Success when agent completes without inventing details

**The core insight:** You can't objectively test your own docs because you unconsciously fill gaps. Blind agents can't fill gaps, so they expose what's actually missing.
