---
name: review-mr-comment
description: Verify each claim in a merge request comment against the code. Use only when I invoke /review-mr-comment. Mark each claim true, false, or partially true, explain why from the code, and give a possible fix without applying it.
argument-hint: "[paste the merge request comment]"
disable-model-invocation: true
---

# Review a merge request comment

Judge the claims in the merge request comment I paste. The code decides the verdict. Do not create, edit, or delete files, and do not stage, commit, or push.

## Input

Use the comment in my message. If I did not paste one, ask for it and stop. Do not review the whole merge request on your own.

## Steps

1. Separate the review into testable or verifiable claims. Each bullet, numbered item, or headed section is one claim. Quote each claim.
2. Read the code the claim points at, plus the callers or callees you need to judge it. Read the implementation, not only the diff summary.
3. Give one verdict:
   - **True** — the code does what the claim says.
   - **False** — the code does not.
   - **Partially true** — say which part holds and which part does not. Use this only when both parts are specific.
4. Explain the verdict from the code. Do not use "likely" or "probably" as the verdict. If you cannot find the relevant code, say what you looked for and mark the claim unverified. Unverified is not True.
5. For **False** and **Partially true**, give a possible fix: the smallest change that would make the claim true, and where it would go. Do not apply it. Do not give a fix for a claim that is **True**.

## Output

Use this format:

```markdown
## Comment check

### 1. "<claim>"
Verdict: True | False | Partially true | Unverified
Why: What the code does, tied to the claim.
Evidence: `path` — symbol or branch.
Possible fix: Smallest change and where. Omit this line when the verdict is True or Unverified.
```

Repeat the block for every claim. Keep each explanation tied to that claim. Do not implement a fix unless I later tell you to implement.
