# Import Command

## Overview

The `import` command applies Gateway configuration from a bundle file, or from variables supplied on the command line, to a target Gateway using GraphQL mutations. This is the primary method for deploying configuration changes, migrating between environments, or restoring backups.

Besides the `install-bundle` and `delete-bundle` mutation queries, the command can also drive the Gateway's in-built plural mutations (`set<Entities>`, `update<Entities>` and `delete<Entities>`) directly. See [Standard Mutations](Standard-Mutations.md) for details.

## Syntax

```bash
graphman import [--query <mutation>] [--input <input-file>] [--variables.<name> <value>,...]
  [--gateway <name>]
  [--output <output-file>]
  [--options.<name> <value>,...]

graphman import --queries <mutation> <mutation> ... [--queryArgs.<position>.<arg-name> <new-arg-name>,...]
  [--input <input-file>] [--variables.<name> <value>,...]
  [--gateway <name>]
  [--output <output-file>]
  [--options.<name> <value>,...]
```

## Parameters

### Input Parameters

| Parameter | Description |
|-----------|-------------|
| `--input` | Input bundle file containing Gateway configuration. Use `-` to read the bundle from the standard input (see [Piping and Standard Input](Piping-and-Standard-Input.md)) |
| `--variables.<name>` | Variables for the mutation. They can also be used to construct the input payload (objects/arrays) in place of, or alongside, `--input` |

> [!NOTE]
> Either `--input` or `--variables` is required. `--input` is optional when `--variables` is used to construct the payload. When both are specified, `--variables` take precedence over `--input` for any overlapping keys. _@since 2.0.23_

### Optional Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `--query` | Name of the mutation query to use for import. It can be a query from the queries directory (e.g., `install-bundle`, `delete-bundle`) or an in-built plural mutation (e.g., `setFolders`, `updateFolders`, `deleteFolders`). _@since 2.0.23_ | `install-bundle` |
| `--queries` | Two or more mutation names to be combined into a single composite mutation (see [Composite Queries](Composite-Queries.md)). _@since 2.0.23_ | None |
| `--queryArgs.<position>.<arg-name>` | Renames an argument of the mutation at the given 1-based position in `--queries`. _@since 2.0.23_ | None |
| `--using` | **Deprecated**, use `--query` instead. It still works, but emits a warning | `install-bundle` |
| `--input-id-mappings` | File containing GOID/GUID mappings | None |
| `--gateway` | Gateway profile name from configuration | `default` |
| `--output` | Output file to capture mutation results | Standard output (console) |
| `--options.<name>` | Customize import operation (name-value pairs) | See defaults below |

### Options

| Option | Default Value | Description |
|--------|---------------|-------------|
| `bundleDefaultAction` | `null` | Default mapping action for entities |
| `mappings.action` | None | Override the mapping action for any entity |
| `mappings.<entity-type-plural-name>.action` | None | Override the mapping action for the specified class of entities (repeatable) |
| `excludeGoids` | `false` | Exclude GOIDs from entities |
| `activate` | None | Activate newly created policy revisions immediately. When set to `false`, revisions are created without activation |
| `comment` | `null` | Comment to leave on the new policy revisions created by the mutation |
| `forceDelete` | `false` | Force deletion of entities when required |
| `forceAdminPasswordReset` | `false` | Force modifying the admin user's password |
| `replaceAllMatchingCertChain` | `false` | Replace all matching certificate chains for keys when required |
| `overrideReplaceRoleAssignees` | None | When specified, overrides the `replaceRoleAssignees` flag over the role entities |
| `overrideReplaceUserGroupMemberships` | None | When specified, overrides the `replaceMemberships` flag over the user/group entities |
| `migratePolicyRevisions` | None | Migrate the policies and services along with their revisions |
| `useRefGoids` | `false` | _@since 2.0.23_ Identify the entities by GOIDs (instead of the natural keys) in the `delete*` mutations, when the bundle is used as the input |
| `deleteEmptyParentFolders` | None | Delete empty parent folders automatically |
| `logSink` | `stdout` | Directs the log messages to `stdout` or `stderr`. Use `stderr` (or `--options.log nolog`) when piping the output to another command. _@since 2.0.23_ |

Options without a default value are not sent unless you specify them.

## Behavior

