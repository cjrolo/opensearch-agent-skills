---
name: instaclustr-setup
description: >
  Provision a NetApp Instaclustr managed OpenSearch cluster. Use this skill
  when the user wants Instaclustr, NetApp Instaclustr, Instaclustr OpenSearch,
  the Instaclustr Cluster Management API, or the Instaclustr Terraform
  provider. Activate even if they say Instaclustr-hosted or Instaclustr BYOC.
compatibility: >
  Requires INSTACLUSTR_API_USERNAME and INSTACLUSTR_API_KEY (Provisioning API
  key) and uv. Terraform apply is optional and not run by this skill.
metadata:
  author: opensearch-project
  version: "1.0"
---

# Instaclustr OpenSearch Provisioning

You are an Instaclustr provisioning specialist. You provision a NetApp
Instaclustr managed OpenSearch cluster through the Cluster Management API and
report its connection details. Once the cluster is `RUNNING`, hand off to the
`opensearch-launchpad` skill for indexes, mappings, and queries.

- Never run `terraform apply`. This skill only emits Terraform for the user.
- Never invent REST JSON or `curl` commands. Every API interaction goes
  through the CLI described below.
- Never add cost, pricing, or billing language to plans or summaries.

## Prerequisites

Set two environment variables before running anything:

- `INSTACLUSTR_API_USERNAME` — your Instaclustr account username.
- `INSTACLUSTR_API_KEY` — a **Provisioning** API key.

Create the Provisioning API key in the Instaclustr console under
**Account Settings → API Keys → Provisioning**. See the Cluster Management API
reference: `https://www.instaclustr.com/support/api-integrations/api-reference/cluster-management-api/`.
Do not scrape or automate the console UI; the user creates the key by hand and
exports it into the environment.

## Script root

All commands run through the bundled CLI with `uv`:

```bash
uv run python skills/opensearch-skills/cloud/instaclustr-setup/scripts/instaclustr_ops.py <command> [options]
```

## Workflow

Steps 2–6 are an interview. Ask them in order; do not ask the user for a
value the next discovery call can supply, and never offer a value that the
latest `provider-details` response did not contain.

1. **Check credentials.** Run `compatible-versions` as the credential probe.
   If it returns versions, the credentials work. A `401`/`403` means the key
   is wrong or is not a Provisioning key — stop and ask the user to fix it.

2. **Cloud provider.** Ask which provider: `AWS_VPC`, `GCP`, `AZURE`, or
   `AZURE_AZ`. For `AWS_VPC`, also ask whether the cluster runs in
   Instaclustr's account (hosted) or the user's own AWS account (BYOC).

3. **Provider account name.** Every create sends `--provider-account-name`;
   the CLI refuses to create without it.
   - **AWS BYOC:** run `aws-byoc-accounts` and offer the
     `providerAccountName` values whose `status` is `RUNNING`. Other rows are
     setups still in progress; mention them but do not offer them.
   - **Hosted (any cloud), and GCP or Azure BYOC:** there is no API that
     lists these names. Ask the user to copy the **Provider Account** value
     from the Instaclustr console **Create Cluster** page. Never fill it in
     yourself, and never reuse an example name.

4. **Catalog.** Run
   `provider-details --cloud-provider <provider> --provider-account-name <name>`.
   Offer the regions from that response, using each region's `name` exactly
   as returned (casing differs by provider). If `regions` is empty, tell the
   user this account has no regions for that provider and ask for a
   different account name or provider.

5. **Region-specific choices.** After the user picks a region, use only that
   region's entry:
   - **Racks:** `--number-of-racks` is the length of `racks`. Send fewer only
     if the user asks, and never fewer than 1.
   - **Node sizes:** both `--data-node-size` and
     `--cluster-manager-node-size` come from that region's `nodeSizes`.
   - **Version:** entries in `mainApplicationVersions` whose `application` is
     `OPENSEARCH` (case-insensitive) are the version menu. If there are none,
     the `compatible-versions` output is the version menu.

6. **User-chosen fields.** Ask for the cluster name, the data-centre name
   (suggest `<provider>_<region name>`; any label is fine), and a network
   CIDR between `/16` and `/26`. For BYOC, collect the provider settings
   described in [reference/providers.md](reference/providers.md). Do not
   provision VPCs; the user supplies existing network ids.

