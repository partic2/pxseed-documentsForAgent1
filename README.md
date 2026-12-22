# pxseed Quick Reference

> Location: `source/partic2/documentsForAgent1/` · Last reviewed: 2026-12-20 (the source code is authoritative; keep this directory in sync when conventions change)

pxseed is a package manager that uses an AMD loader to unify TypeScript/JavaScript code and assets for both the browser and Node.js (server).
Source code lives in `source/`; build output is the runtime root `www/`.

## One-Minute Quick Reference

| Goal | Command (run from the repository root) |
| --- | --- |
| Build all packages | `node www/noderun.js pxseedBuildScript/build` |
| Start the development server | `node www/noderun.js pxseedServer2023/entry` |
| Build and start together | `node script/buildAndRun.js` |
| Prepare the environment (npmdeps, etc.) | `node script/buildEnviron.js` |
| Build packages only | `node script/buildPackages.js` |
| Run any module | `node www/noderun.js <moduleID>`, e.g. `node www/noderun.js demo/test` |
| Clean build output | `node www/noderun.js pxseedBuildScript/build clean` |
| Type-check a single package | `cd source/demo && ../../npmdeps/node_modules/.bin/tsc -p tsconfig.json --noEmit` |
| Bundle an npm library for vendoring | `node source/partic2/experimentaltool2026/npmpacker/packer/main.js --libs <pkg> --out <dir>` (see [packaging.md](./packaging.md)) |
| Open the Web UI | Use the launcher URL printed by the server, e.g. `http://127.0.0.1:8088/pxseed/www/index.html?__jsentry=...` |

## Documentation Index

| File | Contents |
| --- | --- |
| [structure.md](./structure.md) | Repository/package layout, package catalog, module system (AMD), build artifacts, and module ID rules |
| [package-config.md](./package-config.md) | Complete `pxseed.config.json` fields, built-in loaders, and `extra` hooks |
| [runtime.md](./runtime.md) | Browser/Node dual runtime, pxprpc remote calls, Singleton, persistence, workerinit/serverSide conventions, and common pitfalls |
| [workflow.md](./workflow.md) | Development workflow, steps for adding a package/window, packageManager2 proxy settings, and troubleshooting checklist |
| [packaging.md](./packaging.md) | Bundling and vendoring npm packages with npmpacker: browser AMD vs Node CJS output, CLI/config options, integration into `vendor/`, and caveats |

Every package has its own `pxseed.config.json`; the `description` field contains a concise English summary of that package's functionality.
When looking for an existing implementation, enumerate all `pxseed.config.json` files and search their `description` fields for relevant keywords before writing new code, then inspect the matching package's source.

## Core Mental Model

1. **One package = one directory + `pxseed.config.json`**. The package name is stored in `name` and may be scoped (e.g. `partic2/packageManager2`).
2. **Source path = module ID**: `source/demo/webui.tsx` builds to `www/demo/webui.js`, with module ID `demo/webui`.
3. **The same codebase runs on both ends**: the browser loads files from `www/` by URL, while Node loads them via `www/noderun.js` using the same AMD loader.
4. **The browser is only a shell**: pages connect to server-side workers over pxprpc and call async functions exported by server modules via `importRemoteModule(conn, 'moduleID')`.
5. **The build only transpiles**: type errors do not fail the build, so run `tsc --noEmit` separately.