### Mutation Selection

- Default mutation is `install-bundle` for creating or updating entities
- Use `delete-bundle` mutation for deleting entities. The client defaults the `bundleDefaultAction` to `DELETE` for it
- Use an in-built plural mutation such as `setFolders`, `updateFolders` or `deleteFolders` to work with a single class of entities, without a hand-authored query file (see [Standard Mutations](Standard-Mutations.md))
- Use `--queries` to combine two or more mutations into a single composite mutation (see [Composite Queries](Composite-Queries.md))
- Only mutations (not queries) are valid for import operations. Mixing query and mutation names in `--queries` is rejected
- `--using` is deprecated in favor of `--query`; when both are specified, `--query` wins

### Constructing the Input Payload

The mutation variables are built from the input bundle (`--input`) and the `--variables` parameters, with `--variables` winning over the bundle for overlapping keys. Dot notation and the `+` array notation are used to build objects and arrays:

```bash
graphman import --query setClusterProperties \
  --variables.clusterProperties.+.name my.prop.one --variables.clusterProperties.value 1 \
  --variables.clusterProperties.+.name my.prop.two --variables.clusterProperties.value 2 \
  --gateway dev
```

See [CLI Argument Notation](CLI-Argument-Notation.md) for the notation rules.

### Mapping Actions

Mapping actions control how entities are processed during import:

| Action | Behavior |
|--------|----------|
| `NEW_OR_UPDATE` | Create new entity or update if exists |
| `NEW_OR_EXISTING` | Create new entity or use existing without updates |
| `ALWAYS_CREATE_NEW` | Always create a new entity (generates new GOID) |
| `DELETE` | Delete the entity from the Gateway |
| `IGNORE` | Skip the entity entirely |

### Safety Features

- The Gateway profile must have `allowMutations: true` configured
- Import operations are rejected if mutations are not explicitly enabled
- This prevents accidental modifications to production environments

## Examples

### Basic Import

Import a bundle to the default Gateway:

```bash
graphman import --input bundle.json --gateway dev
```

### Import with Specific Action

Import with a specific default action:

```bash
graphman import --input bundle.json --gateway prod --options.bundleDefaultAction NEW_OR_UPDATE
```

### Delete Entities

Delete entities from the Gateway using the `delete-bundle` mutation:

```bash
graphman import --query delete-bundle --input entities-to-delete.json --gateway dev
```

> [!NOTE]
> `--using` is deprecated. Earlier examples such as `graphman import --using delete-bundle ...` still work, but print `--using is deprecated, use --query instead`.

### Delete Specific Entities Using Standard Mutations

Delete a folder identified by its path, without preparing a bundle file:

```bash
graphman import --query deleteFolders --variables.folders.+.ref.path /MyFolder --gateway dev
```

_@since 2.0.23_. See [Standard Mutations](Standard-Mutations.md) for more.

### Import Using Variables Only

Create or update cluster properties without an input file:

```bash
graphman import --query setClusterProperties \
  --variables.clusterProperties.+.name my.prop --variables.clusterProperties.value 10 \
  --gateway dev
```

_@since 2.0.23_

### Import from the Standard Input

Read the bundle from the standard input, for example, from another graphman command:

```bash
graphman export --gateway dev --options.logSink stderr | graphman import --input - --gateway prod --options.logSink stderr
```

See [Piping and Standard Input](Piping-and-Standard-Input.md). _@since 2.0.23_

### Import Using a Composite Mutation

Run two mutations in a single round-trip:

```bash
graphman import --gateway dev \
  --queries setKeys setSecrets \
  --input bundle.json
```

See [Composite Queries](Composite-Queries.md). _@since 2.0.23_

### Import with ID Mappings

Import using GOID/GUID mappings from a diff operation:

```bash
graphman import --input bundle.json --input-id-mappings mappings.json --gateway prod
```

### Import with Entity-Level Mappings

Override mapping actions for specific entity types:

```bash
graphman import --input bundle.json --gateway prod \
  --options.mappings.services.action NEW_OR_UPDATE \
  --options.mappings.policies.action ALWAYS_CREATE_NEW
```

### Import Without GOIDs

Import while excluding GOIDs (useful for cross-environment deployment):

```bash
graphman import --input bundle.json --gateway prod --options.excludeGoids true
```

