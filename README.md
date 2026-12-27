# gha-workflows

Reusable GitHub Actions workflows for other repositories.

Create a workflow under `.github/workflows/` in the calling repository and set
`jobs.<job_id>.uses` to `joshrnoll/gha-workflows/.github/workflows/<file>@<ref>`.
Pass workflow inputs with `with` and required secrets with `secrets` on the same
job. The caller defines when the workflow runs.

## Workflows

- [`t3-issue-trigger`](docs/t3-issue-trigger.md) sends GitHub issue events to a t3 webhook over Tailscale.
