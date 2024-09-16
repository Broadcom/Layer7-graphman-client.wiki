Graphman Client introduces few extension points that are open to change. So that, user can extend the existing functionality (especially by loading the third-party modules).
By default, not all the extensions are enabled for use. Needed extensions can be enabled either by configuration file or using `--options.extensions` CLI argument.

For example:
`--options.extensions multiline-text-diff policy-code-validator`

- pre-request
  - enables the extension to modify the graphman service request (http). 
  - commands (like **export**, **import**, **renew**, etc) that require interactions with the graphman service use it.
  - ref: _modules/graphman-extension-pre-request.js_
- post-export
  - enables the extension to act on the exported configuration prior to writing it the console or file. 
  - **export** command uses it.
  - ref: _modules/graphman-extension-post-export.js_
- pre-import
  - enables the extension to act on the input prior to submitting it for import.
  - **import** command uses it.
  - ref: _modules/graphman-extension-pre-import.js_
- multiline-text-diff
  - enables the extension to compute the line level differences for the multiline text.
  - **diff** command uses it.
  - ref: _modules/graphman-extension-multiline-text-diff.js_
  - default implementation uses the [diff](https://www.npmjs.com/package/diff) third-party module. By default, it is not enabled for use. 
  - once enabled, make sure this package is installed, available for use
    - `npm install diff@5.2.0 --global`
- policy-code-validator
  - enables the extensions to compile the json schema that is needed for policy code validation. 
  - **validate** command uses it.
  - ref: _modules/graphman-extension-policy-code-validator.js_
  - default implementation uses the [ajv](https://www.npmjs.com/package/ajv) third-party module. By default, it is not enabled for use.
  - once enabled, make sure this package is installed, available for use
  - `npm install ajv --global`

> [!NOTE]
> When the extensions are customized and configured to load from the home directory, their third-party packages might not get loaded.     
This can be resolved by installing them local to the home directory (i.e., repeat npm-install for the third-party packages without --global option).