### Import with Policy Activation

Import and immediately activate new policy revisions:

```bash
graphman import --input bundle.json --gateway prod --options.activate true
```

### Import with Comment

Add a comment to policy revisions:

```bash
graphman import --input bundle.json --gateway prod --options.comment "Release v2.0.1"
```

### Force Delete

Force deletion even when dependencies exist:

```bash
graphman import --query delete-bundle --input bundle.json --gateway dev --options.forceDelete true
```

### Import with Certificate Chain Replacement

Replace all matching certificate chains:

```bash
graphman import --input keys-bundle.json --gateway prod --options.replaceAllMatchingCertChain true
```

## Use Cases

### 1. Deploy to Development

Deploy configuration changes to development environment:

```bash
graphman import --input new-features.json --gateway dev --options.bundleDefaultAction NEW_OR_UPDATE
```

### 2. Promote to Production

Promote tested configuration to production:

```bash
graphman import --input release-bundle.json --gateway prod \
  --options.bundleDefaultAction NEW_OR_UPDATE \
  --options.comment "Production Release 2024-12-20"
```

### 3. Restore from Backup

Restore Gateway configuration from backup:

```bash
graphman import --input backup-20241220.json --gateway prod --options.bundleDefaultAction NEW_OR_UPDATE
```

### 4. Cross-Environment Migration

Migrate configuration between environments with ID mappings:

```bash
# First, create diff to get mappings
graphman diff --input-source @source --input-target @target --output diff.json

# Then import with mappings
graphman import --input diff.json --input-id-mappings diff.id-mappings.json --gateway target
```

### 5. Cleanup Unused Entities

Delete obsolete entities from Gateway:

```bash
graphman import --query delete-bundle --input obsolete-entities.json --gateway dev --options.forceDelete true
```

### 6. Policy Revision Migration

Migrate policies with their revision history:

```bash
graphman import --input policies-with-revisions.json --gateway prod \
  --options.migratePolicyRevisions true \
  --options.activate false
```

### 7. Selective Import

Import only specific entity types:

```bash
# First, slice the bundle
graphman slice --input full-bundle.json --sections services policies --output services-policies.json

# Then import
graphman import --input services-policies.json --gateway prod
```

### 8. Targeted Clean-up Without a Bundle

Delete a couple of cluster properties by name:

```bash
graphman import --query deleteClusterProperties \
  --variables.clusterProperties.+.ref.name some.prop \
  --variables.clusterProperties.+.ref.name some.other.prop \
  --gateway dev
```

## Advanced Features

### Mapping Hierarchy

Mappings can be specified at multiple levels (most specific wins):

1. Entity-level mappings in bundle properties
2. Entity-type-level mappings via `--options.mappings.<type>.action`
3. Global mappings via `--options.mappings.action`
4. Bundle default action via `--options.bundleDefaultAction`

### Role and User Group Management

Override role assignee and group membership replacement:

```bash
graphman import --input bundle.json --gateway prod \
  --options.overrideReplaceRoleAssignees true \
  --options.overrideReplaceUserGroupMemberships true
```

### Empty Folder Cleanup

Automatically delete empty parent folders:

```bash
graphman import --query delete-bundle --input entities.json --gateway dev \
  --options.deleteEmptyParentFolders true
```

### Server Module Files

Import bundles with server module files (SMF):

```bash
# Ensure .jar/.aar files are in the same directory as the bundle
graphman import --input bundle-with-smf.json --gateway prod
```

> [!NOTE]
> When the bundle is read from the standard input (`--input -`), the multipart files referenced by the bundle are resolved relative to the current directory.

## Important Notes

- **Mutations Must Be Enabled**: Gateway profile must have `allowMutations: true`
- **Backup First**: Always backup before importing to production
- **Test in Lower Environments**: Test imports in dev/test before production
- **ID Mappings**: Use ID mappings for cross-environment deployments
- **Policy Revisions**: By default, new revisions are activated immediately
- **Dependencies**: Import may fail if dependencies are missing
- **Ordering**: Entity processing order matters for dependencies
- **Rollback**: No automatic rollback; maintain backups for recovery
- **DELETE Action**: Using `bundleDefaultAction DELETE` with any mutation other than `delete-bundle` prints a warning, because an improper order of mutation operations may lead to failures
- **Parameter Validation**: Unknown or mistyped parameters are reported as warnings/errors before the operation runs (see [CLI Argument Notation](CLI-Argument-Notation.md))

