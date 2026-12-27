# Runtime Model (Browser / Server)

## Dual Environment

The same build output runs in both the browser and Node. Detect the environment as follows:

```ts
// Detect Node
if (globalThis.process?.versions?.node !== undefined) { ... }

// Detect browser (wwwroot is an http(s) URL)
import { getWWWRoot } from 'partic2/jsutils1/webutils'
if (getWWWRoot().startsWith('http')) { ... }
```

- Browser: `www/index.html?__jsentry=<moduleID>` → `pxseedInit.main(entry)` → `require([entry])`; baseUrl is `wwwroot`, and module IDs are paths under `www` without extensions.
- Node: `node www/noderun.js <moduleID>`; `__inited__` exported by `pxseedServer2023/nodeentry` starts the HTTP/WebSocket server and workers (default 8088, tries up to 8092 if occupied).
- **Do not** statically `import` node-only dependencies (`node:fs`, `partic2/tjshelper/*`, `partic2/nodehelper/nodeio`, etc.) at the top level of browser-reachable modules; use `await import(...)` inside functions when needed.

## `__inited__` Convention

A module may export a self-executing initialization Promise that importers can await:

```ts
export let __inited__ = (async () => {
    // module-level async initialization
})()
```

For example, `source/pxseedServer2023/entry.ts` awaits `(await import('./nodeentry')).__inited__`.
Note that `noderun.js` only `require`s the entry and **does not automatically await** the exported `__inited__`, so the entry must wait for it explicitly.

## Browser ↔ Server: pxprpc Remote Modules

The browser calls async functions exported by server modules using the standard pattern (see `source/demo/webui.tsx`):

```ts
import { getPersistentRegistered, importRemoteModule, ServerHostWorker1RpcName } from 'partic2/pxprpcClient/registry'
import { Singleton } from 'partic2/CodeRunner/jsutils2'

let remoteServer = new Singleton<typeof import('./server')>(async () => {
    let conn = await (await getPersistentRegistered(ServerHostWorker1RpcName))!.ensureConnected()
    return await importRemoteModule(conn, 'demo/server')
})

// Call
let server = await remoteServer.get()
await server.tslspReadMessage()
```

Key points:

- Available persistent client names include `ServerHostRpcName` (`'server host'`), `ServerHostWorker1RpcName` (`'server host worker 1'`), plus Worker2/3 (compute), WebWorker1/2, and ServiceWorker; see `source/partic2/pxprpcClient/registry.ts`.
- `importRemoteModule` returns a Proxy: accessing a property or calling it executes the target module's exported function remotely. Arguments and return values are serialized over pxprpc (mostly JSON, also `Uint8Array`; see `echoBytes` in `demo/server.ts`).
- Server module state (module-level variables, Singletons) lives in the worker process, and **each module is loaded only once per process**: after editing and rebuilding, restart the server for changes to take effect.
- On the client side, use `import type` for server modules so server code is not bundled into the browser at runtime.

## Server Code Organization Conventions (this project)

- Put server RPC logic in a dedicated module such as `server.ts` / `serverSide.ts` (see `source/partic2/TsJsCodeMirrorNotebook/serverSide.ts`).
- New notebook-based WebUIs should use `partic2/TsJsCodeMirrorNotebook` (see `openNotebookWorkspace` in `workflow.md`) rather than creating legacy `JsNotebook` workspaces.
- Put directory-level notebook environment setup into the directory's `__nbstartup__.ijsnb` (created via `startupCode`); each notebook's `startupScript` calls `initNotebookCodeEnv(_ENV)`, which initializes the TS notebook environment and then loads `./__nbstartup__.ijsnb`.
- To give notebook cells TypeScript completion for objects injected into `_ENV` by a startup script, call `addNotebookEnvTypeDecl` from `partic2/TsJsCodeMirrorNotebook/notebookenv` (see `initNotebookEnviron` in `source/partic2/sshclient/server.ts`).
- **Do not modify the shared bootstrap `source/partic2/JsNotebook/workerinit.ts`** — it is shared by all notebooks/runtime environments; register runtime capabilities through its exposed registration mechanisms in your own modules.
- Keep heavy operations such as file I/O on the server; the browser only sends RPC requests.

## Singleton and "In-Place Reconfiguration"

`Singleton<T>` from `partic2/CodeRunner/jsutils2` takes `() => Promise<T>`; `get()` initializes lazily and caches the result (including rejections) and has **no reset**.
For hot configuration updates, mutate fields of the cached object in place instead of rebuilding the Singleton. Example: replacing `defaultGitClient.http` in `source/partic2/packageManager2/registry.ts`.

```ts
let client = new Singleton(async () => await createClient())
let c = await client.get()
c.http = otherHttp   // replace in place; no need to rebuild
```

## Persistent Configuration

```ts
import { GetPersistentConfig, SavePersistentConfig } from 'partic2/jsutils1/webutils'

let cfg = await GetPersistentConfig(__name__)   // usually keyed by the current module ID
cfg.someField = 1
await SavePersistentConfig(__name__, cfg)
```

- Server/worker: filesystem kvdb stored under `www/partic2/nodehelper/data`.
- Browser: IndexedDB.
- Values are stored as JSON; sensitive data (e.g. proxy passwords) is stored in plaintext, so use with care.

## Low-Level IO / Networking (as needed)

| Module | Purpose |
| --- | --- |
| `partic2/jsutils1/webutils` | `defaultHttpClient`, `getWWWRoot`, kvStore, persistent config |
| `partic2/CodeRunner/jsutils2` | `Singleton`, `ExtendStreamReader`, `utf8conv`, etc. |
| `partic2/nodehelper/nodeio` | `NodeReadableDataSource` / `NodeWritableDataSink`, TLS streams (Node side) |
| `partic2/tjshelper/httpprot` | `HttpClient` over txiki.js low-level streams (`setConnector` for custom connectors) |
| `partic2/proxyTool1/*` | `ProxyClient` / `HttpProxyClient` (CONNECT) / `createTcpTunnelDirectly` and other proxy tools |

## Common Pitfalls

1. **Restart the server after code changes**: worker processes cache loaded modules; otherwise remote calls fail with "is not callable" or still run old logic. During testing, if the server is managed by the daemon, run `pxseed-cli "exitServer()"` and wait 4 seconds for the daemon to respawn the service to apply backend code updates.
2. **The build does not type-check**: run `tsc -p tsconfig.json --noEmit`, or type errors only surface at runtime.
3. **AMD module IDs must be complete**: `partic2/xxx/yyy`; do not use relative paths across packages (even intra-package relative imports should use module IDs).
4. **Do not import node-only modules at browser top level**; use dynamic import plus environment checks.
5. `noderun.js` sets `NODE_TLS_REJECT_UNAUTHORIZED=0` (a development convenience; do not use in production).
6. The launcher URL in server logs contains `__pxprpcKey`; do not drop that parameter when constructing URLs manually.
