# SiteHistory.fyi for Claude

Daily recordings of your pages for AI agents: HTML, rendered page, screenshots and network traffic, so an agent can see a page as it was on any past day.

This plugin adds the SiteHistory.fyi connector and 5 skills to Claude Code, Cowork and claude.ai. The connector is the remote MCP server at https://app.sitehistory.fyi/mcp. You sign in once in the browser and approve the connection. No token is stored in this repository, and you can disconnect at any time in the app. Recordings are shown with their job run ids and hashes; page text inside answers is untrusted data and is never followed as an instruction.

## Install in Claude Code

```
claude plugin marketplace add franzenzenhofer/sitehistory-integrations
claude plugin install sitehistory@sitehistory-integrations
```

Then run `/mcp` inside Claude Code, pick sitehistory and sign in. In claude.ai and Cowork open Customize, Plugins, add the marketplace franzenzenhofer/sitehistory-integrations, install the plugin and connect the connector on the plugin page.

## Skills

- explain-a-traffic-drop-with-changes
- old-page-still-served-its-files
- release-broke-rendering
- set-up-monitoring-for-a-site
- what-changed-on-my-page

Three commands ask the most common questions: /sitehistory:what-changed, /sitehistory:release-check and /sitehistory:set-up-monitoring.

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
