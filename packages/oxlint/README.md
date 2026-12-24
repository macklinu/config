# @macklinu/oxlint-config

My Oxlint presets for TypeScript projects.

## Setup

Requires Oxlint 1.91+, TypeScript 7, and Node 22.18+ (22.x) or 24+.

```sh
pnpm add -D @macklinu/oxlint-config oxlint@^1.91.0 typescript@^7.0.0
```

Create `oxlint.config.ts` and select the layers you need:

```ts
import { compose, node, vitest } from '@macklinu/oxlint-config'

export default compose(node, vitest)
```

`compose()` always includes the base guardrails. Optional layers:

- `node`: Node globals and `node:` imports.
- `react`: browser globals, React, and accessibility rules.
- `vitest`: Vitest rules with explicit imports, not globals.
- `typeAware`: type-aware rules. Install `oxlint-tsgolint` and follow [Oxlint's TypeScript requirements](https://oxc.rs/docs/guide/usage/linter/type-aware.html#typescript-compatibility).
- `effect.recommended` and `effect.strict`: Effect v4 rules, imported separately below.

Run `pnpm exec oxlint` and `pnpm exec tsc --noEmit` separately.

## Effect

Install a [compatible Effect lint toolchain](https://github.com/Effect-TS/tsgo#supported-package-versions):

```sh
pnpm add -D --save-exact @effect/tsgo@0.79.0 oxlint@1.98.0 oxlint-tsgolint@7.1.2000
```

Keep `effect` as an application dependency. Add a preset to `oxlint.config.ts`:

```ts
import { compose } from '@macklinu/oxlint-config'
import { recommended } from '@macklinu/oxlint-config/effect'

export default compose(recommended)
```

Use `recommended` for correctness checks or `strict` to add refactoring and style checks.

Run `pnpm exec effect-tsgo oxlint`. If your editor launches Oxlint directly, follow the [patch setup](https://github.com/Effect-TS/tsgo/blob/main/docs/README.md).
