# knives-out

            <p align="center">
  <img src="docs/assets/knives-out-logo.svg" alt="knives-out logo" width="460">
</p>


Project wiki: [GitHub Wiki](https://github.com/keithwegner/knives-out/wiki)

Community: [Code of Conduct](CODE_OF_CONDUCT.md) · [Contributing](CONTRIBUTING.md) ·
[Security Policy](SECURITY.md) ·
[Discussions](https://github.com/keithwegner/knives-out/discussions)

`knives-out` is a CLI for adversarial API testing from API specs and observed traffic.

It helps developers break their APIs on purpose before someone else does.


            This wiki is a reader-friendly guide generated from the canonical docs
            in the repository.

            ## Quick links

            - [Getting Started](Getting-Started)
            - [CLI Guide](CLI-Guide)
            - [CI Usage](CI-Usage)
            - [Architecture](Architecture)
            - [Extensibility](Extensibility)
            - [Roadmap](Roadmap)
            - [Repository](https://github.com/keithwegner/knives-out)

            ## What it does

            Given an OpenAPI spec, GraphQL schema, or learned traffic model, `knives-out` can:

- inspect the operations in the spec
- capture redacted HTTP traffic through a local reverse proxy
- discover a replayable learned API model from `capture.ndjson` or HAR files
- generate replayable negative test cases
- generate schema-aware mutation attacks from declared constraints
- generate learned invariant attacks from observed producer/consumer workflows
- optionally chain setup requests into replayable workflow attacks
- generate GraphQL query and mutation attacks from SDL or introspection output
- load built-in auth configs for common bearer-token and session-cookie flows
- load auth/session plugins for bearer tokens, login flows, and shared sessions
- execute the same suite across named auth profiles and compare their outcomes
- run those attacks against a live base URL
- produce a Markdown report that highlights suspicious outcomes
- produce an HTML report with linked request and response artifacts
- export SARIF findings for CI-native code-scanning review
- verify findings for CI gating
- promote qualifying findings back into a reusable regression suite
- suppress or triage known findings so CI stays focused on active risk

The initial focus is narrow by design:

- OpenAPI, GraphQL, and learned HTTP input
- replayable JSON artifacts
- deterministic attack generation
- CI-friendly output

            ## Current attack types

            The starter scaffold generates a first wave of useful negative tests:

- missing required query/header parameters
- wrong-type parameter values
- invalid enum values
- below-minimum and above-maximum numeric values
- too-short and too-long string values
- too-few and too-many array items
- invalid `uuid`, `email`, `date`, `date-time`, and `uri` formats
- unexpected JSON properties and missing required JSON properties
- missing request bodies
- malformed JSON bodies
- missing auth headers or query credentials when the spec declares security
- opt-in setup-plus-terminal workflow attacks that reuse extracted response values
- GraphQL variable type coercion, required-variable removal, and invalid enum values
- learned missing-setup, stale-reference, and invalid lifecycle reuse attacks

This is not a full fuzzing engine yet. It is a structured attack generator, runner, and CI gate.

            ## Quick start

            ```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

            - Inspect the sample spec with `knives-out inspect`.
            - Generate a replayable suite with `knives-out generate`.
            - Add `--auto-workflows` when you want built-in stateful coverage.
            - Run attacks against a live API, then render `report.md` and verify the results.

            See [Getting Started](Getting-Started) for the full install and command walkthrough.
