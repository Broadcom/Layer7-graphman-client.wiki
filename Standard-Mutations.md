# Standard Mutations

_@since 2.0.23_

## Overview

Besides the `install-bundle` and `delete-bundle` mutation queries, the [import](Import-Command.md) command can drive the Gateway's in-built plural mutations directly. For every entity type, the Gateway schema exposes three standard mutations:

| Mutation | Purpose | Input type (e.g., folders) |
|----------|---------|----------------------------|
| `set<Entities>` (e.g., `setFolders`) | Create or update entities from their full definitions | `[FolderInput!]!` |
| `update<Entities>` (e.g., `updateFolders`) | Update existing entities, identified by a `ref` or their own identifying fields | `[FolderPartialInput!]!` |
| `delete<Entities>` (e.g., `deleteFolders`) | Delete entities, identified by a `ref` or their own identifying fields | `[FolderPartialInput!]!` |

There is no need to author a query file for them. The client generates the mutation from the schema on the fly when the name passed to `--query` is not found in the queries directory.

> [!NOTE]
> The exact list of mutations depends on the Gateway schema version. Use `graphman describe` to list the `available in-built mutations`.

## Discovering the Mutations

```bash
# list all the available in-built mutations
graphman describe

# find the standard mutations of an entity type
graphman describe --query "*Folders"

# preview the generated mutation
graphman describe --query deleteFolders
```

**Sample Output:**

```
[info] query deleteFolders
mutation deleteFolders($folders: [FolderPartialInput!]!) {
  deleteFolders(input: $folders) {
    detailedStatus {
      action
      status
      description
      source {
        name
        value
      }
      target {
        name
        value
      }
    }
  }
}
# FolderRefInput - identify the existing entity to update/delete by one of:
#   goid: ID
#   path: String
```

## The Generated Mutation

- The mutation has a single variable, named after the plural name of the entity type (e.g., `$folders`, `$clusterProperties`, `$services`, `$keys`, `$policies`). Supply it using `--variables.<plural-name>` (see [CLI Argument Notation](CLI-Argument-Notation.md)). Variables are merged on top of any `--input` bundle, so `--input` is optional
- The mutation selects `detailedStatus` only, so the result is compact: one entry per submitted entity
- For `update` and `delete` mutations, the comment lines at the end of the described mutation list the fields of the reference type (e.g., `FolderRefInput`) that can be used to identify the existing entity

## Identifying Entities (`ref`)

The `update` and `delete` mutations accept partial inputs. An existing entity can be identified in any of the following ways:

| Style | Example (folders) | Meaning |
|-------|-------------------|---------|
| `ref` with `goid` | `--variables.folders.+.ref.goid <goid>` | Identify the entity using its GOID |
| `ref` with natural key | `--variables.folders.+.ref.path /MyFolder` | Identify the entity using its natural key |
| Without `ref` | `--variables.folders.+.path /MyFolder` | The natural key (or `goid`) fields of the input itself identify the entity |

The natural key depends on the entity type, for example:

| Entity type | Natural key fields |
|-------------|--------------------|
| folders | `path` |
| clusterProperties | `name` |
| services | `resolutionPath` and `serviceType` |
| policies | `name` (and `policyType`) |
| keys | `alias` (and `keystoreId`) |

If none of the identifying fields is supplied, the entity is reported with status `ERROR` and a description starting with `At least one identifying field (goid or a natural key) must be supplied for`.

## Examples

All the examples use `--gateway dev`; the profile must have `allowMutations: true`.

### Delete by GOID

```bash
graphman import --query deleteFolders \
  --variables.folders.+.ref.goid 0a1b2c3d4e5f60718293a4b5c6d7e8f9 \
  --gateway dev
```

### Delete by Natural Key

Folders are identified by their paths. The first entry uses `ref`, the second one does not:

```bash
graphman import --query deleteFolders \
  --variables.folders.+.ref.path /GrandParent/Parent \
  --variables.folders.+.path /GrandParent \
  --gateway dev
```

Cluster properties are identified by their names:

```bash
graphman import --query deleteClusterProperties \
  --variables.clusterProperties.+.ref.name some-other-cwp \
  --variables.clusterProperties.+.name some-cwp-by-name \
  --gateway dev
```

