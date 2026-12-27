# Trigger a t3 workflow from a GitHub issue

This [reusable workflow](../.github/workflows/t3-issue-trigger.yml) connects
the GitHub Actions runner to Tailscale and posts issue details to a t3 webhook.

## Caller workflow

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

## Inputs

Pass optional inputs under the caller job's `with` key.

| Input | Type | Default | Purpose |
| --- | --- | --- | --- |
| `t3_project` | String | Caller's `owner/name` | Project identifier sent to t3. |
| `hermes_host` | String | `hermes.mink-pirate.ts.net` | Tailscale hostname to ping after connecting. |

## Secrets

Set both required secrets in the caller repository and pass them under the
caller job's `secrets` key as shown above.

| Secret | Value |
| --- | --- |
| `TS_AUTHKEY` | Reusable, ephemeral, pre-approved Tailscale auth key. |
| `T3_WEBHOOK_URL` | Full t3 webhook URL, including the secret token path. |

Tag the Tailscale auth key if your tailnet ACLs require a tag. The runner needs
tailnet access to the webhook host and must be able to ping `hermes_host`.

## Security gate

The reusable job runs only when both the GitHub event actor and the issue
author are `joshrnoll`. The caller example applies the same check before
invoking the reusable workflow. If either check fails, the job is skipped.

## Webhook request

The workflow sends a POST with `Content-Type: application/json` and
`Idempotency-Key: github-issue:<owner/name>#<issue.number>:<action>`.
The key stays the same across retries for the same repository, issue, and
action. The `delivery` field combines the GitHub Actions run ID and run attempt.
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
