# Context Engineering Quick Checklist

Essential practices extracted from the LangChain × Manis webinar on context engineering for production AI agents.

## Context Management Checklist

### Thresholds to Track

- [ ] Know your model's pre-rot threshold (typically 128K-200K tokens)
- [ ] Set trigger threshold at ~70% of pre-rot
- [ ] Monitor context utilization during long sessions

### Reduction Order

- [ ] Apply compaction FIRST (reversible)
- [ ] Summarize only AFTER compaction gains are minimal
- [ ] Always use structured schemas for summarization (never free-form)

### Compaction Rules

- [ ] Strip content that can be reconstructed from external state
- [ ] Preserve retrieval identifiers (paths, URLs, queries)
- [ ] Keep last 5-10 tool calls in full detail
- [ ] Compact oldest 50% first, measure gains

### Offloading Best Practices

- [ ] Use file system as external memory
- [ ] Send only minimal reference info back to context
- [ ] Use line-based formats (JSONL, plain text)
- [ ] Include unique identifiers for retrieval

### Sub-Agent Patterns

- [ ] Use "By Communicating" for independent tasks (minimal context)
- [ ] Use "By Sharing Context" only when history matters
- [ ] Define output schemas as contracts
- [ ] Minimize number of agents (coordination overhead)

### Tool Management

- [ ] Keep native function calls to ~10-20 atomic tools
- [ ] Use layered action space: functions → CLI → code
- [ ] Don't exceed ~30 tools in function calling space
- [ ] Everything else goes to sandbox (shell tools, scripts)

## Anti-Patterns to Avoid

- [ ] Free-form summarization (unstable, loses information)
- [ ] Multi-agent by role (designer, manager - doesn't map to agent architecture)
- [ ] Too many tools (causes confusion, breaks cache)
- [ ] Over-engineering (simplify first, add complexity only when needed)
- [ ] Waiting for hard limit (quality degrades before hitting limits)

## Quick Actions

### When Context Feels Bloated

1. Run `/context-status` to assess
2. Run `/compact` to strip reconstructible content
3. If compaction gains <10%, run `/offload "description"` for research
4. Consider sub-agent for isolated task

### Before Complex Tasks

1. Check context status
2. Offload accumulated findings
3. Compact if needed
4. Start fresh phase with clean context

### During Long Sessions

1. Offload proactively (don't wait for limits)
2. Compact periodically
3. Use sub-agents for independent sub-tasks
4. Keep recent work in full detail

## Structured Summary Schema (Quick Reference)

```
### Files Modified
- `path` - description

### User's Goal
[clear statement]

### Where I Left Off
[current state]

### Key Findings
- finding 1
- finding 2

### Decisions Made
- choice because reason

### Next Steps
1. next action
2. following action

### Retrieval Identifiers
- Files: [paths]
- URLs: [urls]
- Searches: [queries]
```

## Key Principles

1. **Context engineering is "filling the window with just the right information for the next step"**

2. **Compaction is reversible, summarization is not** - always try compaction first

3. **Sub-agents exist to isolate context, not to anthropomorphize roles**

4. **Use schemas as contracts** - structured > free-form

5. **Trust the model more, build less scaffolding**

6. **Make the model's job simpler, not harder**

7. **Tokens-per-task > tokens-per-request** - aggressive compression that loses critical details costs more overall
