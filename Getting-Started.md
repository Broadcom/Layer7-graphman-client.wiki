
## Prerequisites
To get started with the command line interface, you need to have [node.js](https://nodejs.org/en/about) installed on your system. You can
check that you have node installed by running this command:
```
node -v
```

If node is not already installed on your system, you can download it from https://nodejs.org/en/download/.
Minimum version that is expected to work with is 16.+.

Finally, make sure the gateway that you want to talk to is ready with Graphman internal service published.

## Install the client from registry
- install the client directly from the Broadcom's npm registry
  - `npm install @layer7/graphman --global --registry https://packages.broadcom.com/artifactory/api/npm/layer7-npm`
- in case if you want to install the particular version of client, specify release version.
  - `npm install @layer7/graphman@<some-release-version> --global --registry https://packages.broadcom.com/artifactory/api/npm/layer7-npm`
- verify the installation by running the version command
  - `graphman version`
- choose some directory to keep the custom queries, extensions and configuration files and set the **GRAPHMAN_HOME** environment variable to it.
  - `export GRAPHMAN_HOME=/path/to/layer7-graphman-home`

> [!NOTE] 
> - As the module is installed globally, graphman client can be executed from any directory workspace. 
> - And, no extension is needed to refer it.

> [!IMPORTANT]
> - Broadcom's NPM registry is protected by the token-based authentication. Refer [Graphman Client Artifacts](https://techdocs.broadcom.com/us/en/ca-enterprise-software/layer7-api-management/overview/apim/downloading-apim-artifacts-from-broadcom-artifactory/graphman-artifacts.html) to learn how to use the registry token to install NPM packages from the Broadcom Artifactory.

> [!IMPORTANT]
> - Latest release available is **2.0.22**
> - Please refer the [Previous Releases](./Previous-Releases) page for installing the legacy clients

> [!IMPORTANT]
> - It is NOT recommended to use this client from the system where the gateway is deployed. Installing the node and its associated components on the system running the gateway would unnecessarily increase the risk of vulnerability.

Here, you may skip to the [Configure Home directory](#configure-home-directory) section.

## Update the client from registry
- installed client (from Broadcom's registry) can be updated to the latest available.
  - `npm update @layer7/graphman --global --registry https://packages.broadcom.com/artifactory/api/npm/layer7-npm`
- verify the update by running the version command
  - `graphman version`

> [!NOTE]
> npm-update is not applicable if the existing client was not installed from the registry. You must uninstall it and continue installing it from registry.

## Uninstall the client
- starting from 1.3.* releases, client should be uninstalled using npm.
  - `npm uninstall @layer7/graphman --global`
- in particular to the 1.3.00 release, cd to the home directory and run the npm-uninstall command.
  - `npm uninstall @layer7/graphman`
- remove the client's home directory path from the PATH environment variable
- delete the client's home directory itself

## Configure home directory
Run the following command to quickly setup the home directory for use
```
graphman config --init-home /path/to/layer7-graphman-home
```

And, set the **GRAPHMAN_HOME** environment variable to your home directory if not done already.

The **graphman.configuration** file from the home directory can be used to configure the client for effective use. 
You may add one or more gateway profiles (under _gateways_ section) to it and refer them by name using _--gateway_ parameter at CLI. When this parameter is omitted, it will be defaulted to the **_default_** gateway profile.

```
{
    "credentials": {
        "default": {
            "username": "admin",
            "password": "<gateway-admin-password>",
            "keyFilename": null,
            "certFilename": null,
            "keyPassphrase": null
        }
    },

    "gateways": {
        "default": {
            "address": "https://localhost:8443/graphman",
            "credential": "default",
            "rejectUnauthorized": true,
            "passphrase": "<gateway-passphrase>",
            "allowMutations": false
        }
    },

    "options": {
        "log": "info",
        "logSink": "stdout",
        "schema": null,
        "excludeDeprecatedFields": true,
        "policyCodeFormat": "xml",
        "keyFormat": "p12",
        "caFilename": null,
        "extensions": [
            "pre-request",
            "post-export",
            "pre-import",
            "post-revise"
        ]
    }
}
```
> [!NOTE]
> mTLS based authentication takes the precedence over the password-based authentication.
>
> There is no default password. Replace the placeholders with your own values. Avoid storing plain-text secrets: use `encoded:` values (see the `config` command), or pass them at run time with `--credentials.<name>.password` _@since 2.0.23_.

> [!NOTE]
> In order to protect the gateways from the accidental mutations, by default, mutation based queries are disallowed. You must enable them by setting the _allowMutations_ field of the gateway profile to _true_.
> It is recommended to set this value to false in the profile, and override it from the CLI arguments (`--gateways.<profile>.allowMutations`).
> Likewise, the credentials can be overridden from the CLI arguments (`--credentials.<name>.<field>`) to avoid storing the secrets in the configuration file, _@since 2.0.23_.
> 

> [!NOTE]
> This configuration format is revised since 2.0.17 release. Still, the latest client honors the old configuration format as it is.

## Now, you are ready to start using it. 

To bundle the entire configuration of the gateway, run the following command:
```
graphman export --gateway <source-gateway> --query all --output source-bundle.json
```

You can apply this configuration bundle as-is to the target gateway.
```
graphman import --gateway <target-gateway> --input source-bundle.json
```

Congratulations, you just packaged all the configuration from the source gateway, and applied it to the target gateway.

_@since 2.0.23_ Commands can also be chained using the pipes. Use `-` as the input to read the bundle from the standard input, and direct the log messages to the standard error so that they do not get mixed with the bundle.
```
graphman export --gateway <source-gateway> --query all --options.logSink stderr | graphman import --gateway <target-gateway> --input -
```
See [Piping and Standard Input](Piping-and-Standard-Input.md) for more details. To create, update or delete the entities without a bundle file, see [Standard Mutations](Standard-Mutations.md).

Run it with no arguments will reveal the supported operations. You can get more information about every operation by specifying the _--help_ parameter.
```
graphman <operation> --help
```

> [!WARNING]
> Graphman is still under continuous development to extend its support to the gateway entities. 
> As GraphQL schema is subjected to the frequent modifications, new or modified queries may not be compatible with the older gateways. 
> 

Supported schema(s) (i.e., version of the Layer7 API Gateway) can be observed from [compatibility-matrix](https://github.com/Layer7-Community/graphman-client/wiki#compatibility-matrix).

You can switch to the one of the supported schemas either by specifying in the graphman.configuration file or using CLI argument (`--options.schema <schema>`) 

