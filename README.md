# pipeline-templates

Reusable GitHub Actions workflows and composite actions shared by [`projects`](https://github.com/liam-goodchild/projects) and [`homelab`](https://github.com/liam-goodchild/homelab).

| Workflow | Purpose |
| --- | --- |
| `reusable-lint.yml` | Runs MegaLinter against the pull request diff |
| `reusable-tag.yml` | Tags a release from the merged branch prefix |
| `reusable-terraform-check.yml` | Formats, validates and lints Terraform without cloud access |
| `reusable-terraform-deploy.yml` | Plans, scans and applies Terraform, rejecting empty state and unexpected deletions |

Consumers pin every reference by full commit SHA. See [composite actions](./docs/composite-actions.md) and [reusable workflows](./docs/reusable-workflows.md).
