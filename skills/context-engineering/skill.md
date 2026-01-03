---
name: Context Engineering
description: This skill should be used when the user asks about "context engineering", "context management", "context window limits", "pre-rot threshold", "context degradation", "token limits", "long sessions", "context compression", "when to compact", "when to summarize", or mentions issues with context filling up during long coding sessions. Provides core principles and decision frameworks for managing context effectively.
version: 1.0.0
---

# Context Engineering

Context engineering is the delicate art and science of filling the context window with just the right information needed for the next step. This skill provides actionable frameworks for managing context during long Claude Code sessions.

## Core Problem

Production agent tasks exhibit a fundamental tension:
- Complex tasks require many tool calls (~50+ per task)
- Conversations can span hundreds of turns
- Performance degrades as context grows ("context rot")
- The paradox: agents need lots of context, but performance drops as context grows

## Key Thresholds

Track these context length thresholds:

| Threshold | Typical Value | Action |
|-----------|---------------|--------|
| Hard limit | Model maximum (varies) | Cannot exceed |
| Pre-rot threshold | 128K-200K tokens | Quality begins degrading |
| Trigger threshold | 70% of pre-rot | Activate reduction strategies |

## Two Reduction Approaches

Context reduction has two distinct strategies. Apply them in order:

### 1. Compaction (Reversible) — Use First

Strip information that can be reconstructed from file system or external state:

- File write operations → Keep path, drop content (content exists in file)
- Web fetches → Keep URL, drop body (can re-fetch)
- Search results → Keep query, drop results (can re-search)
- Tool outputs → Keep identifier, drop payload

**Key principle**: No information is truly lost—just externalized. This is critical because agents chain predictions based on previous actions; old actions can become important 10 steps later.

**Execution**:
1. Context approaches pre-rot threshold → trigger compaction first
2. Compact oldest 50% of tool calls, keep newer ones in full detail
3. Check how much context was freed
4. If gain is tiny after multiple rounds → then summarize

### 2. Summarization (Irreversible) — Use Carefully

Only trigger after compaction gains become minimal. Always use full version of data when summarizing (not compact version).

**Critical**: Use structured schemas, NOT free-form prompts:

```
Files modified: [list with paths]
User's goal: [clear statement]
Where I left off: [current state]
Key findings: [important discoveries]
Decisions made: [choices and rationale]
Next steps: [planned actions]
```

**Pre-summarization safety**:
- Offload key parts to files before summarizing
- Dump entire pre-summary context as text/log file for potential recovery
- Always keep last few tool calls/results in full detail (prevents style/tone shifts)

## Context Offloading

Use file system as external memory. Send minimal reference info back to context (path, URL, query). Full payload retrieved on demand when needed.

### What to Offload

| Content Type | Offload Strategy | Retrieval Identifier |
|--------------|------------------|---------------------|
| Tool outputs (web search, API calls) | Write to file immediately | File path |
| Research findings | Structured JSONL file | Path + line number |
| Intermediate notes | Markdown with sections | Path + heading |
| Pre-summarization dumps | Full context log file | File path |

### File Format Preference

Prioritize line-based formats for grep-ability:
- JSONL over JSON (each line greppable)
- Plain text over markdown (markdown can cause over-use of bullet points)
- Avoid formats that complicate parsing

### Unique Identifiers

Every offloaded item needs a natural identifier for later retrieval:
- File operations → file path
- Browser operations → URL
- Search operations → query string
- API calls → endpoint + parameters

## Decision Framework

When context utilization exceeds 70%:

```
1. Is context >70% of pre-rot threshold?
   └─ No → Continue normally
   └─ Yes → Proceed to step 2

2. What dominates context usage?
   └─ Tool outputs → Apply observation masking
   └─ Message history → Apply compaction
   └─ Retrieved docs → Apply summarization

3. Apply compaction first
   └─ Compact oldest 50% of tool calls
   └─ Keep last 5-10 tool calls in full detail
   └─ Measure reduction

4. If compaction gain <10% after 2 rounds
   └─ Trigger structured summarization
   └─ Use schema (not free-form)
   └─ Offload pre-summary context to file
```

## Anti-Patterns to Avoid

**Free-Form Summarization**
- Unstable, loses information unpredictably
- Always use structured schemas with explicit fields

**Over-Engineering**
- Biggest leaps come from simplifying, not adding layers
- Goal: make model's job simpler, not harder
- "Build less, understand more"

**Ignoring Pre-Rot**
- Don't wait for hard limit
- Quality degrades before hitting limits
- Proactive reduction preserves quality

## Commands Available

This plugin provides commands for context management:

- `/offload [description]` - Save current findings to JSONL file
- `/compact` - Trigger structured compaction on demand
- `/context-status` - Show context health and threshold proximity

## Additional Resources

### Reference Files

For detailed schemas and patterns:
- **`${CLAUDE_PLUGIN_ROOT}/references/summarization-schema.md`** - Complete structured summarization schema
- **`${CLAUDE_PLUGIN_ROOT}/references/quick-checklist.md`** - Quick reference checklist from webinar

## Quick Reference

**Reduction Order**: Compaction first → Summarization second

**Compaction Target**: 50-70% token reduction with <5% quality degradation

**Always Preserve**: Last 5-10 tool calls in full detail

**File Formats**: Line-based (JSONL, plain text) for grep-ability

**Schema Fields**: Files modified, User's goal, Where I left off, Key findings, Decisions made, Next steps
