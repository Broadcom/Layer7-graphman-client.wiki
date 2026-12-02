# Export Command

## Overview

The `export` command retrieves Gateway configuration using GraphQL queries and saves it as a bundle file. This is the primary method for extracting configuration from a Gateway for backup, migration, or version control purposes.

## Syntax

```bash
graphman export [--query <query>] [--variables.<name> <value>,...] [--gateway <name>]
  [--output <output-file>]
  [--filter.<section>.<field-name> [<matching-criteria>] <field-value>]
  [--options.<name> <value>,...]

graphman export --queries <query> <query> ... [--queryArgs.<position>.<arg-name> <new-arg-name>,...]
  [--variables.<name> <value>,...] [--gateway <name>]
  [--output <output-file>]
  [--options.<name> <value>,...]
```

## Parameters

### Optional Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `--query` | Name of the query to use for export. _@since 2.0.23_ (replaces `--using`) | `all` |
| `--queries` | Two or more query names to be combined into a single composite query and exported in one round-trip (see [Composite Queries](Composite-Queries.md)). _@since 2.0.23_ | None |
| `--queryArgs.<position>.<arg-name>` | Renames an argument of the query at the given 1-based position in `--queries`, either to give it a meaningful name, or to deliberately share an argument used by another query. _@since 2.0.23_ | None |
| `--using` | **Deprecated**, use `--query` instead. It still works, but emits a warning | `all` |
| `--variables.<name>` | Variables for the query (name-value pairs) | None |
| `--gateway` | Gateway profile name from configuration | `default` |
| `--output` | Output file to save the exported bundle | Standard output (console) |
| `--filter.<section>.<field>` | Filter exported entities by field values | None |
| `--options.<name>` | Customize export operation (name-value pairs) | See defaults below |

### Default Options

| Option | Default Value | Description |
|--------|---------------|-------------|
| `bundleDefaultAction` | `NEW_OR_UPDATE` | Default mapping action for entities |
| `excludeDependencies` | `false` | Exclude dependency entities |
| `excludeGoids` | `false` | Exclude GOIDs from entities |
| `includePolicyRevisions` | `false` | Include policy revision history (never included for the policy dependencies) |

### Additional Options

| Option | Description |
|--------|-------------|
| `includeMultipartFields` | Include multipart fields (`filePartName`) so that server module files are fully exported |
| `excludeRolesIfRequired` | Exclude roles with no user and group assignees |
| `logSink` | Directs the log messages to `stdout` (default) or `stderr`. Use `stderr` (or `--options.log nolog`) when piping the output to another command. _@since 2.0.23_ |

## Behavior

### Query Selection

