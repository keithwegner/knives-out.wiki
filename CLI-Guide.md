# CLI Guide

            The command surface below is derived from the repository README.

            ## CLI

### `inspect`

Shows a summary of operations discovered in an OpenAPI document.

```bash
knives-out inspect path/to/openapi.yaml
```

`inspect` surfaces preflight warnings for spec gaps such as missing request schemas, vague
security declarations, and broken `$ref` pointers.

### `generate`

Builds an `AttackSuite` JSON file from an OpenAPI document.

```bash
knives-out generate path/to/openapi.yaml --out attacks.json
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

You can also load auth/session plugins from entry points or local modules:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --auth-plugin env-bearer \
  --auth-plugin-module examples/auth_plugins/login_bearer.py \
  --out results.json
```

### `report`

Renders Markdown from a results JSON file.

```bash
knives-out report results.json --out report.md
```

You can include a prior `results.json` as a baseline to add regression sections for new, resolved,
and persisting findings:

```bash
knives-out report results.json --baseline previous-results.json --out report.md
```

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
