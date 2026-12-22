# Vendoring npm Packages with npmpacker

> Tool source: `source/partic2/experimentaltool2026/npmpacker/packer/` (`pack.ts`, `main.ts`, `pack.config.json`)
> CLI entry: `node source/partic2/experimentaltool2026/npmpacker/packer/main.js`
> Reference consumer: `source/partic2/CommonFileFormatToolkit1/`

`npmpacker` bundles third-party npm packages into pxseed-compatible artifacts so a package can commit them under its own `vendor/` directory and use them both in the browser and in Node without installing them into `npmdeps`.

## Two Output Platforms

| Platform | Format | Use case |
| --- | --- | --- |
| `browser` (default) | AMD modules (`define([...], function(...) {...})`), minified, one entry per requested library plus shared chunks | Loaded by pxseed's AMD loader in both the browser and Node (`www/noderun.js`) |
| `node` | Self-contained CJS bundle with an AMD `define` footer | Server-only libraries that rely on Node builtins / native optional dependencies |

Key behavior:

- **Browser output**:
  - Each library becomes `<moduleName>.js`; `/` in `moduleName` is replaced with `-` (e.g. `@pdf-lib/fontkit` -> `@pdf-lib-fontkit.js`).
  - Shared dependencies of `node_modules` are emitted as extra chunks (`<pkg>.js`, e.g. `pako.js`, `-pdf-lib-standard-fonts.js`) and imported through relative AMD dependencies; **copy all generated `.js` files together** or loading fails.
  - Type declarations are bundled with `rollup-plugin-dts` into `out/types/<moduleName>.d.ts` plus `out/index.d.ts`. These are `.d.ts` files and are not minified.
  - Node builtins / optional peer deps are stubbed only for modules registered in `BROWSER_STUBS` in `pack.ts` (`playwright`, `node:fs`, `node:url` at the time of writing). Other Node-only imports must be avoided or added to `BROWSER_STUBS`.
  - `nodeResolve` prefers `browser`/`module`/`main` fields; CJS packages under `node_modules` are converted by `@rollup/plugin-commonjs`.
  - Unresolved imports fail the build with the importer/exporter in the error message. Builds also print Rollup circular-dependency warnings, which are expected for many libraries.
- **Node output**:
  - One bundle named by `bundleName` (default `bundle`) in `outputDir`, containing all requested libraries re-exported by name.
  - Node builtins and names listed in `external` remain runtime `require(...)` calls; other dependencies are inlined.
  - Types are bundled next to the JS as `<bundleName>.d.ts`.

## CLI Usage

Run the CLI with a working directory containing a `package.json` (a temporary directory is recommended). The packer checks `process.cwd()/node_modules` and runs `npm install --save ...` there for missing libraries, so the project's own `node_modules` is not touched.

```sh
mkdir -p /tmp/vendor-build && cd /tmp/vendor-build
npm init -y

# Browser AMD bundles + types
node /data/sda1/user/Repository/pxseed/source/partic2/experimentaltool2026/npmpacker/packer/main.js \
  --libs fflate,docx \
  --platform browser \
  --out ./out

# Node self-contained bundle
node /data/sda1/user/Repository/pxseed/source/partic2/experimentaltool2026/npmpacker/packer/main.js \
  --libs ssh2 \
  --platform node \
  --name ssh2 \
  --external cpu-features \
  --out ./out-node
```

CLI options (override `pack.config.json`):

| Option | Meaning |
| --- | --- |
| `--config <file>` | Config file path; defaults to `pack.config.json` next to `main.js` |
| `--libs a,b,c` | Comma-separated libraries; supports `pkg@version` |
| `--platform browser\|node` | Output platform, default `browser` |
| `--out <dir>` | Output directory (resolved to an absolute path) |
| `--name <bundleName>` | Node platform bundle file name (without extension) |
| `--external a,b` | Extra packages kept as runtime `require` on the node platform |
| `--no-minify` | Disable terser minification |

