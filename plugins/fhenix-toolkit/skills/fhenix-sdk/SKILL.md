---
name: fhenix-sdk
description: Use when working with @cofhe/sdk in TypeScript — encrypting inputs, managing ACPs (Access Control Permissions), choosing decrypt modes (decryptForView vs decryptForTx), or wiring CoFHE into a Next.js / wagmi / viem dApp. Activates on imports of @cofhe/sdk or its subpaths, on hooks named useCofhe* or useACP*, and on prompts like "encrypt this input" or "set up cofhe in Next.js."
---

# fhenix-sdk — integrate @cofhe/sdk in dApps

You activate when the user is writing TypeScript that uses Fhenix's `@cofhe/sdk` — initializing the client, encrypting inputs, managing ACPs (formerly called permits in `< 0.7`), decrypting handles, or building React/Next.js hooks around any of the above.

## Hard rules — never violate

1. **Encryption is lazy.** SDK keys aren't fetched until the first `client.encryptInputs(...).setConsumingContract(addr).execute()`. Don't await `createCofheClient` for crypto-readiness; only the first `.execute()` triggers the heavy init.

2. **`.connect(publicClient, walletClient)` is mandatory before any `.execute()`.** Without chain context, calls fail with opaque "no chain" errors.

3. **`.setConsumingContract(contractAddress)` is required before `encryptInputs(...).execute()`.** The verifier binds the batch proof to the contract that calls `FHE.asEuint*` / `batchVerifyInputs`. Omitting it is a compile error (`EncryptInputsBuilderUnset` has no `.execute()`).

4. **ACPs are explicit — no auto-creation.** Unlike legacy `cofhejs`, the SDK does NOT auto-generate ACPs. Call `client.acp.getOrCreateSelfACP(...)` before any `decryptForView` or `decryptForTx().withACP()` call. Verify the current signature via `references/lookup-recipes.md`.

5. **ACP expiration is Unix SECONDS, not milliseconds.** `Date.now()` returns ms — divide by 1000.

6. **`decryptForTx(...).withoutACP()` requires on-chain `FHE.allowPublic(ct)`.** Otherwise the threshold network refuses. Pair them.

7. **`encryptInputs` returns `[...hashes, proof]` (`inputs.length + 1` elements).** Pass the `external*` hash(es) and the shared `bytes` proof as separate contract arguments — the legacy `InEuintXX` struct was removed in `0.7` / `1.0`.

8. **SSR-unsafe by default.** In Next.js, wrap the client in a Proxy so it lazy-instantiates only in the browser. See `references/concepts/init-singleton.md`.

9. **`issuer` must equal the connected signer.** Always derive `issuer` from `client.getSnapshot().account` — never hardcode. Hardcoding is the single most common cause of "Invalid issuer signature." See `references/concepts/permit-issuer-gotcha.md`.

10. **`/web` and `/node` are not interchangeable.** Don't alias `web → node` in your bundler — `/web` uses Web Worker + browser storage (`IndexedDB`), while `/node` uses `node-tfhe` + filesystem storage. See `references/concepts/entry-points-web-vs-node.md`.

11. **Declare `@cofhe/abi` explicitly and pin it with `@cofhe/sdk`.** Pin matching `@cofhe/*` versions (e.g. via `pnpm-workspace.yaml` overrides) so transitives can't drift.

12. **Don't externalize `@cofhe/sdk` server-side.** In Next.js use `transpilePackages: ['@cofhe/sdk']`, NOT `serverExternalPackages`. See `references/concepts/bundler-config.md`.

Full rule list: `references/hard-rules.md`.

## The three decryption modes

| Mode | Use when | Returns | Requires on-chain |
|---|---|---|---|
| `decryptForView(ctHash, utype).withACP().execute()` | UI display only | `{ decryptedValue }` | `FHE.allow(ct, user)` + valid ACP |
| `decryptForTx(ctHash).withACP().execute()` | User will call back into a contract that runs `FHE.verifyDecryptResult` | `{ decryptedValue, signature }` | `FHE.allow(ct, user)` + valid ACP |
| `decryptForTx(ctHash).withoutACP().execute()` | Contract called `FHE.allowPublic`; anyone can decrypt | `{ decryptedValue, signature }` | `FHE.allowPublic(ct)` |

Decision tree: `references/decision-trees.md`.

## Default init flow

```typescript
const config = createCofheConfig({ supportedChains: [...] });
const cofheClient = createCofheClient(config);

// in your wallet-ready hook:
await cofheClient.connect(publicClient, walletClient);
```

For SSR / Next.js: wrap `cofheClient` in a Proxy in `services/cofhe-client.ts`. See `references/concepts/init-singleton.md`.

## Default encrypt flow

```typescript
const [hash, proof] = await cofheClient
  .encryptInputs([Encryptable.uint64(secretAmount)])
  .setConsumingContract(contractAddress)
  .execute();

await writeContractAsync({
  address: contractAddress,
  abi,
  functionName: 'submit', // Solidity: function submit(externalEuint64 amount, bytes calldata proof)
  args: [hash, proof],
});
```

## Default ACP flow

The first two positional args are `publicClient` / `walletClient` overrides (`undefined` reuses the connected clients); options is the third:

```typescript
const acp = await cofheClient.acp.getOrCreateSelfACP(
  undefined,
  undefined,
  {
    issuer: address,
    name: `myapp-${gameId}`,                                       // scope per-cycle if state cycles
    expiration: Math.floor(Date.now() / 1000) + 30 * 24 * 3600,    // 30 days, in SECONDS
  }
);

const { decryptedValue } = await cofheClient
  .decryptForView(ctHash, FheTypes.Uint64)
  .withACP()
  .execute();
```

Verify the exact signature against `node_modules/@cofhe/sdk/dist/acps.d.ts` — see `references/lookup-recipes.md`.

## Concepts to read on demand

- `init-singleton.md` — SSR-safe Proxy singleton (Next.js / wagmi).
- `entry-points-web-vs-node.md` — `/web` vs `/node` subpath imports and what each exports.
- `bundler-config.md` — full Next.js `next.config.js` and Vite `vite.config.ts` recipes for the SDK's WASM, top-level await, CJS interop. Includes the Vite blank-page diagnostic checklist.
- `encrypt-input.md` — `Encryptable.uintN`, `.setConsumingContract(...)`, `[...hashes, proof]` batch return shape.
- `decrypt-view-vs-tx.md` — the three modes and their pairings with on-chain `allow*`.
- `permits.md` — the three ACP types (`SelfACP`, `SharingACP`, `RecipientACP`), lifecycle, scoping, expiration, `acpVersion` re-render trick.
- `sharing-permits.md` — issuer/recipient flow for selective disclosure (off-chain export and on-chain `ACPShareRegistry`) with concrete code.
- `permit-issuer-gotcha.md` — "Invalid issuer signature," EOA vs SA, ERC-6492 not-deployed pitfall.
- `permit-dedup.md` — avoiding double wallet popups under React strict mode / concurrent callers.
- `debugging-decryption.md` — diagnostic playbook: client state, `getTaskManagerAddress`, on-chain `isAllowed`, retry, stale-cache.
- `error-handling.md` — typed `CofheError` + `isCofheError`, recoverable vs fatal patterns.
- `hooks-pattern.md` — `useCofhe`, `useACP`, `@cofhe/react` hooks, Zustand integration.

## Looking up @cofhe/sdk API surface

For method signatures, type names, error codes, or version-specific shapes, **never recall — look up**. See `references/lookup-recipes.md` for the canonical commands (prefer the user's installed `node_modules/@cofhe/sdk/dist/*.d.ts` over remote sources).
