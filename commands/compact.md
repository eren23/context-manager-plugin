---
name: compact
description: Trigger structured context compaction. Strips reconstructible information from tool calls while preserving retrieval identifiers.
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Task
---

# Context Compaction Command

Perform reversible context compaction by stripping information that can be reconstructed from external state (files, URLs, queries) while preserving retrieval identifiers.

## Execution Steps

1. **Analyze current context**:
   - Identify tool calls in conversation history
   - Categorize by type: file operations, web fetches, searches, API calls
   - Identify which have large payloads that could be stripped

2. **Apply compaction rules**:

   | Tool Type | Keep | Strip |
   |-----------|------|-------|
   | File Write/Edit | Path, operation type | Full content (exists in file) |
   | File Read | Path, key findings | Full file content |
   | Web Fetch | URL, summary | Full page content |
   | Search/Grep | Query, file matches | Full match content |
   | API calls | Endpoint, parameters | Full response body |
   | Bash | Command, exit code | Full stdout (if large) |

3. **Preserve essential context**:
   - Keep last 5-10 tool calls in full detail (prevents style/tone shifts)
   - Preserve all decision points and rationale
   - Keep user messages intact
   - Maintain the logical flow of work

4. **Create compaction summary**:
   Generate a structured summary of what was compacted:
   ```
   ## Compaction Summary

   ### Files Modified
   - path/to/file1.ts (lines 45-67)
   - path/to/file2.py (new file)

   ### Resources Accessed
   - URL: https://example.com (fetched for API docs)
   - Search: "function authenticate" (found in 3 files)

   ### Key Operations
   - Implemented authentication flow
   - Fixed validation bug in user input

   ### Retrieval Identifiers
   - File content: Read from paths above
   - Web content: Re-fetch URLs if needed
   - Search results: Re-run queries if needed
   ```

5. **Report results**:
   - Estimate tokens freed (approximate)
   - List what was compacted
   - Confirm retrieval identifiers are preserved

## Output Format

```
## Compaction Complete

Estimated reduction: ~X tokens

### Compacted Items
- 5 file read operations → paths preserved
- 2 web fetches → URLs preserved
- 3 search results → queries preserved

### Preserved in Full
- Last 7 tool calls (most recent work)
- All user messages
- Decision rationale

### Retrieval Ready
All compacted content can be reconstructed using preserved identifiers.
```

## When to Use

- Context feels bloated with repeated file contents
- Multiple similar tool calls accumulating
- Approaching 70% of typical context threshold
- Before starting a new phase of work

## Tips

- Run `/context-status` first to assess need
- Compaction is reversible - information externalized, not lost
- If compaction gains are minimal, consider `/offload` for more aggressive reduction
- Keep recent work in full detail to maintain coherent flow
