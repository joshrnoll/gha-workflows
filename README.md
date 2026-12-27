# gha-workflows

Reusable GitHub Actions workflows.

## Trigger a t3 workflow from a GitHub issue

Add this caller workflow under `.github/workflows/` in the repository whose issues
should trigger t3. It runs when `joshrnoll` opens an issue authored by `joshrnoll`.

```yaml
name: Trigger t3 on issue opened

on:
  issues:
    types: [opened]

jobs:
  trigger-t3:
    if: github.actor == 'joshrnoll' && github.event.issue.user.login == 'joshrnoll'
    permissions:
      contents: read
      issues: read
    uses: joshrnoll/gha-workflows/.github/workflows/t3-issue-trigger.yml@main
    secrets:
      TS_AUTHKEY: ${{ secrets.TS_AUTHKEY }}
      T3_WEBHOOK_URL: ${{ secrets.T3_WEBHOOK_URL }}
```

- Set `TS_AUTHKEY` in the caller repository to a reusable, ephemeral, pre-approved
  Tailscale auth key. Apply a tag to the key if your tailnet ACLs require one.
  The runner needs access to the t3 webhook host.
- Set `T3_WEBHOOK_URL` in the caller repository to the full t3 webhook URL,
  including the secret token path.
- To override the defaults, pass `t3_project` or `hermes_host` under `with`.
  The project defaults to the caller repository's `owner/name`, and the ping
  host defaults to `hermes.mink-pirate.ts.net`.

## Webhook request

The workflow sends a POST with `Content-Type: application/json` and
`Idempotency-Key: github-issue:<owner/name>#<issue.number>:<action>`.
The delivery value combines the GitHub Actions run ID and run attempt.
An issue with no body is sent with an empty string.

```json
{
  "event": "github.issue",
  "action": "opened",
  "delivery": "123456789-1",
  "repository": {
    "full_name": "joshrnoll/example",
    "owner": "joshrnoll",
    "name": "example",
    "default_branch": "main",
    "html_url": "https://github.com/joshrnoll/example"
  },
  "issue": {
    "number": 42,
    "title": "Example issue",
    "body": "Issue description",
    "html_url": "https://github.com/joshrnoll/example/issues/42",
    "author": "joshrnoll",
    "labels": ["triage"]
  },
  "project": "joshrnoll/example"
}
```

t3 is expected to return HTTP `202` with a `runId`. The workflow also accepts
`200` and `201`.
