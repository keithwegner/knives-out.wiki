# CLI Guide

            The command surface below is derived from the repository README.

            ## CLI

### `edition`

Shows whether the running package is the MIT Free edition or a Pro extension has registered
licensed capabilities.

```bash
knives-out edition --format json
```

### `inspect`

Shows a summary of operations discovered in an OpenAPI document, GraphQL schema, or learned model.

```bash
knives-out inspect path/to/openapi.yaml
```

GraphQL SDL or introspection JSON works too:

```bash
knives-out inspect examples/graphql/library.graphql --graphql-endpoint /graphql
```

`inspect` surfaces preflight warnings for spec gaps such as missing request schemas, vague
security declarations, broken `$ref` pointers, and low-confidence learned inferences.

Learned-model inputs work with the same command:

```bash
knives-out inspect learned-model.json
```

You can filter inspection to exact tags or paths:

```bash
knives-out inspect examples/openapi/storefront.yaml \
  --tag orders \
  --path /draft-orders/{draftId}
```

For machine-readable inspection output:

```bash
knives-out inspect examples/openapi/storefront.yaml --format json
```

### `generate`

Builds an `AttackSuite` JSON file from an OpenAPI document, GraphQL schema, or learned model.

```bash
knives-out generate path/to/openapi.yaml --out attacks.json
```

GraphQL SDL or introspection JSON uses the same command:

```bash
knives-out generate examples/graphql/library.graphql --out graphql-attacks.json
```

Learned-model inputs use the same command too:

```bash
knives-out generate learned-model.json --out shadow-attacks.json
```

`generate` echoes the same preflight warnings as `inspect` because many CI flows skip an explicit
inspection step. `run` does not re-lint the spec because it operates on a saved attack suite.

You can load custom attack packs from installed entry points or local modules:

```bash
knives-out generate path/to/openapi.yaml \
  --pack unexpected-header \
  --pack-module examples/custom_packs/unexpected_header.py \
  --out attacks.json
```

You can also opt in to built-in workflow generation or load workflow packs:

```bash
knives-out generate path/to/openapi.yaml \
  --auto-workflows \
  --workflow-pack-module examples/workflow_packs/listed_pet_lookup.py \
  --out attacks.json
```

Filters are also available during generation:

```bash
knives-out generate examples/openapi/storefront.yaml \
  --tag orders \
  --path /draft-orders/{draftId} \
  --out attacks.json
```

When the spec declares constraints, `generate` now emits additive schema-aware mutations such as
`below_minimum`, `too_long`, `too_many_items`, `invalid_format`,
`unexpected_property`, and `missing_required_property`.

### `run`

Executes a saved attack suite against a base URL.

```bash
knives-out run attacks.json --base-url http://localhost:8000 --out results.json
```

You can provide default headers and query params that will be merged into every request:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --header "Authorization: Bearer dev-token" \
  --query "api_key=dev-secret" \
  --out results.json
```

You can also use a built-in auth config for common bearer/session flows:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --auth-config examples/auth_configs/client-credentials.yml \
  --out results.json
```

Or load a custom auth/session plugin from entry points or local modules:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --auth-plugin env-bearer \
  --auth-plugin-module examples/auth_plugins/login_bearer.py \
  --out results.json
```

For authorization testing, you can load a profile file and optionally narrow to specific profiles:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --profile-file examples/auth_profiles/anonymous-user-admin.yml \
  --profile anonymous \
  --profile admin \
  --out results.json
```

Each profile can contribute its own headers, query params, entry-point plugins, or local
`auth_plugin_modules`, and can optionally reference a named built-in auth config with
`auth_config`. Multi-profile runs aggregate per-profile outcomes into one `results.json` and add
auth comparison findings such as `anonymous_access` and `authorization_inversion` when those
differences are strong enough to infer safely.

Run-time filters match the same exact tag/path semantics:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --tag orders \
  --path /draft-orders/{draftId} \
  --out results.json
