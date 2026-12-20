# pxseed.config.json

The description file for each package. The type definition is `PxseedConfig` in `source/pxseedBuildScript/buildlib.ts`.

## Basic Structure

```json
{
  "name": "demo",
  "loaders": [
    { "name": "copyFiles", "include": ["assets/**/*"] },
    { "name": "typescript" }
  ],
  "clean": {
    "include": ["**/*.js"],
    "exclude": ["state", "data", "config.json"]
  },
  "description": "Demo and example package...",
  "extra": {
    "partic2/packageManager/registry": {
      "webui": { "entry": "./webui", "label": "demo/webui" }
    }
  }
}
```

| Field | Description |
| --- | --- |
| `name` | Full package name, optionally scoped (`partic2/packageManager2`). Determines the output directory and module ID prefix |
| `loaders` | Build steps executed in order (see below) |
| `clean` | What the `clean` command deletes: globs matched with `include` inside the package output directory, with `exclude` exclusions. The current implementation only reads `include`/`exclude` (`excludeRegexp` used by some configs is not handled yet) |
| `description` | Concise English summary of the package's functionality |
| `extra` | Extension configuration keyed by the handling module name, interpreted by that module (e.g. packageManager) |

## Loaders

### `typescript`

```json
{ "name": "typescript" }
{ "name": "typescript", "include": ["./**/*.ts", "./**/*.tsx"], "createTsConfig": true }
```

- Default include is `./**/*.ts`, `./**/*.tsx`; `.d.ts` and `.d.tsx` are skipped.
- **Only runs `ts.transpile` (AMD / ES2020 / jsx=react for TSX), never type-checks**; type errors can only be found by running `tsc --noEmit` separately. Configs may contain `"transpileOnly": true`, but the built-in loader is transpile-only regardless.
- Incremental: only compiles files whose mtime is newer than the package's `lastSuccessBuildTime`.
- On first build, if the package has no `tsconfig.json` and `createTsConfig` is not disabled, one is generated automatically (paths point to the source root and `../npmdeps/node_modules`, extends root `tsconfig.base.json`).
- Failures are recorded in the status file and `status.currentBuildError`; other files continue compiling.

### `copyFiles`

```json
{ "name": "copyFiles", "include": ["assets/**/*"], "outDir": "${packageOutput}/static" }
```

- Copies incrementally based on mtime; `outDir` defaults to `${packageOutput}`.
- Template variables: `${sourceRoot}`, `${outputRoot}`, `${packageSource}`, `${packageOutput}`.

### `ensure`

```json
{ "name": "ensure", "packages": ["partic2/CodeRunner"] }
```

Before building the current package, ensures these packages are built first (resolves build-order/dependency artifact issues).

### `subpackage`

```json
{ "name": "subpackage", "packages": ["subdir1", "subdir2"] }
```

Treats the specified subdirectories as independent package roots and continues building them recursively (each subdirectory needs its own `pxseed.config.json`).

### Custom loader: `pxseedjs:<module>.<function>`

```json
{ "name": "pxseedjs:partic2/CodeRunner/pxseedLoader.addAsyncHookPxseedLoader" }
```

At build time, dynamically `import(module)` and call `function(dir, loaderConfig, pstat)` for arbitrary build-time processing (e.g. demo registers pxseedLoader async hooks this way). The `include`/`exclude` fields are passed through to the hook in `loaderConfig`.

## extra (consumed by `partic2/packageManager/registry`)

The key of `extra` is the handling module name; currently `partic2/packageManager/registry` is the main consumer:

```json
"extra": {
  "partic2/packageManager/registry": {
    "webui": { "entry": "partic2/packageManager2/webui", "label": "partic2/packageManager2", "icon": "/partic2/pxseedMedia1/icons/server.svg" },
    "dependencies": ["partic2/webMediaUtils1", "partic2/proxyTool1"],
    "repositories": {
      "partic2": ["https://gitee.com/partic/pxseed-${subname}.git", "https://github.com/partic2/pxseed-${subname}.git"]
    }
  }
}
```

| Field | Description |
| --- | --- |
| `webui` | Browser UI entry. `entry` is a module ID (a relative path such as `./webui` is also accepted), `label` is the display name, `icon` is an optional icon |
| `onInstalled` | `{module, func}` callback invoked after installation completes |
| `onServerStartup` | `{module, func}` callback invoked on server startup |
| `onWebuiStartup` | `{module, func}` callback invoked on Web UI startup (browser scope) |
| `dependencies` | Installation dependencies: `partic2/xxx` for pxseed packages, `npm:<pkg>` for npm dependencies (installed as flat AMD bundles at the `www/` root for browser use) |
| `repositories` | Git repository URL templates per scope; `${subname}` is replaced with the second segment of the package name |

> Package name to repository resolution is implemented by `getRepoInfoFromPkgName` in `source/partic2/packageManager/registry.ts`: `partic2/<subname>` maps to e.g. `https://gitee.com/partic/pxseed-<subname>.git`.

## Reference Examples

- Minimal package: [source/pxseedBuildScript/pxseed.config.json](../../pxseedBuildScript/pxseed.config.json)
- With `clean` and webui: [source/pxseedServer2023/pxseed.config.json](../../pxseedServer2023/pxseed.config.json)
- With custom build hook: [source/demo/pxseed.config.json](../pxseed.config.json)
- With npm dependencies/repository templates: [source/partic2/packageManager2/pxseed.config.json](../../partic2/packageManager2/pxseed.config.json)
