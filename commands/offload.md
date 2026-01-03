---
name: offload
description: Save current research, findings, or context to a JSONL file for later retrieval. Use when accumulating findings that should persist beyond current context.
argument-hint: "[description of what to offload]"
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
---

# Context Offloading Command

Save the current research findings, accumulated context, or intermediate results to a JSONL file for later retrieval. This implements the "file system as external memory" pattern.

## Execution Steps

1. **Determine what to offload**:
   - If user provides a description, use it to identify relevant content
   - If no description, summarize current research/findings from conversation
   - Focus on token-heavy content: tool outputs, research results, intermediate findings

2. **Prepare the offload entry**:
   Create a structured JSONL entry with:
   ```json
   {
     "id": "<unique-id-timestamp>",
     "timestamp": "<ISO-8601>",
     "description": "<user-provided or auto-generated>",
     "type": "<research|findings|notes|tool-output>",
     "content": {
       "summary": "<brief summary>",
       "details": "<full content>",
       "files_referenced": ["<paths>"],
       "key_points": ["<bullets>"]
     },
     "retrieval_hints": ["<keywords for later search>"]
   }
   ```

3. **Determine storage location**:
   - Default: `.claude/context/offloaded.jsonl` in current project
   - Create directory if it doesn't exist
   - Append to existing file (JSONL = one JSON object per line)

4. **Write the entry**:
   - Append the JSON object as a single line
   - Ensure valid JSON formatting
   - Report the file path and line number for retrieval

5. **Provide retrieval instructions**:
   - Show the file path
   - Show grep command for finding this entry: `grep "<id>" .claude/context/offloaded.jsonl`
   - Confirm what was saved

## Output Format

After offloading, report:
```
Offloaded to: .claude/context/offloaded.jsonl
Entry ID: <id>
Type: <type>
Summary: <brief summary>

To retrieve: grep "<id>" .claude/context/offloaded.jsonl | jq .
```

## Tips

- Offload proactively before context gets too large
- Use descriptive IDs that hint at content
- Group related findings in single offload when possible
- Keep the offloaded.jsonl file line-based for grep-ability
