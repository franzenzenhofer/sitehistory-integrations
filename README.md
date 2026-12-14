# SiteHistory.fyi integrations

Daily recordings of your pages for AI agents: HTML, rendered page, screenshots and network traffic, so an agent can see a page as it was on any past day. This repository holds the ready-made packages that connect AI assistants to SiteHistory.fyi. Every package points at the same remote MCP server, https://app.sitehistory.fyi/mcp, and carries the same 5 skills. You sign in once in the browser with OAuth; no package contains a token or a secret. The files are generated from the product repository at every release, so edit nothing here by hand.

## Packages

| Assistant | Folder or file | Install |
|---|---|---|
| Claude Code, Cowork, claude.ai | `claude/` | `claude plugin marketplace add franzenzenhofer/sitehistory-integrations` then `claude plugin install sitehistory@sitehistory-integrations` |
| Codex CLI and ChatGPT | `codex/` | `codex plugin marketplace add franzenzenhofer/sitehistory-integrations` then `codex plugin add sitehistory@sitehistory-integrations` |
| Antigravity | `antigravity/` | `git clone https://github.com/franzenzenhofer/sitehistory-integrations.git` then `agy plugin install ./sitehistory-integrations/antigravity` |
| Grok Build (formerly Cursor) and other Agent Plugins clients | `agent-plugin/` | `git clone https://github.com/franzenzenhofer/sitehistory-integrations.git` then copy `agent-plugin` to `~/.cursor/plugins/local/sitehistory` |
| Gemini CLI | `gemini-extension.json` at the root | `gemini extensions install https://github.com/franzenzenhofer/sitehistory-integrations` |

The marketplace files sit where each tool looks for them: `.claude-plugin/marketplace.json` for Claude and `.agents/plugins/marketplace.json` for Codex.

## Skills

- explain-a-traffic-drop-with-changes
- old-page-still-served-its-files
- release-broke-rendering
- set-up-monitoring-for-a-site
- what-changed-on-my-page

## Links

Documentation: https://www.sitehistory.fyi/docs.html
Support: https://www.sitehistory.fyi/docs.html
Privacy: https://www.sitehistory.fyi/legal.html#priv
Terms: https://www.sitehistory.fyi/terms.html

Released under the MIT licence, see LICENSE.
