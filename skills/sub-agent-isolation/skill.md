---
name: Sub-Agent Isolation Patterns
description: This skill should be used when the user asks about "sub-agents", "subagents", "agent isolation", "agent-as-tool", "parallel agents", "spawning agents", "agent communication", "context partitioning", or mentions running multiple agents for complex tasks. Provides patterns for effective context isolation through sub-agents.
version: 1.0.0
---

# Sub-Agent Isolation Patterns

Sub-agents exist primarily to isolate context, not to anthropomorphize role division. Context isolation—partitioning work across separate context windows—is the fundamental advantage enabling capabilities beyond single-agent limits.

## Why Sub-Agents Matter

Context partitioning distributes work across sub-agents with isolated contexts, separating detailed operations from coordinator-level synthesis. This enables:

- Parallel execution of independent tasks
- Fresh context for each sub-task
- Prevention of context rot in the main session
- Specialized focus without context pollution

## Two Communication Patterns

Choose the pattern based on what information the sub-agent needs:

### Pattern 1: "By Communicating" (Minimal Context)

Sub-agent receives only the instruction prompt. Main agent doesn't see how sub-agent works, only gets result.

**When to use**:
- Short, clear tasks where only final output matters
- Tasks that don't require conversation history
- Embarrassingly parallel operations

**Example scenarios**:
- "Search codebase for specific snippet"
- "Format this data as JSON"
- "Validate this configuration file"
- "Run tests and report results"

**Benefits**:
- Smaller input, lower cost
- Can reuse KV cache
- Faster execution
- Clean separation

**Implementation**:
```
Main Agent → [Instruction only] → Sub-Agent → [Result only] → Main Agent
```

### Pattern 2: "By Sharing Context" (Full History)

Sub-agent sees entire previous context (all tool usage history). Has its own system prompt and action space.

**When to use**:
- Complex scenarios requiring full history
- Tasks where final report depends on intermediate work
- Deep research where context matters

**Example scenarios**:
- "Investigate this bug with full codebase context"
- "Continue the refactoring we discussed"
- "Complete the implementation based on our design"

**Trade-offs**:
- More expensive (larger input)
- Cannot reuse KV cache
- But enables deeper reasoning with full context

**Implementation**:
```
Main Agent → [Full context + instruction] → Sub-Agent → [Result] → Main Agent
```

## Agent-as-Tool Pattern

From the model's perspective, it's calling a function (e.g., `advanced_search`). But that function triggers a sub-agent with its own workflow.

**Key elements**:
1. Sub-agent has fixed output schema
2. Result returns in structured format
3. Main agent sees only the final output
4. Internal sub-agent operations hidden

**Output Schema Contract**:
```
Main agent defines output schema when spawning sub-agents
Sub-agent has submit_result tool
Use constraint decoding to ensure output matches schema
Think of it as "agentic map-reduce" — generates data constrained by schema
```

## Practical Decision Framework

```
1. Can this task be done without conversation history?
   └─ Yes → Use "By Communicating" pattern
   └─ No → Proceed to step 2

2. Does task require understanding of previous decisions?
   └─ Yes → Use "By Sharing Context" pattern
   └─ No → Use "By Communicating" pattern

3. Are multiple similar tasks needed?
   └─ Yes → Spawn multiple sub-agents in parallel
   └─ No → Single sub-agent is sufficient

4. Is output format well-defined?
   └─ Yes → Define output schema contract
   └─ No → Allow flexible output, review in main agent
```

## Common Sub-Agent Configurations

### Research Sub-Agent (By Communicating)
- **Input**: Research question only
- **Output**: Structured findings (files, summaries, recommendations)
- **Context**: Fresh, no history
- **Tools**: Read, Grep, Glob, WebSearch

### Implementation Sub-Agent (By Sharing)
- **Input**: Full conversation + implementation task
- **Output**: Completion confirmation + file list
- **Context**: Full history needed for design decisions
- **Tools**: Read, Write, Edit, Bash

### Validation Sub-Agent (By Communicating)
- **Input**: What to validate + criteria
- **Output**: Pass/fail + issues list
- **Context**: Fresh, criteria-focused
- **Tools**: Read, Bash (for tests), Grep

### Planning Sub-Agent (By Communicating)
- **Input**: Goal description + constraints
- **Output**: Structured plan with steps
- **Context**: Fresh perspective (avoids "getting lost in execution")
- **Tools**: Read, Glob (for exploration)

## Anti-Patterns to Avoid

### Multi-Agent by Role
Don't anthropomorphize (designer agent, manager agent, etc.). Human org charts don't map to agent architecture. Communication between agents is hard—minimize agents.

### Supervisor Bottleneck
Avoid patterns where supervisor accumulates context from all sub-agents. The "telephone game problem" causes supervisors to misparaphrase sub-agent responses.

**Fix**: Use `forward_message` pattern for direct sub-agent-to-user communication when appropriate.

### Coordination Overhead
If coordination overhead negates parallelization benefits, reconsider the split. Sometimes a single agent with good context management is better.

## Output Schema Examples

### Search Results Schema
```json
{
  "query": "string",
  "files_found": ["path1", "path2"],
  "relevant_snippets": [
    {"file": "path", "line": 123, "content": "..."}
  ],
  "summary": "string"
}
```

### Validation Results Schema
```json
{
  "passed": boolean,
  "issues": [
    {"severity": "error|warning", "message": "string", "location": "string"}
  ],
  "recommendations": ["string"]
}
```

### Implementation Results Schema
```json
{
  "completed": boolean,
  "files_modified": ["path1", "path2"],
  "files_created": ["path3"],
  "tests_status": "passed|failed|skipped",
  "notes": "string"
}
```

## When to Use Claude Code's Task Tool

The Task tool in Claude Code implements these patterns:

**For "By Communicating"**:
- Use descriptive prompt with all necessary context
- Sub-agent starts fresh
- Result returns to main conversation

**For "By Sharing Context"**:
- Some agent types have "access to current context"
- These see full conversation history
- Use for tasks needing prior decisions

## Quick Reference

**Pattern Selection**:
- Needs history? → By Sharing Context
- Independent task? → By Communicating
- Parallel tasks? → Multiple sub-agents with By Communicating

**Schema Contract**:
- Define output format upfront
- Use structured responses
- Main agent only sees final output

**Avoid**:
- Role-based agent naming (designer, manager)
- Supervisor bottlenecks
- Excessive coordination overhead