- If no query is specified, the `all` query is used to export all Gateway entities
- Custom queries can be specified to export specific entity types
- The client attempts to generate queries dynamically if they don't exist
- Only queries (not mutations) are valid for export operations
- `--using` is deprecated in favor of `--query`. When both are specified, `--query` wins
- The query name of a standard query may carry modes and fields, `<query>[:<modes>[:<fields>]]` (e.g., `policies:summary`, `policies:full,revisions:-folderPath`). The `revisions` mode includes the policy revisions and, from the schema v11.2.2, selects them inline, e.g., `policies:revisions[0;-1]` (`0` for the active, `-1` for the latest revision). See [Command Reference](Command-Reference.md#query-suffix-modes-and-fields-since-2023). _@since 2.0.23_
- `--queries` combines two or more queries into one composite query. Colliding argument names are renamed automatically by appending the 1-based position of the query (e.g., `$name` and `$name2`), see [Composite Queries](Composite-Queries.md)

### Summary

After a successful export, a summary of the operation is printed using the log sink (`[info]` level): operation name, start and end time, duration, total entities, and the per-section entity counts. It is hidden with `--options.log warn` or `nolog`, and is sent to the standard error with `--options.logSink stderr`. _@since 2.0.23_

### Filtering

Filters can only be applied at section level:

- **Section-level filters**: Apply to specific entity types (e.g., `--filter.services.name`)
- When matching criteria is omitted, it will be defaulted to equals (i.e., _**eq**_)
- Multiple filters are combined with AND logic

### Supported Matching Criteria

| Criteria | Description | Example |
|----------|-------------|---------|
| `eq` | Exact match (default) | `--filter.services.name MyService` or `--filter.services.name eq MyService` |
| `neq` | Not equals | `--filter.services.enabled neq false` |
| `regex` | Regular expression | `--filter.services.name regex ^API.*` |
| `gt` | Greater than | `--filter.policies.version gt 5` |
| `lt` | Less than | `--filter.policies.version lt 10` |
| `gte` | Greater than or equals | `--filter.services.version gte 1` |
| `lte` | Less than or equals | `--filter.services.version lte 5` |

## Examples

### Basic Export

Export all Gateway configuration:

```bash
graphman export --gateway prod --output prod-config.json
```

### Export Specific Entity Types

Export only services:

```bash
graphman export --query services --gateway prod --output services.json
```

### Export by Name

Export a specific service by name:

```bash
graphman export --query serviceByName --variables.name "My API Service" --gateway prod --output my-api.json
```

### Export with Filters

Export services in a specific folder:

```bash
graphman export --query services --filter.services.folderPath /APIs/External --gateway prod --output external-apis.json
```

Export services matching a name pattern:

```bash
graphman export --query services --filter.services.name regex "^Customer.*" --gateway prod --output customer-services.json
```

### Export with Policy Revisions

Include policy revision history:

```bash
graphman export --query all --options.includePolicyRevisions true --gateway prod --output full-backup.json
```

### Export Without Dependencies

Export only primary entities, excluding dependencies:

```bash
graphman export --query services --options.excludeDependencies true --gateway prod --output services-only.json
```

### Export Without GOIDs

Export configuration without Gateway Object IDs:

```bash
graphman export --query all --options.excludeGoids true --gateway prod --output portable-config.json
```

### Export Encapsulated Assertion

Export an encapsulated assertion with its backing policy:

```bash
graphman export --query encass --variables.name "MyEncass" --gateway prod --output encass.json
```

## Use Cases

### 1. Configuration Backup

Create a complete backup of Gateway configuration:

```bash
graphman export --gateway prod --output backups/prod-backup-$(date +%Y%m%d).json
```

### 2. Environment Migration

Export configuration for migration to another environment:

```bash
graphman export --query all --options.excludeGoids true --gateway dev --output migration-bundle.json
```

### 3. Selective Export

Export only specific services for deployment:

```bash
graphman export --query services --filter.services.folderPath /Release/v2.0 --gateway dev --output release-v2.0.json
```

### 4. Version Control

Export configuration for version control:

```bash
graphman export --gateway dev --output repo/gateway-config.json
git add repo/gateway-config.json
git commit -m "Updated gateway configuration"
```

### 5. Configuration Analysis

Export and analyze Gateway configuration:

```bash
graphman export --gateway prod --output analysis/prod-config.json
# Analyze the JSON file with other tools
```

### 6. Disaster Recovery

Regular automated exports for disaster recovery:

```bash
#!/bin/bash
DATE=$(date +%Y%m%d-%H%M%S)
graphman export --gateway prod --output dr-backups/prod-$DATE.json
```

## Advanced Features

### Multiple Variable Parameters

Pass multiple variables to a query:

```bash
graphman export --query customQuery \
  --variables.name "MyService" \
  --variables.enabled true \
  --variables.folderPath "/APIs" \
  --gateway prod --output result.json
```

### Complex Filtering

Combine multiple filters:

```bash
graphman export --query services \
  --filter.services.enabled true \
  --filter.services.folderPath regex "^/Production" \
  --gateway prod --output prod-enabled-services.json
```

### Server Module Files

Export services with server module files:

```bash
graphman export --query services \
  --options.includeMultipartFields true \
  --gateway prod --output services-with-modules.json
```

### Composite Query

Export cluster properties (summary fields) and system information in a single round-trip:

```bash
graphman export --queries clusterProperties:summary sysinfo --gateway prod --output combined.json
```

Export a policy and a secret that are both looked up by `name`. The second `$name` is renamed to `$name2` automatically:

```bash
graphman export --queries policyByName secretByName \
  --variables.name my-policy \
  --variables.name2 my-secret \
  --gateway prod --output result.json
```

Give the second argument a meaningful name instead:

```bash
graphman export --queries policyByName secretByName \
  --queryArgs.2.name secretName \
  --variables.name my-policy \
  --variables.secretName my-secret \
  --gateway prod --output result.json
```

Preview the composite query first using `graphman describe --queries policyByName secretByName` (see [Describe Command](Describe-Command.md)).

### Piping the Export

Keep the logs away from the standard output so that the bundle can be piped to another graphman command:

```bash
graphman export --gateway dev --options.logSink stderr | graphman slice --input - --sections services --options.logSink stderr
```

See [Piping and Standard Input](Piping-and-Standard-Input.md).

### Roles Without Assignees

Exclude the roles with no user and group assignees:

```bash
graphman export --gateway prod --options.excludeRolesIfRequired true --output config.json
```

## Important Notes

- The Gateway must be accessible and the profile must be configured in `graphman.configuration`
- Export operations are read-only and do not modify the Gateway
- Large exports may take time depending on the Gateway size and network speed
- Exported bundles are in JSON format
- Policy revisions can significantly increase bundle size
- GOIDs are environment-specific; exclude them for portable bundles
- Filters are applied after data is retrieved from the Gateway

## Error Handling

Common errors and solutions:

| Error | Solution |
|-------|----------|
| Gateway details are missing | Configure the Gateway profile in `graphman.configuration` |
| Invalid query for export | Ensure the query starts with `query` (not `mutation`) |
| Connection timeout | Check Gateway accessibility and network connectivity |
| Query not found | Use `describe` command to list available queries |
| `duplicate query name(s) in --queries: <names>` | List each query only once in `--queries` |
| `cannot combine query and mutation names in the same composite` | Use only query names in `--queries` for export |
| `conflicting variable declaration for <name> ... (see --queryArgs...)` | Choose a different name using `--queryArgs.<position>.<arg-name>` |
| `missing variable: <name>` (warning) | Supply the variable using `--variables.<name>` (mind the renamed `<name><position>` arguments of composite queries) |
| `unknown parameter: <name>` (warning) | Check the spelling of the parameter, or see `graphman export --help` |
| `--using is deprecated, use --query instead` (warning) | Replace `--using` with `--query` |

## Related Commands

- **[import](Import-Command.md)**: Import exported bundles to a Gateway
- **[describe](Describe-Command.md)**: List and describe available queries
- **[diff](Diff-Command.md)**: Compare exported bundles
- **[filter](Slice-Command.md)**: Further filter exported bundles

## Performance Tips

1. Use specific queries instead of `all` when possible
2. Use `excludeDependencies` to reduce bundle size
3. Avoid `includePolicyRevisions` unless necessary
4. Use filters to limit the scope of export
5. Export during off-peak hours for large configurations


