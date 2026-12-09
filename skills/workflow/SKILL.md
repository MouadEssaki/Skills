---
name: workflow
description: "Routes requests to the right skill or agent. Use for any planning, implementation, testing, or wide codebase search request."
---

# Workflow routing

| User intent | What to run |
|---|---|
| Plan a task before coding ("plan") | `plan` skill |
| Plan a tracked ticket ("jira plan", an issue key + "plan") | `jira-plan` skill. If it touches many modules, launch the `scout-manager` agent first and pass its report in |
| Search many places, "where is X used", map a feature, or any explore step that spans more than one area | Launch the `scout-manager` agent automatically. Do not wait for the user to name it. It launches `scout` subagents |
| Implement a plan or a step ("implement", "do step N") | `implement-plan` skill. That skill launches the `test-writer` agent, then the `report-writer` agent |
| Implement a plan in parallel, tasks that do not share files | `multiagent` agent |
| The user names test writing ("write tests", "test-writer", "cover edge cases") | `test-writer` skill. Same result as the `test-writer` agent |
| The user names the wrap-up ("report-writer", "changelog", "commit message", "MR summary") | `report-writer` skill. Same result as the `report-writer` agent |
| Check a merge request comment | `review-mr-comment` skill |
| Check acceptance criteria | `check-acceptance` skill |
| Document a page, screen, or behaviour | `feature-documentation` skill |

## Rules
- `scout` is a subagent. `scout-manager` launches it, and routing starts `scout-manager` when the search spans more than one area.
- Calling the `test-writer` or `report-writer` skill does that job. Do not run it a second time for the same change.
- `scout` uses its configured fast model. `report-writer` uses its configured model. Any other subagent uses the caller's current model.
- Tests are not run unless the initial request asks. The user runs them.
- Do not use a heavy workflow for a one-line fix or a quick question.
- Do not write pointers to an external knowledge base into memory or instruction files. Use one only when the user asks.
