Client can be configured at global level to deal with certain configuration details. Use the **_options_** section of _graphman.configuration_ file
- **log**: log level for the client. Permitted values are _nolog_, _warn_, _info_, _fine_, _debug_.  
- **logSink**: _@since 2.0.23_ destination of the log messages. Permitted values are _stdout_ (default) and _stderr_. Use _stderr_ when the command output (e.g., a bundle) is piped to another command, so that the log messages do not get mixed with the output. See [Piping and Standard Input](Piping-and-Standard-Input.md).
- **schema**: version of the GraphQL schema to use (e.g., _v11.2.0_). By default, the latest supported schema is used.
- **excludeDeprecatedFields**: when _true_, deprecated fields of the entities are left out of the generated queries.
- **policyCodeFormat**: Policy code is now represented in multiple formats (_xml_, _json_, _yaml_). Use this option to choose one of it.
- **keyFormat**: Key data can be managed in both _p12_ and _pem_ formats. Use this option to choose either of the one.
- **caFilename**: name of the custom CA certificate file (resolved against the Graphman home directory) to be used for the SSL validation.
- **extensions**: list of the [extensions](Extensions.md) to be enabled.

```json
"options": {
    "log": "info",
    "logSink": "stdout",
    "policyCodeFormat": "xml",
    "keyFormat": "p12"
}
```

> [!NOTE]
> Global options from the configuration file can be overridden using the CLI argument (`--options.<name> <value>`). 
> For example, `graphman export --query all:summary --gateway dev --options.logSink stderr`.

> [!NOTE]
> Any other value for `logSink` is ignored with the warning `unsupported log sink`.
