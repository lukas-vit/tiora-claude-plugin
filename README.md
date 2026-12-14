# Tiora plugin for Claude

Plugin packaging for [Tiora](https://www.tiora.cz/en) QA test management. It connects Claude to the hosted Tiora MCP server at `https://www.tiora.cz/mcp` and adds a `get-started` skill that explains the core workflow.

This repository holds connector packaging only (manifest, MCP config, skill and assets). The Tiora application itself is proprietary.

Docs: [https://www.tiora.cz/en/docs/mcp](https://www.tiora.cz/en/docs/mcp)

## What you can do

After you sign in with OAuth, Claude is bound to one Tiora Workspace. You can list and search Test Cases, Test Runs and Defects. You can create or revise Test Cases, start Test Runs, record passed, failed, blocked or skipped results and file Defects from failures.

Tiora does not run tests. It stores cases and the outcomes you or Claude report.

## Install

Install **Tiora** from the Claude plugin directory, then complete OAuth when Claude asks you to connect.

To add the server by hand in Claude Code:

```bash
claude mcp add --transport http tiora https://www.tiora.cz/mcp
```

## Try it

- "Confirm my Tiora connection and list my projects."
- "List ready checkout test cases in Tiora."
- "Open my latest Tiora test run and list failed tests."

## Support

- Support: [https://www.tiora.cz/en/support](https://www.tiora.cz/en/support)
- Privacy: [https://www.tiora.cz/en/privacy](https://www.tiora.cz/en/privacy)
- Terms: [https://www.tiora.cz/en/terms](https://www.tiora.cz/en/terms)
- Contact: info@tiora.cz
