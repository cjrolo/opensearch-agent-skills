# Instaclustr provider discovery

## Goal

`instaclustr-setup` can create a cluster once every value is already known.
It cannot tell the user which cloud, region, data-centre fields, node sizes,
or account name are valid. Tracked as
[cjrolo/opensearch-agent-skills#1](https://github.com/cjrolo/opensearch-agent-skills/issues/1).

v1 adds two read commands and a fixed interview in the skill. The agent asks
for the provider account name, then offers only values returned for that
account. It does not hardcode this account's name, `INSTACLUSTR`.

## What the API actually returns

`GET /cluster-management/v2/data-sources/cloud-provider-details/v2/`
accepts `cloudProvider`, `providerAccountName`, and `region`. Each region
includes `name`, `displayName`, `racks`, `nodeSizes`, and
`mainApplicationVersions`. Region `name` is copied through as returned.
A GCP cluster has been created with `us-central1`. An AWS sample uses
`US_EAST_1`. The skill does not impose one casing.

`GET /cluster-management/v2/resources/byoc-setups/aws/v1/` lists this
account's AWS BYOC provider accounts. GCP and Azure have no equivalent
list endpoint.

`GET /data-sources/applications/opensearch/compatible-node-sizes/v2/` stays
in the CLI. The interview does not use it as a menu.
`compatible-versions` stays the credential probe, and the version menu only
when the chosen region has no OpenSearch versions.

## Interview

1. Run `compatible-versions`. `401` or `403` stops the run.
2. Ask for the cloud: `AWS_VPC`, `GCP`, `AZURE`, or `AZURE_AZ`.
3. Resolve `providerAccountName`. It is required on every create.
   - When the cloud is `AWS_VPC`, ask whether the cluster is Instaclustr-hosted
     or BYOC.
   - AWS BYOC: run `aws-byoc-accounts`. Offer names whose status is
     `RUNNING`.
   - Instaclustr-hosted, and any GCP or Azure account (hosted or BYOC): ask
     the user to copy the Provider Account value from the console Create
     Cluster page. The skill never fills this in.
4. Run `provider-details --cloud-provider <choice> --provider-account-name <name>`.
   Offer each region's `name` exactly as returned.
5. After the user picks a region, use only that region's fields:
   - `numberOfRacks` is the number of racks returned. A smaller count is
     sent only when the user asks for one that is at least 1 and no greater
     than that rack list.
   - Data-node size and cluster-manager size both come from that region's
     `nodeSizes`.
   - An entry in `mainApplicationVersions` counts as OpenSearch when its
     `application` value equals `OPENSEARCH`, compared case-insensitively.
     Those `version` values are the version menu. If none match,
     `compatible-versions` is the version menu.
6. Ask for the data-centre name and a network CIDR from `/16` to `/26`.
   Suggest `{cloudProvider}_{region name}` as the data-centre name. The user
   may change it. The agent does not create a VPC.
7. Show the plan: name, provider, account name, region, both node sizes,
   version, data-centre name, and network. After an explicit yes, run
   `create --yes` with `providerAccountName` set.

Wait, connection details, env file, and Terraform emission are unchanged.
`create` is never issued twice to repair a local file.

## CLI

`provider-details` requires `--cloud-provider` and `--provider-account-name`.
`--region` is optional and only narrows the response. The command calls

```
GET /cluster-management/v2/data-sources/cloud-provider-details/v2/
```

with those query parameters. It prints reduced JSON:

- provider `cloudProvider` and `displayName`
- per region: `name`, `displayName`, `racks`
- per node size: `name`, plus `cpuCores`, `memoryQuota`, and `diskQuota`
  when the API sent a non-null value
- `mainApplicationVersions` unchanged

The CLI does not decide which `application` string means OpenSearch.

`aws-byoc-accounts` takes no arguments. It calls

```
GET /cluster-management/v2/resources/byoc-setups/aws/v1/
```

and prints that list, including accounts that are not `RUNNING`.

Both commands use the existing Basic auth and the existing single retry on
`429`. An empty region list or an empty account list exits 0.

## Errors

- `401` or `403` on either read stops the run.
- `429` retries once, then the error is reported.
- A transport failure is a JSON error. The agent does not continue to `create`.
- `400` from `provider-details`: show the body and ask the user to copy the
  Provider Account value again. Do not switch to `compatible-sizes`.
- Empty regions: tell the user this account has no regions for that provider
  and ask for a different account name or cloud.
- Empty AWS BYOC list: tell the user there is no AWS BYOC account on this
  key. If they meant Instaclustr-hosted, ask for that name from the console.
- A size, version, or region absent from the latest `provider-details`
  response is not placed on the create command.
- `400` from `create`: call `provider-details` again with the same cloud and
  account name, and build the next plan only from that response. `create` is
  not retried by itself.
- `providerAccountName` is sent on hosted creates as well as BYOC creates.

## Docs

`SKILL.md` gains the two commands and the interview above.
`reference/providers.md` drops the instruction to omit `providerAccountName`
for Instaclustr-hosted, and drops the universal `US_EAST_1` casing rule.
Both are replaced by "use the discovery response, and always send
`providerAccountName`." `reference/api.md` documents the two new endpoints
with the same auth, rate-limit, and error rules as the other reads.

## Tests

Unit tests with a fake transport:

- `provider-details` sends `cloudProvider` and `providerAccountName`, and
  sends `region` only when `--region` was passed.
- Reduced JSON keeps region `name`, `displayName`, `racks`, size `name`,
  non-null `cpuCores` / `memoryQuota` / `diskQuota`, and
  `mainApplicationVersions` as returned.
- `aws-byoc-accounts` calls `/cluster-management/v2/resources/byoc-setups/aws/v1/`
  and prints that body.
- `401` on either command exits the same way as the credential probe.

Skill-text checks:

- The interview requires `providerAccountName`.
- The skill does not tell the agent to omit that field or to use
  `INSTACLUSTR`.
- Region, rack, and node-size selection point at `provider-details`.
- `compatible-versions` is the credential probe and the version fallback.
- `reference/providers.md` no longer states the omit-account rule or a
  universal `US_EAST_1` casing rule.

No live API call is required for this change.

## Out of scope

- A `plan` command that stores interview state.
- Hardcoding any provider account name.
- GCP or Azure BYOC account listing.
- Deleting the `compatible-sizes` or `compatible-versions` commands.
- `terraform apply`, console automation, or a delete command.
