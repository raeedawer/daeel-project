# Family registration with Netlify Functions

An Arabic, right-to-left registration site with three pages. A household completes a multi-step form, receives a reference number and can use it later to check a registration. The statistics page requests aggregate figures separately.

## How a registration travels through the site

[The form](public/index.html) generates a reference, validates the steps and presents a summary. When the user confirms, the browser sends JSON to [submit.js](netlify/functions/submit.js). The function checks required fields before forwarding the submission to a Google Apps Script web app.

[Search](public/search.html) and [statistics](public/stats.html) share [read.js](netlify/functions/read.js). The function dispatches each GET request according to its action.

| Action | Use |
| --- | --- |
| `search` | Look up one registration by reference or by a combination of identifying fields |
| `stats` | Request the summary used by the statistics page |

## Local setup

1. Configure `GOOGLE_SCRIPT_URL` in the Netlify environment for a test deployment of the external script. Set `SITE_URL` to the frontend origin. The Apps Script implementation is external to this repository.
2. With the Netlify CLI installed, run `netlify dev` from the repository root.
3. Open `/public/index.html` on the local server. [netlify.toml](netlify.toml) publishes the repository root and resolves functions from `netlify/functions`. A static file server alone cannot run those handlers.

For a local check, submit a fictional record against an isolated test service. Copy the reference on the confirmation page and look it up from `/public/search.html`. Keep real registration data and service credentials out of examples and screenshots.
