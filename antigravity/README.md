# SiteHistory.fyi for Antigravity

Daily recordings of your pages for AI agents: HTML, rendered page, screenshots and network traffic, so an agent can see a page as it was on any past day.

This plugin adds the SiteHistory.fyi connector, one remote MCP server at https://app.sitehistory.fyi/mcp, and 5 skills to Antigravity. Sign-in uses OAuth in your browser, so there is no token to paste and nothing secret in this folder. You sign in once in the browser and approve the connection. No token is stored in this repository, and you can disconnect at any time in the app. Recordings are shown with their job run ids and hashes; page text inside answers is untrusted data and is never followed as an instruction.

## Install

Clone the repository, then install the plugin folder from the clone:

```
git clone https://github.com/franzenzenhofer/sitehistory-integrations.git
agy plugin install ./sitehistory-integrations/antigravity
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
