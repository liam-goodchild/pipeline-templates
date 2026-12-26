# Composite actions — consumer snippets

Pin `@<sha>` to a release commit and keep the `# vX.Y.Z` comment. Replace `<sha>`
with the real release SHA. All Azure actions default `login: true` and run
`azure/login` themselves; pass `login: "false"` when the job already ran
`azure/login` once (recommended — avoids re-authenticating per action).

## `ensure-tfstate-container`

```yaml
      - uses: liam-goodchild/pipeline-templates/actions/ensure-tfstate-container@<sha> # v1.0.0
        with:
          storage_account_name: stplatformdevuks02
          container_name: my-state-container
          login: "false"
```

## `break-tfstate-lease`

Callers must keep `if: always()` so a crashed run still releases the lease.

```yaml
      - if: always()
        uses: liam-goodchild/pipeline-templates/actions/break-tfstate-lease@<sha> # v1.0.0
        with:
          storage_account_name: stplatformdevuks02
          container_name: my-state-container
          # state_key: terraform.tfstate
          login: "false"
```

## `terraform-backend-init`

```yaml
      - uses: liam-goodchild/pipeline-templates/actions/terraform-backend-init@<sha> # v1.0.0
        with:
          environment: dev
          platform_subscription_id: ${{ vars.AZURE_PLATFORM_SUBSCRIPTION_ID }}
          container_name: my-state-container
          # working_directory: infra
          # state_key: terraform.tfstate
```

## `keyvault-secrets`

Fetches named secrets from a platform Key Vault after Azure login, masks each
value, and exports them as environment variables for later steps. Multiline
values (e.g. PEM private keys) are supported. The logged-in principal needs
`Key Vault Secrets User` on the vault.

Key Vault secret names use kebab case and follow
`<scope>-<service>-<purpose>-<credential-type>`. The supported scopes are
`platform` for shared infrastructure, `app` for application-owned credentials,
and `homelab` for the homelab environment. Names end with the credential type,
such as `api-key`, `token`, `id`, `private-key`, or `kubeconfig`.

```yaml
      - uses: liam-goodchild/pipeline-templates/actions/keyvault-secrets@<sha> # v2.0.0
        with:
          keyvault_name: kv-platform-prd-uks-02
          secrets: |
            TF_VAR_cloudflare_api_token=platform-cloudflare-api-token
            TF_VAR_cloudflare_account_id=platform-cloudflare-account-id
          login: "false"
```

## `checkov-plan-scan`

```yaml
      - id: checkov
        uses: liam-goodchild/pipeline-templates/actions/checkov-plan-scan@<sha> # v1.0.0
        with:
          working_directory: infra
          plan_binary: tfplan-dev.binary   # path passed to terraform -out
          # checkov_config: .github/validation/checkov.yaml
```
