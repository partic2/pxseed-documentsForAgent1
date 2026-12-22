# Development Workflow Quick Reference

All commands below are run from the repository root `pxseed/` unless noted otherwise.

## Daily Loop

```sh
# 1. Build (incremental; reads each package's .pxseed.status.json)
node www/noderun.js pxseedBuildScript/build

# 2. Type-check (per package; the build does not type-check)
cd source/partic2/packageManager2
../../../npmdeps/node_modules/.bin/tsc -p tsconfig.json --noEmit
cd -

# 3. Restart the server (modules are cached by workers, so restart after code changes)
node www/noderun.js pxseedServer2023/entry

# 4. Open the launcher URL printed by the server in a browser (includes __pxprpcKey)
```

One-shot scripts (without starting the server):

```sh
node www/noderun.js demo/test          # runs source/demo/test.ts
node www/noderun.js <package>/<path>   # module ID = path relative to source/, without extension
```

## Common Scripts

| Command | Purpose |
| --- | --- |
| `node script/buildEnviron.js` | Prepare the environment (npmdeps, etc.) |
| `node script/buildPackages.js` | Build all packages |
| `node script/buildAndRun.js` | Build and start the server |
| `node script/cleanPackages.js` | Clean build output according to each package's `clean` config |
| `pxseed-cli "<code>"` | Run code in a global environment (`npm i -g @partic2/pxseed-cli`) |

## Creating a New Package

1. Create directory `source/<scope>/<name>/` and write `pxseed.config.json`:

```json
{
  "name": "<scope>/<name>",
  "description": "Short English summary of the package functionality",
  "loaders": [
    { "name": "copyFiles", "include": ["assets/**/*"] },
    { "name": "typescript" }
  ]
}
```

2. Write source code (module ID = path). To provide a browser window, add `webui.tsx` and register it:

```json
"extra": {
  "partic2/packageManager/registry": {
    "webui": { "entry": "<scope>/<name>/webui", "label": "<name>" }
  }
}
```

3. Build, then confirm the package appears in the Web UI (package manager) package list. Local packages under `source/` do not need to be "installed"; they are usable directly after building. Remote packages can be installed through package management (git URL / package name).

4. Window UIs are based on `partic2/pComponentUi` (preact): `openNewWindow(<component/>, { title, icon, layoutHint })`.
   Windows with the same `layoutHint` persist/restore their position and size (implementation in `source/partic2/pComponentUi/workspace.tsx`).

## Server Function + Browser Call (Shortest Path)

```ts
// source/demo2/server.ts — runs in the server worker
export async function hello(name: string) { return 'hi ' + name }

// source/demo2/webui.tsx — browser
import { getPersistentRegistered, importRemoteModule, ServerHostWorker1RpcName } from 'partic2/pxprpcClient/registry'
import { Singleton } from 'partic2/CodeRunner/jsutils2'

let remote = new Singleton<typeof import('./server')>(async () =>
    await importRemoteModule(await (await getPersistentRegistered(ServerHostWorker1RpcName))!.ensureConnected(), 'demo2/server'))

// Usage: await (await remote.get()).hello('pxseed')
```

Conventions: put server logic in `server.ts` / `serverSide.ts`; use `import type` only on the browser side; never modify `partic2/JsNotebook/workerinit.ts`.

## When Persistent Configuration Is Needed

```ts
import { GetPersistentConfig, SavePersistentConfig } from 'partic2/jsutils1/webutils'
let cfg = await GetPersistentConfig(__name__)
cfg.xxx = 1
await SavePersistentConfig(__name__, cfg)
```

On the server it is stored in `www/partic2/nodehelper/data` (kvdb); in the browser it is stored in IndexedDB. To read/write this kvdb from a one-shot Node script, first `import { setupImpl } from 'partic2/nodehelper/kvdb'` and call `setupImpl()`.

## Vendoring npm Libraries

Use `source/partic2/experimentaltool2026/npmpacker/packer/main.js` to bundle a third-party npm library, copy the emitted files into the package's root `vendor/` directory, and include `vendor/**/*` in both the `copyFiles` loader and `clean.include`. See [packaging.md](./packaging.md) for the full CLI/config reference, browser vs Node output details, and known caveats.

## packageManager2 Git Proxy

`partic2/packageManager2/registry.ts` manages the proxy used for git package fetching:

- `getProxyType()` / `setHttpProxyConfig()` / `setWebSocketProxyConfig()` manage the proxy mode and settings.
- `getHttpProxyConfig()` / `getWebSocketProxyConfig()` read current settings.
- `installGitHttpClient()` installs the proxied HTTP client used by the default git client.
- `testHttpProxy(...)` / `testWebSocketProxy(...)` test connectivity to a target host.
- The settings UI is `ProxySettingsFormFields` in `partic2/packageManager2/ui/proxysettings.tsx`; proxy passwords are stored in persistent config (plaintext JSON).

## Troubleshooting Checklist

| Symptom | Check |
| --- | --- |
| Build error | Inspect `currentBuildError` / `lastBuildError` in `www/<package>/.pxseed.status.json` |
| RPC cannot reach new export | Modules are cached by workers — restart the server |
| `Cannot find module` | Check that the module ID matches the path relative to `www/` (without extension) and that the build succeeded |
| Port occupied | Development server defaults to 8088 and automatically tries 8088–8092 |
| Browser still runs old code | Hard refresh (the loader's urlArgs is fixed at `v=0.0.1`, so caches may hit) |
| Type errors pile up | The build is transpile-only; run `tsc --noEmit` per package |
| Blank browser page | Open devtools console; a common cause is pulling node-only modules into the browser |
