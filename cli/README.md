# sitehistory - the command line tool of SiteHistory.fyi

`sitehistory` reads and manages your SiteHistory.fyi account from a terminal or a script: properties, jobs, job runs, their
files, comparisons, findings, alerts and usage. Every command is one call of the REST API with a token of your account. The tool
needs Node 22 or newer and has no other dependency. It runs no install script and stores nothing except the update check below.

## Install

```
npm install -g sitehistory
sitehistory --version
```

## Sign in

Create an API token in the app (Settings, Agents and API) and set it for your shell:

```
export SNAP_TOKEN=snp_...
sitehistory projects
```

The token decides what the tool may do. Reading works with every token. Starting a job run and creating or changing jobs needs
a token with write access; creating, deleting and restoring a property needs admin. `SNAP_API` names another service address
than the default.

## Commands

This is the output of `sitehistory help` for version 0.1.0.

```
sitehistory 0.1.0: the command line tool of SiteHistory.fyi. Every command reads or changes your account over the REST API.

Sign in once per shell:
  export SNAP_TOKEN=snp_...        an API token of your account (the app: Agents and API). Keep it out of scripts you share.
  export SNAP_API=https://app.sitehistory.fyi   only when you use another address than this default

  sitehistory timeline <url> [--from t] [--to t] [--profile p]
  sitehistory state <jobId>                              is the job running, how did its last job run end, the run counts, as of when (UTC)
  sitehistory get <url> --at <time> [--profile desktop] --what <artifact> [--out file]
  sitehistory har <captureId | url> [--profile p] [--at <time>] [--out file.har]   the whole network as HAR (Chrome DevTools: Network, Import HAR)
  sitehistory pull <host|project.json> [--from t] [--to t] --dir <dir>
  sitehistory batch <jobId> [--last N] [--from t] [--to t]   up to 31 job runs in one call (newest first); also: --ids id1,id2 | --jobs j1,j2 --at t
       [--fields f1,f2] [--inline bytes] [--limit n] [--cursor c] [--all] [--download dir]
                                                  --all follows nextCursor; --download writes every artifact to <dir>/<captureId>/<name>, sha256 verified
  sitehistory artifact <captureId> <name> [--out file] [--decode] [--range a-b]   the artifact bytes exactly as stored (--decode: raw.html as UTF-8 text)
  sitehistory results <captureId> [--plugin p]           the stored plugin result envelopes of a job run
  sitehistory derived <captureId>                        fingerprint, CrUX, CrUX history, Lighthouse, Search Console day of a job run (JSON)
  sitehistory ledger <projectId> <runId>                 one run ledger with every entry and manifest hash (JSON)
  sitehistory findings <project-name> [--since 7d]
  sitehistory events <project-name> [--since 7d] [--type <type>]
  sitehistory sent-alerts <project> [--limit N] [--before <time>]   mails and webhooks sent, withheld or failed, newest first; the alert mail is channel digest
  sitehistory alerts [<project>] [--job <jobId>] [--script <id>] [--state raised|ended|suppressed] [--since <time>] [--limit N] [--before <cursor>]
                                                  the alerts that alert scripts raised and ended, newest first
  sitehistory alert-scripts [list]                       your alert scripts and the default ones, with where each is switched on
                                                  filters: --property <p> --job <jobId> (only scripts switched on there), --enabled true|false, --own true|false
  sitehistory alert-scripts get <id>                     one script with its source (also: sitehistory alert-script <id>)
  sitehistory alert-scripts save <id> <file.js>          check and store a script; a refusal names line and column. Language: https://github.com/franzenzenhofer/alertscript (AGENTS.md)
  sitehistory alert-scripts test <id> --job <jobId> [--file <file.js>] [--runs N] [--params <json or file>] [--property <p>]
                                                  replay the stored job runs of one job: what it would raise and end; nothing is stored
  sitehistory alert-scripts enable <id> --property <p> [--jobs all|a,b] [--mail daily|every-2-days|weekly|monthly|N|none] [--params <json or file>]
                                                  switch a script on for a property (default: all jobs); the Free plan mails monthly only
  sitehistory alert-scripts disable <id> --property <p>  switch a script off for a property
  sitehistory alert-scripts delete <id>                  delete an own script and switch it off everywhere
  sitehistory gsc <command> | sitehistory ga <command>          Search Console and Google Analytics data, read-only
  sitehistory traffic <propertyId> [--days 28|90|365] [--job <jobId>]   GA4 sessions, users and key events per day next to the changes and job runs
  sitehistory bug-report --title <t> --tool <tool> --expected <t> --got <t> --severity blocks-task|wrong-data|unclear|minor [--arguments <json or file>] [--error-code c] [--status n] [--property p] [--job j] [--job-run r] [--client c]
                                                  report a bug of the service: a wrong answer, a refusal you do not understand, missing data
  sitehistory bug-reports [<id>] [--status open|closed] [--since 7d] [--limit 1..100]   your bug reports with their state and the owner's note, or one report whole
  sitehistory event <event-id>
  sitehistory statements <project-name> [--week 2026-W46]
  sitehistory plugins set <plugin> --property <id> [--on | --off] [--job <jobId> --on | --off]  
                                                  switch js-render-break or asset-integrity on or off for a property, or for one job
                                                  of it; every other job stays as it is (token with scope admin)
  sitehistory preview <jobId> --action <run_now|js_check|experiment|asset_run|cadence> [--cadence daily|weekly]   can this run now? the same checks as the call, nothing started or counted (remote mode)
  sitehistory operation <operationId> [--wait seconds]   one started check, experiment or asset run: waits up to 60 s a read, stops at --wait, backs off on 429 (remote mode)
  sitehistory js-break <jobId> [--start] [--wait seconds] [--check <checkId>]   JS render break check of a job
  sitehistory js-break <jobId> --wipers | --experiment [--kind <failure kind> --files <list> [--cut <percent>] [--delay <ms>]]   wipers of a check, experiments
  sitehistory assets <jobId> [--start] [--wait seconds] [--run <runId>] [--job-run <id>] [--asset <assetId>] [--deploys]   Asset integrity of a job
  sitehistory assets <jobId> --old-files [--job-run <id>] [--state gone|changed|unknown|same] [--limit n] [--cursor c]
                                                  do the files of past job runs still load today, unchanged? the verdict sentence first,
                                                  then one line per past job run with broken files (--job-run: its files, --state: the list)
  sitehistory assets <jobId> --churn                     which addresses and contents changed from job run to job run (stored job runs only)
  sitehistory assets <jobId> --start --scope old-files [--wait seconds]   check the old files now: 1 asset run of the month, on the probe cap
  sitehistory property create <name> <domain>            a new property for one domain
  sitehistory property delete <propertyId> --yes         stops its jobs and hides its job runs; can be restored for 30 days
  sitehistory property restore <propertyId>
  sitehistory property list                              the properties of the account (same as: sitehistory projects)
  sitehistory domain verify <propertyId> [--method dns|file|meta|gsc|email]   checks the domain; prints what to publish for dns, file and meta
  sitehistory job create <propertyId> <url> [--render-mode <mode>] [--banner <mode>]
                                                  exactly one job: one URL in one render mode (desktop, smartphone, googlebot-desktop,
                                                  googlebot-smartphone; default desktop) with one cookie banner mode (keep, none, accept, decline, remove; default keep)
  sitehistory job pause <jobId>                          this one job does not run until it is resumed; its job runs are kept
  sitehistory job resume <jobId>
  sitehistory job delete <jobId> --yes                   removes this one job; its job runs are kept
  sitehistory job list [propertyId]                      the jobs of the account or of one property (same as: sitehistory targets)
  sitehistory compare <jobRunA> <jobRunB>                the change report of two job runs: its summary lines, or all of it with --json
  sitehistory share create <jobRunId> [--days n]         a read-only link to one job run (n: 1 to 365 days)
  sitehistory share list
  sitehistory share revoke <id>
  sitehistory pin <jobRunId>                             keep a job run beyond the retention of the plan
  sitehistory unpin <jobRunId>
  sitehistory pins                                       the pinned job runs, the pins in use and the limit of the plan
  sitehistory usage                                      every limit of the plan with what is used
  sitehistory export <project-name> [--from t] [--to t] [--out file.zip]
  sitehistory gsc sites                                            Which Search Console properties can this Google connection read? Googl
  sitehistory gsc site --site <siteUrl>                            One Search Console property with the permission level of the connectio
  sitehistory gsc sitemaps --site <siteUrl>                        Which sitemaps were submitted for a property, with errors, warnings an
  sitehistory gsc sitemap --site <siteUrl> --feedpath <feedpath>   One submitted sitemap: contents by type, errors, warnings, last submit
  sitehistory gsc query --site <siteUrl> [--days N] [--body file.json | --body-json '{...}'] Clicks, impressions, CTR and position by any dimension and date range,
  sitehistory gsc inspect --site <siteUrl> --url <inspectionUrl> [--body file.json | --body-json '{...}'] Index status of one URL as Google sees it: coverage, canonical, last c
  sitehistory ga report --property <propertyId> [--body file.json | --body-json '{...}'] A GA4 report: any dimensions, metrics, date ranges, filters and order
  sitehistory ga batch-report --property <propertyId> [--body file.json | --body-json '{...}'] Up to 5 GA4 reports in one call for one property
  sitehistory ga pivot --property <propertyId> [--body file.json | --body-json '{...}'] A GA4 pivot report
  sitehistory ga batch-pivot --property <propertyId> [--body file.json | --body-json '{...}'] Up to 5 GA4 pivot reports in one call
  sitehistory ga realtime --property <propertyId> [--body file.json | --body-json '{...}'] GA4 events of the last 30 minutes
  sitehistory ga compatibility --property <propertyId> [--body file.json | --body-json '{...}'] Which dimensions and metrics can be combined in one GA4 report
  sitehistory ga metadata --property <propertyId>                  Every dimension and metric a GA4 property offers, custom ones included
  sitehistory ga funnel --property <propertyId> [--body file.json | --body-json '{...}'] A GA4 funnel: users per step, completion and abandonment
  sitehistory ga quotas --property <propertyId>                    How much of the GA4 Data API quota of a property is used now
  sitehistory ga accounts                                          Which GA4 accounts and properties can this Google connection read?
  sitehistory ga account-list                                      The GA4 accounts of the connection with region and create time
  sitehistory ga account --account <accountId>                     One GA4 account
  sitehistory ga properties --account <accountId>                  The GA4 properties of one account
  sitehistory ga property --property <propertyId>                  One GA4 property: time zone, currency, industry, service level
  sitehistory ga retention --property <propertyId>                 How long a GA4 property keeps event and user data
  sitehistory ga custom-dimensions --property <propertyId>         The custom dimensions of a GA4 property
  sitehistory ga custom-metrics --property <propertyId>            The custom metrics of a GA4 property
  sitehistory ga streams --property <propertyId>                   The web and app data streams of a GA4 property with their website URL
  sitehistory ga key-events --property <propertyId>                The key events
  sitehistory ga ads-links --property <propertyId>                 The Google Ads links of a GA4 property
  sitehistory ga firebase-links --property <propertyId>            The Firebase links of a GA4 property
  sitehistory ga access --property <propertyId> [--body file.json | --body-json '{...}'] Who read the data of a GA4 property and when
  sitehistory gsc compare --site <siteUrl> (--days N | --p1-start d --p1-end d --p2-start d --p2-end d) [--dimensions query,page] [--limit N]   two periods side by side
  (gsc and ga: remote mode, token with scope google; every command takes --connection <id|email>, --json (the envelope) or --csv (the rows))
  sitehistory now <url> [--profile p] [--wait s] [--key k] start one job run of a configured job now and wait for it; repeat with the same --key and it never runs twice
  sitehistory projects                                   the properties of the account
  sitehistory targets [propertyId]                       the jobs of the account or of one property
  sitehistory help | --help                              this text
  sitehistory --version

Times: 2026-10-16, 2026-10-16T08:00Z, ISO 8601, or folder time 20261016T080000Z. All times are UTC.
Every command takes --json. --api URL and --token T work too; the environment variable keeps the token out of the process list.
Exit codes: 0 ok, 1 usage or not allowed (401, 403), 2 not found, 3 job run blocked or partial, 4 the service did not answer (429, 5xx, timeout).
A command that changes something needs a token with write access; property create, delete and restore need admin. Deleting needs --yes.
SNAP_TIMEOUT_MS sets the request timeout (default 30000).
```

## Update notice

At most once per 24 hours the tool asks the public npm registry for the newest version of this package and prints one line to
stderr when a newer one exists. The request carries no token and no account data. The answer is cached in
`sitehistory/update-check.json` below `XDG_CONFIG_HOME` (default `~/.config`). Nothing is printed when stderr is not a terminal
or when the request fails. Set `SITEHISTORY_NO_UPDATE_CHECK=1` to switch the check off.

## Links

Documentation: https://sitehistory.fyi/llms.txt

Released under the MIT licence, see LICENSE.
