# ACP `issuer` — "Invalid issuer signature"

## What

A CoFHE ACP (formerly called a permit in `< 0.7`) is EIP-712 (domain `("ACL", "2")`). The backend recovers the signer from the signature and compares it against the declared `issuer` field. If they don't match, the threshold network refuses the decrypt (`ACPInvalid` / "invalid issuer signature").

The match is exact: address-bytes equal address-bytes. There is no "issuer chain", no fallback, no `tx.origin`. Every ACP-related failure where the signature is "wrong" is, in practice, an issuer-vs-signer mismatch.

## The rule

**Always derive `issuer` from the connected client. Never hardcode.**

```typescript
// CORRECT — issuer is whatever the wallet client is signing as
const snapshot = cofheClient.getSnapshot();
const issuer = snapshot.account;            // matches the signer for any signer mode
const acp = await cofheClient.acp.createSelf({ issuer });
```

```typescript
// WRONG — hardcoded address
const issuer = eoaAddress;                  // but client is connected with the SA
const acp = await cofheClient.acp.createSelf({ issuer });
// → backend recovers signer = SA, but issuer = EOA → "invalid issuer signature"
```

The auto-creation path in `client.acp.getOrCreateSelfACP(undefined, undefined, { issuer, name, expiration })` defaults `issuer = walletClient.account.address` and is safe **as long as** the wallet client's account is the one that will actually sign. The trap is only when you call `createSelf({ issuer: <something-else> })` manually.

## EOA vs smart account

| Wallet client signs as... | `issuer` must be... |
|---|---|
| Raw EOA (default viem `createWalletClient`) | EOA address |
| Smart account via EIP-1271 adapter (e.g. `smartWalletViemAdapter`) | Smart account address |

In smart-account mode the wallet client's `account.address` is the SA, not the underlying EOA. As long as you derive `issuer` from `client.getSnapshot().account`, you get the right one automatically.

## Smart account not deployed → ERC-6492-wrapped signature

EIP-1271 verification reads `isValidSignature(...)` from the SA contract. If the contract isn't deployed yet at the time of the ACP signing, the wallet client returns an **ERC-6492-wrapped** signature (the bytes end in `…6492…6492`). The threshold network does not currently unwrap ERC-6492; the ACP is rejected.

The fix is to ensure the SA is deployed before any first ACP signature. Common patterns:

```typescript
// Lazy-deploy guard inside ensureACP:
const code = await publicClient.getCode({ address: smartAccountAddress });
if (!code || code === '0x') {
  // Send any low-cost tx (a self-transfer of 0, a no-op) via the smart account
  // so the bundler deploys it. Wait for the receipt.
  const userOp = await smartAccountClient.sendTransaction({
    to: smartAccountAddress,
    value: 0n,
  });
  await publicClient.waitForTransactionReceipt({ hash: userOp });
}
// Now ACP signing produces a non-6492 signature.
const acp = await cofheClient.acp.getOrCreateSelfACP(/* ... */);
```

This particularly hits read-only users — auditors, compliance reviewers, anyone who would otherwise never trigger a write tx and therefore never have their SA deployed.

## Stuck bad ACP — recovery

A mismatched ACP stays in the client's store as "active." Rotate it explicitly:

```typescript
const active = cofheClient.acp.getActiveACP();
if (active) cofheClient.acp.removeACP(active.hash);
// Now getOrCreateSelfACP will sign a fresh one.
const fresh = await cofheClient.acp.getOrCreateSelfACP(/* ... */);
```

Expose this as a "regenerate ACP" button somewhere users can find it.

## ACPs keyed by `(chainId, account)`

`client.acp.getActiveACP()` returns the ACP for the **connected** account on the **current** chain. If you switch wallets mid-session, the previous account's ACP isn't reachable via `getActiveACP` — but it's still in `client.acp.getACPs()`. Pass it explicitly via `.withACP(acpObject)` if you need a cross-account decrypt.

## Gotchas

- **`issuer` is case-sensitive at the byte level after checksumming.** Don't lowercase, don't checksum manually — pass through what the client gives you.
- **An ACP signed by Alice cannot decrypt Bob's data**, even if Bob `FHE.allow`'d Alice's address. The threshold network checks both the ACP signature AND the on-chain ACL. Wrong direction.
- **EIP-1271 contracts must be `view` and gas-efficient.** A reverting `isValidSignature` looks identical to "invalid issuer" from the SDK side.
- **ACPs don't transfer between clients.** If your app rebuilds `cofheClient` (chain change, wallet change, hot reload), re-call `client.acp.getOrCreateSelfACP`.
- **Check on-chain status directly.** `await cofheClient.acp.checkAccess(active, handle)` reports whether an ACP is `valid`, `expired`, `revoked`, or has an invalid signature before hitting the decrypt endpoint.

## Diagnostic snippet

```typescript
const snap = cofheClient.getSnapshot();
const active = cofheClient.acp.getActiveACP();
console.log({
  // What's the wallet signing as right now?
  connected_account: snap.account,
  wallet_client_account: snap.walletClient?.account,
  chain_id: snap.chainId,
  // What's in the ACP?
  acp_issuer: active?.issuer,
  acp_expiration: active?.expiration,
  acp_name: active?.name,
});
```

If `connected_account !== acp_issuer`, that's your bug. If they match and you still see `ACPInvalid` / "invalid issuer signature," check ERC-6492 wrapping (SA not deployed).
