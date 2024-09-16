Client can be configured at global level to deal with certain configuration details. Use the **_options_** section of _graphman.configuration_ file
- **log**: log level for the client. Permitted values are _nolog_, _warn_, _info_, _fine_, _debug_.  
- **policyCodeFormat**: Policy code is now represented in multiple formats (_xml_, _json_, _yaml_). Use this option to choose one of it.
- **keyFormat**: Key data can be managed in both _p12_ and _pem_ formats. Use this option to choose either of the one.

> [!NOTE]
> Global options from the configuration file can be overridden using the CLI argument (`--options.<name> <value>`). 