```

### `report`

Renders Markdown from a results JSON file.

```bash
knives-out report results.json --out report.md
```

You can include a prior `results.json` as a baseline to add regression sections for new, resolved,
and persisting findings. Persisting entries also show whether severity, confidence, status, or
schema outcome drifted since the baseline:

```bash
knives-out report results.json --baseline previous-results.json --out report.md
```

If `.knives-out-ignore.yml` exists in the repo root, `report` will automatically show suppressed
findings separately. You can also point at another file explicitly with `--suppressions path/to.yml`.
When the run used `--profile-file`, the report includes a per-profile outcome table under each
attack so you can compare status codes and issues by identity.

### `bundle`

Creates a portable review bundle zip from a results file and optional review evidence.

```bash
knives-out bundle results.json --artifact-dir artifacts --out review-bundle.zip
```

You can also include a baseline results file, checked-in suppressions, and imported review
defaults:

```bash
knives-out bundle results.json \
  --baseline previous-results.json \
  --artifact-dir artifacts \
  --name "Staging review handoff" \
  --min-severity medium \
  --min-confidence low \
  --out review-bundle.zip
```

The bundle zip always carries `manifest.json` plus `current/results.json`, and it adds
`baseline/results.json`, `review/suppressions.yml`, and `artifacts/**` when you supply those
inputs. Use **Import review bundle** on the home page to create a new review-only project in the
workbench.

### `inspect-bundle`

Validates a portable review bundle zip and prints the import-ready manifest details.

```bash
knives-out inspect-bundle review-bundle.zip
```

Use JSON output when CI needs to gate or annotate the bundle handoff:

```bash
knives-out inspect-bundle review-bundle.zip --format json
```

The command reuses the same bundle validation as workbench import, including manifest version,
required `current/results.json`, optional baseline and suppressions expectations, artifact path
safety, and artifact counts.

### `inspect-snapshot`

Validates a portable project snapshot zip and prints the import-ready manifest details.

```bash
knives-out inspect-snapshot project-snapshot.zip
```

Use JSON output when CI needs to gate or annotate a snapshot artifact:

```bash
knives-out inspect-snapshot project-snapshot.zip --format json
```

The command reuses the same snapshot validation as workbench import, including manifest version,
project/job consistency, expected result and artifact counts, and artifact path safety.

### `export`

Renders a machine-readable CI export from a results JSON file.

```bash
knives-out export results.json --format sarif --out results.sarif
```

You can include a prior `results.json` as a baseline to attach `new` vs `persisting` metadata and
persisting delta details to the exported SARIF findings:

```bash
knives-out export results.json \
  --format sarif \
  --baseline previous-results.json \
  --out results.sarif
```

`export` auto-loads `.knives-out-ignore.yml` when present and excludes suppressed findings by
default, so CI-facing SARIF stays aligned with the rest of the review flow.

### `verify`

Checks a results JSON file against a CI policy and exits non-zero when the policy fails.

```bash
knives-out verify results.json
```

To fail only on new high-signal regressions, compare against a prior results file:

```bash
knives-out verify results.json \
  --baseline previous-results.json \
  --min-severity high \
  --min-confidence medium
```

`verify` also auto-loads `.knives-out-ignore.yml` when present, so known accepted findings do not
fail CI. Use `--suppressions path/to.yml` when you want a different file.

### `promote`

Turns qualifying findings from `results.json` back into a replayable `AttackSuite`.

```bash
knives-out promote results.json \
  --attacks attacks.json \
  --out regression-attacks.json
```

For baseline-aware regression promotion, pass the same prior `results.json` you would use with
`verify`:

```bash
knives-out promote results.json \
  --attacks attacks.json \
  --baseline previous-results.json \
  --out regression-attacks.json
```

`promote` uses the same suppression behavior as `verify`, so suppressed findings stay out of the
generated regression suite.

### `triage`

Generates review-ready suppression entries for the current active findings.

```bash
knives-out triage results.json --out .knives-out-ignore.yml
```

If the output file already exists, `triage` appends only new selector entries and keeps the
existing rules intact. The generated YAML includes placeholder `reason` and `owner` fields so the
team can review and fill them in before committing.

Example suppression file:

```yaml
suppressions:
  - attack_id: atk_create_pet_missing_body
    issue: server_error
    operation_id: createPet
    method: POST
    path: /pets
    tags:
      - pets
      - write
    reason: Known issue tracked in API backlog
    owner: api-team
    expires_on: 2026-06-30
```

Example auth profile file:

```yaml
profiles:
  - name: anonymous
    anonymous: true
    level: 0

  - name: user
    level: 10
    headers:
      Authorization: Bearer user-token

  - name: admin
    level: 20
    headers:
      Authorization: Bearer admin-token
```
