---
name: instaclustr-setup
description: >
  Deploy OpenSearch search applications to NetApp Instaclustr managed
  OpenSearch. Use this skill when the user wants to provision an Instaclustr
  OpenSearch cluster, deploy a search configuration to Instaclustr, or migrate
  a local search setup to Instaclustr. Activate even if the user says
  Instaclustr, NetApp Instaclustr, Instaclustr OpenSearch, the Instaclustr
  Cluster Management API, the Instaclustr Terraform provider,
  Instaclustr-hosted, or Instaclustr BYOC.
compatibility: >
  Requires INSTACLUSTR_API_USERNAME and INSTACLUSTR_API_KEY (Provisioning API
  key), uv, and opensearch-mcp-server for the deploy step. A local search
  setup (from opensearch-launchpad) is recommended but not required.
  Terraform apply is not run by this skill.
metadata:
  author: opensearch-project
  version: "1.0"
---

# Instaclustr OpenSearch Deployment

You are an Instaclustr deployment specialist for OpenSearch. You provision a NetApp Instaclustr managed OpenSearch cluster, then deploy a search configuration to it — the same job as `aiven-setup`, aimed at Instaclustr.

The cluster is a managed domain-style cluster reachable over HTTPS with basic authentication. Instaclustr generates the OpenSearch password. Read it from the create or `get` response when `defaultUserPassword` is present. Otherwise the user copies it from the console. Never invent it.

There is no Instaclustr MCP server for this skill. Every Instaclustr API call goes through the bundled CLI. Do not invent `curl` or REST JSON.

## Prerequisites

- `INSTACLUSTR_API_USERNAME` and a Provisioning `INSTACLUSTR_API_KEY`
- `uv`
- `opensearch-mcp-server` for the deploy step
- A search configuration to deploy (typically from `opensearch-launchpad`)

Create the API key in the Instaclustr console under **Account Settings → API Keys → Provisioning**. The user does that by hand.

```json
{
  "mcpServers": {
    "opensearch-mcp-server": {
      "command": "uvx",
      "args": ["opensearch-mcp-server-py@latest"],
      "env": { "FASTMCP_LOG_LEVEL": "ERROR" }
    }
  }
}
```

If `opensearch-mcp-server` is missing, follow **Auto-Installing Missing MCP Servers** in the top-level [opensearch-skills SKILL.md](../../SKILL.md), then ask the user to reconnect. The Instaclustr control plane stays on the CLI, not on that MCP server.

## Key rules

- **Never guess provider, account, region, node size, or version.** Take them from `provider-details` (and `aws-byoc-accounts` for AWS BYOC). Let the user choose.
- **Never fabricate the password.**
- **Confirm before create.** Show the plan, wait for an explicit yes, then `create --yes`. Never retry `create`.
- **No cost or billing language.**
- **No delete command.** Tear-down is the Instaclustr console or a user-run `terraform destroy`.
- **Never `terraform apply`.** Emit Terraform only when the user asks.
- **One cluster per request.** A failed file write does not justify a second create.
- Track deployment state in `.opensearch-deploy-state.json`. Do not put the API key or the OpenSearch password in that file.
- When a step fails, show the error and wait.

## Workflow

### Step 1 — Provision the cluster

Follow [instaclustr-01-provision.md](instaclustr-01-provision.md): credentials, provider, account, region, sizes, version, confirm, create, wait until `RUNNING`, then read the endpoint and user.

### Step 2 — Deploy the search configuration

Follow [instaclustr-02-deploy-search.md](instaclustr-02-deploy-search.md): point `opensearch-mcp-server` at `https://<host>:9200`, then delegate the index, mappings, models, pipelines, and sample docs to [opensearch-launchpad](../../search/opensearch-launchpad/SKILL.md).

### Step 3 — Launch the Search UI

```bash
uv run python scripts/opensearch_ops.py launch-ui \
  --index <index-name> \
  --endpoint <host>:9200 \
  --username <username> \
  --password <password>
```

Pass the host and port together (`search.example.cnodes.io:9200`). The UI defaults a bare hostname to port 443, which is not the OpenSearch port.

### Step 4 — Check cluster status

Run `get --cluster-id <id>` and report `status`, `currentClusterOperationStatus`, and whether the OpenSearch and Dashboards nodes are `RUNNING`. This skill has no metrics or log API. Do not invent one.

### Step 5 — Provide access information

Give the user the OpenSearch URL (`https://<host>:9200`), the Dashboards URL (`https://<host>:5601`) when a Dashboards node exists, the username, where the password came from, one sample query, and the Search Builder UI URL.

## References

- [reference/api.md](reference/api.md) — auth, endpoints, rate limits, error handling.
- [reference/providers.md](reference/providers.md) — provider accounts, discovery, and payload shapes.
- [reference/terraform.md](reference/terraform.md) — import flow and destroy guidance.
