# @macklinu/oxfmt-config

## 2.1.0

### Minor Changes

- bd7360e: Support Oxfmt 0.85.x alongside 0.84.x. No changes to `oxfmt.config.ts` are needed.

## 2.0.0

### Major Changes

- f826b93: Require Oxfmt 0.84.x and drop support for 0.77 and 0.80. To upgrade, install `oxfmt@^0.84.0` alongside the new preset version. No changes to `oxfmt.config.ts` are needed.

## 1.1.0

### Minor Changes

- 226ec31: The Oxfmt preset now accepts Oxfmt 0.80 and continues to accept 0.77.

  The Oxlint Effect preset now accepts `@effect/tsgo` 0.74.1 alongside 0.67.3. For Oxlint 1.95.0, upgrade `@effect/tsgo` to 0.74.1 and `oxlint-tsgolint` to 7.0.2009 together.

## 1.0.0

### Major Changes

- f76ba20: Add the initial Oxfmt configuration for use from `oxfmt.config.ts`.

  Use single quotes, including JSX attributes, and omit semicolons. Sort imports, `package.json` fields, and Tailwind CSS classes, and ignore `repos/**`. Keep Oxfmt's default `trailingComma: 'all'` and all other defaults.

  Group imports in this order, with blank lines between groups:
  1. Side effects, preserving their original order.
  2. Node.js built-ins.
  3. Packages, including type imports.
  4. Internal aliases, subpath imports, and otherwise unclassified imports.
  5. Relative imports.

  Type imports stay with their source group rather than moving to a separate types-first section. This follows the broad grouping of `simple-import-sort`, not every comparison rule. Oxfmt also recognizes bare built-ins such as `fs`, not only `node:` imports.

  ### Before

  ```ts
  import { Button } from './button'
  import { theme } from '@/theme'
  import type { User } from 'user-kit'
  import { join } from 'node:path'
  import './z-polyfill'
  import { loadUser } from 'user-kit'
  import { readFile } from 'node:fs/promises'
  import { settings } from '../settings'
  import './a-reset.css'
  import { createApp } from 'app-kit'
  import { home } from '.'
  ```

  ### After

  ```ts
  import './z-polyfill'
  import './a-reset.css'

  import { readFile } from 'node:fs/promises'
  import { join } from 'node:path'

  import { createApp } from 'app-kit'
  import type { User } from 'user-kit'
  import { loadUser } from 'user-kit'

  import { theme } from '@/theme'

  import { home } from '.'
  import { settings } from '../settings'
  import { Button } from './button'
  ```
