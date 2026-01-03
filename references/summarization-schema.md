# Structured Summarization Schema

This reference defines the exact schema for context summarization. Use this schema instead of free-form summarization to ensure predictable information preservation.

## Why Structured Over Free-Form

Free-form summarization is unstable and loses information unpredictably. The model may:
- Forget critical file paths
- Omit important decisions
- Miss retrieval identifiers needed to reconstruct context
- Produce inconsistent formats across summarizations

Structured schemas solve this by:
- Forcing explicit attention to each category
- Ensuring retrieval identifiers are always captured
- Providing predictable format for later parsing
- Making it clear when information is missing

## Complete Schema

```markdown
## Structured Context Summary

### Files Modified
[Exhaustive list of all files that were created, edited, or deleted]
- `exact/path/to/file.ts` - Brief description of change (e.g., "Added auth middleware")
- `another/file.py` - Brief description (e.g., "Fixed bug on lines 45-67")
- `new/file.json` - Brief description (e.g., "Created configuration")

### User's Goal
[Single clear statement of what the user wants to accomplish. Trace back to original request and include any refinements made during conversation.]

Example: "Implement user authentication with JWT tokens, supporting login, logout, and token refresh endpoints."

### Where I Left Off
[Current state of work - what was the last action taken, what's currently in progress or partially complete]

Example: "Just finished implementing the login endpoint. Token generation working. Starting on logout endpoint next."

### Key Findings
[Important discoveries made during work - patterns noticed, insights, issues uncovered]
- Finding 1: Describe discovery
- Finding 2: Describe pattern noticed
- Finding 3: Describe insight gained

### Decisions Made
[Choices made during work with explicit rationale - critical for maintaining continuity]
- Chose JWT over session-based auth because: stateless, scalable, mobile-friendly
- Using bcrypt for password hashing because: industry standard, configurable work factor
- Storing refresh tokens in Redis because: fast lookup, automatic expiry

### Next Steps
[Actionable items that should follow from current state]
1. Implement logout endpoint
2. Add refresh token rotation
3. Write tests for authentication flow

### Retrieval Identifiers
[Everything needed to reconstruct detailed context from external state]

**Files** (read to recover content):
- `src/auth/login.ts`
- `src/auth/middleware.ts`
- `src/config/jwt.json`

**URLs** (fetch to recover web content):
- `https://jwt.io/introduction` (referenced for JWT spec)

**Searches** (re-run to recover search results):
- `grep "authenticate" src/` (found auth patterns)
- `glob "*.test.ts"` (found test files)
```

## Field-by-Field Guide

### Files Modified

**Purpose**: Track all file system changes for potential rollback and context

**Requirements**:
- Exact paths (copy from tool calls)
- Include operation type implicitly (created, modified, deleted)
- Brief description of what changed

**Good example**:
```
- `src/components/Auth.tsx` - Added login form component with validation
- `src/api/auth.ts` - Implemented login/logout API calls
- `package.json` - Added jwt-decode dependency
```

**Bad example**:
```
- Modified some auth files
- Updated package.json
```

### User's Goal

**Purpose**: Maintain focus on original intent through context changes

**Requirements**:
- Single clear statement
- Include any refinements from conversation
- Specific enough to guide continued work

**Good example**:
```
Implement user authentication with JWT tokens, supporting login, logout, and token refresh. Use bcrypt for passwords. Include rate limiting on login attempts.
```

**Bad example**:
```
Add authentication
```

### Where I Left Off

**Purpose**: Enable seamless continuation of work

**Requirements**:
- What was the last action
- What's the current state
- What's partially complete (if anything)

**Good example**:
```
Completed login endpoint implementation. JWT generation working with 15-minute expiry. Middleware for protected routes in place. About to start logout endpoint - need to decide on token invalidation strategy.
```

**Bad example**:
```
Working on auth stuff
```

### Key Findings

**Purpose**: Preserve insights that informed decisions

**Requirements**:
- Bulleted list of discoveries
- Each finding specific and actionable
- Include negative findings (what didn't work)

**Good example**:
```
- Found existing User model at src/models/User.ts with password field already hashed
- Discovered rate limiting middleware already exists at src/middleware/rateLimit.ts
- Noticed tests use Jest with msw for API mocking
- Previous auth attempt used sessions - removed due to mobile app requirements
```

**Bad example**:
```
- Looked at some files
- Found some things
```

### Decisions Made

**Purpose**: Critical for continuity - explains WHY certain paths were taken

**Requirements**:
- Each decision with explicit rationale
- Include rejected alternatives
- Capture constraints that influenced choice

**Good example**:
```
- Chose JWT over sessions because: mobile app needs stateless auth, reduces server memory
- Using RS256 algorithm because: allows public key verification, better for microservices
- Storing refresh tokens in Redis (not DB) because: faster lookup, automatic TTL cleanup
- NOT using HTTP-only cookies because: need token access in mobile app
```

**Bad example**:
```
- Used JWT
- Added Redis
```

### Next Steps

**Purpose**: Provide clear continuation path

**Requirements**:
- Numbered list (implies order)
- Each step actionable
- First step should be immediately doable

**Good example**:
```
1. Implement logout endpoint (invalidate refresh token)
2. Add refresh token rotation on use
3. Create protected route middleware tests
4. Add rate limiting to login endpoint
5. Document API endpoints in README
```

**Bad example**:
```
- Finish the rest
- Test it
```

### Retrieval Identifiers

**Purpose**: Enable reconstruction of detailed content from external state

**Requirements**:
- Categorized by type (files, URLs, searches)
- Exact identifiers (paths, URLs, queries)
- Include everything needed to recover content

**Good example**:
```
**Files**:
- `src/auth/login.ts` - login implementation details
- `src/auth/types.ts` - type definitions
- `tests/auth.test.ts` - test patterns

**URLs**:
- `https://jwt.io/introduction` - JWT specification reference
- `https://docs.redis.com/latest/rs/` - Redis commands used

**Searches**:
- `grep "middleware" src/` - middleware patterns
- `glob "src/**/*.test.ts"` - test file locations
```

**Bad example**:
```
Some files in src/
```

## Usage Patterns

### When to Apply Schema

1. Before manual compaction (`/compact` command)
2. During automatic compaction (PreCompact hook)
3. When explicitly summarizing progress
4. Before spawning sub-agents that need context

### Pre-Summarization Safety

Before applying summarization:

1. **Offload token-heavy content first**
   - Use `/offload` for research findings
   - Write detailed notes to file
   - Keep only references in summary

2. **Dump full context as backup**
   - Optional but recommended for long sessions
   - Creates recovery point

3. **Apply structured summary**
   - Use this schema
   - Fill every field

### Post-Summarization Verification

After summarization, verify:
- [ ] All modified files listed with paths
- [ ] User goal is clear and complete
- [ ] Current state is explicit
- [ ] Key decisions have rationale
- [ ] Next steps are actionable
- [ ] Retrieval identifiers are complete
