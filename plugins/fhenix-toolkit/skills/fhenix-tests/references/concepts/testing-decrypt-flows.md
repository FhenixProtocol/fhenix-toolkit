# Testing the decrypt flows

## What

CoFHE decryption is SDK-mediated. The legacy on-chain `FHE.decrypt(ct)` + `getDecryptResultSafe(ct)` poll loop has been removed; all decrypt paths now run through `client.decryptForView(...)` or `client.decryptForTx(...)`. Tests must model the new shape, not the legacy on-chain async pattern.

## The two flows your tests need to cover

### A. `decryptForView` — UI-only reveal

```typescript
const ctHash = await contract.balanceOf(user.address);
const { decryptedValue } = await client
  .decryptForView(ctHash, FheTypes.Uint64)
  .withACP()
  .execute();
expect(decryptedValue).to.equal(expected);
```

Test must ensure:

1. Contract called `FHE.allow(ct, user)` for the user reading the value.
2. User has a valid ACP (`client.acp.getOrCreateSelfACP` was called).
3. Result shape is `{ decryptedValue }` — no `signature`.

### B. `decryptForTx` — client decrypt + on-chain verify

```typescript
// Contract calls FHE.allowPublic(ct) inside requestSettlement
await contract.requestSettlement();
const ctHash = await contract.publicHandle();

// Client decrypts via SDK
const { decryptedValue, signature } = await client
  .decryptForTx(ctHash).withoutACP().execute();

// Settle by calling back with the proven plaintext
await contract.finalizeSettlement(decryptedValue, signature);
// Contract verifies via FHE.verifyDecryptResult(decryptedValue, signature)
```

Test must ensure:

1. Contract called `FHE.allowPublic(ct)` (for `withoutACP`) OR `FHE.allow(ct, user)` + ACP (for `withACP`).
2. Settlement function calls `FHE.verifyDecryptResult(decryptedValue, signature)` — assert this both succeeds with a valid signature AND reverts with a tampered one.

## Latency expectations

`execute()` is the single async terminator. In **MOCK** mode it resolves in milliseconds. In **TESTNET** mode it resolves in 2–10 seconds (real threshold network). Don't put 50 testnet decrypt tests in a tight loop; budget your CI accordingly.

## Failure-path tests worth writing

- **Tampered signature** — call `finalizeSettlement` with a corrupted signature; assert revert.
- **Wrong `utype`** — call `decryptForView(ct, FheTypes.Uint32)` when the actual type is `Uint64`; assert garbage / revert.
- **Missing ACP** for `decryptForView` — assert rejection (`ACPNotFound`).
- **Missing `FHE.allowPublic`** with `withoutACP` — assert rejection (`NotPubliclyAllowed`).
- **Expired or revoked ACP** — assert rejection (`ACPExpired` / `ACPRevoked`).

These cover the gotcha-driven test classes; cross-reference with `fhenix-review/references/gotchas.md`.

## Foundry equivalent

For Foundry mock testing (`@cofhe/foundry-plugin`'s `CofheTest` / `CofheClient`), the decryption flow resolves synchronously within the block. Assert directly via `assertHashValue`, or exercise the decrypt-for-tx helpers (`cofheClient.decryptForTx_withoutACP` / `decryptForTx_withACP`):

```solidity
import { CofheTest } from "@cofhe/foundry-plugin/contracts/CofheTest.sol";

contract MyTest is Test, CofheTest {
    function test_settle() public {
        // ... deploy, drive contract to a state where ct exists ...

        // The mock's plaintext-backed storage exposes the value:
        assertHashValue(ct, expectedPlaintext);
    }
}
```

For the SDK-mediated path (the `decryptForTx` + `finalizeSettlement` round trip), use Pattern B in the Hardhat tests instead — Foundry isn't where you exercise the SDK end-to-end. Look up `assertHashValue` and `decryptForTx_*` helpers in `FhenixProtocol/cofhesdk/packages/foundry-plugin/contracts/` — see `references/lookup-recipes.md`.

## Gotchas

- **`decryptForView` returns `{ decryptedValue }` only**; `decryptForTx` returns `{ decryptedValue, signature }`. Don't destructure `signature` from a view result.
- **`signature` from `decryptForTx` is opaque bytes** from the threshold network, NOT a wallet signature. Don't confuse with wallet ACP signatures.
- **Real testnet runs are slow.** Time-out generously (30s+) and don't chain many in CI.
- **Mock-only tests miss real threshold-network edge cases** — re-run ACL-sensitive cases against testnet before claiming coverage.
- **Don't poll after `execute()`** — the `await` IS the wait. The legacy `getDecryptResultSafe` poll loop doesn't exist anymore.
