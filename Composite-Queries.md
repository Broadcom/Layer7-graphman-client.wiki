# Composite Queries

_@since 2.0.23_

## Overview

A composite query combines two or more independently named queries (or mutations) into a single GraphQL document, so that they are executed against the Gateway in one round-trip. It is available for the following commands:

| Command | Use | Names must be |
|---------|-----|---------------|
| [export](Export-Command.md) | `--queries <query> <query> ...` | queries |
| [import](Import-Command.md) | `--queries <mutation> <mutation> ...` | mutations |
| [describe](Describe-Command.md) | `--queries <name> <name> ...` | all queries, or all mutations (to preview the result) |

The generated operation is always named `composite`.

## Syntax

```bash
graphman export --queries <query> <query> ... [--queryArgs.<position>.<arg-name> <new-arg-name>,...]
  [--variables.<name> <value>,...] ...

graphman import --queries <mutation> <mutation> ... [--queryArgs.<position>.<arg-name> <new-arg-name>,...]
  [--input <input-file>] [--variables.<name> <value>,...] ...

graphman describe --queries <name> <name> ... [--queryArgs.<position>.<arg-name> <new-arg-name>,...]
```

| Parameter | Description |
|-----------|-------------|
| `--queries` | Two or more query/mutation names, separated by spaces. A `:<suffix>` is honored per name, e.g., `clusterProperties:summary` |
| `--queryArgs.<position>.<arg-name>` | Overrides the name used for the argument `<arg-name>` of the query at the given **1-based** position in `--queries` |

When `--queries` is specified, it is used in place of `--query`.

## Examples

### Combine Two Queries

```bash
graphman export --queries clusterProperties:summary sysinfo --gateway dev --output combined.json
```

Preview the combined query:

```bash
graphman describe --queries clusterProperties sysinfo
```

```
[info] composite query clusterProperties, sysinfo
query composite {
  clusterProperties {
    goid
    name
    checksum
    ...
  }
  ...
}
```

### Combine Mutations

```bash
graphman import --queries setKeys setSecrets --input bundle.json --gateway dev
```

```bash
graphman describe --queries setFolders deleteKeys
```

The result contains one section per mutation (e.g., `setKeys` and `setSecrets`), each with its own `detailedStatus`.

## Argument Names

Every query declares its own variables. When two or more of the combined queries declare the same argument name, the client keeps them apart as follows.

### Auto-renaming of Colliding Arguments

The later query's argument gets renamed by appending its **1-based position** in `--queries`:

```bash
graphman describe --queries policyByName secretByName
```

```
query composite($name: String!, $name2: String!) {
  policyByName(name: $name) {
    ...
  }
  secretByName(name: $name2) {
    ...
  }
}
```

Hence, supply the variables using the renamed names:

```bash
graphman export --queries policyByName secretByName \
  --variables.name my-policy \
  --variables.name2 my-secret \
  --gateway dev --output result.json
```

The same applies to mutations. `setFolders` and `deleteFolders` both use `$folders`, so the second one becomes `$folders2`:

```bash
graphman describe --queries setFolders deleteFolders
```

```
mutation composite($folders: [FolderInput!]!, $folders2: [FolderPartialInput!]) {
  setFolders(input: $folders) { ... }
  deleteFolders(input: $folders2) { ... }
}
```

```bash
graphman import --queries setFolders deleteFolders \
  --variables.folders.+.path /New \
  --variables.folders2.+.ref.path /Old \
  --gateway dev
```

### Shared Optional Toggles

Optional arguments with a default value and an identical declaration in more than one query, such as `$includeAllDependencies` and `$includePolicyRevisions`, are **shared** rather than renamed. They are declared once in the composite query:

```bash
graphman describe --queries folder service
```

```
query composite($folderPath: String!, $includeAllDependencies: Boolean = false, $includePolicyRevisions: Boolean = false, $resolutionPath: String!) {
  ...
}
```

Required arguments (without a default) used by more than one query are always renamed, even when their declarations are identical.

### Overriding Names with `--queryArgs`

Use `--queryArgs.<position>.<arg-name> <new-arg-name>` to choose the name yourself, for a more meaningful variable name:

```bash
graphman describe --queries policyByName secretByName --queryArgs.2.name secretName
```

```
query composite($name: String!, $secretName: String!) {
  ...
}
```

```bash
graphman export --queries policyByName secretByName \
  --queryArgs.2.name secretName \
  --variables.name my-policy \
  --variables.secretName my-secret \
  --gateway dev --output result.json
```

An override can also point back to a name already used by another query, to share that argument deliberately. Here, both queries receive the same `name`:

```bash
graphman export --queries policyByName secretByName \
  --queryArgs.2.name name \
  --variables.name same-name \
  --gateway dev --output result.json
```

> [!NOTE]
> `--queryArgs` is keyed by position, not by name. Positions start at 1, in the order of `--queries`.

## Errors and Warnings

| Message | Cause and solution |
|---------|--------------------|
| `duplicate query name(s) in --queries: <names>` | The same name is listed more than once in `--queries` (`export` and `import`). List each name once |
| `cannot combine query and mutation names in the same composite: <names>` | A GraphQL document can only be one operation type. Use only queries (export), or only mutations (import) |
| `conflicting variable declaration for <name> while building composite query (see --queryArgs.<position>.<arg>)` | A `--queryArgs` override points to a name that is declared differently by another query. Pick a different name |
| `unable to resolve conflicting variable declaration for <arg> in query '<name>' ...; use --queryArgs.<position>.<arg> <new-name> to disambiguate` | The automatic `<arg><position>` name is already taken. Specify a name using `--queryArgs` |
| `unable to parse generated query for <name> while building composite query` | The named query could not be combined |
| `missing variable: <name>` (warning) | A declared argument has no value. Supply it with `--variables.<name>`, taking renamed arguments into account. Not reported by `describe` |
| `invalid query for import operation` / `invalid query for export operation` | A composite built with the wrong operation type was used with the command |

## Important Notes

- Use `graphman describe --queries ...` first to see the exact variable names of the composite query
- `--variables` are shared by all the combined queries; per-query values are given through the renamed arguments
- `describe --queries` does not accept wildcards
- A single name in `--queries` is accepted as well, and is wrapped as a composite with one query
- Use `--queries` in place of `--query` (and the deprecated `--using`)

## Related

- [Export Command](Export-Command.md)
- [Import Command](Import-Command.md)
- [Describe Command](Describe-Command.md)
- [Standard Mutations](Standard-Mutations.md)
- [CLI Argument Notation](CLI-Argument-Notation.md)
