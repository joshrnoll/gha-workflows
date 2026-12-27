# Trigger a t3 workflow from a GitHub issue

This [reusable workflow](../.github/workflows/t3-issue-trigger.yml) connects
the GitHub Actions runner to Tailscale and posts issue details to a t3 webhook.

## Caller workflow

Add this caller workflow under `.github/workflows/` in the repository whose issues
should trigger t3. This example runs when `joshrnoll` adds the `t3` label to an issue.
Remove and re-add the label to trigger another run.

```yaml
name: Trigger t3 when an issue receives the t3 label

on:
  issues:
    types: [labeled]

jobs:
  trigger-t3:
    if: github.actor == 'joshrnoll' && github.event.label.name == 't3'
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

The reusable job requires `joshrnoll` as the event actor. For `labeled` events,
Josh can label issues from any author. For `opened` events, the issue author
must also be `joshrnoll`. The caller example filters for the `t3` label.

## Webhook request

The workflow sends a POST with `Content-Type: application/json` and
`Idempotency-Key: github-issue:<owner/name>#<issue.number>:<action>:<github.run_id>`.
The key stays the same across reruns of the same GitHub Actions run. Re-adding
the label creates a new run with a new key. The `delivery` field combines the
run ID and run attempt. The top-level `label` is the label added by the event
or JSON `null` when the event supplies no label. The `issue.labels` array lists
all labels on the issue.
An issue with no body is sent with an empty string.

```json
{
  "event": "github.issue",
  "action": "labeled",
  "label": "t3",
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
    "labels": ["triage", "t3"]
  },
  "project": "joshrnoll/example"
}
```

t3 is expected to return HTTP `202` with a `runId`. The workflow also accepts
`200` and `201`.
