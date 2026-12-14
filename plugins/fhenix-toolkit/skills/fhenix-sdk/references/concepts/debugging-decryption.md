# Debugging decryption — when `decryptForView` / `decryptForTx` fails

## What

A failing decrypt almost always falls into one of three buckets:

1. **ACL mismatch** — the contract never `FHE.allow`'d the issuer for this handle, or the on-chain `allow*` doesn't match the SDK call's pairing.
2. **ACP problem** — wrong issuer, expired, revoked, out of scope, missing, or stuck-bad.
3. **Transient network state** — coprocessor lag (`CtNotFound`), threshold network busy, RPC flake.

This file is the diagnostic playbook. Work top-down: log state, check ACP status and the on-chain ACL directly, then layer retries.

## Step 1 — log the client state

```typescript
const snap = cofheClient.getSnapshot();
console.log('account (ACL key):       ', snap.account);
console.log('walletClient.account:    ', snap.walletClient?.account);
console.log('chainId:                 ', snap.chainId);
console.log('active ACP hash:         ', cofheClient.acp.getActiveACPHash());
console.log('active ACP:              ', cofheClient.acp.getActiveACP());
console.log('handle being decrypted:  ', handle.toString());
console.log('utype passed to SDK:     ', utype);
```

What to look for:
- `snap.account` should equal the ACP's `issuer`. Mismatch → see `concepts/permit-issuer-gotcha.md`.
- `snap.walletClient?.account` should equal `snap.account`. Mismatch → wallet client wasn't reconnected after a signer-mode change.
- `chainId` should match the chain where the handle was created. Cross-chain handles aren't valid.

## Step 2 — query ACP status and the on-chain ACL directly

The SDK (`@cofhe/sdk` ≥ 0.8) exposes `client.acp.checkAccess(acp, handle)` which returns an on-chain status (`valid`, `expired`, `revoked`, `allowed`, `out-of-scope`, `issuer-not-allowed`, or invalid signature) without reverting. You can also query the ACL contract directly after resolving the TaskManager via `getTaskManagerAddress(publicClient)` (note: `TASK_MANAGER_ADDRESS` was removed in `0.8.0`):

```typescript
import { getTaskManagerAddress } from '@cofhe/sdk';

// 1. Resolve the TaskManager from CoFHEAddressBook, then read its ACL address
const taskManagerAddress = await getTaskManagerAddress(publicClient);
const acl = await publicClient.readContract({
  address: taskManagerAddress,
  abi: [{
    name: 'acl', type: 'function', inputs: [],
    outputs: [{ type: 'address' }], stateMutability: 'view',
  }],
  functionName: 'acl',
});

// 2. Check if the issuer has access to this handle
const isAllowed = await publicClient.readContract({
  address: acl,
  abi: [{
    name: 'isAllowed', type: 'function',
    inputs: [
      { name: 'handle', type: 'uint256' },
      { name: 'account', type: 'address' },
    ],
    outputs: [{ type: 'bool' }],
    stateMutability: 'view',
  }],
  functionName: 'isAllowed',
  args: [BigInt(handle), acp.issuer],
});

console.log('on-chain isAllowed:', isAllowed);
```

If `isAllowed` is `false`, decryption will fail no matter what the signature says — the contract that created the handle never granted the issuer access. The on-chain side needs `FHE.allow(ct, issuer)`. See the fhenix-contracts skill — specifically `fhenix-contracts/references/concepts/allow-cascade.md` for the per-op rule and `fhenix-contracts/references/concepts/handle-lifecycle-backfill.md` for the multi-write-path case.

Never hardcode `TASK_MANAGER_ADDRESS` (removed in `@cofhe/sdk` 0.8.0) — always resolve via `getTaskManagerAddress(publicClient)` (or `useCofheTaskManagerAddress()` in `@cofhe/react`).

## Step 3 — verify the pairing

| Off-chain call | Required on-chain `allow*` |
|---|---|
| `decryptForView(...).withACP().execute()` | `FHE.allow(ct, user)` + valid ACP |
| `decryptForTx(...).withACP().execute()` | `FHE.allow(ct, user)` |
| `decryptForTx(...).withoutACP().execute()` | `FHE.allowPublic(ct)` |