## Config File (`pack.config.json`)

```json
{
  "libraries": [
    "fflate",
    { "lib": "@pdf-lib/fontkit", "moduleName": "fontkit" },
    { "lib": "docx@9.7.1" }
  ],
  "outputDir": "./out",
  "platform": "browser",
  "minify": true
}
```

| Field | Description |
| --- | --- |
| `libraries` | Non-empty array of package names (`pkg` or `pkg@version`) or `{ lib, moduleName? }`. `moduleName` controls the AMD entry/module filename and type entry name while `lib` is still what npm installs/resolves |
| `outputDir` | Output directory, default `dist` |
| `platform` | `browser` or `node` |
| `bundleName` | Node platform bundle name, default `bundle` |
| `external` | Extra runtime `require` packages for the node platform |
| `minify` | Whether to minify JS, default `true` |
| `commonChunkName` | Accepted by validation but currently unused; browser chunks are split per `node_modules` package |

Notes:

- If a package has no bundled type declarations, the packer attempts `npm install --no-save @types/<name>`; if that fails it only warns and skips type bundling.
- Do **not** run multiple packer invocations concurrently in the same working directory: npm installs mutate the same `package.json` / `node_modules` and can corrupt each other. Run packs sequentially or use separate working directories.

## Integrating a Vendored Library into a pxseed Package

1. Copy the generated bundle files into the package's root `vendor/` directory so multiple modules in the package can reuse them:
   - Browser: copy every `.js` in `outputDir` (entries and chunks) and the `.d.ts` files (generated `types/*.d.ts` next to the entry `.js`, or under `vendor/types/` with a shim `.d.ts` re-exporting them).
   - Node: copy `<bundleName>.js` and `<bundleName>.d.ts`.
2. Include vendor assets in `pxseed.config.json`:

```json
{
  "loaders": [
    { "name": "copyFiles", "include": ["assets/**/*", "vendor/**/*"] },
    { "name": "typescript" }
  ],
  "clean": {
    "include": ["**/*.js", "assets/**/*", "vendor/**/*"]
  }
}
```

`typescript` skips `.d.ts` files, so `vendor/**/*` copies both JS bundles and declaration files to the output directory.

3. Import by full module ID, e.g.:

```ts
import * as fflate from 'partic2/CommonFileFormatToolkit1/vendor/fflate'
```

The `.d.ts` must sit beside the `.js` and expose the same module name (`vendor/fflate.d.ts` for `vendor/fflate.js`). Internal chunk dependencies are resolved relative to the entry file, so keep all chunks in the same directory tree.

4. Verify after building:
   - `tsc -p tsconfig.json --noEmit` in the package directory.
   - `node www/noderun.js pxseedBuildScript/build` from the repository root.
   - Run a small smoke-test module with `node www/noderun.js <moduleID>` that imports the vendored library and exercises its main APIs. Because the browser bundle is plain AMD, it also runs under the Node loader.

## Known Caveats

- **Generated `.d.ts` may be incomplete for complex packages**: `rollup-plugin-dts` can leave unresolved relative imports (observed with `pdf-lib`). Workaround: copy the package's own declaration tree (e.g. `node_modules/pdf-lib/cjs/**/*.d.ts`) under `vendor/types/<lib>/` and add a shim `vendor/<lib>.d.ts` that re-exports its entry (`export * from './types/<lib>/index'`); patch any bare type imports to relative paths if needed.
- **Packages without types** (e.g. `mammoth`): add a minimal hand-written `<lib>.d.ts` shim next to the vendored `.js` covering the exported functions you wrap.
- **Verify runtime, not just build**: some packages generate multiple chunks or rely on optional browser globals; exercise the main create/parse paths in a smoke test.
- **Vendor directory layout**: keep all third-party libraries in the package-root `vendor/` folder (one subdirectory only when a package emits conflicting chunk names) rather than per-feature subfolders, to keep imports short and reusable.
