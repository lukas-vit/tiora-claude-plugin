---
name: run-ui-checks
description: Use when the user asks you to run a Sanity or regression pass or to check screens, flows, copy or accessibility in a browser and record the results in Tiora with screenshots.
---

# Run UI checks and record them in Tiora

Tiora holds the checks that need eyes on the interface: how a screen looks, how a flow works, what the copy says, whether it is accessible and how it behaves on other viewports. Unit, integration and API tests stay in the repo. Tiora does not drive the app. You drive it with your own browser tools (for example Playwright MCP) and Tiora records what you saw.

## Pick the pass

1. Call `get_verification_brief`. It lists the built-in Recipes with their Ready case counts, the latest Run per Environment, what is still failing and Defects ready to retest.
2. Pick one:
   - After a deploy: `create_test_run` with `recipeSlug: "sanity"` (Ready cases with the Sanity label).
   - Before a release: `create_test_run` with `recipeSlug: "full-regression"` (every Ready case).
   - For one change: `create_test_run` with the `testCaseKeys` of the Ready cases that cover it.
   - To retest a fix: `retest` with the Run and the Defect.
3. Pass the build you test as `buildVersion` (release tag or git SHA) and the target `environmentId`. The Environment base URL is the app address.

## Run each check with fresh eyes

If you built the feature in this session, launch a subagent with a clean context to check it. Pass it the Run key. Do not pass your conversation history or your opinion of whether the feature works.

For each execution the checking session:

1. Calls `claim_next_execution` and reads the steps.
2. Follows the steps in the browser and compares the screen with each expected result. Check the viewport, the copy and the states the case names.
3. Takes a screenshot of the final state (and of the problem when something is wrong). Uploads it with `create_screenshot_upload`, PUTs the bytes to `uploadUrl` and calls `finalize_screenshot`. Never send image bytes as base64 in tool arguments.
4. Calls `record_result` with `outcome`, step outcomes, `screenshotIds`, `reportedModel` and `profile` (browser, os, device, viewport and colorScheme it checked on, matching the Run `targetProfile` when the Run has one). Attach a screenshot to every result, Passes included.
5. Files a Defect with `file_defect` for every Failed check: what was expected, what the screen showed and the screenshot.
6. Records `BLOCKED` with a reason when it could not judge the check, instead of guessing a Pass.
7. Repeats until `claim_next_execution` returns nothing.

## Report

Read the Run with `get_test_run` and report `gateFailed` and the outcome counts.

- Report the outcomes as they are. Do not turn Failed, Blocked or unexecuted checks into a pass.
- If a Pass has no screenshot, say so.
