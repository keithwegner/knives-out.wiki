# knives-out

            Project wiki: [GitHub Wiki](https://github.com/keithwegner/knives-out/wiki)

`knives-out` is a CLI for adversarial API testing from OpenAPI specs.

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

            Given an OpenAPI document, `knives-out` can:

- inspect the operations in the spec
- generate replayable negative test cases
- optionally chain setup requests into replayable workflow attacks
- load auth/session plugins for bearer tokens, login flows, and shared sessions
- run those attacks against a live base URL
- produce a Markdown report that highlights suspicious outcomes

The initial focus is narrow by design:

- OpenAPI input
- replayable JSON artifacts
- deterministic attack generation
- CI-friendly output

            ## Current attack types

            The starter scaffold generates a first wave of useful negative tests:

- missing required query/header parameters
- wrong-type parameter values
- invalid enum values
- missing request bodies
- malformed JSON bodies
- missing auth headers or query credentials when the spec declares security
- opt-in setup-plus-terminal workflow attacks that reuse extracted response values

This is not a full fuzzing engine yet. It is a structured attack generator and runner.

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
