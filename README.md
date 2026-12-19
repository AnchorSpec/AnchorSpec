# Use OpenSpec (its telemetry can be easily disabled, now)

AnchorSpec is retired and this repository is archived. It was a fork of [OpenSpec](https://github.com/Fission-AI/OpenSpec) with telemetry removed.

To use OpenSpec with telemetry disabled, set this environment variable, for example in your shell profile:

```sh
export OPENSPEC_TELEMETRY=0
npm install -g @fission-ai/openspec@latest
```

See the [OpenSpec docs](https://github.com/Fission-AI/OpenSpec/blob/main/docs/cli.md#environment-variables) for details.

## Coming from AnchorSpec?

Run `npm uninstall -g anchorspec`, rename your project's `anchorspec/` folder to `openspec/`, delete the generated `anchorspec` skills and `ansx` commands, then run `openspec init`.