### Delete with a Multi-field Natural Key

Services need both the resolution path and the service type. Fields that follow a `+` entry without `+` are added to the same (current) entry:

```bash
graphman import --query deleteServices \
  --variables.services.+.ref.resolutionPath /some-web-api \
  --variables.services.ref.serviceType WEB_API \
  --variables.services.+.resolutionPath /some-web-api-2 \
  --variables.services.serviceType WEB_API \
  --gateway dev
```

Keys use the alias, along with the keystore:

```bash
graphman import --query deleteKeys \
  --variables.keys.+.ref.alias ec-bob \
  --variables.keys.+.alias ec-signer \
  --variables.keys.keystoreId 00000000000000000000000000000002 \
  --gateway dev
```

### Set Entities

Create or update entities using their full definitions:

```bash
graphman import --query setClusterProperties \
  --variables.clusterProperties.+.name my.prop.one --variables.clusterProperties.value 1 \
  --variables.clusterProperties.+.name my.prop.two --variables.clusterProperties.value 2 \
  --gateway dev
```

### Update Entities

```bash
graphman import --query updateClusterProperties \
  --variables.clusterProperties.+.ref.name my.prop.one \
  --variables.clusterProperties.value 10 \
  --gateway dev
```

### Combine Several Mutations

Run multiple standard mutations in a single round-trip, see [Composite Queries](Composite-Queries.md):

```bash
graphman import --queries setFolders deleteKeys \
  --variables.folders.+.path /MyFolder \
  --variables.keys.+.ref.alias old-key \
  --gateway dev
```

## Output

The result lists a `detailedStatus` entry per entity, for example when deleting a folder:

```json
{
  "data": {
    "deleteFolders": {
      "detailedStatus": [
        {
          "action": "DELETE",
          "status": "DELETED",
          "description": null,
          "source": [...],
          "target": [{"name": "goid", "value": "0a1b2c3d4e5f60718293a4b5c6d7e8f9"}]
        }
      ]
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `action` | The mapping action applied, e.g., `DELETE`, `NEW_OR_UPDATE` |
| `status` | Outcome for the entity, e.g., `CREATED`, `UPDATED`, `USED_EXISTING`, `DELETED`, `IGNORED`, `NONE` or `ERROR` |
| `description` | Additional detail, such as the reason for `NONE` or `ERROR` |
| `source` | Identifying properties of the submitted entity |
| `target` | Identifying properties of the entity found or created on the Gateway (e.g., its `goid`) |

Typical outcomes when deleting:

| Situation | `status` | `description` |
|-----------|----------|---------------|
| Entity found and deleted | `DELETED` | |
| Entity not found | `NONE` | `Did not find the entity, ignoring the mutation` |
| No identifying field supplied | `ERROR` | `At least one identifying field (goid or a natural key) must be supplied for ...` |

A summary of the operation is printed after the result, see [Import Command](Import-Command.md#summary).

## Dry-run

The `--options.test` request-level option is passed to the Gateway. In the client's tests, the mutations run with it report `DELETED`, but the entities are still present afterwards, so it behaves as a dry-run. Since it is not a declared option of the `import` command, the client prints an `unknown parameter: options.test` warning.

## Important Notes

- The Gateway profile must have `allowMutations: true`, otherwise the operation is ignored with a warning
- `--query` replaces `--using`. `--using deleteFolders` still works, but prints a deprecation warning
- The mutation name must be a known in-built mutation with an `input` argument; otherwise, the client fails with `unrecognized mutation <name>`
- Only the plural `set`/`update`/`delete` mutations on the bundle entity types are generated this way
- `--options.bundleDefaultAction DELETE` with a mutation other than `delete-bundle` prints a warning about the order of mutation operations
- Variables are type-converted by the client: `true`/`false` become booleans and whole numbers become numbers (see [CLI Argument Notation](CLI-Argument-Notation.md))

## Related

- [Import Command](Import-Command.md)
- [Describe Command](Describe-Command.md)
- [Composite Queries](Composite-Queries.md)
- [CLI Argument Notation](CLI-Argument-Notation.md)
