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

During testing, when the server is managed by the daemon, run `pxseed-cli "exitServer()"` and wait 4 seconds for the daemon to respawn the service; this applies backend code updates without manually restarting the server.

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

## Offline Package Export / Import

Package manager Web UI Export/Import uses a single binary archive (`.pxpack`) for fully offline batch installation.

- Export lets the user select packages; the archive contains the selected package sources, recursive pxseed package dependencies (from `extra["partic2/packageManager/registry"].dependencies`, excluding `npm:` entries), `partic2/prebuiltTypescript5d8` (required to build in the txiki.js runtime), `source/tsconfig.base.json`, and metadata. The repository registry is not included in the archive.
- Format: 8-byte magic `PXSEEDPK`, little-endian uint32 header length, UTF-8 JSON metadata (`format`, `version`, `createdAt`, `packages`, `files`), then raw concatenated file bytes in metadata order (no compression; CPU-friendly).
- Import validates and extracts paths relative to the pxseed root, then builds packages in dependency order via `installLocalPackage(sourceDir, { offline: true })`. `offline` only skips dependency resolution/download (dependencies are expected to be in the archive); the source is still copied to the canonical `source/<pkgname>` directory and built from there. No network or git operations are attempted.
- Repository configuration is stored per scope in `partic2/packageManager/pkgdb` (`scopeRepo:<scope>` keys, enumerated via `PackageDatabases.iterateScopes()`), so export/import do not touch it.
- Backend entry points: `exportPackagesArchive(packageNames?)` and `importPackagesArchive(archive)` in `source/partic2/packageManager/registry.ts`; `exportPackagesArchiveToFile(packageNames, filePath)` and `importPackagesArchiveFromFile(filePath)` access files through `JsEnviron.defaultFileSystem` and require absolute server paths (for example `/D:/path/archive.pxpack`); relative paths are not supported.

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

## Opening a Configured CodeMirror Notebook Workspace

Packages that need an interactive TypeScript notebook should reuse `TsJsCodeMirrorNotebook` instead of the legacy `JsNotebook` workspace. `openNotebookWorkspace` accepts options to customize the workspace directory, window title, directory startup notebook and sample notebook (see `source/partic2/sshclient/index.tsx`):

```ts
import { openNotebookWorkspace } from 'partic2/TsJsCodeMirrorNotebook/notebookWorkspace'
import { path } from 'partic2/jsutils1/webutils'

await openNotebookWorkspace({
    workspaceSubDir: 'sshclient', // subfolder inside the shared workspace, separates modules/purposes
    startupCode: [`await (await import('partic2/sshclient/server')).initNotebookEnviron(_ENV)`],
    sampleCode: [`let s1 = new SshConfig()\n...`]
})
```

- `workspaceDir` defaults to the shared workspace `<wwwroot>/partic2/TsJsCodeMirrorNotebook/data/workspace`; `workspaceSubDir` places `startupCode` (`__nbstartup__.ijsnb`) and the sample notebook in a subfolder so multiple packages/modules share one workspace window and are separated by folders. Opening the workspace again activates the existing shared window and navigates to the requested subfolder.
- Directory-level startup: `startupCode` creates `__nbstartup__.ijsnb` in the workspace directory when it does not exist yet (existing files are never overwritten). Each notebook initializes the TS notebook environment through its own `startupScript`, which defaults to `NotebookInitStartupScript`:
  ```js
  // ----partic2/TsJsCodeMirrorNotebook START----
  await (await import('partic2/TsJsCodeMirrorNotebook/notebookenv')).initNotebookCodeEnv(_ENV)
  // ----partic2/TsJsCodeMirrorNotebook END ----
  ```
  The marker comments (`NotebookInitStartupMarkerStart` / `NotebookInitStartupMarkerEnd`) make the injected block easy to locate, remove or detect.
  `initNotebookCodeEnv` is no longer called from the notebook UI; it runs inside the code context via the injected `startupScript` and then invokes `DirectoryStartupScript` / `loadNotebookStartup(_ENV, './__nbstartup__.ijsnb')` internally. `loadNotebookStartup(_ENV, startupPath?)` resolves relative paths against the current notebook's directory, runs all cells of the startup notebook in order (TS syntax is supported), skips execution when the opened notebook is the startup file itself, runs a file only once per code context (path + mtime), and silently ignores a missing startup file. (`SimpleRepl` injects the same init call into the `startupScript` it passes to `workerinit.initNotebookCodeEnv`.)
