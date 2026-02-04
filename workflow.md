# Zero-Context Validation Workflow

## Main Agent + Blind Sub-Agent Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                    MAIN AGENT (You)                         │
│                                                             │
│  Has Context: You wrote the code and documentation         │
│  Role: Orchestrate, judge results, iterate on docs         │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  1. Write code and documentation                     │  │
│  │  2. Spawn blind sub-agent with docs                  │  │
│  └──────────────────┬──────────────────────────────────┘  │
│                     │                                       │
│                     ▼                                       │
│         ╔═══════════════════════════╗                      │
│         ║   BLIND SUB-AGENT         ║                      │
│         ║   (Fresh, Zero Context)   ║                      │
│         ╚═══════════════════════════╝                      │
│                     │                                       │
│         Attempts implementation using                      │
│         ONLY the provided documentation                    │
│                     │                                       │
│            ┌────────┴────────┐                             │
│            │                 │                             │
│            ▼                 ▼                             │
│      [SUCCESS]         [BLOCKED]                           │
│   No assumptions     Reports gaps                          │
│                           │                                 │
│  ┌────────────────────────┘                                │
│  │                                                          │
│  │  3. Judge: Are gaps real blindspots?                   │
│  │  4. Fix documentation                                   │
│  │  5. Spawn NEW blind agent (iteration++)                │
│  │                                                          │
│  └─────────────┐ Repeat until success                     │
│                ▼                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  6. Blind agent succeeds without assumptions        │  │
│  │  7. Documentation is complete! ✅                   │  │
│  └─────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Why This Pattern Works

**The Problem:**
- You have context (you wrote the code)
- You unconsciously fill documentation gaps while reading
- You can't objectively test if docs are complete

**The Solution:**
- Blind sub-agents have ZERO context
- They can't fill gaps unconsciously
- They expose actual blindspots

**The Result:**
- Iterative improvement
- Documentation that actually works for fresh readers
- Gaps found before they waste real developer time

## Concrete Example

```
Main Agent (you): "I just implemented Widget API"

Iteration 1:
Main Agent: Spawn blind sub-agent to add premium widget
Blind Agent: "BLOCKED - Widget class not defined"
Main Agent: "Real gap! I know Widget but didn't document it."
Main Agent: Add Widget documentation
Main Agent: Spawn new blind agent

Iteration 2:
Blind Agent: "BLOCKED - render() return type unclear"
Main Agent: "Valid! I know it returns HTMLElement."
Main Agent: Add render() contract
Main Agent: Spawn new blind agent

Iteration 3:
Blind Agent: "SUCCESS - Premium widget implemented!"
Main Agent: Review code - no assumptions ✅
Main Agent: Docs complete! ✅
```

## Key Principles

1. **You orchestrate** - spawn agents, judge results, iterate
2. **Blind agents test** - expose blindspots you can't see
3. **Multiple iterations are normal** - first agent almost always finds gaps
4. **Success = blind agent completes without assumptions**
5. **Your verdict matters** - you judge if gaps are real blindspots

## Integration with Development

**During feature development:**
```
1. Implement feature
2. Write documentation
3. Use zero-context-validation:
   - Spawn blind agent
   - Agent finds blindspots
   - Fix docs iteratively
   - Ship when blind agent succeeds
```

**Why integrate:** Catches incomplete docs before they confuse real developers.
