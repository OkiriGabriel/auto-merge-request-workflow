# Environment promotion workflow

GitHub Actions template that opens a pull request to promote one branch into another. Merge stays manual so reviewers remain the release gate.

Use this repository as a [GitHub template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) and adjust the caller workflows to match your branch names.

## Default promotion paths

```
test  ──►  dev     Promote test to dev
UAT   ──►  main    Promote UAT to production
```

Each path is a thin workflow that calls a shared reusable job. Adding another path is a copy of one caller file.

## How it works

1. You run the workflow from the **Actions** tab and describe the change.
2. The job compares source and target. If they are already in sync, it exits without creating a pull request.
3. If commits exist on the source branch, it opens a pull request (or reuses one that is already open).
4. Reviewers approve the GitHub Environment, then merge the pull request themselves.

The workflow never merges or tags automatically.

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `change_details` | Yes | Short description used in the pull request title |
| `version_tag` | No | Version label recorded on the pull request |
| `ticket` | No | Ticket or change-request ID appended to the title |

## Repository layout

```
.github/workflows/
  reusable-promote.yml   Shared promotion logic
  promote-dev.yml        test → dev
  promote-prod.yml       UAT → main
docs/
  SETUP.md               One-time GitHub settings
  CUSTOMIZATION.md       Branch names and extra paths
```

## Quick start

1. Create a repository from this template.
2. Complete the steps in [docs/SETUP.md](docs/SETUP.md).
3. Open **Actions**, choose a promotion workflow, and run it.

To change branch names or add another environment, see [docs/CUSTOMIZATION.md](docs/CUSTOMIZATION.md).

## Requirements

- Source and target branches already exist on the remote.
- GitHub Environments `development` and `production` exist (or the names you configure).
- Actions has permission to create pull requests.

An optional `PAT_TOKEN` secret is only needed if pull request events must trigger other workflows. `GITHUB_TOKEN` is enough for creating the pull request itself.
