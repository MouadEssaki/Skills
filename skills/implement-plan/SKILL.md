---
name: implement-plan
description: 'Implement an approved implementation plan, or one step/section of it (e.g. "BE Step 2", "Frontend"), then hand off to the test-writer agent to write given/when/then tests and to report-writer for changelog, commit message and MR summary. Invoke with `implement-plan <plan file> [step]`. Use when: "implement the plan", "implement step", "do step 1", "execute the plan", "start implementation".'
argument-hint: '<plan file> [step / section, default: next not-done step]'
---

# Implement Plan

Invoked manually: `implement-plan <plan file> [step]`. Anything after the plan reference (step, constraints, "skip tests", "should" naming) is part of the request.

## Workflow

1. **Load the plan.** Read the plan file (e.g. `PROJ-123-implementation-plan.md`). If no file is given, look for `*-implementation-plan.md` near the current file or workspace root; if several match, ask which one.
2. **Pick the scope.** The requested step(s) or section; if none is given, the first step not yet implemented. Read its "Files to add / Files to edit", "How to test locally", dependencies and the plan's open questions/decisions.
3. **Check dependencies.** Verify that the steps this one depends on are already in the code (files/symbols exist). If not, stop and say which step must be done first.
4. **Prepare the branch.** If the plan has an issue key and the repo is not already on that ticket's feature branch, follow the repo's branch convention (or the `feature-branch` skill, if the project has one) before editing. If already on it, continue.
5. **Read before editing.** Read every file in scope and 1-2 neighbours to mirror conventions (naming, packages, logging, DI, error handling, i18n). For wide steps touching several modules, use the `scout` agent in parallel (one per module) instead of reading everything yourself.
6. **Implement exactly the step.**
   - Only what the step lists. No refactors, extra features, or comments explaining the change.
   - If the code contradicts the plan (file moved, signature differs, approach impossible), stop and report the mismatch with a proposed adjustment instead of improvising.
   - Unresolved open questions that affect this step: ask before coding that part.
   - Update existing tests that break because of the change (renames, signatures) so the module compiles; new test coverage is the test-writer's job.
7. **Compile / static check.** Check editor errors on changed files and build the affected modules (e.g. `mvn -q -pl <module> -am compile -DskipTests`, `npx ng build` or `npx tsc --noEmit`). Fix errors you introduced.
8. **Hand off to tests.** Unless the user said "skip tests", launch the `test-writer` agent. Set `model` to your own current model (see Rules) and pass a self-contained brief:
   - plan file + step name, and the step's goal in 1-2 lines;
   - the list of changed/added production files;
   - expected behaviour and edge cases from the plan/ticket (incl. decisions from answered open questions);
   - naming style (`then` by default, `should` if the user asked);
   - scope (unit / integration / e2e) and the step's "How to test locally" line.
   Tests are not run unless the user asked for it in the initial request.
   If test-writer reports bugs in the new code, fix the production code, then re-run test-writer on the failing tests only.
9. **Wrap up.** Launch the `report-writer` agent with the issue key, step goal, changed files, and improvements or bug fixes. Show its per-repo output (changes, commit message, MR summary) in chat. Skip this launch if that wrap-up was already done for the same change.
10. **Report.**

## Output format (chat)

```
Plan: <plan file> — <step name>
Changed files:
- [path/File.ext](C:/workspace/path/File.ext) — <what changed>
Build: <command> -> OK / errors
Tests (test-writer): <n added/edited>, run command(s), bugs found: <none | list>
Report (report-writer): <per-repo block from report-writer>
How to test locally: <from the plan, adjusted if needed>
Deviations from plan: <none | what and why>
Next step: <name> (dependencies satisfied: yes/no)
```

## Rules

- **Subagent models:** `scout` keeps its own fixed model (GPT-6 Luna). `report-writer` uses its configured model. Every other subagent (`test-writer`, `multiagent`, `Explore`, writers...) must run on the same model as you: pass your current model name in the `model` parameter (format `<Model Name> (copilot)`, e.g. `GPT-6 Luna (copilot)`). Never let it fall back to a default model.
- One step at a time unless the user asks for several; run independent steps sequentially in dependency order.
- Never commit, push or open MRs unless asked.
- Do not mark the plan as done or edit the plan file unless the user asks; mention deviations in the report instead.