# Getting Started

## Index
* [Prerequisites](#prerequisites)

## Prerequisites
To get started with the command line interface, you need to have [node.js](https://nodejs.org/en/about) installed on your system. You can
check that you have node installed by running this command:
```
node -v
```

If node is not already installed on your system, you can download it from https://nodejs.org/en/download/.
Minimum version that is expected to work with is 16.+.

Finally, make sure the gateway that you want to talk to is ready with Graphman internal service published.

## Install the graphman client from registry
- install the client directly from the Broadcom's npm registry
  - `npm install @layer7/graphman --global --registry https://packages.broadcom.com/artifactory/api/npm/layer7-npm`
- in case if you want to install the particular version of client, specify release version.
  - `npm install @layer7/graphman@<some-release-version> --global --registry https://packages.broadcom.com/artifactory/api/npm/layer7-npm`
- verify the installation by running the version command
  - `graphman version`
- choose some directory to keep the custom queries, extensions and configuration files and set the **GRAPHMAN_HOME** environment variable to it.
  - `export GRAPHMAN_HOME=/path/to/layer7-graphman-home`

> [!NOTE] 
> As the module is installed globally, graphman client can be executed from any directory workspace. And, no extension is needed to refer it.

> [!NOTE]
> Please refer the [Previous Releases'](docs/previous-releases.md) page for installing the older clients

## Update the graphman client from registry
- installed client (from Broadcom's registry) can be updated to the latest available.
  - `npm update @layer7/graphman --global --registry https://packages.broadcom.com/artifactory/api/npm/layer7-npm`
- verify the update by running the version command
  - `graphman version`

> [!NOTE]
> npm-update is not applicable if the existing client was not installed from the registry. You must uninstall it and continue installing it from registry.

## Uninstall the graphman client
- starting from 1.3.* releases, client should be uninstalled using npm.
  - `npm uninstall @layer7/graphman --global`
- in particular to the 1.3.00 release, cd to the home directory and run the npm-uninstall command.
  - `npm uninstall @layer7/graphman`
- remove the client's home directory path from the PATH environment variable
- delete the client's home directory itself
  
Then, you may configure one or more gateway profiles (under _gateways_ section) to interact with by editing the _**graphman.configuration**_ file. 
Choose one of the gateway profile as part of _--gateway_ parameter while working with CLI. When this parameter is omitted, it will be defaulted to the **_default_** gateway profile.
```
{
    "gateways": {
        "default": {
            "address": "https://localhost:8443/graphman",
            "username": "admin",
            "password": "7layer",
            "rejectUnauthorized": false,
            "keyFilename": null,  /* key for mTLS based authentication */
            "certFilename": null,  /* cert for mTLS based authentication */
            "passphrase": "7layer",
            "allowMutations": false  /* true to allow mutations */
        }
    },

    "options": {
        "log": "info",
        "policyCodeFormat": "xml",
        "keyFormat": "p12"
    }
}
```
> [!NOTE]
> mTLS based authentication takes the precedence over the password-based authentication.

> [!NOTE]
> In order to protect the gateways from the accidental mutations, by default, mutation based queries are disallowed. You must enable them by setting the _allowMutations_ field of the gateway profile to _true_.
> It is recommended to set this value to false in the profile, and override it from the CLI arguments (`--gateways.<profile>.allowMutations`).
> 
You are now ready to start using Graphman. 

To bundle the entire configuration of the gateway, run the
following command:
```
graphman.sh export --gateway <source-gateway> --using all --output source-bundle.json
```

You can apply this configuration bundle as-is to the target gateway.
```
graphman.sh import --gateway <target-gateway> --input source-bundle.json
```

Congratulations, you just packaged all the configuration from the source gateway, and applied it to the
target gateway.

> [!TIP]
> Running GRAPHMAN with no arguments lists the supported operations and shows how to get started. 
 
You can get more information about every operation by specifying the _--help_ parameter.
```
graphman.sh <operation> --help
```

To know about client itself, now use the _**version**_ operation
```
graphman.sh version
```

> [!WARNING]
> Graphman is still under continuous development to extend its support to the gateway entities. 
> As GraphQL schema is subjected to the frequent modifications, new or modified queries may not be compatible with the older gateways. 
> 

> Supported schema(s) (i.e., version of the Layer7 API Gateway)
- v11.1.1 (default)
- v11.1.00
- v11.0.00-CR03

> Switch to the one of the above supported schemas using CLI argument (`--options.schema <schema>`) 

> Use the older clients (https://github.com/Layer7-Community/graphman-client/releases) to work with the earlier schemas.

