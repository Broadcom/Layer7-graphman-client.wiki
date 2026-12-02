# Piping and Standard Input

_@since 2.0.23_

## Overview

Graphman commands can be chained using shell pipes. A command writes its result (a bundle) to the standard output, and the next command reads it from the standard input using `-` as the input file name. For this to work, the log messages must be kept away from the standard output.

```bash
graphman export --gateway dev --options.logSink stderr \
  | graphman slice --input - --sections services --options.logSink stderr \
  | graphman import --input - --gateway prod --options.logSink stderr
```

## Reading from the Standard Input

Use `-` in place of the input file name:

| Command | Parameter |
|---------|-----------|
| [import](Import-Command.md) | `--input -` |
| [slice](Slice-Command.md) | `--input -` |
| [validate](Validate-Command.md) | `--input -` |
| [revise](Revise-Command.md) | `--input -` |
| [renew](Renew-Command.md) | `--input -` |
| [explode](Explode-Command.md) | `--input -` |
| [mappings](Mappings-Command.md) | `--input -` |
| [combine](Combine-Command.md) | `--inputs -` (in place of one of the file names) |
| [diff](Diff-Command.md) | `--input-source -` or `--input-target -` (only one of them) |

The standard input must contain a JSON bundle.

## Keeping the Logs Away from the Output

By default, the log messages (`[info]`, `[warn]`, `[error]`) are written to the standard output, together with the result. When the output is piped to another command, the log lines would corrupt the bundle. There are two ways to handle it:

| Option | Effect |
|--------|--------|
| `--options.logSink stderr` | Sends the log messages to the standard error, leaving the standard output for the result |
| `--options.log nolog` | Switches the logging off completely |

The `logSink` option accepts `stdout` (default) and `stderr`. Any other value is reported as `unsupported log sink`. It can also be configured in the `options` section of `graphman.configuration`, see [Global Options](Global-Options.md).

> [!NOTE]
> Use `--options.logSink stderr` for every command in the pipeline, including the last one when its own output is redirected. Errors are logged through the same sink, so with `stderr` you still see them on the terminal.

## Examples

### Slice and Revise

```bash
graphman slice --input full-bundle.json --sections clusterProperties --options.logSink stderr \
  | graphman revise --input - --options.logSink stderr > revised.json
```

### Export, Slice and Save

```bash
graphman export --gateway dev --options.logSink stderr \
  | graphman slice --input - --sections services policies --options.logSink stderr > services-policies.json
```

### Promote from One Gateway to Another

```bash
graphman export --gateway dev --options.logSink stderr \
  | graphman import --input - --gateway prod --options.logSink stderr
```

### Validate a Bundle Without Saving It

```bash
graphman export --gateway dev --options.logSink stderr | graphman validate --input - 
```

### Combine the Standard Input with a File

```bash
graphman export --gateway dev --options.logSink stderr \
  | graphman combine --inputs - local-overrides.json --options.logSink stderr > combined.json
```

### Feed a Bundle from Another Tool

```bash
cat bundle.json | graphman import --input - --gateway dev
```

### Keep the Logs in a File

```bash
graphman export --gateway dev --options.logSink stderr 2> export.log | graphman slice --input - --sections services --options.logSink stderr
```

## Important Notes

- **The standard input can be read only once.** An operation that reads more than once (e.g., `graphman combine --inputs - -`) fails with `standard input is already consumed, it can be read only once`. For `diff`, only one of the source and the target inputs can be read from the standard input
- **Data must be piped.** When nothing is piped in (for example, when running from a terminal), the command fails with `no data piped to the standard input`
- **The data must be a valid JSON bundle.** Otherwise, the command fails with `standard input is not a valid json bundle, <reason>`
- **Multipart files** (server module files) referenced by a bundle read from the standard input are resolved relative to the current directory, see [Import Command](Import-Command.md)
- The summary printed after `export`, `import` and `renew` operations is a log message, so it follows the log sink
- A blank line may still be written to the standard output after the result, which does not affect the JSON

## Error Handling

| Error | Solution |
|-------|----------|
| `standard input is already consumed, it can be read only once` | Use `-` only once in the command |
| `no data piped to the standard input` | Pipe the bundle into the command, e.g., `cat bundle.json \| graphman ...` |
| `standard input is not a valid json bundle` | Check that the upstream command writes only JSON, i.e., the logs are sent to `stderr` or switched off |
| Bundle in the pipe is corrupted by `[info]` lines | Add `--options.logSink stderr` (or `--options.log nolog`) to the upstream command |

## Related

- [Import Command](Import-Command.md)
- [Export Command](Export-Command.md)
- [Global Options](Global-Options.md)
- [CLI Argument Notation](CLI-Argument-Notation.md)
- [Troubleshooting](Troubleshooting.md)
