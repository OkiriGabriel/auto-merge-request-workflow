# Customization

All environment-specific values live in the caller workflows. The reusable workflow stays generic.

## Change branch names

Edit the `with:` block in the caller:

```yaml
with:
  source_branch: release-candidate
  target_branch: main
  environment: production
```

The GitHub Environment name in `environment:` must match an environment that exists under **Settings → Environments**.

## Add another promotion path

1. Copy `.github/workflows/promote-dev.yml`.
2. Change the workflow `name`.
3. Point `source_branch`, `target_branch`, `environment`, `labels`, and `title_prefix` at the new path.
4. Create the matching GitHub Environment and protect the target branch.

Example: promote `dev` to `UAT`.

```yaml
name: Promote dev to UAT

on:
  workflow_dispatch:
    inputs:
      change_details:
        description: Short description of the change
        required: true
        type: string
      version_tag:
        required: false
        type: string
      ticket:
        required: false
        type: string

jobs:
  promote:
    uses: ./.github/workflows/reusable-promote.yml
    with:
      source_branch: dev
      target_branch: UAT
      environment: uat
      change_details: ${{ inputs.change_details }}
      version_tag: ${{ inputs.version_tag }}
      ticket: ${{ inputs.ticket }}
      labels: deployment,uat
      title_prefix: Promote to UAT
    secrets: inherit
```

## Labels and titles

| Input | Purpose |
| --- | --- |
| `labels` | Comma-separated labels applied to the pull request |
| `title_prefix` | Start of the pull request title |

The final title is `{title_prefix}: {change_details}` and includes `({ticket})` when a ticket is provided.

## What this template does not do

- It does not create a temporary deploy branch.
- It does not merge the pull request.
- It does not create a git tag.

Those steps stay with the reviewer after the pull request is open. If you need them later, add a separate workflow that runs on `pull_request` close or on a tag push.
