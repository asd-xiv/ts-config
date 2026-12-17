[![Release](https://github.com/asd-xiv/ts-config/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/asd-xiv/ts-config/actions/workflows/release.yml)
[![npm version](https://img.shields.io/npm/v/@asd14/ts-config.svg)](https://www.npmjs.com/package/@asd14/ts-config)

# @asd14/ts-config

> TypeScript configs for code that runs as written: write the syntax of the Node
> LTS you ship to, and test the code you write.

**🎯 A target per kind of project**\
`node` for a package on Node 26, `react` for an app a bundler builds, and `ink`
for a terminal app built with Ink, on Node 26. All 3 extending a common set of
rules

**🏃 Node runs the source as written**\
Node 26 runs `src/` without a build: `erasableSyntaxOnly` rejects the syntax
Node cannot strip, eg. an `enum`. `tsc` keeps the syntax as written, so `dist/`
is `src/` without the types, and the tests run the JS you publish

**🔒 Strict in TypeScript and in JS files**\
The targets turn on `strict` and `noUncheckedIndexedAccess`. `checkJs`
type-checks the JS files too, eg. `eslint.config.js`

## Table of contents

<!-- vim-markdown-toc GFM -->

- [Install](#install)
- [Quick Start](#quick-start)
- [How to](#how-to)
  - [Import a file from another folder of `src/`](#import-a-file-from-another-folder-of-src)
  - [Add type tests](#add-type-tests)
  - [Set up a React app](#set-up-a-react-app)
  - [Set up an Ink app](#set-up-an-ink-app)
- [Targets](#targets)
  - [Common Configuration](#common-configuration)
  - [Node](#node)
  - [React](#react)
  - [Ink](#ink)
- [License](#license)

<!-- vim-markdown-toc -->

## Install

```sh
npm install --save-dev @asd14/ts-config typescript@^6
npm install --save-dev @types/node   # for the node and ink targets
```

> [!IMPORTANT]\
> The node and ink targets set `"types": ["node"]`, so `tsc` fails without
> `@types/node` (TS2688)

## Quick Start

Pick the target by the kind of project:

| Target  | For                           | Writes the JS                   |
| :------ | :---------------------------- | :------------------------------ |
| `node`  | a package on Node 26          | `tsc`                           |
| `ink`   | a terminal app built with Ink | `tsc`                           |
| `react` | a React app                   | a bundler, eg. `@asd14/vblocks` |

The steps below set up a Node package, `@acme/todo`:

```text
todo/
├── .tsconfig/
│   ├── base.json     # extends a target
│   ├── code.json     # src/ minus the tests, built to dist/
│   ├── tests.json    # the *.test.ts files
│   └── other.json    # the tools' config files, eg. eslint.config.js
├── src/
│   ├── index.test.ts
│   └── index.ts
├── eslint.config.js
├── package.json
└── tsconfig.json     # lists the configs of .tsconfig/, for the editor
```

Create a config only when the package has a file for it, because `tsc` fails on
a config whose `include` matches no file (TS18003).

1. **Extend a target**

   In `.tsconfig/base.json`:

   ```json
   {
     "$schema": "https://json.schemastore.org/tsconfig",
     "extends": "@asd14/ts-config/targets/node",
     "compilerOptions": {
       "rootDir": "../",
       "customConditions": ["@acme/todo/source"]
     },
     "exclude": ["../node_modules", "../dist", "../coverage"]
   }
   ```

   - The targets set no `include`, `rootDir` or `outDir`. Only the package knows
     where its files are
   - `customConditions` makes `tsc` resolve the package's own imports to `src/`,
     through the maps of step 6

   > [!IMPORTANT]\
   > Name the condition after the package. Node applies a condition to every
   > package it resolves. With a shared name, eg. `source`, Node also resolves
   > each dependency that uses `source` to its `src/`, which the dependency does
   > not publish

2. **Build `src/` to `dist/`**

   In `.tsconfig/code.json`:

   ```json
   {
     "$schema": "https://json.schemastore.org/tsconfig",
     "extends": "./base.json",
     "compilerOptions": {
       "rootDir": "../src",
       "outDir": "../dist",
       "tsBuildInfoFile": "../node_modules/.tmp/tsconfig.code.tsbuildinfo"
     },
     "include": ["../src"],
     "exclude": [
       "../src/**/*.test.ts",
       "../node_modules",
       "../dist",
       "../coverage"
     ]
   }
   ```

   - `rootDir` makes `dist/` mirror `src/`: `src/index.ts` becomes
     `dist/index.js`, not `dist/src/index.js`
   - The targets turn on `incremental`. `tsBuildInfoFile` moves its cache out of
     `.tsconfig/`, one file per config
   - `code.json` excludes the tests, or `tsc` would write them to `dist/`

3. **Type-check the tests**

   Create `.tsconfig/tests.json` with the first `*.test.ts`:

   ```json
   {
     "$schema": "https://json.schemastore.org/tsconfig",
     "extends": "./base.json",
     "compilerOptions": {
       "tsBuildInfoFile": "../node_modules/.tmp/tsconfig.tests.tsbuildinfo"
     },
     "include": ["../src/**/*.test.ts"]
   }
   ```

4. **Type-check the tools' config files**

   Create `.tsconfig/other.json` with the first one, eg. `eslint.config.js`:

   ```json
   {
     "$schema": "https://json.schemastore.org/tsconfig",
     "extends": "./base.json",
     "compilerOptions": {
       "tsBuildInfoFile": "../node_modules/.tmp/tsconfig.other.tsbuildinfo"
     },
     "include": ["../eslint.config.js"]
   }
   ```

5. **List the configs for the editor**

   In `tsconfig.json`:

   ```json
   {
     "$schema": "https://json.schemastore.org/tsconfig",
     "files": [],
     "references": [
       { "path": "./.tsconfig/code.json" },
       { "path": "./.tsconfig/tests.json" },
       { "path": "./.tsconfig/other.json" }
     ]
   }
   ```

   - The editor opens each file with the first config in `references` that
     matches it
   - `"files": []` leaves the root config without a file of its own, so `tsc` on
     it checks nothing. Run the scripts of step 7

6. **Map the imports**

   In `package.json`:

   ```json
   {
     "name": "@acme/todo",
     "type": "module",
     "files": ["dist"],
     "imports": {
       "#self/*.ts": {
         "@acme/todo/source": "./src/*.ts",
         "default": "./dist/*.js"
       }
     },
     "exports": {
       ".": {
         "@acme/todo/source": "./src/index.ts",
         "types": "./dist/index.d.ts",
         "default": "./dist/index.js"
       }
     }
   }
   ```

   - The package can import itself by name, eg. `@acme/todo` in an example file
   - The node target needs `"type": "module"`. Under `verbatimModuleSyntax`, a
     CommonJS file cannot use `import` or `export` (TS1295)

7. **Add the scripts**

   In `package.json`:

   ```json
   {
     "scripts": {
       "prebuild": "rm -rf dist node_modules/.tmp/tsconfig.code.tsbuildinfo",
       "build": "tsc --noEmit false --project ./.tsconfig/code.json",
       "typecheck:code": "tsc --project ./.tsconfig/code.json",
       "typecheck:tests": "tsc --project ./.tsconfig/tests.json",
       "typecheck:other": "tsc --project ./.tsconfig/other.json",
       "typecheck": "npm run typecheck:code && npm run typecheck:tests && npm run typecheck:other",
       "test:code": "node --conditions=@acme/todo/source --test 'src/**/*.test.ts'",
       "coverage": "node --conditions=@acme/todo/source --test --experimental-test-coverage --test-coverage-include='src/**' --test-coverage-exclude='src/**/*.test.ts' 'src/**/*.test.ts'"
     }
   }
   ```

   - `build` passes `--noEmit false`, because the targets set `noEmit`. Without
     it, `tsc` writes nothing, and still exits 0
   - `--conditions` does for Node what `customConditions` does for `tsc`
   - `prebuild` deletes `dist/`, because `tsc` never deletes the output of a
     deleted or renamed file
   - `prebuild` deletes the build's cache too, because `tsc` writes nothing into
     an emptied `dist/` while that cache exists

8. **Type-check, test and build**

   ```sh
   npm run typecheck
   npm run test:code
   npm run build
   ls dist
   # => index.d.ts  index.js
   ```

   > [!NOTE]\
   > The targets set `target` to `esnext`, so `tsc` only strips the types. Write
   > only the syntax Node 26 runs: `tsc` accepts `accessor` and decorators, and
   > Node 26 fails on them, in the tests and in `dist/`. `@asd14/eslint-config`
   > reports both in the editor

## How to

### Import a file from another folder of `src/`

Import a file in the same folder or below by a relative path. Import any other
file through `#self/*`, in place of a path with `../`:

```ts
// src/todos/format-todo.ts
import { formatDate } from "#self/utils/format-date.ts"
import { stringifyTodo } from "./stringify-todo.ts"
```

In `dist/`, `tsc` rewrites `./stringify-todo.ts` to `./stringify-todo.js`, and
leaves `#self/utils/format-date.ts` for `imports` to resolve

> [!IMPORTANT]\
> Never use `paths` in a Node package. `tsc` leaves a `paths` import as written
> in `dist/`, and Node cannot resolve it, there or in the tests. The node and
> ink targets reject a `paths` import with a `.ts` extension (TS2877)

### Add type tests

1. **Install TSTyche**

   ```sh
   npm install --save-dev tstyche
   ```

2. **Create `.tsconfig/tstyche.json` with the first `*.tst.ts`**

   ```json
   {
     "$schema": "https://json.schemastore.org/tsconfig",
     "extends": "./base.json",
     "compilerOptions": {
       "tsBuildInfoFile": "../node_modules/.tmp/tsconfig.tstyche.tsbuildinfo"
     },
     "include": ["../src/**/*.tst.ts"]
   }
   ```

3. **Exclude the type tests from `code.json`**

   ```diff
      "exclude": [
        "../src/**/*.test.ts",
   +    "../src/**/*.tst.ts",
        "../node_modules",
        "../dist",
        "../coverage"
      ]
   ```

4. **List `tstyche.json` in `references`**

   ```diff
        { "path": "./.tsconfig/tests.json" },
   -    { "path": "./.tsconfig/other.json" }
   +    { "path": "./.tsconfig/other.json" },
   +    { "path": "./.tsconfig/tstyche.json" }
   ```

5. **Add its script**

   ```json
   {
     "scripts": {
       "type-test": "tstyche"
     }
   }
   ```

   TSTyche type-checks each `*.tst.ts` with `tstyche.json`, so the package needs
   no `typecheck:tstyche`

### Set up a React app

A bundler writes the JS of a React app, eg. `@asd14/vblocks`. In
`tsconfig.json`:

```json
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "extends": "@asd14/ts-config/targets/react",
  "compilerOptions": {
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.tsbuildinfo",
    "paths": { "@self/*": ["./src/*"] }
  },
  "include": ["src"]
}
```

- `tsc` cannot write the JS of a React app (TS5096): the react target turns on
  `allowImportingTsExtensions` without `rewriteRelativeImportExtensions`. To
  write its `.d.ts`, pass `--noEmit false` and `--emitDeclarationOnly`
- A `paths` alias works here, because the bundler resolves it too
- Since 4.2.0, the react target accepts a `paths` import with a `.tsx`
  extension, eg. `@self/pages/box/index.tsx`

### Set up an Ink app

Follow the Quick Start, with the ink target in `.tsconfig/base.json`:

```diff
 {
   "$schema": "https://json.schemastore.org/tsconfig",
-  "extends": "@asd14/ts-config/targets/node",
+  "extends": "@asd14/ts-config/targets/ink",
```

```tsx
// src/hello.tsx
import { Text } from "ink"

const Hello = () => <Text>hi</Text>

export { Hello }
```

```js
// dist/hello.js
import { jsx as _jsx } from "react/jsx-runtime";
import { Text } from "ink";
const Hello = () => _jsx(Text, { children: "hi" });
export { Hello };
```

## Targets

### Common Configuration

```json
// @asd14/ts-config/targets/common.json, which the 3 targets extend
{
  "allowImportingTsExtensions": true,
  "allowJs": true,
  "checkJs": true,
  "declaration": true,
  "erasableSyntaxOnly": true,
  "esModuleInterop": true,
  "forceConsistentCasingInFileNames": true,
  "incremental": true,
  "moduleDetection": "force",
  "noEmit": true,
  "noFallthroughCasesInSwitch": true,
  "noImplicitOverride": true,
  "noImplicitReturns": true,
  "noPropertyAccessFromIndexSignature": true,
  "noUncheckedIndexedAccess": true,
  "noUnusedLocals": true,
  "noUnusedParameters": true,
  "removeComments": false,
  "resolveJsonModule": true,
  "skipDefaultLibCheck": true,
  "skipLibCheck": true,
  "sourceMap": false,
  "strict": true,
  "target": "esnext",
  "verbatimModuleSyntax": true
}
```

### Node

```json
// @asd14/ts-config/targets/node.json
{
  "module": "nodenext",
  "moduleResolution": "nodenext",
  "lib": ["es2025"],
  "rewriteRelativeImportExtensions": true,
  "types": ["node"]
}
```

### React

```json
// @asd14/ts-config/targets/react.json
{
  "module": "esnext",
  "moduleResolution": "bundler",
  "jsx": "react-jsx",
  "lib": ["dom", "dom.iterable", "esnext"]
}
```

### Ink

```json
// @asd14/ts-config/targets/ink.json
{
  "module": "nodenext",
  "moduleResolution": "nodenext",
  "jsx": "react-jsx",
  "lib": ["es2025", "dom"],
  "rewriteRelativeImportExtensions": true,
  "types": ["node"]
}
```

## License

MIT
