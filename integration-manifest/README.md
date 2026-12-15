# Datadog Integration Manifest schema

JSON Schema for Datadog tracer integration manifests (`*.manifest.yaml` or `manifest.yaml`).

An integration manifest is a declarative YAML file colocated with tracer integration code that describes what the integration instruments: its identity, activating packages, operation categories, bound backend systems, and creation date. This schema defines the shared contract for validating manifests across Datadog tracing libraries.

## Versions

```
integration-manifest/
└── v1/
    └── manifest.schema.json
```

| Version | Schema URL |
| --- | --- |
| `v1` | `https://raw.githubusercontent.com/DataDog/schema/main/integration-manifest/v1/manifest.schema.json` |

Within `v1`, changes are additive only (new `category` or `systems` enum values and definition clarifications). Renaming or removing values, adding required fields, or changing field structure requires a new major version (`v2`).

## Example

```yaml
_v: 1
name: psycopg
display_name: Psycopg
description: Instruments synchronous and asynchronous Psycopg database connections, queries, transactions, and optional result
  fetching for PostgreSQL.
packages:
- name: psycopg
- name: psycopg2-binary
category:
- db.client
systems:
- postgresql
creation_date: '2016-06-20'
```

## Usage

Validate a manifest from the command line with any JSON Schema draft-07 validator, for example [check-jsonschema](https://github.com/python-jsonschema/check-jsonschema):

```sh
check-jsonschema --schemafile https://raw.githubusercontent.com/DataDog/schema/main/integration-manifest/v1/manifest.schema.json path/to/psycopg.manifest.yaml
```

## What the schema contains

- Structural rules for all eight required fields (`_v`, `name`, `display_name`, `description`, `packages`, `category`, `systems`, `creation_date`), rejecting unknown properties (`additionalProperties: false`) and disallowing combining `other` with another category.
- Closed vocabularies for `category` (operation families) and `systems` (concrete, statically bounded systems, protocols, providers, services, and platforms).
- The schema follows [JSON Schema draft-07](https://json-schema.org/draft-07/schema) and works with any conforming validator.
- Custom `x-category-applicability`, `x-category-definitions`, `x-system-applicability`, and `x-system-definitions` annotations document the semantic policy and [OpenTelemetry (OTel)](https://opentelemetry.io/docs/specs/semconv/) references for each value. Standard JSON Schema validators ignore these annotations, while contributors and tooling use them to select values consistently.

## Proposing a value

Before adding a new `category` or `systems` value, check the existing vocabulary and its `x-category-definitions` or `x-system-definitions` in `v1/manifest.schema.json`. Most integrations fit an existing value, or use `systems: []` when the backend is selected at runtime, or `category: [other]` when no listed category applies.

If no existing value fits, open a pull request editing `integration-manifest/v1/manifest.schema.json`:

1. Insert the new value in alphabetical order in `items.enum`.
2. Add its matching entry in alphabetical order in `x-category-definitions` (`definition`, `positive_concepts`, `reject_when`, `signal_scope`, `otel_anchors`) or `x-system-definitions` (`definition`, `kind`, and `otel` metadata when an OpenTelemetry semantic convention exists).
3. In the pull request description, link to at least one real tracer integration that needs the value and explain why existing values do not apply.

Proposals under `integration-manifest/` are reviewed by `@DataDog/apm-idm`.
