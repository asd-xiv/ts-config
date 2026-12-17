---
name: use-asd14-ts-config
description: |
  Sets up TypeScript in a package with @asd14/ts-config: the tsconfig.json and
  .tsconfig/*.json files, the #self imports, and the build, typecheck and test
  scripts. Use when the project's package.json has @asd14/ts-config, when a
  tsconfig.json or a .tsconfig/*.json extends it, or when the User adds
  TypeScript to a package, unless the User chose another shared tsconfig, eg.
  @tsconfig/node22.
metadata:
  version: "0.1.0"
---

`@asd14/ts-config` contains TypeScript configs for code that runs as written,
one per target: `node`, `react` and `ink`, like `@tsconfig/node22`. The targets
set no `include`, `rootDir` or `outDir`: only the package knows where its files
are. The targets set `noEmit`: the build script turns it off.

## Features

<!-- sh41: copied from the features at the top of README.md. Update both
together -->

- `node` for a package on Node 26, `react` for an app a bundler builds, and
  `ink` for a terminal app built with Ink, on Node 26. All 3 extending a common
  set of rules
- Node 26 runs `src/` without a build: `erasableSyntaxOnly` rejects the syntax
  Node cannot strip, eg. an `enum`. `tsc` keeps the syntax as written, so
  `dist/` is `src/` without the types, and the tests run the JS you publish
- The targets turn on `strict` and `noUncheckedIndexedAccess`. `checkJs`
  type-checks the JS files too, eg. `eslint.config.js`

## Node package

<!-- sh41: the README's Quick Start, for the package @acme/todo. Update both
together -->

```sh
npm install --save-dev @asd14/ts-config typescript@^6 @types/node
```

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

```json
// .tsconfig/base.json
{
  "extends": "@asd14/ts-config/targets/node",
  "compilerOptions": {
    "rootDir": "../",
    // Resolves the package's own imports to src/, as package.json maps them
    "customConditions": ["@acme/todo/source"]
  },
  "exclude": ["../node_modules", "../dist", "../coverage"]
}
```

```json
// .tsconfig/code.json
{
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

```json
// .tsconfig/tests.json. other.json is the same, with
// "include": ["../eslint.config.js"] and its own tsBuildInfoFile
{
  "extends": "./base.json",
  "compilerOptions": {
    "tsBuildInfoFile": "../node_modules/.tmp/tsconfig.tests.tsbuildinfo"
  },
  "include": ["../src/**/*.test.ts"]
}
```

```json
// tsconfig.json
{
  "files": [],
  "references": [
    { "path": "./.tsconfig/code.json" },
    { "path": "./.tsconfig/tests.json" },
    { "path": "./.tsconfig/other.json" }
  ]
}
```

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
  },
  "scripts": {
    "clean:dist": "mkdir -p dist && find dist -type f '(' -name '*.js' -o -name '*.js.map' ')' -delete",
    "clean:ts-cache": "rm -f node_modules/.tmp/*.tsbuildinfo",
    "clean:types": "npm run clean:ts-cache && mkdir -p dist && find dist -type f '(' -name '*.d.ts' -o -name '*.d.ts.map' ')' -delete",
    "prebuild": "npm run clean:dist && npm run clean:types",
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

```ts
// src/todos/format-todo.ts
import { parseTodo } from "./parse-todo.ts" // the same folder or below
import { formatDate } from "#self/utils/format-date.ts" // any other folder
```

**Type tests**, with TSTyche:

```sh
npm install --save-dev tstyche
```

```json
// .tsconfig/tstyche.json. List it in the references of tsconfig.json, and
// add "../src/**/*.tst.ts" to the exclude of code.json. TSTyche checks the
// types with it, so the package needs no typecheck:tstyche
{
  "extends": "./base.json",
  "compilerOptions": {
    "tsBuildInfoFile": "../node_modules/.tmp/tsconfig.tstyche.tsbuildinfo"
  },
  "include": ["../src/**/*.tst.ts"]
}
```

```json
{
  "scripts": {
    "type-test": "tstyche"
  }
}
```

## React app

A bundler writes the JS, eg. `@asd14/vblocks`.

```text
app/
├── src/
│   └── index.tsx
├── package.json
└── tsconfig.json
```

```json
// tsconfig.json
{
  "extends": "@asd14/ts-config/targets/react",
  "compilerOptions": {
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.tsbuildinfo",
    // The bundler resolves the alias too
    "paths": { "@self/*": ["./src/*"] }
  },
  "include": ["src"]
}
```

```json
{
  "scripts": {
    "typecheck": "tsc"
  }
}
```

## Ink app

Set it up as a Node package, with the ink target in `.tsconfig/base.json`:

```diff
 {
-  "extends": "@asd14/ts-config/targets/node",
+  "extends": "@asd14/ts-config/targets/ink",
```

```tsx
// src/hello.tsx: no React import, "jsx": "react-jsx" imports react/jsx-runtime
import { Text } from "ink"

const Hello = () => <Text>hi</Text>

export { Hello }
```

## Conventions

- Create a config only when the package has a file for it, because `tsc` fails
  on a config whose `include` matches no file (TS18003)
- Name the condition after the package. Node applies a condition to every
  package it resolves. With a shared name, eg. `source`, Node also resolves each
  dependency that uses `source` to its `src/`, which the dependency does not
  publish
- Pass `--noEmit false` in each script that writes files. Without it, `tsc`
  writes nothing, and still exits 0
- Keep `prebuild`. `tsc` leaves the output of a deleted file in `dist/`, and
  writes nothing into an emptied `dist/` while its cache exists
- Run the scripts, never `tsc` on the root `tsconfig.json`. `"files": []` leaves
  the root config without a file of its own, so `tsc` on it checks nothing
- Write only the syntax Node 26 runs. `tsc` accepts `accessor` and decorators,
  and Node 26 fails on them, in the tests and in `dist/`. `@asd14/eslint-config`
  reports both
- Never use `paths` in a Node package or an Ink app: `tsc` leaves the import as
  written in `dist/`, where Node cannot resolve it. Import through `#self/*`
- On the react target, `tsc` cannot write the JS (TS5096). To write the `.d.ts`,
  pass `--noEmit false` and `--emitDeclarationOnly`

## Index

If you are unsure about a topic, read the docs below that cover it, instead of
answering on a guess.

Paths are relative to the package root: the ts-config repo, or
`node_modules/@asd14/ts-config/` in a project.

- `README.md`
