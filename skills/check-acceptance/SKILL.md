---
name: check-acceptance
description: Check pasted acceptance criteria against the current code. Use only when I invoke /check-acceptance. Report implemented, partial, missing, or unclear for each criterion with evidence. Do not edit files.
argument-hint: "[paste acceptance criteria]"
disable-model-invocation: true
---

# Check acceptance criteria

Check whether the current code meets the acceptance criteria I give you. Report only. Do not create, edit, or delete files, and do not stage, commit, or push.

## Input

Use the criteria in my message. If I point at a file, ticket, or comment, read that source and use its criteria.

If I did not provide criteria, ask for them and stop.

## Steps

1. Split the criteria into a numbered list. Split a sentence when its parts can pass or fail independently. Keep the original wording.
2. If a criterion is too vague to test against code, mark it Unclear. Ask one question that would make it testable. Do not invent a meaning and then mark it implemented.
3. For every clear criterion, read the code path that would satisfy it. Names, comments, and TODOs are not implementation.
4. Assign one status:
   - **Implemented** — the behavior is in the code and matches the criterion.
   - **Partial** — a named part is present and a named part is absent.
   - **Missing** — the behavior is not in the code. A comment, a disabled flag, or a test with no production behavior counts as Missing.
5. Cite the file and the symbol or branch that proves the status. If you cannot find the code, the status is Missing or Unclear, not Implemented.

A test shows that a test exists. Also check the production code unless the criterion is about tests.

## Output

Use this format:

```markdown
## Acceptance check

| # | Criterion | Status | Evidence |
| --- | --- | --- | --- |
| 1 | ... | Implemented, Partial, Missing, or Unclear | `path` — what the code does |

### Gaps
- **#2 Partial.** What is present, and what is still absent.
- **#3 Missing.** What the criterion requires and where you looked.

### Questions
- **#4.** The one question needed to test this criterion.
```

Omit a section when it has no items. Do not propose a broad redesign. Do not implement the gaps unless I later tell you to implement.
