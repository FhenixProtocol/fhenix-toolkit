# Decrypt — view vs tx

## What

`@cofhe/sdk` splits decryption into two purpose-built builder methods, which together yield three usable modes:

- `decryptForView` — UI display only. ACP-gated. Returns `{ decryptedValue }`.
- `decryptForTx` — for on-chain follow-up. Returns `{ decryptedValue, signature }`. Two variants: `.withACP()` and `.withoutACP()`.

Pick based on **what you'll do with the value next** (display, or call a contract).

## The three modes (one View, two Tx variants)

### decryptForView — UI only, never on-chain

```typescript
const { decryptedValue } = await cofheClient
  .decryptForView(ctHash, FheTypes.Uint64)
  .withACP()
  .execute();
// display decryptedValue to the user. Never round-trips on-chain.
```

Requires an ACP (`client.acp.getOrCreateSelfACP` first). Best for: showing the user their encrypted balance, displaying their personal data.

### decryptForTx().withACP() — on-chain follow-up, scoped ACP

```typescript
const { decryptedValue, signature } = await cofheClient
  .decryptForTx(ctHash)
  .withACP()
  .execute();

await writeContractAsync({
  abi,
  functionName: 'claimVictory',
  args: [gameId, decryptedValue, signature],
});
// Contract calls FHE.verifyDecryptResult(decryptedValue, signature) to validate.
```

Use when the contract called `FHE.allow(ct, user)` and the user holds the ACP.

### decryptForTx().withoutACP() — protocol-public reveal

```typescript
const { decryptedValue, signature } = await cofheClient
  .decryptForTx(ctHash)
  .withoutACP()
  .execute();
// Use in a settlement call: contract earlier called FHE.allowPublic(ct).
```

Use when the contract called `FHE.allowPublic(ct)`. No ACP needed because anyone can decrypt.

## The pairing matrix — the most important table in this skill

| Off-chain method | Requires on-chain `allow*` |
|---|---|
| `decryptForView(...).withACP().execute()` | `FHE.allow(ct, user)` and a valid ACP |
| `decryptForTx(...).withACP().execute()` | `FHE.allow(ct, user)` (ACP binds the user) |
| `decryptForTx(...).withoutACP().execute()` | `FHE.allowPublic(ct)` |

Wrong pairing produces rejections from the threshold network (`ACPDenied` / `NotPubliclyAllowed`).

## Canonical examples

Note: older example repos may still show pre-0.7 `.withPermit()` / `.withoutPermit()` names — use `.withACP()` / `.withoutACP()` on `@cofhe/sdk` 1.0:

- **Auction settle (allowPublic + withoutACP).**
  https://github.com/FhenixProtocol/poc-sealed-bid-auction
  → `packages/nextjs/hooks/useAuction.ts`. Decrypts `winnerCt` after `requestSettlement` ran `FHE.allowPublic`.

- **Secret Santa target reveal (decryptForView only).**
  https://github.com/FhenixProtocol/encrypted-secret-santa
  → `packages/nextjs/hooks/useSecretSanta.ts`. `decryptForView(targetCt, FheTypes.Uint32)` — never round-trips on-chain.

- **Equle claim-victory (decryptForTx withoutACP).**
  https://github.com/FhenixProtocol/miniapp-equle
  → `packages/cofhe-nextjs/src/app/hooks/useDecryptEquation.ts`. Contract `finalizeGame()` called `allowPublic` first; client decrypts then calls `ClaimVictory(decryptedValue, signature)`.

## Gotchas

- **`decryptForView` always needs an ACP.** Even for values the user "owns." No exception.
- **Wrong `utype` parameter** in `decryptForView(ct, FheTypes.Uint32)` when the actual type is `Uint64` returns garbage (interpreted as the wrong type).
- **`signature` from `decryptForTx` is opaque bytes**, NOT a wallet signature. Don't confuse with wallet ACP signatures.
- **`.execute()` is the one async terminator.** Builder calls (`.withACP()`, `.withoutACP()`) are synchronous chain steps; only `.execute()` returns a Promise.
- **Latency is variable.** Network busy-ness affects time-to-result. Surface a spinner.
