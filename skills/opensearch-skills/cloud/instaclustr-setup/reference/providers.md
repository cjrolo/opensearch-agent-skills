# Cloud provider payloads

Each cluster has one data centre whose shape depends on the cloud provider.
Collect the fields below, then let the CLI build the payload — do not
hand-write JSON.

## Common rules

- **`providerAccountName`** is sent on every create, hosted or BYOC. Hosted
  account names differ per customer, so never assume one.
- **`region`** is copied from the `name` field of a `provider-details`
  region, exactly as returned. Casing differs by provider (for example an
  AWS region and a GCP region are not spelled the same way). Do not convert
  between casings.
- **`numberOfRacks`**, node sizes, and the OpenSearch version come from the
  same `provider-details` region entry.
- **`network`** is a CIDR block sized between `/16` and `/26`. It must not
  overlap ranges you intend to peer with.
- The agent **must not provision VPCs, subnets, or networks.** For BYOC, the
  user supplies existing network / account identifiers.

## Finding the provider account name

| Deployment | How to get `providerAccountName` |
|---|---|
| Hosted on any cloud (Instaclustr's account) | User copies **Provider Account** from the console **Create Cluster** page. |
| AWS BYOC | `aws-byoc-accounts`; offer names with `status` `RUNNING`. |
| GCP or Azure BYOC | User copies it from the console **Create Cluster** page. No list API exists. |

An existing cluster's `get` output also shows the account it was created
under, in `dataCentres[].providerAccountName`.

## Instaclustr-hosted (Instaclustr-run account)

Instaclustr runs the underlying cloud account. Pass the account name the
user copied from the console.

- `cloudProvider`: `AWS_VPC`, `GCP`, or `AZURE` / `AZURE_AZ`
- `region`, `network`, node sizes, version — no provider-specific settings
  block required.

## AWS BYOC

Run the cluster in the user's own AWS account.

- `cloudProvider`: `AWS_VPC`
- `providerAccountName`: the name of the user's linked AWS provider account.
- `awsSettings` is a one-element array. Its supported optional keys are
  `ebsEncryptionKey`, `customVirtualNetworkId`, and `storageNetwork`:

```json
"awsSettings": [{
  "ebsEncryptionKey": "<configured KMS key id>",
  "customVirtualNetworkId": "vpc-...",
  "storageNetwork": "10.1.0.0/24"
}]
```

Pass the inner object to `--aws-settings-json`; the CLI normalizes it to the
required one-element array.

## GCP

- `cloudProvider`: `GCP`
- `providerAccountName`: the user's linked GCP provider account (BYOC).
- `gcpSettings` is a one-element array. Its supported optional key is
  `customVirtualNetworkId`:

```json
"gcpSettings": [{
  "customVirtualNetworkId": "projects/example/global/networks/opensearch"
}]
```

Pass the inner object to `--gcp-settings-json`.

## Azure

- `cloudProvider`: `AZURE` or `AZURE_AZ` (availability-zone variant).
- `providerAccountName`: the user's linked Azure provider account (BYOC).
- `azureSettings` is a one-element array. Its supported optional keys are
  `resourceGroup`, `customVirtualNetworkId`, and `storageNetwork`:

```json
"azureSettings": [{
  "resourceGroup": "opensearch-rg",
  "customVirtualNetworkId": "/subscriptions/.../virtualNetworks/opensearch",
  "storageNetwork": "10.2.0.0/24"
}]
```

Pass the inner object to `--azure-settings-json`.

## ON-PREMISES

The CLI also accepts `cloudProvider: ONPREMISES` for clusters running on
user-managed hardware. This is outside the v1 focus of this skill (managed
cloud provisioning) — support it only if the user explicitly asks, and expect
network / node details to be supplied entirely by the user.

## Provider settings validation

Only one provider settings array can appear in a data centre, and it must
match `cloudProvider`: `awsSettings` with `AWS_VPC`, `gcpSettings` with `GCP`,
or `azureSettings` with `AZURE` / `AZURE_AZ`. The CLI rejects mismatches,
arrays with other than one object, and keys outside the sets documented above.
If the current API documentation changes, update the CLI and tests before
using a new field; do not pass through an unverified key.

Official schema:
`https://instaclustr.redoc.ly/Current/tag/OpenSearch-Provisioning-V2/`

## Confirming allowed values

Region, rack, node-size, and version validity depends on the provider and
the provider account. Take every one of those values from the latest
`provider-details` response for that provider and account. The flat
`compatible-sizes` list spans all providers and is not a selection menu.
`compatible-versions` is the version menu only when the chosen region lists
no OpenSearch entries in `mainApplicationVersions`.

A `400` from `create` usually means a value is not offered for that
provider, account, and region: re-run `provider-details` and rebuild the
plan from it.
