---
name: context-status
description: Show current context health, estimated usage, and recommendations for context management.
allowed-tools:
  - Read
  - Bash
---

# Context Status Command

Analyze the current session and provide context health metrics with actionable recommendations.

## Execution Steps

1. **Estimate context composition**:
   Analyze the conversation to estimate what's consuming context:
   - Tool call count and types
   - Large content blocks (file contents, web fetches)
   - Conversation length (turns)
   - Code blocks and outputs

2. **Assess context health**:

   | Metric | Healthy | Warning | Critical |
   |--------|---------|---------|----------|
   | Tool calls | <20 | 20-50 | >50 |
   | Large payloads | <5 | 5-15 | >15 |
   | Conversation turns | <30 | 30-80 | >80 |
   | Repeated file reads | <3 per file | 3-5 | >5 |

3. **Check for compaction opportunities**:
   - Files read multiple times (content duplicated)
   - Large tool outputs that could be stripped
   - Old tool calls that could be compacted
   - Research findings not yet offloaded

4. **Generate recommendations**:
   Based on analysis, suggest:
   - `/compact` if many old tool calls with large payloads
   - `/offload` if research findings accumulating
   - Specific files to re-read instead of keeping in context
   - Sub-agent patterns if task is decomposable

## Output Format

```
## Context Status

### Session Metrics
- Conversation turns: ~X
- Tool calls: ~Y (Z with large payloads)
- Files accessed: N unique files
- Estimated context usage: [LOW | MODERATE | HIGH | CRITICAL]

### Context Composition (estimated)
- System/skill instructions: ~10-15%
- Conversation history: ~X%
- Tool call results: ~Y%
- Code/file contents: ~Z%

### Compaction Opportunities
- [ ] N file read operations could be stripped (paths preserved)
- [ ] M web fetches could be stripped (URLs preserved)
- [ ] K search results could be stripped (queries preserved)

### Recommendations
1. [Primary recommendation based on status]
2. [Secondary recommendation if applicable]

### Quick Actions
- Run `/compact` to strip reconstructible content
- Run `/offload "description"` to save findings to file
- Consider sub-agent for [specific task] to isolate context
```

## Interpretation Guide

**LOW usage**: Continue normally, no action needed

**MODERATE usage**: Consider proactive compaction before heavy operations

**HIGH usage**: Recommend compaction or offloading soon

**CRITICAL usage**: Immediate action recommended - compact, offload, or spawn sub-agent

## Tips

- Run periodically during long sessions
- Run before starting complex new tasks
- Use to decide between compaction vs offloading
- Check after returning from sub-agent work