- `defaultStartupScript` (and optional `defaultRpc`) is written into newly created `.ijsnb` files and into the auto-generated sample notebook (`sampleFileName`, default `sample.ijsnb`), which is created only when the workspace contains no notebook other than `__nbstartup__.ijsnb` yet and opened automatically unless `openSampleNotebook: false`.
- Notebooks opened from the workspace use `CodeMirrorNotebook` (a subclass of `JsNotebook/notebook.NotebookViewer`), so server-side code can still call `_ENV.jsnotebook.callFunctionInNotebookWebui(...)` to open browser windows.
- To make symbols injected into `_ENV` visible to the notebook's TypeScript language service, register declarations with `addNotebookEnvTypeDecl` from `partic2/TsJsCodeMirrorNotebook/notebookenv` (see `source/partic2/sshclient/server.ts`).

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

## File Viewer Integration (CommonFileFormatToolkit1)

`partic2/CommonFileFormatToolkit1/viewers/index` exports `createToolkitFileHandlers()`, which currently returns viewer handlers for PDF, ZIP archives, and SVG editing. Each handler lazily imports its UI module (`viewers/pdfviewer`, `viewers/zipviewer`, `viewers/svgeditor`) when opened, so registration stays lightweight. The SVG editor provides source editing with line numbers, live preview validation, Ctrl+S save, and revert. The PDF viewer rasterizes pages to PNG images using vendored pdf.js (`vendor/pdfjs/`: `pdf.js`, `pdf.worker.min.js`, `cmaps/`, `standard_fonts/`), with page navigation, fit/zoom, rotation and current-page PNG download. The ZIP viewer supports extracting the whole archive to an editable destination path (default: sibling folder named after the archive) through `extractZipToFileSystem` in `zip/index.ts`, skipping unsafe traversal entries and writing via the handler's `SimpleFileSystem`.

File open methods are registered through a persistent server-side registry in `partic2/packageManager2/fileopenregistry` (stored in kvdb via `GetPersistentConfig`/`SavePersistentConfig`). Each entry stores `id`, `title`, `extension`, `priority`, `module`, optional `exportName`, `enabled`, `source` (`installed`/`manual`), and optional `ownerPackage`. `CommonFileFormatToolkit1` declares an `onInstalled` listener in `pxseed.config.json` pointing to `onToolkitInstalled` in `viewers/index.ts`, which tries to import the registry module and calls `registerPackageFileOpenHandlers` with `getToolkitFileOpenHandlerRegistrations()` (idempotent replacement of entries owned by the package; ignored if packageManager2 is not installed). `packageManager2` declares an `onUninstalled` hook that clears entries owned by uninstalled packages.

`partic2/packageManager2/viewers/index.ts` now only registers built-in handlers. External handlers are synced from the registry by `viewers/externalhandlers.ts` through `importRemoteModule` and wrapped in `RegisteredFileHandler`, which imports the registered module/export only when the file is actually opened (class constructors, handler objects, or zero-arg factories returning a handler are supported). `FileExplorer.openFile` awaits `ensureFileOpenHandlersLoaded(true)` before selecting a handler; `CommonFileFormatToolkit1` is intentionally **not** in packageManager2's `pxseed.config.json` dependencies. Manual registration is exposed by the toolkit's own WebUI (`CommonFileFormatToolkit1/webui.tsx`): it lists the supported formats and their registry status and provides a "Register supported formats" button that calls `registerPackageFileOpenHandlers` via RPC, optionally refreshing packageManager2's runtime handlers immediately.

To add another toolkit-backed viewer, implement a handler class (or factory) with `open(ctx, filePath)`, append it to `createToolkitFileHandlers()`, and add its descriptor (including `module` and `exportName`) to `getToolkitFileOpenHandlerRegistrations()` so the `onInstalled` hook registers it.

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
