---
description: Summarize a file or directory structure with key insights
---

# Summarize Command

Generate a concise summary of the specified file or directory.

## Arguments

- `$ARGUMENTS`: File path or directory to summarize

## Behavior

### For a single file:
1. Read the file
2. Identify: purpose, exports, dependencies, complexity
3. Output a 3-5 bullet summary

### For a directory:
1. List files in the directory
2. Identify patterns (components, utils, tests, etc.)
3. Summarize the directory's role and key files

## Output Format

```
## Summary: [path]

**Purpose:** [one-line description]

**Key Points:**
- [point 1]
- [point 2]
- [point 3]

**Notable:** [any gotchas, complexity notes, or recommendations]
```

## Example Usage

- `/code-helper:summarize src/utils/` - Summarize the utils directory
- `/code-helper:summarize src/api/client.ts` - Summarize a specific file
