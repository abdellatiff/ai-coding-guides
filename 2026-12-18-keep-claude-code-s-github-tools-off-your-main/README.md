# Keep Claude Code's GitHub tools off main

What you get: Claude Code uses GitHub's MCP tools with no prompts on its own branches, and any call from those tools that writes to `main` is refused (or asks you first).

## Why
- GitHub's MCP server gives Claude tools such as `push_files`. Its `branch` field takes any branch name, `main` included.
- A permission rule used to name only a whole MCP tool in a settings file: allow every push, or block every push.
- Since Claude Code v2.1.352, **deny** and **ask** rules in settings files can match **one field (parameter)** of an MCP tool call: `mcp__<server>__<tool>(field:value)`.
- Rules are checked in this order: deny, then ask, then allow. An allow rule can't make an exception to a deny rule.

## Before you start
- Claude Code v2.1.352 or later (check with `claude --version`, update with `claude update`).
- GitHub's MCP server added under the name `github`, for example:
  ```bash
  claude mcp add --transport http github https://api.githubcopilot.com/mcp -H "Authorization: Bearer YOUR_GITHUB_PAT"
  ```
  If you named the server differently, replace `github` in every rule below with that name.

## Steps
1. Open your settings file: `.claude/settings.json` in the project (shared with your team), `.claude/settings.local.json` (just you, this project) or `~/.claude/settings.json` (just you, every project).
2. Allow the GitHub tools, and deny the three tools that write files when their `branch` is `main`:
   ```json
   {
     "permissions": {
       "allow": ["mcp__github__*"],
       "deny": [
         "mcp__github__push_files(branch:main)",
         "mcp__github__create_or_update_file(branch:main)",
         "mcp__github__delete_file(branch:main)"
       ]
     }
   }
   ```
   Each rule names one tool and one field. `push_files`, `create_or_update_file` and `delete_file` each have a required `branch` field in GitHub's MCP server.
3. Rather be asked than blocked? Put the same three lines under `"ask"` instead of `"deny"`. Claude then stops and asks you before that call.
4. Keep branch protection on for `main` in your GitHub repository settings. The rules are a seatbelt in Claude Code, not a lock on GitHub.

## How the match works
- The value is compared with the text Claude sends in that one field. `*` matches any run of characters (`branch:release/*`); without `*` the match is exact.
- In our test, `Main` was refused too (capitals didn't matter), but `refs/heads/main` was **not** matched. Add `mcp__github__push_files(branch:refs/heads/main)` (and the same for the other two tools) if you want to cover that spelling.
- Only top-level fields can be matched, one field per rule. A field that Claude leaves out never matches.
- **Allow rules can't take a field.** `claude doctor` reports such a rule as skipped: "Parentheses in an MCP rule work only in deny and ask rules on one tool".
- Other GitHub tools are not covered by these three rules, for example `merge_pull_request` (it merges into the pull request's base branch). Add your own deny or ask rule for any tool you want to gate, such as `mcp__github__merge_pull_request`.

## Check it works
1. Run `claude doctor` in the project. Your three rules should **not** appear under "Invalid settings".
2. Type `/permissions` in a session: the deny rules are listed with the settings file they come from.
3. Ask Claude to push a small file to a test branch: it goes through. Ask it to push to `main`: Claude gets "Permission to use mcp__github__push_files with branch:main has been denied." and nothing is pushed.

## Status
Stable in Claude Code v2.1.352 (released 17 December 2026). Tested on v2.1.352 with a test MCP server on 2026-12-18. On that date the permissions docs page still said settings files skip `mcp__` rules with parentheses; the changelog and v2.1.352 itself load them.

## Sources
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/permissions
- https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-claude.md
- https://github.com/github/github-mcp-server