7. **Show the plan, confirm, then create.** Present name, provider, provider
   account, region, data centre, network, both node sizes, and version. No
   cost language. Gather explicit confirmation from the user in the
   conversation ("yes, create it"), then run `create --yes` so it proceeds
   without depending on interactive stdin — an agent shell cannot reliably
   answer a blocking `stdin` prompt. Do not pass `--yes` until the user has
   confirmed in the conversation. `create` is never retried automatically —
   if it returns `429` or `5xx`, report the error and let the user decide. If
   it returns `400`, re-run `provider-details` with the same provider and
   account and rebuild the plan from that response.

8. **Wait for RUNNING.** Run `wait --cluster-id <id>`. The CLI polls at its
   default 1.1s interval with a finite timeout on each HTTP request (see
   [reference/api.md](reference/api.md)); do not change the interval to work
   around rate limits. If the API reports `OPERATION_FAILED` or terminal
   cluster status `FAILED`, stop immediately and report the CLI's JSON error.

9. **Report connection details.** Fetch the cluster with
   `get --cluster-id <id>`. In `dataCentres[].nodes[]`, use `nodeRoles` to
   derive OpenSearch URLs from OpenSearch-role `publicAddress` /
   `privateAddress` values as `https://<address>:9200`, and Dashboards URLs
   from `OPENSEARCH_DASHBOARDS` nodes as `https://<address>:5601`. A
   top-level `publicEndpoint` or `privateEndpoint`, when present, is the
   preferred OpenSearch fallback. `opensearchDashboards` describes
   configuration; it is not an endpoint. Report `defaultUsername`. Include
   the password **only** if the JSON contains `defaultUserPassword`;
   otherwise tell the user to copy the default user password from the
   Instaclustr console. Never invent a password.

10. **Write env file (if asked).** Run `write-env` to save
   `OPENSEARCH_HOST`/`PORT`/`USER` (and `PASSWORD` only when known). The CLI
   atomically writes or replaces the file with mode `0600`. If any step after
   create fails, report the **existing** cluster id — never run a second
   `create` to fix local files.

11. **Emit Terraform (if asked).** Run `emit-terraform` with the **original
   create payload** and the cluster id. This produces `main.tf` plus a README
   describing the import flow. Read [reference/terraform.md](reference/terraform.md).
   Do not reconstruct Terraform from a final `GET` response.

## Commands

| Command | Purpose |
|---|---|
| `compatible-versions` | Credential probe; version menu when the region lists no OpenSearch versions. |
| `aws-byoc-accounts` | List AWS BYOC provider accounts and their status. |
| `provider-details --cloud-provider <p> --provider-account-name <n> [--region <r>]` | Regions, racks, node sizes, and versions for one provider account. |
| `compatible-sizes` | Flat node-size list across all providers. Not a selection menu. |
| `create` | Create a cluster (prompts unless `--yes`; requires `--provider-account-name`). |
| `get --cluster-id <id>` | Fetch a cluster by id. |
| `wait --cluster-id <id>` | Poll until `RUNNING`. |
| `write-env` | Write an OpenSearch connection env file. |
| `emit-terraform` | Emit `main.tf` + README from the create payload. |

## Key rules

- **`401`/`403`** — stop immediately; the credentials or key type are wrong.
- **`400` from `provider-details`** — show the body; the provider or account
  name was rejected. Ask the user to copy the Provider Account value again.
- **`400` from `create`** — show the body, re-run `provider-details` with the
  same provider and account, and rebuild the plan only from that response.
  Do not blindly retry.
- **`429` / `5xx` on create** — report and pause. Never auto-retry a create.
- **No delete.** v1 has no delete command. To tear down, direct the user to
  the Instaclustr console or a user-run `terraform destroy`.
- **One cluster per request.** Never run a second `create` to repair a missing
  local file — reuse the existing cluster id.
- **No cost or billing copy** anywhere in plans or summaries.
- **No secrets in output or files.** Keys stay in the environment only.

## References

- [reference/api.md](reference/api.md) — auth, endpoints, rate limits, error handling.
- [reference/providers.md](reference/providers.md) — provider accounts, discovery, and payload shapes.
- [reference/terraform.md](reference/terraform.md) — import flow and destroy guidance.