Mismatched pairing produces a threshold-network rejection (`ACPDenied` / `NotPubliclyAllowed`). See `concepts/decrypt-view-vs-tx.md`.

## Step 4 — retry on transient failures

Coprocessor lag is real. A handle freshly written may not be decryptable for a second or two. Retry with backoff:

```typescript
async function decryptWithRetry<T>(
  handle: bigint,
  type: FheTypes,
  maxRetries = 3,
): Promise<T> {
  for (let i = 0; i < maxRetries; i++) {
    try {
      await ensureACP();
      const { decryptedValue } = await cofheClient
        .decryptForView(handle, type)
        .withACP()
        .execute();
      if (decryptedValue !== undefined) return decryptedValue as T;
    } catch (err) {
      if (i === maxRetries - 1) throw err;
      await new Promise((r) => setTimeout(r, 2000 * (i + 1)));
    }
  }
  throw new Error('Decryption failed after retries');
}
```

Tune `maxRetries` and the backoff multiplier for the chain. Base Sepolia at quiet times resolves in ~1 second; busy times can stretch to 5-10. Don't retry forever — surface a user-visible error after 3-4 attempts so they can refresh.

## Step 5 — handle-keyed cache for stale detection

Decrypted plaintext is only valid as long as the on-chain handle is unchanged. Cache `(handle, plaintext)` together; on every load, fetch the current handle and only re-decrypt on mismatch:

```typescript
type Cached = { handle: string; value: string };
const cache: Cached | null = readCache(userKey, contractAddress, recordId);
const currentHandle = await getEncryptedHandle(recordId);

if (cache && cache.handle === currentHandle.toString()) {
  // Cache valid — no decrypt
  setValue(BigInt(cache.value));
} else {
  // Stale — re-decrypt
  await ensureACP();
  const { decryptedValue } = await cofheClient
    .decryptForView(currentHandle, FheTypes.Uint64)
    .withACP()
    .execute();
  writeCache(userKey, contractAddress, recordId, currentHandle, decryptedValue);
  setValue(decryptedValue as bigint);
}
```

Pair this with a contract event subscription. Events that mutate stored encrypted values (`SalaryUpdated`, `BidPlaced`, etc.) are your signal that any cached decryption *might* be stale. Bump a refresh counter, re-run the cache check, stale rows silently re-decrypt while everything else stays put.

## Common failure modes — quick lookup

| Symptom | First check |
|---|---|
| `ACPInvalid` / "Invalid issuer signature" | `concepts/permit-issuer-gotcha.md` — issuer ≠ signer |
| `ACPDenied` / `NotPubliclyAllowed`, fresh decrypt | On-chain `isAllowed` / `allowPublic` for the issuer (this file, Step 2) |
| `ACPExpired` / `ACPRevoked`, was working | Stale or revoked ACP; rotate via `client.acp.removeACP` + `client.acp.getOrCreateSelfACP` |
| `TaskManagerUnresolved` | Chain lacks `CoFHEAddressBook` or `TASK_MANAGER_ID` is unset |
| Handle returns 0 from `confidentialBalanceOf` | Account never received tokens; skip the decrypt, treat as zero |
| `decryptForView` returns wrong-looking number | Wrong `utype` (passed `Uint32` for a `Uint64` handle, or v.v.) |
| ACP popup appears repeatedly | Concurrent `ensureACP()` calls; see `concepts/permit-dedup.md` |
| First decrypt is slow, later ones fast | Expected — TFHE WASM init runs lazily on first `execute()` |

## Gotchas

- **`isAllowed` reads the persistent ACL only.** `allowTransient` grants don't show up in this view; if a contract used `allowTransient` for a decrypt path, that's a bug regardless. (Transient is for in-tx cross-contract handoffs only.)
- **The TaskManager and ACL addresses are chain-dependent.** Never hardcode — resolve TaskManager via `getTaskManagerAddress(publicClient)` (cached per chain) and read `acl()` from it.
- **`isAllowed(handle, account)` returns `false` for the *zero* handle.** Skip the check if handle is 0; the decrypt would have been skipped anyway.
- **Don't paper over an ACL bug with retries.** If `isAllowed` is `false`, retrying won't help — fix the contract.