## Safety Checklist

Before importing to production:

- [ ] Backup current production configuration
- [ ] Test import in development environment
- [ ] Review mapping actions
- [ ] Verify Gateway profile has `allowMutations: true`
- [ ] Check for dependency conflicts
- [ ] Plan rollback procedure
- [ ] Schedule during maintenance window
- [ ] Notify stakeholders

## Output

The import command outputs the mutation result including:

- Status of each entity (for example `CREATED`, `UPDATED`, `USED_EXISTING`, `DELETED`, `IGNORED`, `NONE` or `ERROR`)
- Detailed status (`detailedStatus`) messages, including the action taken, a description, and the `source` and `target` identifying properties of each entity
- GOIDs of newly created entities
- Warnings and errors encountered

Entries with an empty `status`/`detailedStatus` list are dropped from the result. The result is written to the console, or to the file specified by `--output`.

### Summary

After the mutation completes, a summary of the operation is printed using the log sink (`[info]` level). It includes the operation name, start and end time, duration, total entities and the per-section entity counts of the submitted payload. _@since 2.0.23_

```
[info] summary:
[info]   operation: import
[info]   start time: <timestamp>
[info]   end time: <timestamp>
[info]   duration: <n> ms
[info]   total entities: <n>
[info]   sections:
[info]     <section>: <n>
```

> [!NOTE]
> The summary is a log message, not a part of the result. It is hidden with `--options.log warn` or `--options.log nolog`, and is sent to the standard error with `--options.logSink stderr`.

## Error Handling

Common errors and solutions:

| Error | Solution |
|-------|----------|
| `<name> gateway is not opted for mutations, ignoring the operation` | Set `allowMutations: true` in Gateway profile |
| `either --input or --variables parameter is required` | Provide `--input` and/or `--variables.<name>` |
| `invalid query for import operation` | Ensure using a mutation (not a query) |
| `unrecognized mutation <name>` / `no matching mutation definition available` | The name is neither a query file in the queries directory nor an in-built `set`/`update`/`delete` plural mutation; use `graphman describe` to list the available ones |
| `duplicate query name(s) in --queries: <names>` | Each mutation can be listed only once in `--queries` |
| `cannot combine query and mutation names in the same composite` | Use only mutation names in `--queries` for import |
| `conflicting variable declaration for <name> ... (see --queryArgs...)` | Choose a different name using `--queryArgs.<position>.<arg-name>` |
| `standard input is already consumed, it can be read only once` | Only one input can be read from the standard input |
| `no data piped to the standard input` / `standard input is not a valid json bundle` | Pipe a valid JSON bundle into the command when using `--input -` |
| `unknown parameter: <name>` (warning) | Check the spelling of the parameter, or see `graphman import --help` |
| `parameter '<name>' has an invalid value (...); expected type <type>` | Correct the value type, e.g. `true`/`false` for boolean options |
| `missing variable: <name>` (warning) | Supply the variable using `--variables.<name>` or the input bundle |
| Dependency not found | Import dependencies first or include in bundle |
| Entity already exists | Use appropriate mapping action |
| Force delete required | Add `--options.forceDelete true` |

## Related Commands

- **[export](Export-Command.md)**: Export configuration for import
- **[diff](Diff-Command.md)**: Generate import bundles from differences
- **[mappings](Mappings-Command.md)**: Define mapping instructions
- **[validate](Validate-Command.md)**: Validate bundles before import
- **[describe](Describe-Command.md)**: Preview the mutation that will be generated

## Best Practices

1. **Always test imports in non-production first**
2. **Use version control for bundle files**
3. **Maintain ID mapping files for cross-environment deployments**
4. **Use comments to track changes**: `--options.comment "Ticket-123"`
5. **Exclude GOIDs for portable bundles**: `--options.excludeGoids true`
6. **Use specific mapping actions** instead of relying on defaults
7. **Review output for errors** before considering import successful
8. **Keep backups** of production configuration
9. **Preview generated mutations** with `graphman describe --query <mutation>` before running them

