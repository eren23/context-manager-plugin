# Context Engineering Plugin

A Claude Code plugin implementing context engineering best practices for managing long coding sessions effectively.

Based on principles from the LangChain × Manus webinar on production AI agent systems.

## The Problem

- Complex agent tasks require many tool calls (~50+ per task)
- Conversations can span hundreds of turns
- Performance degrades as context grows ("context rot")
- The paradox: agents need context, but too much context hurts performance

## The Solution

This plugin provides tools for "filling the context window with just the right information needed for the next step":

- **Structured compaction** - Strip reconstructible info while preserving retrieval identifiers
- **Context offloading** - Use file system as external memory
- **Structured summarization** - Schema-based summaries instead of free-form
- **Sub-agent patterns** - Context isolation through delegation

## Installation

### From Local Marketplace

```bash
# Install from local marketplace
claude /plugins install context-engineering
```

### From GitHub

```bash
# Clone and install
git clone https://github.com/eren23/context-engineering.git
claude --plugin-dir ./context-engineering
```

### Manual Installation

Copy the plugin to your Claude Code plugins directory:

```bash
# Copy to global plugins
cp -r context-engineering ~/.claude/plugins/

# Or copy to project-local plugins
cp -r context-engineering/.claude-plugin your-project/.claude-plugin
```

### Test Locally

```bash
# Run with plugin directory
claude --plugin-dir /path/to/context-engineering
```

## Components

### Skills (Auto-Activated)

| Skill                   | Triggers On                                       | Purpose                                         |
| ----------------------- | ------------------------------------------------- | ----------------------------------------------- |
| `context-engineering` | "context management", "pre-rot", "context window" | Core principles, thresholds, decision framework |
| `sub-agent-isolation` | "sub-agent", "agent isolation", "parallel agents" | Communication patterns, output schemas          |

### Commands

| Command             | Usage                            | Purpose                                        |
| ------------------- | -------------------------------- | ---------------------------------------------- |
| `/offload`        | `/offload "research findings"` | Save context to JSONL file for later retrieval |
| `/compact`        | `/compact`                     | Trigger structured compaction on demand        |
| `/context-status` | `/context-status`              | Show context health and recommendations        |

### Agents

| Agent                     | Purpose                                          |
| ------------------------- | ------------------------------------------------ |
| `structured-summarizer` | Apply schema-based summarization (not free-form) |

### Hooks

| Hook       | Event             | Purpose                                        |
| ---------- | ----------------- | ---------------------------------------------- |
| PreCompact | Before compaction | Ensure structured summarization schema is used |

## Key Concepts

### Context Thresholds

| Threshold  | Value            | Action                   |
| ---------- | ---------------- | ------------------------ |
| Hard limit | Model maximum    | Cannot exceed            |
| Pre-rot    | 128K-200K tokens | Quality begins degrading |
| Trigger    | 70% of pre-rot   | Activate reduction       |

### Reduction Order

1. **Compaction first** (reversible) - Strip info that can be reconstructed
2. **Summarization second** (irreversible) - Only when compaction gains minimal

### Structured Summary Schema

```
### Files Modified
- `path` - description

### User's Goal
[clear statement]

### Where I Left Off
[current state]

### Key Findings
- discoveries

### Decisions Made
- choice because reason

### Next Steps
1. action items

### Retrieval Identifiers
- Files, URLs, Searches
```

## Usage Examples

### Long Coding Session

```
# Check context health periodically
/context-status

# When research accumulates
/offload "API documentation analysis for auth implementation"

# When context feels bloated
/compact

# Context automatically uses structured summarization during compaction
```

### Before Complex Sub-Tasks

```
# Assess current state
/context-status

# Offload findings before spawning sub-agent
/offload "requirements gathered from codebase exploration"

# Now spawn sub-agent with clean context
```

## Configuration

Create `.claude/context-engineering.local.md` in your project:

```yaml
---
offload_path: .claude/context/
compression_level: balanced
---

# Project-specific context notes
```

## File Storage

Offloaded context is stored in JSONL format:

```
.claude/
└── context/
    └── offloaded.jsonl
```

Each line is a JSON object with:

- `id` - Unique identifier for retrieval
- `timestamp` - When offloaded
- `description` - What was saved
- `content` - The actual content
- `retrieval_hints` - Keywords for searching

Retrieve with: `grep "keyword" .claude/context/offloaded.jsonl | jq .`

## References

- `references/summarization-schema.md` - Complete schema documentation
- `references/quick-checklist.md` - Quick reference checklist

## Principles

1. **Compaction is reversible, summarization is not** - Try compaction first
2. **Use schemas as contracts** - Structured > free-form
3. **Sub-agents isolate context** - Not for anthropomorphizing roles
4. **Offload proactively** - Don't wait for limits
5. **Tokens-per-task > tokens-per-request** - Losing critical info costs more

## Plugin Structure

```
context-engineering/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
├── skills/
│   ├── context-engineering/ # Core context management skill
│   └── sub-agent-isolation/ # Sub-agent patterns skill
├── commands/
│   ├── offload.md           # /offload command
│   ├── compact.md           # /compact command
│   └── context-status.md    # /context-status command
├── agents/
│   └── structured-summarizer.md
├── hooks/
│   └── hooks.json           # PreCompact hook
├── references/
│   ├── summarization-schema.md
│   └── quick-checklist.md
└── README.md
```

## License

MIT

## Credits

Based on context engineering practices from the LangChain × Manis webinar on building production AI agent systems.
