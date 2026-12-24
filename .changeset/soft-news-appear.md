---
'@macklinu/oxlint-config': minor
---

Support `@effect/tsgo@0.79.0` with Oxlint `1.98.0` and `oxlint-tsgolint@7.1.2000`.

On this toolchain, both Effect presets flag `Schema.Struct({})` in tool parameters. Use `Tool.EmptyParams` instead. The strict preset also flags redundant `Option.match` calls.
