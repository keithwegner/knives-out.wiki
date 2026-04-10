# Extensibility

            Extend `knives-out` with custom attack packs and workflow packs
            without forking the core project.

            ## Custom attack packs

Custom attack packs let you contribute additional `AttackCase` records without forking the core generator.

An attack pack can be either:

- a callable `generate(operation: OperationSpec) -> list[AttackCase]`
- an object exposed as `attack_pack` with a `name` and `generate(operation)` method

The easiest helper is `make_attack_pack()` from `knives_out.attack_packs`.

Local module example:

```python
from knives_out.attack_packs import make_attack_pack
from knives_out.generator import attack_id, base_request_context
from knives_out.models import AttackCase, OperationSpec


def generate(operation: OperationSpec) -> list[AttackCase]:
    path_params, query, headers, body = base_request_context(operation)
    headers["X-Example-Custom-Pack"] = "unexpected-header"
    return [
        AttackCase(
            id=attack_id(operation.operation_id, "unexpected_header", "header:X-Example"),
            name="Unexpected header probe",
            kind="unexpected_header",
            operation_id=operation.operation_id,
            method=operation.method,
            path=operation.path,
            description="Adds an unexpected header to probe strict header handling.",
            path_params=path_params,
            query=query,
            headers=headers,
            body_json=body,
        )
    ]


attack_pack = make_attack_pack("unexpected-header", generate)
```

Load that module with:

```bash
knives-out generate examples/openapi/petstore.yaml \
  --pack-module examples/custom_packs/unexpected_header.py \
  --out attacks.json
```

Installed entry point example:

```toml
[project.entry-points."knives_out.attack_packs"]
unexpected-header = "my_package.attack_packs:attack_pack"
```

Then load it with:

```bash
knives-out generate examples/openapi/petstore.yaml --pack unexpected-header --out attacks.json
```

            ## Custom workflow packs

Workflow packs contribute `WorkflowAttackCase` records after the request attacks are generated, so
they can reuse existing terminal attacks instead of rebuilding request payloads from scratch.

A workflow pack can be either:

- a callable `generate(operations: list[OperationSpec], request_attacks: list[AttackCase]) -> list[WorkflowAttackCase]`
- an object exposed as `workflow_pack` with a `name` and `generate(operations, request_attacks)` method

The easiest helper is `make_workflow_pack()` from `knives_out.workflow_packs`.

Local module example:

```bash
knives-out generate examples/openapi/petstore.yaml \
  --auto-workflows \
  --workflow-pack-module examples/workflow_packs/listed_pet_lookup.py \
  --out attacks.json
```

Installed entry point example:

```toml
[project.entry-points."knives_out.workflow_packs"]
listed-id-lookup = "my_package.workflow_packs:workflow_pack"
```

Then load it with:

```bash
knives-out generate examples/openapi/petstore.yaml \
  --workflow-pack listed-id-lookup \
  --out attacks.json
```
