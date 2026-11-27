# Instaclustr OpenSearch — Step 1: Provision the cluster

Create one NetApp Instaclustr managed OpenSearch cluster through the bundled CLI. Do not hand-write REST JSON or `curl` commands.

```bash
uv run python skills/opensearch-skills/cloud/instaclustr-setup/scripts/instaclustr_ops.py <command> [options]
```

Credentials are `INSTACLUSTR_API_USERNAME` and `INSTACLUSTR_API_KEY` (a Provisioning API key). The user creates the key in the Instaclustr console under **Account Settings → API Keys → Provisioning** and exports it. Do not scrape the console.

## Interview

Ask these in order. Do not ask the user for a value the next discovery call can supply, and never offer a value that the latest `provider-details` response did not contain.

1. **Check credentials.** Run `compatible-versions`. A list of versions means the credentials work. `401`/`403` means the key is wrong or is not a Provisioning key — stop.

2. **Cloud provider.** Ask which provider: `AWS_VPC`, `GCP`, `AZURE`, or `AZURE_AZ`. For `AWS_VPC`, also ask whether the cluster runs in Instaclustr's account (hosted) or the user's own AWS account (BYOC).

3. **Provider account name.** Every create sends `--provider-account-name`; the CLI refuses to create without it.
   - **AWS BYOC:** run `aws-byoc-accounts` and offer the `providerAccountName` values whose `status` is `RUNNING`. Other rows are setups still in progress; mention them but do not offer them.
   - **Hosted (any cloud), and GCP or Azure BYOC:** there is no API that lists these names. Ask the user to copy the **Provider Account** value from the Instaclustr console **Create Cluster** page. Never fill it in yourself, and never reuse an example name.

4. **Catalog.** Run `provider-details --cloud-provider <provider> --provider-account-name <name>`. Offer the regions from that response, using each region's `name` exactly as returned. If `regions` is empty, tell the user this account has no regions for that provider and ask for a different account name or provider.

5. **Region-specific choices.** After the user picks a region, use only that region's entry:
   - **Racks:** `--number-of-racks` is the length of `racks`. Send fewer only if the user asks, and never fewer than 1.
   - **Node sizes:** both `--data-node-size` and `--cluster-manager-node-size` come from that region's `nodeSizes`.
   - **Version:** entries in `mainApplicationVersions` whose `application` is `OPENSEARCH` (case-insensitive) are the version menu. If there are none, the `compatible-versions` output is the version menu.

6. **User-chosen fields.** Ask for the cluster name, the data-centre name (suggest `<provider>_<region name>`), and a network CIDR between `/16` and `/26`. For BYOC, collect the provider settings in [reference/providers.md](reference/providers.md). Do not provision VPCs; the user supplies existing network ids.

7. **Show the plan, confirm, then create.** Present name, provider, provider account, region, data centre, network, both node sizes, and version. No cost language. After the user says yes in the conversation, run `create --yes`. Do not pass `--yes` before that. `create` is never retried. On `429` or `5xx`, report and stop. On `400`, re-run `provider-details` for the same provider and account and rebuild the plan from that response.

8. **Wait for RUNNING.** Run `wait --cluster-id <id>`. Leave the default 1.1s poll interval. `OPERATION_FAILED` or cluster status `FAILED` stops the wait; report the CLI's JSON error.

9. **Read connection details.** Run `get --cluster-id <id>`. In `dataCentres[].nodes[]`, use `nodeRoles` to derive OpenSearch URLs from OpenSearch-role addresses as `https://<address>:9200`, and Dashboards URLs from `OPENSEARCH_DASHBOARDS` nodes as `https://<address>:5601`. A top-level `publicEndpoint` or `privateEndpoint`, when present, is the preferred OpenSearch host. `opensearchDashboards` is configuration, not an endpoint. Report `defaultUsername`. Include the password **only** if the JSON contains `defaultUserPassword`; otherwise tell the user to copy it from the Instaclustr console. Never invent a password.

## Optional local files

- `write-env` writes `OPENSEARCH_HOST`/`PORT`/`USER` (and `PASSWORD` only when known) with mode `0600`. Run it only if the user asks.
- `emit-terraform` writes `main.tf` plus a README from the **original create payload** and the cluster id. Read [reference/terraform.md](reference/terraform.md). Do not run `terraform apply` or `terraform destroy`. Do not reconstruct Terraform from the final `GET`.

If either write fails, report the existing cluster id. Do not create a second cluster to repair a local file.

## State

Update `.opensearch-deploy-state.json`. Do not write the password or the API key into it.

```json
{
  "step_completed": "provision-cluster",
  "cluster_id": "<id>",
  "resource_host": "<public endpoint host>",
  "resource_port": "9200",
  "resource_endpoint": "https://<host>:9200",
  "os_username": "<defaultUsername>",
  "dashboards_url": "https://<dashboards host>:5601"
}
```

## Next step

Continue with [Deploy Search Configuration](instaclustr-02-deploy-search.md).
