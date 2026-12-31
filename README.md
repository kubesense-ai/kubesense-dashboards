# Kubesense-Dashboards

Ready-made, read-only dashboards that KubeSense installs for every customer. The KubeSense API downloads this repository every 6 hours and stores each dashboard. Users can view and clone them but not edit them.

## Branches

The `dev` API reads `dev`, the `test` API reads `test`, and production reads `main`. Changes go into `dev` first and are promoted to `test`, then `main`.

## Adding a dashboard

1. Build the dashboard in KubeSense and use **Export**.
2. Save the exported file anywhere in this repo as a `.json` file. Folder names are up to you.
3. Export writes `preset` as a JSON string. Replace it with the object itself so pull requests show readable diffs. Both forms load the same.
4. Add a `meta` block to the file:

```json
{
  "meta": {
    "key": "aws-ec2-overview",
    "version": 1,
    "requires": {
      "match": "any",
      "conditions": [{ "integration": "aws" }]
    },
    "tags": ["aws", "ec2"]
  },
  "name": "AWS EC2 Overview",
  "description": "...",
  "preset": {
    "panels": [...],
    "gridLayout": [...],
    "variables": [...]
  }
}
```

- `key` is the dashboard's permanent identity. Never change it. Renaming the dashboard or moving the file is fine.
- `version` starts at 1. Raise it whenever you change the dashboard, otherwise the API keeps the old copy. Reformatting the file, or turning a string `preset` into an object, is not a change and needs no bump.
- Write every filter in KQL: `"filterMode": "KQL"`, `"filters": { "kql": ["..."] }` and `"kqlVersion": 1`, in panels, variables and event overlays. Three cases cannot use it yet and keep their own form: metrics queries, host maps (kubeapi's preset schema refuses it) and alert panels that use dashboard variables (they are not filled in inside the KQL text). The checks below do not compile KQL, so import the dashboard into a KubeSense with KQL on first: the import does.
- `requires` is optional. It says when the dashboard is copied into an install and shown:

```json
"requires": {
  "match": "any",
  "conditions": [
    { "env": "kubernetes" },
    { "integration": "aws" },
    { "rum": "mobile" },
    { "metric": "kubesense_cloud_resource_metric{service=\"rds\"}" }
  ]
}
```

  - `match` is `any` (one condition is enough) or `all` (every condition must hold).
  - Each condition has exactly one key, which says what kind it is.
  - `env` is `kubernetes` or `legacy`. `legacy` means virtual machine hosts: it is met when VM host metrics were seen in the last 7 days. `docker` is reserved and not supported yet. Titles of dashboards for legacy hosts say "VM".
  - `integration` is one of `aws`, `gcp`, `azure`, `confluent`, `github`, `mongodbatlas` or `synthetics`. It is met while an account is connected for that integration. `synthetics` is met while the install runs the Synthetics gateway (`synthetics.enabled` with a `synthetics.base_url`).
  - `rum` is `browser` or `mobile`. It is met once an application of that type exists.
  - `metric` is a MetricsQL series selector, with labels if you need them. It is met when the selector had any sample in the last 7 days.
  - A dashboard whose conditions name exactly one integration is grouped under that integration's tab on the Integrations page and gets its logo. With none, or more than one, it belongs to no tab.
  - With no `requires`, the dashboard is copied and shown everywhere.
  - The API re-checks every requirement on each sync. When one is no longer met, an already-copied dashboard is hidden and no new copies are made. If a check cannot be evaluated (an error, or the metrics store is off), nothing changes.
- Never put anything specific to one customer (cluster names, account IDs, hostnames) in a query, a filter default or a condition. This repository is public.
- To remove a dashboard, set `"retired": true` and raise `version`. Deleting the file does nothing.

## Checks

Every pull request and every push is checked by kubeapi's own validator. It is built from the kubeapi branch with the same name as the dashboards branch being changed, so a dashboard can be tested against an unmerged kubeapi change. When kubeapi has no such branch, it uses the branch being merged into (`dev` for a plain push), or `dev` when kubeapi has neither, as for a pull request stacked on another feature branch. A pull request is checked against the branch it targets, and again whenever its target changes. It refuses invalid dashboards, duplicate keys, changes without a version bump and deleted keys.

### Schema

Every dashboard file starts with a `$schema` key pointing at `.schema/dashboard.schema.json`, as a relative path (`"../.schema/dashboard.schema.json"` for a file one folder down). Editors use it for autocomplete and inline errors. The loader ignores the key, so adding it needs no version bump.

CI runs `.schema/check.sh`, which fails a file with a missing or wrong `$schema`, a file that breaks the schema, and a schema that no longer accepts or rejects its fixtures in `.schema/tests`. Run it locally the same way (needs `check-jsonschema` or `uvx`).

The schema checks the envelope and `meta` only. kubeapi's validator still checks the preset, the `metric` selectors, duplicate keys and version bumps. When kubeapi's rules change (a new integration, a new condition kind), update `.schema/dashboard.schema.json` and its fixtures in the same change. Keep the schema and fixtures in a dot-folder: the loader treats every other `.json` file as a dashboard.
