# Reusable workflows — consumer snippets

Pin `@<sha>` to a release commit and keep the `# vX.Y.Z` comment (zizmor enforces
SHA pinning). Replace `<sha>` below with the real release SHA.

## `reusable-tag.yml`

Consumer keeps only the trigger:

```yaml
name: Tag
on:
  pull_request:
    branches: [main]
    types: [closed]
permissions: {}
jobs:
  tag:
    permissions:
      contents: write
    uses: liam-goodchild/pipeline-templates/.github/workflows/reusable-tag.yml@<sha> # v1.0.0
```

## `reusable-lint.yml`

```yaml
name: Lint
on:
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  lint:
    uses: liam-goodchild/pipeline-templates/.github/workflows/reusable-lint.yml@<sha> # v1.0.0
    with:
      flavor: cupcake          # or 'terraform' for infra repos
      # config_file: .mega-linter.yml
      # validate_all_codebase: false
```

The consumer keeps a small `.mega-linter.yml` holding its `DISABLE` list and
linter config paths (this replaces the per-repo `VALIDATE_*: false` wall). For
`infra` repos, disable the IaC linters (Checkov/TFLint/terrascan) — Terraform
scanning is owned by `reusable-terraform-check.yml` and
`reusable-terraform-deploy.yml`.

## `reusable-terraform-check.yml`

Runs on pull requests and needs no cloud access.

```yaml
jobs:
  terraform:
    uses: liam-goodchild/pipeline-templates/.github/workflows/reusable-terraform-check.yml@<sha> # v3.0.0
    with:
      working_directory: apps/portfolio/infra
```

## `reusable-terraform-deploy.yml`

Runs on `main`. It stops when the state is empty, and when the plan deletes or
replaces anything unless `allow_destroy` is true.

```yaml
jobs:
  terraform:
    permissions:
      contents: read
      id-token: write
    uses: liam-goodchild/pipeline-templates/.github/workflows/reusable-terraform-deploy.yml@<sha> # v3.0.0
    with:
      environment: portfolio
      working_directory: apps/portfolio/infra
      state_container: app-cvengine-portfolio
      apply: true
      tf_var_secrets: |
        TF_VAR_cloudflare_api_token=platform-cloudflare-api-token
```

The workflow signs in with the caller's GitHub environment variables:
`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` and
`AZURE_PLATFORM_SUBSCRIPTION_ID`. Secrets listed in `tf_var_secrets` are read
from `kv-platform-prd-uks-02` and masked.
