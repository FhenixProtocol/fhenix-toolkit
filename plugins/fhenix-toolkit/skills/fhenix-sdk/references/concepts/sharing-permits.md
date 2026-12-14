# Sharing ACPs — selective disclosure (off-chain or via `ACPShareRegistry`)

> **Renamed in `@cofhe/sdk` 0.7.0:** `SharingPermit` / `RecipientPermit` / `client.permits.*` → `SharingACP` / `RecipientACP` / `client.acp.*`. `@cofhe/sdk` ≥ 0.7 also added on-chain sharing via `ACPShareRegistry` (`shareOnChain`, `getIncomingShares`, `importFromChain`).

## What

A **sharing ACP** lets an issuer (Alice) authorize a specific recipient (Bob) to decrypt one or more of Alice's encrypted handles **without** granting on-chain ACL access to Bob. Alice can either export the signed sharing ACP off-chain (`ACPUtils.export(sharing)`) or publish it for Bob to discover via `client.acp.shareOnChain(sharing)`.

This is the foundation of selective-disclosure patterns: prove a fact to one party (an auditor, a counterparty, a regulator) without leaking it to anyone else.

## The three-party setup

```
Alice (issuer)   ──┐
                   │
                   ├── signs SharingACP  ──► OOB JSON or shareOnChain() ──►  Bob (recipient)
                   │       (recipient: Bob's addr,                               │
                   │        scope: global | contracts | handles, until X)        │
                   │                                                             ▼
                   │                                                Bob imports + signs as recipient
                   │                                                             │
Threshold network ◄┴──────  Bob calls decryptForView(...).withACP(recipientACP) ─┤
       │                    Network checks: issuer signed for this recipient     │
       └─── returns plaintext to Bob ◄───────────────────────────────────────────┘
```

## Concrete code

### Alice — issue and export (or share on-chain)

```typescript
import { ACPUtils } from '@cofhe/sdk/acps';

// Verify exact API shape via references/lookup-recipes.md before authoring.
// Note: createSharing stores the ACP without overwriting Alice's active self-ACP.
const sharing = await aliceClient.acp.createSharing({
  issuer: aliceClient.getSnapshot().account!,
  recipient: bobAddress,
  expiration: Math.floor(Date.now() / 1000) + 7 * 24 * 3600, // 7 days (Unix seconds)
});

// Option A: off-chain export (only accepts signed sharing ACPs; throws on SelfACP)
const exported = ACPUtils.export(sharing);
const json = JSON.stringify(exported);

// Option B: on-chain discovery via ACPShareRegistry
await aliceClient.acp.shareOnChain(sharing);
```

### Bob — import and use

```typescript
// Option A: from off-chain JSON (pass { activate: false } to keep Bob's own self-ACP active)
const recipientACP = await bobClient.acp.importShared(json, { activate: false });

// Option B: from ACPShareRegistry
// const incoming = await bobClient.acp.getIncomingShares();
// const recipientACP = await bobClient.acp.importFromChain(incoming[0], { activate: false });

// importShared / importFromChain has Bob sign as the recipient,
// proving possession of the recipient address's private key.

const { decryptedValue } = await bobClient
  .decryptForView(aliceCtHash, FheTypes.Uint64)
  .withACP(recipientACP)
  .execute();
```

### On-chain side — minimal

The contract does NOT need to call `FHE.allow(ct, bobAddress)`. The sharing ACP chains Alice's existing access to Bob:

```solidity
// Alice's grant suffices:
FHE.allow(salary, alice);
// The sharing ACP Alice signs is enough for the threshold network to grant Bob's read.
```

(Compare: a `decryptForView` from Alice's own client needs `FHE.allow(ct, alice)` and Alice's self-ACP. A sharing-ACP decrypt from Bob's client needs `FHE.allow(ct, alice)` *plus* the signed sharing ACP. The on-chain side is identical.)

## The three ACP types

| Type | Purpose | Issuer | Recipient field |
|---|---|---|---|
| `SelfACP` | Alice decrypts Alice's data | Alice | Alice (same address) |
| `SharingACP` | Alice authorizes Bob | Alice | Bob's address |
| `RecipientACP` | What Bob holds locally after importing the sharing ACP | Alice (original signer) | Bob |

`client.acp.createSelf` produces `SelfACP`; `client.acp.createSharing` produces `SharingACP`; `client.acp.importShared` / `importFromChain` produces `RecipientACP` from a signed sharing ACP.

## The rule

- **Treat exported JSON as a capability token.** Anyone who gets the blob can import it as Bob (if they have Bob's signer). Don't post it publicly.
- **Scope tightly.** Narrow `scope` (`contracts` or `handles`) and set short expirations to limit blast radius. Alice can also revoke early with `aliceClient.acp.revokeACP(sharing)`.
- **`ACPUtils.export(acp)` throws on non-sharing ACPs.** Gate calls on `acp.type === 'sharing'`.
- **No on-chain ACL change needed.** If your contract already `FHE.allow`'d the issuer, the sharing ACP chain is enough. Don't double-grant.

## Canonical example

- **Selective disclosure demo — sharing ACP scoping.**
  https://github.com/FhenixProtocol/selective-disclosure-demo
  → Note: older commits may show pre-0.7 `permits` names; use `client.acp.createSharing` / `importShared` / `ACPUtils.export` / `shareOnChain` on `@cofhe/sdk` 1.0.

## Gotchas

- **`createSharing` does not activate the sharing ACP** (fixed in `0.7.0`) so it won't hijack Alice's own active self-ACP.
- **The recipient signature happens at import time, in Bob's client.** Bob's wallet pops up on `importShared` / `importFromChain`. If Bob is a smart account, the same EIP-1271 considerations apply (see `concepts/permit-issuer-gotcha.md`).
- **Avoid overwriting Bob's active self-ACP** — pass `{ activate: false }` to `importShared` / `importFromChain` and pass the imported ACP explicitly via `.withACP(recipientACP)` (or `<CofheACPScope acp={recipientACP}>` in `@cofhe/react`). Use `client.acp.getACPs()` and `client.acp.selectActiveACP(hash)` to manage stored ACPs.
- **Check share validity without reverting** — `client.acp.checkAccess(recipientACP, handle)` reports `valid`, `expired`, `revoked`, `allowed`, `out-of-scope`, or `issuer-not-allowed`.
- **Sharing ACPs do NOT replace on-chain `FHE.allow(ct, X)`** for any address that needs to *write* into the contract using the value. They only authorize off-chain decryption.
