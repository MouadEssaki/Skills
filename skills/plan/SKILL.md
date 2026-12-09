---
name: plan
description: Plan a specific task or step before coding. Invoke manually with `plan <task>`. Asks open questions instead of guessing, explores the codebase read-only, then outputs an ordered BE/FE plan with clickable file links and local test steps. Does not edit code until the plan is approved.
---
# Plan

Invoked manually: `plan <task or step description>`. Anything the user writes after the skill name (task, context, constraints, scope like "only FE") is the request.

## Workflow

1. **Get the task** from the text right after the skill name. If it is missing or too vague to plan, ask for it in one short question. Do not invent task content.
2. **Analyse**: what must change, what is new, what is unclear.
3. **No guessing.** Anything ambiguous, missing or underspecified (behaviour, naming, data shape, edge cases, scope) becomes an **open question**. There is no limit on the number of questions. Never fill a gap with an assumption. If open questions block the plan, ask them before planning; otherwise list them clearly in the plan and the chat summary.
4. **Explore the codebase** (read-only) to find the real files, modules, callers, endpoints, and components. Never invent paths: only list files you found, or mark a new file as "to add" with a path following the repo's conventions.
5. **Inspect the data layer when needed**: if the task touches data (new field, collection/table, query, index, migration, aggregation), inspect the real schemas, document shapes and indexes (with a database tool if one is available) before planning. Skip it otherwise.
6. **Decide the scope.** Split into Backend and/or Frontend **only if needed by the task or explicitly requested by the user**. A task can be FE-only or BE-only; then present only that side. When both are needed, put BE first so it can be tested locally before touching the FE.
7. **Order the work** into steps by dependency (for example schema or model, then persistence, then API, then UI). Each backend step should leave the system locally testable when possible.

## The plan itself (plan file / internal)

Free format. Use whatever structure is best for the implementation (as detailed as needed, any sections, any order). No imposed template.
Every file listed under "Files to add" or "Files to edit" must be a clickable Markdown link, not just a plain or code-formatted path. Keep the repository-relative path as the link text and use a target that resolves from the saved plan file to the intended workspace file. Link new files to their intended destination even though they do not exist yet.

## Presenting the plan in chat (required format)

Whenever you present the plan or its summary to the user in chat (including plan mode), use this format. Adapt freely: omit lines that do not apply, add lines when useful. Do not pad.
Every file listed under "Files to add" or "Files to edit" must also be a clickable Markdown link in chat. Use the full workspace path as the link target, with forward slashes in the Markdown URL.

```
Task: <short title>
Summary: <2-3 lines: what and why>
Open questions:
- <every unclear point, no limit>

## User flow
1. User clicks <button/action> -> <request> sent to <service/endpoint>
2. <service> does <x> -> writes <data> or publishes <message>
3. The client receives the result -> page shows <data>
[...]

## Backend changes            (only if needed or requested)

### Step 1 — <name> (dependencies: none)
<what this step does, 1-2 lines>
Files to add:
- [path/File.ext](C:/workspace/path/File.ext) — <will do y>
Files to edit:
- [path/File.ext](C:/workspace/path/File.ext) — <will do y>
How to test locally: <command / request / expected result>

### Step 2 — <name> (dependencies: Step 1)
Uses <x> from Step 1.
Files to add / Files to edit: ...
How to test locally: ...

## Frontend changes           (only if needed or requested)

### Step 1 — <name> (dependencies: BE Step N, if any)
Files to add / Files to edit: ...
How to test: ...
```

### Rules for the chat format

- **Dependencies** are listed only when real. Never write "use x from step 1" unless the step needs it.
- Step names are examples (model or schema, persistence, service or API, UI, config); use what the task needs.
- Every file gets a one-line "will do y". Separate "to add" and "to edit"; omit an empty list.
- Every BE step has a "How to test locally" line (curl/request, log to watch, DB query, expected result).
- If only one side (BE or FE) is needed, drop the other section entirely.
- The "User flow" section is optional: drop it for small tasks where it adds nothing.
- Be concise: no explanations beyond what a step needs.

## Plan mode

- Write the plan file in whatever format is best for implementation.
- When presenting the summary to the user, use the chat format above, never a vague paragraph.
- Do not edit code until the plan is approved.