# CLI Argument Notation

## Overview

The graphman client parses the command-line arguments into a structured parameters object. Dot notation builds nested objects, a `+` token builds arrays, and `--variables` constructs the payload for queries and mutations. Before an operation runs, the parameters are validated against the parameter schema of the operation.

## Basic Syntax

```bash
graphman <command> --<name> <value> --<name>=<value> --<flag>
```

| Form | Example | Result |
|------|---------|--------|
| Name and value | `--gateway dev` | `gateway: "dev"` |
| Name=value | `--options.comment="Release 1"` | `options.comment: "Release 1"` |
| Flag without value | `--options.activate` | `options.activate: true` |
| Multiple values | `--queries setKeys setSecrets` | `queries: ["setKeys", "setSecrets"]` |

Values are converted to a matching data type:

- `true` and `false` become booleans
- whole numbers (e.g., `12`) become numbers; values such as `007` remain strings
- everything else is a string

> [!NOTE]
> When the same name is repeated with a single value each time (e.g., `--x a --x b`), the last one wins. To pass several values, list them after one name (e.g., `--x a b`).

## Dot Notation

Dots in a name build nested objects. All the flags that share a prefix end up in the same object:

```bash
graphman export --options.includePolicyRevisions true --options.excludeGoids true --filter.services.name regex "^API.*"
```

results in

```json
{
  "options": {"includePolicyRevisions": true, "excludeGoids": true},
  "filter": {"services": {"name": ["regex", "^API.*"]}}
}
```

Typical uses are `--options.<name>`, `--variables.<name>`, `--filter.<section>.<field>`, `--options.mappings.<entity-type>.action` and `--queryArgs.<position>.<arg-name>`, `--gateways.<profile>.<field>` and `--credentials.<name>.<field>`.

## Arrays Using `+`

A `+` token in the name turns the preceding field into an array. _@since 2.0.23_

### Array of Records

When `+` appears in the middle of a name, it starts a new record, which becomes the current record. Subsequent flags on the same path **without** `+` keep filling that current record:

```bash
graphman import --query setFolders \
  --variables.folders.+.path /A --variables.folders.name A \
  --variables.folders.+.path /B
```

results in

```json
{"variables": {"folders": [{"path": "/A", "name": "A"}, {"path": "/B"}]}}
```

Nested objects work too. In the following, the first record has a `ref` object with two fields, and the second record has two plain fields:

```bash
graphman import --query deleteServices \
  --variables.services.+.ref.resolutionPath /x \
  --variables.services.ref.serviceType WEB_API \
  --variables.services.+.resolutionPath /y \
  --variables.services.serviceType WEB_API
```

```json
{"variables": {"services": [
  {"ref": {"resolutionPath": "/x", "serviceType": "WEB_API"}},
  {"resolutionPath": "/y", "serviceType": "WEB_API"}
]}}
```

### Array of Plain Values

A trailing `+` pushes a new plain value:

```bash
--variables.names.+ a --variables.names.+ b
```

results in `{"variables": {"names": ["a", "b"]}}`.

## Using `--variables`

`--variables.<name>` provides the variables of a query or mutation. With dot and `+` notation, it can build complete input payloads, so that no input bundle is needed:

```bash
graphman import --query setClusterProperties \
  --variables.clusterProperties.+.name my.prop --variables.clusterProperties.value 10 \
  --gateway dev
```

- For `export`, `--variables` are the variables of the query (e.g., `--variables.name MyService`)
- For `import`, `--variables` are merged over the bundle given by `--input`; for overlapping keys, `--variables` win. `--input` is optional when `--variables` is given, but one of them is required
- The variable names for the standard plural mutations match the plural entity name (e.g., `folders`, `services`), see [Standard Mutations](Standard-Mutations.md)
- For composite queries, colliding argument names are renamed (e.g., `name2`), see [Composite Queries](Composite-Queries.md)
- Variables are **not** validated by the validator. Unknown variables are passed to the Gateway as they are

> [!NOTE]
> Numbers and booleans in `--variables` are converted to their types. For example, `--variables.name 123` is sent as the number `123`.

## Parameter Validation

Every operation declares the parameters it supports, and the common parameters (`--help`, `--gateways`, and the global `--options.log`, `--options.logSink`, `--options.schema`, `--options.policyCodeFormat`, `--options.keyFormat`, `--options.caFilename` and `--options.extensions`) are recognized for all of them. The client validates the parsed arguments against this schema before running the operation. Use `graphman <command> --help` for the parameters of a command. _@since 2.0.23_

| Situation | Outcome |
|-----------|---------|
| Unknown parameter, e.g., a typo in an option name | Warning `[warn] unknown parameter: options.exludeGoids`. The operation continues, and the parameter is ignored |
| A boolean flag given without a value | Warning `[warn] parameter 'options.excludeGoids' was specified without a value; defaulting to true`. The operation continues |
| Value of the wrong type, e.g., `--options.excludeGoids notabool` | Error `[error] parameter 'options.excludeGoids' has an invalid value ("notabool"); expected type boolean`. The operation is **not** run |
| An object expected, but a plain value given | Error `parameter '<name>' has an invalid value (...); expected type object` |
| Array parameter given with a single value | Accepted as an array with one element |

Parameters under `--variables`, and the dynamic subtrees such as `--queryArgs`, `--filter` and `--options.mappings`, are not checked for unknown names.

> [!NOTE]
> A purely numeric value is converted to a number, so it fails validation for parameters that expect a string (e.g., `--options.comment 123`). Use a non-numeric value, such as `--options.comment "Ticket-123"`.

### Example

```bash
graphman import --input bundle.json --options.exludeGoids true
```

```
[warn] unknown parameter: options.exludeGoids
```

## Related

- [Import Command](Import-Command.md)
- [Export Command](Export-Command.md)
- [Composite Queries](Composite-Queries.md)
- [Standard Mutations](Standard-Mutations.md)
- [Global Options](Global-Options.md)
- [Troubleshooting](Troubleshooting.md)
