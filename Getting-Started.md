# Getting Started

            <p align="center">
  <img src="docs/assets/knives-out-logo.svg" alt="knives-out logo" width="460">
</p>


Project wiki: [GitHub Wiki](https://github.com/keithwegner/knives-out/wiki)

Community: [Code of Conduct](CODE_OF_CONDUCT.md) · [Contributing](CONTRIBUTING.md) ·
[Security Policy](SECURITY.md) ·
[Discussions](https://github.com/keithwegner/knives-out/discussions)

`knives-out` is a CLI for adversarial API testing from API specs and observed traffic.

It helps developers break their APIs on purpose before someone else does.


            This page tracks the canonical quick-start flow from the repository README.

            ## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Inspect the sample specs:

```bash
knives-out inspect examples/openapi/petstore.yaml
knives-out inspect examples/openapi/storefront.yaml --tag orders
knives-out inspect examples/graphql/library.graphql
```

Generate attacks:

```bash
knives-out generate examples/openapi/petstore.yaml --out attacks.json
knives-out generate examples/openapi/storefront.yaml --tag orders --out attacks.json
knives-out generate examples/openapi/petstore.yaml --kind missing_auth --out auth-attacks.json
knives-out generate examples/openapi/petstore.yaml --exclude-kind malformed_json_body --out quieter-attacks.json
knives-out generate examples/graphql/library.graphql --out graphql-attacks.json
```

Learn a model from real traffic:

```bash
knives-out capture \
  --target-base-url http://localhost:8000 \
  --out capture.ndjson

knives-out discover capture.ndjson --out learned-model.json
knives-out inspect learned-model.json
knives-out generate learned-model.json --out shadow-attacks.json
```

The learned model keeps auth material redacted, records confidence-scored workflows, and feeds the
same replayable attack suite format as spec-driven generation.

If your GraphQL endpoint is not `/graphql`, pass it during inspection or generation:

```bash
knives-out generate examples/graphql/library.graphql \
  --graphql-endpoint /api/graphql \
  --out graphql-attacks.json
```

Opt in to built-in stateful workflows:

```bash
knives-out generate examples/openapi/storefront.yaml \
  --tag orders \
  --auto-workflows \
  --out attacks.json
```

The checked-in `examples/openapi/storefront.yaml` demonstrates exact tag/path filters, schema
constraints, and a producer/consumer workflow chain via `createDraftOrder` -> `getDraftOrder`.

Run them against a live API:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --header "Authorization: Bearer dev-token" \
  --out results.json
```

Or use a built-in auth config when static headers are not enough:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --auth-config examples/auth_configs/user-admin.yml \
  --auth-profile user \
  --out results.json
```

Or move up to a custom plugin when the built-in config strategies are not enough:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --auth-plugin-module examples/auth_plugins/login_bearer.py \
  --out results.json
```

Or execute the same suite across named profiles:

```bash
knives-out run attacks.json \
  --base-url http://localhost:8000 \
  --profile-file examples/auth_profiles/anonymous-user-admin.yml \
  --out results.json
```

Create a Markdown report:

```bash
knives-out report results.json --out report.md
```

Or render an HTML report with an artifact index for CI review:

```bash
knives-out report results.json --format html --artifact-root artifacts --out report.html
```

Verify findings against the default CI policy:

```bash
knives-out verify results.json
```

Generate a machine-readable summary for dashboards or CI annotations:

```bash
knives-out summary results.json --out summary.json
```

Publish a compact Markdown summary in GitHub Actions:

```bash
knives-out summary results.json --format markdown >> "$GITHUB_STEP_SUMMARY"
```

Export active findings as SARIF for CI-native code scanning:

```bash
knives-out export results.json --format sarif --out results.sarif
```

Promote qualifying findings back into a reusable regression suite:

```bash
knives-out promote results.json --attacks attacks.json --out regression-attacks.json
```

Generate a review-ready suppressions file for known findings:

```bash
knives-out triage results.json --out .knives-out-ignore.yml
```
