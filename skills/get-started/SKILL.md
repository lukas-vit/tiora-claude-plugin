---
name: get-started
description: Use when the user asks about Tiora or wants to list, search, create or run QA test cases, test runs or defects in a Tiora workspace through the Tiora MCP tools.
---

# Get started with Tiora

Tiora is a QA test management workspace. After OAuth in Claude, this plugin is bound to one Workspace. Use Hybrid MCP tools without inventing a Workspace id.

Tiora does not run tests. It stores cases and the outcomes a person or agent reports with `record_result`.

## First connection

1. Confirm the grant with `connection` and note the Workspace name, Projects, and scopes.
2. If `connection` returns `needs_workspace`, call `create_workspace` (optional `workspaceName`, `projectName`, `prefix`) before any other tool.
3. Call `list_projects` when you need prefixes. If multiple Projects exist, pass `projectPrefix` when creating artifacts.
4. Prefer Artifact Keys: `PREFIX-T7` is a Test Case, `PREFIX-R3` is a Test Run, `PREFIX-D2` is a Defect, `PREFIX-S12` is a Run Recipe.

## Core workflows

### List and search

Use `list_test_cases` (folder, label, lifecycle filters) or `list_test_runs` for browsing. Use `search` with a short query when you only have keywords. Summarize keys and titles. Do not invent results.

### Create or revise a test case

Use `save_test_case` with a clear Objective and discrete steps. Prefer multiple `content.steps` entries over one numbered instruction blob. Use `create_test_cases` for batch authoring.

### Runs and results

1. Create a run with `create_test_run` when needed (or from a Run Recipe via `recipeKey` / `recipeSlug`).
2. Read progress with `get_test_run` (default is a summary without step bodies. Pass `detail: "full"` only when you need steps) or `list_test_runs`.
3. For automation-style loops, use `claim_next_execution` then `record_result` (`PASSED`, `FAILED`, `BLOCKED`, or `SKIPPED`).

### File defects from failures

Use `file_defect` from a failed execution when possible. Keep the actual result. Use `update_defect`, `get_defect`, or `retest` for follow-up.

## Boundaries

- Do not claim access outside the connected Workspace.
- Do not transfer money, delete the Workspace, or change billing.
- If a tool returns an auth or permission error, ask the user to reconnect from Tiora Settings → Connectors.
