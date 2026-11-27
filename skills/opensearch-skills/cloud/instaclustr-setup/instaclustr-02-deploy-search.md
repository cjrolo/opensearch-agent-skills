# Instaclustr OpenSearch — Step 2: Deploy Search Configuration

Point `opensearch-mcp-server` at the cluster from Step 1, then hand the search build to [opensearch-launchpad](../../search/opensearch-launchpad/SKILL.md). Do not reimplement index, mapping, model, or pipeline setup here.

## State input

From `.opensearch-deploy-state.json`:

- `resource_host`, `resource_port`, `resource_endpoint`
- `os_username` — the OpenSearch user from `defaultUsername` (typically `icopensearch`)
- `search_strategy` — which launchpad components to deploy

The password is not in the state file. Use `defaultUserPassword` from the create or `get` response when that field is present. Otherwise ask the user to copy it from the Instaclustr console. Never invent it.

## Step 0: Point opensearch-mcp-server at Instaclustr

Instaclustr OpenSearch uses basic authentication over HTTPS on port **9200**.

```json
{
  "opensearch-mcp-server": {
    "command": "uvx",
    "args": ["opensearch-mcp-server-py@latest"],
    "env": {
      "OPENSEARCH_URL": "https://<resource_host>:9200",
      "OPENSEARCH_USERNAME": "<os_username>",
      "OPENSEARCH_PASSWORD": "<password>",
      "FASTMCP_LOG_LEVEL": "ERROR"
    }
  }
}
```

Ask the user to reconnect MCP servers after changing the env block. If the server accepts connection details per call, pass them on each request instead.

Verify connectivity by listing indices (`ListIndexTool`) before building anything. A timeout on `:9200` is a network or firewall problem: the cluster can be `RUNNING` while this machine cannot reach it. Ask the user to allow this machine's IP for OpenSearch in the Instaclustr firewall. Do not create another cluster.

## Step 1: Deploy the search configuration

Hand off to [opensearch-launchpad](../../search/opensearch-launchpad/SKILL.md) for the index, mappings, models, pipelines, and sample documents. Run that flow against this endpoint the same way as against any other cluster.

Instaclustr notes for that flow:

- **Replicas.** A dev cluster with one data node cannot assign a replica. Use `number_of_replicas: 0` in that case. Multi-node data tiers can use a replica.
- **Plugins.** This skill's create payload does not enable optional plugins (k-NN, SQL, alerting, and the rest). Do not assume they are on. If launchpad needs one, say so and stop; do not invent a second create to turn it on.
- **Remote model connectors.** There is no AWS IAM role on this cluster. Prefer a local model unless the user has already allowed the remote endpoint.

Update state when launchpad finishes: `index_name`, and `model_id`, `ingest_pipeline_name`, and `search_pipeline_name` when those exist.

## State output

```json
{
  "step_completed": "deploy-search",
  "index_name": "<index-name>",
  "model_id": "<if created>",
  "ingest_pipeline_name": "<if created>",
  "search_pipeline_name": "<if created>"
}
```

## Next step

Return to [instaclustr-setup SKILL.md](SKILL.md): launch the Search UI (Step 3), check cluster status (Step 4), and give the user the access details (Step 5).
