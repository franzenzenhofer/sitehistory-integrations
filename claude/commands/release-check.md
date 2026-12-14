---
description: Check whether a release or deploy broke how a page renders
argument-hint: <page URL and the release date>
---

Use the skill release-broke-rendering with the SiteHistory.fyi MCP tools to answer this: $ARGUMENTS

Start with list_jobs and list_deploys, compare the job runs before and after the deploy mark, then read the JS render break result. Report read-only findings first and ask before anything that starts a new check.
