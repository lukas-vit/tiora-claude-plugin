---
name: get-started
description: Use when the user asks about Tiora or wants to list, search, create or run QA test cases, test runs or defects in a Tiora workspace through the Tiora MCP tools.
---

# Get started with Tiora

Tiora is a QA workspace for UX/UI checks, Sanity and regression. Unit, integration and API tests stay in the repo. Tiora holds the checks that need eyes on the interface. After OAuth in Claude, this plugin is bound to one Workspace. Use Hybrid MCP tools without inventing a Workspace id.

Tiora does not run tests. It stores cases and the outcomes a person or agent reports with `record_result`.

## First connection

1. Confirm the grant with `connection` and note the Workspace name, Projects, and scopes.
2. If `connection` returns `needs_workspace`, call `create_workspace` (optional `workspaceName`, `projectName`, `prefix`) before any other tool.
3. Call `get_verification_brief` to see what to run and what needs attention. Call `list_projects` when you need prefixes. If multiple Projects exist, pass `projectPrefix` when creating artifacts.
4. Prefer Artifact Keys: `PREFIX-T7` is a Test Case, `PREFIX-R3` is a Test Run, `PREFIX-D2` is a Defect and `PREFIX-S12` is a Run Recipe.

## Core workflows

### List and search

Use `list_test_cases` (folder, label, lifecycle filters) or `list_test_runs` for browsing. Use `search` with a short query when you only have keywords. Summarize keys and titles. Do not invent results.

### Create or revise a test case

Use `save_test_case` with a clear Objective and discrete steps. Each step says what to do and what the screen should show. Add the Sanity label to checks that must pass after every deploy. Prefer multiple `content.steps` entries over one numbered instruction blob. Use `create_test_cases` for batch authoring.

### Runs and results

1. Create a run with `create_test_run` when needed (or from a Run Recipe via `recipeKey` / `recipeSlug`: `sanity` after a deploy, `full-regression` before a release).
2. Read progress with `get_test_run` (default is a summary without step bodies. Pass `detail: "full"` only when you need steps) or `list_test_runs`.
3. For automation-style loops, use `claim_next_execution` then `record_result` (`PASSED`, `FAILED`, `BLOCKED`, or `SKIPPED`).
4. Send `reportedModel` with every `record_result`. Attach a screenshot (`screenshotIds`) or an `evidenceLog` with every Pass.
5. Read `gateFailed` and the outcome counts from `get_test_run` to see whether the Run passed, failed or is still in progress.
6. To run checks in a browser and record them with screenshots, follow the `run-ui-checks` skill.

### File defects from failures

Use `file_defect` from a failed execution when possible. Keep the actual result. Use `update_defect`, `get_defect` or `retest` for follow-up.

### Run UI checks

To run a Sanity or regression pass in a browser and record each result with a screenshot, follow the `run-ui-checks` skill.

## Boundaries

- Do not claim access outside the connected Workspace.
- Do not transfer money, delete the Workspace, or change billing.
- If a tool returns an auth or permission error, ask the user to reconnect from Tiora Settings → Connectors.
