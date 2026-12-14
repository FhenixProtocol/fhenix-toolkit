# Hard rules — fhenix-sdk

These rules are timeless across SDK versions. Violating them produces silent failures more often than loud ones.

## Rule 1: Lazy init — keys fetched on first `.execute()`

`createCofheClient(config)` is synchronous; it returns immediately. The heavy work (fetching FHE keys, initializing the TFHE WASM module) happens lazily on the first `await client.<builder>(...).execute()` call — whether that's `encryptInputs`, `decryptForView`, or `decryptForTx`.

**Implication:** don't try to `await createCofheClient` (it isn't async) and don't write loading-spinner code around it. Spin only around the first `.execute()`.

## Rule 2: `.connect(publicClient, walletClient)` is required before any `.execute()`

The client needs chain context. Call `.connect` from a hook that runs after wagmi reports `isConnected`:

```typescript
useEffect(() => {
  if (!isConnected || !publicClient || !walletClient) return;
  cofheClient.connect(publicClient, walletClient);
}, [isConnected, publicClient, walletClient, chainId, address]);
```

Without `.connect`, calls fail with opaque "no chain" errors.

## Rule 3: ACPs are explicit — no auto-creation

Legacy `cofhejs.initialize(...)` auto-generated a self-permit. `@cofhe/sdk` does NOT auto-create ACPs. Call `client.acp.getOrCreateSelfACP(...)` before any decrypt that needs an ACP — see `concepts/permits.md` for the current signature.

## Rule 4: ACP expiration is in Unix SECONDS

`Date.now()` returns milliseconds. The SDK expects seconds. Always divide:

```typescript
expiration: Math.floor(Date.now() / 1000) + 30 * 24 * 3600   // 30 days
```

A wrong unit gives you an instantly-expired ACP and an opaque rejection on the first decrypt call.

## Rule 5: `decryptForTx(...).withoutACP()` requires on-chain `FHE.allowPublic`

The threshold network checks: if no ACP accompanies the decrypt, the handle must be public.

```solidity
// Solidity
FHE.allowPublic(ct);
```

```typescript
// TypeScript
const result = await client.decryptForTx(ctHash).withoutACP().execute();
```

If `allowPublic` is missing, the SDK call fails with `NotPubliclyAllowed` (or a threshold-network rejection).

## Rule 6: SSR-safe singleton via Proxy

In Next.js or any SSR framework, the SDK touches browser globals (`window`, `crypto.subtle`, WASM). Wrap the client in a Proxy so it lazy-initializes only on the client. See `concepts/init-singleton.md`.

## Rule 7: `.setConsumingContract(address)` is mandatory before `encryptInputs(...).execute()`

The verifier binds the batch signature to the contract that calls `FHE.asEuint*` / `batchVerifyInputs`. `encryptInputs(...)` returns `EncryptInputsBuilderUnset`, which has no `.execute()` method until `.setConsumingContract(contractAddress)` is called (JS callers hit `ConsumingContractUninitialized` at runtime). Passing an invalid address throws `ConsumingContractInvalid` before proving starts.

## Rule 8: Encryption batches return `[...hashes, proof]` (`inputs.length + 1` elements)

`encryptInputs([Encryptable.uint64(a), Encryptable.uint16(b)]).setConsumingContract(addr).execute()` returns a tuple of `0x${string}` values: one `external*` hash per input in order, followed by a single trailing batch `proof` signature. Pass the handles and the shared proof to the contract (not the removed `InEuintXX` struct).

## Rule 9: Result shape differs by decrypt mode

- `decryptForView(...).withACP().execute()` returns `{ decryptedValue }` only.
- `decryptForTx(...).execute()` returns `{ decryptedValue, signature }`.

Don't destructure `signature` from a `decryptForView` result — it doesn't exist.

## Rule 10: Errors are typed, not Result-wrapped

`@cofhe/sdk` throws `CofheError` (typed). Catch with `try`/`catch`, not the legacy `Result<T>` tuple pattern. Detect with `isCofheError(error)` and discriminate via `error.code`. See `concepts/error-handling.md`.

## Rule 11: `issuer` must equal the connected signer

A CoFHE ACP is EIP-712 (domain `("ACL", "2")`). The backend recovers the signer from the signature and compares it against the declared `issuer`. Hardcoding `issuer` is the single most common cause of "Invalid issuer signature." Always derive from the client:

```typescript
const issuer = cofheClient.getSnapshot().account;
```

Smart accounts in EIP-1271 mode: the wallet client's `account.address` is the SA, not the underlying EOA. As long as `issuer` comes from `getSnapshot()`, you get the right address automatically. See `concepts/permit-issuer-gotcha.md`.

## Rule 12: `createCofheConfig` is browser-only on `/web` — lazy-init it

`createCofheConfig({...})` from `@cofhe/sdk/web` touches browser-only APIs (`IndexedDB`, `crypto.subtle`). Calling it at module top-level crashes SSR. Wrap in a lazy getter:

```typescript
let cofheConfig: ReturnType<typeof createCofheConfig> | null = null;
function getCofheConfig() {
  if (!cofheConfig) {
    cofheConfig = createCofheConfig({ supportedChains: [...] });
  }
  return cofheConfig;
}
```

Pair with the Proxy singleton for the client itself — see `concepts/init-singleton.md`.

## Rule 13: Don't alias `web → node`

`@cofhe/sdk/web` and `@cofhe/sdk/node` target different runtimes (browser Web Worker + IndexedDB vs `node-tfhe` + filesystem storage). Import each subpath where appropriate — never collapse the two. See `concepts/entry-points-web-vs-node.md`.

## Rule 14: Declare `@cofhe/abi` explicitly; pin it with `@cofhe/sdk`

Add `@cofhe/abi` to your `package.json` explicitly and pin all `@cofhe/*` packages to the same version (e.g. via `pnpm-workspace.yaml` overrides) so transitive installs can't pull a mismatched copy:

```yaml
# pnpm-workspace.yaml
overrides:
  '@cofhe/sdk': <version>
  '@cofhe/abi': <version>
```

## Rule 15: Don't externalize `@cofhe/sdk` server-side

In Next.js, `serverExternalPackages: ['@cofhe/sdk']` tells Node's `require` to handle it — but the CJS build drags in ESM-only `tfhe` and crashes the server. Use `transpilePackages: ['@cofhe/sdk']` instead. See `concepts/bundler-config.md`.
