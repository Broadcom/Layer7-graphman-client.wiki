## 'graphman' is not recognized as an internal or external command
Most likely, you might have installed the older client (<=1.3.1) that requires external CLI wrapper for use. Or, client is not installed with `--global` option. 

Usually, npm-install from registry should install the latest available release. We've been working on fixing this sync problem. Till then, please specify the latest available release explicitly to install the client. 

**Example:**

`npm install @layer7/graphman@1.3.8 --global --registry https://packages.broadcom.com/artifactory/api/npm/layer7-npm`


## Validation error of type FieldUndefined: Field 'xxx' in type 'Query' is undefined @ 'yyy'
GraphQL schema mismatch between client and server (targeting gateway) leads to these kind of errors. 

- Make sure, you are connecting to the intended gateway using `--gateway` CLI parameter. 
- And, specify the compatible schema using `--options.schema` CLI parameter. 

Please refer the [Compatibility Matrix](https://github.com/Layer7-Community/graphman-client/wiki#compatibility-matrix) section.


## warn: unknown parameter: xxx
_@since 2.0.23_ The client validates the CLI arguments against the parameters supported by the operation. This warning indicates that the named parameter (e.g., `unknown parameter: options.logsink`) is not recognized by the operation and will be ignored. 

- Check the spelling and the letter case of the parameter. 
- Use `graphman <operation> --help` to see the supported parameters.
- See [CLI Argument Notation](CLI-Argument-Notation.md) for the notation rules.

Parameters under `--variables` are not validated.

## parameter 'xxx' has an invalid value (...); expected type yyy
The value supplied for the parameter does not match the expected type (e.g., `string`, `number`, `boolean`, `array`). The command fails without performing the operation. Correct the value and retry.

A boolean option specified without a value (e.g., `--options.normalize`) gets the warning `parameter 'options.normalize' was specified without a value; defaulting to true`. 

## standard input is already consumed, it can be read only once
The standard input can be consumed only once per command. This error is raised when more than one input is specified as `-` (e.g., `graphman combine --inputs - -`, or `graphman diff --input-source - --input-target -`). Read at most one input from the standard input, and supply the others as files. See [Piping and Standard Input](Piping-and-Standard-Input.md).

## no data piped to the standard input
`-` was specified as an input, but nothing is piped into the command (i.e., the standard input is a terminal). Pipe the data to the command, e.g., `graphman export --query all --gateway dev | graphman slice --input - --sections services`.

## duplicate query name(s) in --queries: xxx
The same name is listed more than once in `--queries`. Each query (or mutation) name can appear only once in a composite. See [Composite Queries](Composite-Queries.md).

## cannot combine query and mutation names in the same composite
`--queries` mixes the query names (e.g., `folders`) with the mutation names (e.g., `setFolders`). Use either the queries with `export`, or the mutations with `import`. 

## conflicting variable declaration for xxx while building composite query
Composite queries with the same argument name but different declarations are disambiguated automatically by suffixing the query's position. The following errors are raised when it is not possible:

- `conflicting variable declaration for <name> while building composite query (see --queryArgs.<position>.<arg>)` - the name given using `--queryArgs.<position>.<arg> <new-name>` clashes with an argument of a different declaration. Choose another name.
- `unable to resolve conflicting variable declaration for <arg> in query '<query>' ...; use --queryArgs.<position>.<arg> <new-name> to disambiguate` - supply a unique name for the argument using `--queryArgs.<position>.<arg> <new-name>`.

See [Composite Queries](Composite-Queries.md).

## either --input or --variables parameter is required
`graphman import` needs the payload, either as a bundle (`--input <file>` or `--input -`) or constructed from the CLI arguments (`--variables.<name> <value>`). See [Import](Import-Command.md).

## warn: --using is deprecated, use --query instead
_@since 2.0.23_ The `--using` parameter of `export` and `import` is deprecated and replaced with `--query`. It still works for now, but switch to `--query` at the earliest.
