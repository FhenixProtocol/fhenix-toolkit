# Entry points — `/web` vs `/node`

## What

`@cofhe/sdk` ships two runtime-specific entry points (`/web` and `/node`), plus specialty subpaths (`/chains`, `/acps`, `/adapters`). `/web` and `/node` are **not** drop-in replacements for each other.

```typescript
// Browser runtime — Web Worker + IndexedDB key storage.
import { createCofheClient, createCofheConfig } from '@cofhe/sdk/web';

// Node.js runtime — node-tfhe + filesystem key storage.
import { createCofheClient, createCofheConfig } from '@cofhe/sdk/node';

// Core values & helpers.
import { Encryptable, FheTypes, getTaskManagerAddress } from '@cofhe/sdk';

// Chains (re-export of common chain configs).
import { baseSepolia } from '@cofhe/sdk/chains';

// ACP types & utilities (formerly `@cofhe/sdk/permits` before 0.7.0).
import { ACPUtils, type ACP, type SelfACP, type SharingACP } from '@cofhe/sdk/acps';
```

Verify the exact export list against the installed types — see `references/lookup-recipes.md`.

## What each entry point exports

| Symbol | `/web` | `/node` |
|---|:-:|:-:|
| `createCofheClient` | ✅ (Web Worker + browser TFHE) | ✅ (`node-tfhe`) |
| `createCofheConfig` | ✅ (`createWebStorage` / IndexedDB) | ✅ (`createNodeStorage` / `~/.cofhesdk`) |
| `client.encryptInputs` / `decryptForView` / `decryptForTx` | ✅ | ✅ |
| `client.acp.*` | ✅ | ✅ |
| `terminateWorker` | ✅ | ❌ |
| `createWebStorage` / `createIndexedDbStorage` | ✅ | ❌ |
| `getTfheThreadPoolStatus` | ✅ | ❌ |

Import `Encryptable`, `FheTypes`, `CofheError`, `CofheErrorCode`, `isCofheError`, and `getTaskManagerAddress` from the root `@cofhe/sdk` entry point.

## The rule

- **Frontend / browser code** → `import { createCofheClient, createCofheConfig } from '@cofhe/sdk/web'`.
- **Server-side / Node.js scripts and backend services** → `import { createCofheClient, createCofheConfig } from '@cofhe/sdk/node'`.
- **Don't alias `web → node`** in your bundler as a workaround for SSR errors. Browser-only helpers (`terminateWorker`, `createWebStorage`, `createIndexedDbStorage`) don't exist on `/node`, and `/node` pulls in `node-tfhe` / `fs`.

If you need both, import each subpath where appropriate — don't try to reach for `/web` from a Node-only file.

## Mismatch symptoms

| Symptom | Likely cause |
|---|---|
| `self is not defined` during SSR | Importing `@cofhe/sdk/web` at module scope from a server-rendered page. Wrap in the Proxy singleton (see `concepts/init-singleton.md`). |
| `Cannot find module '@cofhe/sdk/permits'` | Pre-0.7 subpath removed in 0.7.0. Change to `@cofhe/sdk/acps`. |
| `does not provide an export named 'X'` (Vite) | CJS-interop failure with a transitive dep being served raw. Confirm only `tfhe` is in `optimizeDeps.exclude` — see `concepts/bundler-config.md`. |
| Node API route returns "browser-only" | A route that triggered `/web` code by accident. Audit imports; the route should use `/node`. |

## Gotchas

- **`@cofhe/abi` is a separate package** — install it explicitly in `package.json` and pin all `@cofhe/*` packages to the same version. (See `references/hard-rules.md`.)
- **`@cofhe/sdk/chains`** re-exports chains with extra CoFHE metadata. The `baseSepolia` you get from there is a *different object* from `viem/chains`' `baseSepolia` — they share the chain ID but have different fields. Use whichever the function you're calling expects; never mix.
- **TypeScript `paths` aliases can mask import problems** at compile time. Run the bundle (`next build`, `vite build`) before assuming the imports work everywhere.
