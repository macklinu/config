---
'@macklinu/oxlint-config': minor
---

Support `@effect/tsgo@0.79.0` alongside the existing Effect toolchain versions. To upgrade the Effect linter, use Oxlint `1.98.0` and `oxlint-tsgolint@7.1.2000` with it.

On the new toolchain, both Effect presets flag `Schema.Struct({})` in AI tool parameters. Use `Tool.EmptyParams` instead. The strict preset also flags `Option.match` calls that can use `Option` predicates or unwrapping helpers directly.
