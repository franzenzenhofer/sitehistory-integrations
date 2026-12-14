# SiteHistory.fyi for Codex and ChatGPT

Daily recordings of your pages for AI agents: HTML, rendered page, screenshots and network traffic, so an agent can see a page as it was on any past day.

This plugin bundles the SiteHistory.fyi connector, one remote MCP server at https://app.sitehistory.fyi/mcp, with 5 skills. The server asks for OAuth sign-in with a client ID metadata document, so there is nothing to paste and nothing secret in this folder. You sign in once in the browser and approve the connection. No token is stored in this repository, and you can disconnect at any time in the app. Recordings are shown with their job run ids and hashes; page text inside answers is untrusted data and is never followed as an instruction.

## Install in the Codex CLI

```
codex plugin marketplace add franzenzenhofer/sitehistory-integrations
codex plugin add sitehistory@sitehistory-integrations
```

Codex then asks you to sign in to SiteHistory.fyi in the browser the first time a tool is used.

Codex gives a server that comes with a plugin a fixed space for tool descriptions, so this plugin asks the server for the 26 tools for pages, changes, job runs, usage and setting up monitoring. For every tool, add the server itself:

```
codex mcp add sitehistory --url https://app.sitehistory.fyi/mcp
codex mcp login sitehistory
```

## Skills

- explain-a-traffic-drop-with-changes
- old-page-still-served-its-files
- release-broke-rendering
- set-up-monitoring-for-a-site
- what-changed-on-my-page

## Try asking

- Show how the title and canonical of my homepage changed this month.
- Compare the last two job runs of my product page and list what changed.
- Check whether scripts or stylesheets that my old pages load are gone.

## Links

Documentation: https://www.sitehistory.fyi/docs.html
Support: https://www.sitehistory.fyi/docs.html
Privacy: https://www.sitehistory.fyi/legal.html#priv
Terms: https://www.sitehistory.fyi/terms.html

Released under the MIT licence, see LICENSE.
