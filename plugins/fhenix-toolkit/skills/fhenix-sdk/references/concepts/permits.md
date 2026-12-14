# ACPs (Access Control Permissions) — lifecycle, scoping, expiration

> **Renamed in `@cofhe/sdk` 0.7.0:** "Permit" was renamed to **ACP** (Access Control Permission) across types, client methods, subpaths (`@cofhe/sdk/acps`), and React hooks, and old `Permit` names were removed.

## What

An ACP is a signed EIP-712 authorization (domain `("ACL", "2")`) that lets the SDK ask the threshold network for plaintext on behalf of a user. ACPs are explicit, scoped (Global, Contract, or Handles), revocable, and time-bounded.

## The three ACP types

| Type | Purpose | Signed by | Recipient |
|---|---|---|---|
| `SelfACP` | Decrypt your own data | you | you (same address) |
| `SharingACP` | Authorize someone else to decrypt your data | issuer | a specific recipient address |
| `RecipientACP` | What the recipient holds locally after importing a `SharingACP` | original issuer (replayed) + recipient (proves possession) | recipient |

Self-ACPs are by far the most common — covered below. Sharing/recipient flow lives in its own concept file: `sharing-permits.md`.

## ACP operations

The exact signatures are versioned — always verify against the installed `node_modules/@cofhe/sdk/dist/acps.d.ts` (see `references/lookup-recipes.md`). Note the singular client namespace: **`client.acp`** (not `client.permits`).

```typescript
// Get-or-create (idempotent — most apps use this).
// First two args are publicClient / walletClient overrides (pass undefined to use the connected ones).
// Third arg is the options bag.
const acp = await cofheClient.acp.getOrCreateSelfACP(
  undefined,
  undefined,
  {
    issuer: address,
    name: 'myapp',
    expiration: Math.floor(Date.now() / 1000) + 30 * 24 * 3600,  // SECONDS
  }
);

// Read the cached active ACP
const active = cofheClient.acp.getActiveACP();

// Remove an ACP by its hash
if (active) {
  cofheClient.acp.removeACP(active.hash);
}

// On-chain revocation (default revoker: ACPTimestampRevoker)
await cofheClient.acp.revokeACP(active);
// or revoke every existing ACP for the connected account:
await cofheClient.acp.revokeAllACPs();
```

For lower-level direct creation and utilities, see `ACPUtils` and `SelfACPOptions` / `SharingACPOptions` in `@cofhe/sdk/acps` (`packages/sdk/acps/types.ts`).

## ACP scoping — name & scope strategy

In `@cofhe/sdk` ≥ 0.7, ACPs carry explicit on-chain scope fields (`scope`: `0` Global | `1` Contract | `2` Handles; `contracts: Hex[]`; `handles: Hex[]` as `bytes32` hex strings). Scopes only ever **narrow** the issuer's existing ACL access; they never widen it.

For self-ACP naming:

**App-wide** (state never cycles):
```typescript
name: 'myapp'
```
Best for: persistent balances, identity, anything the user keeps for the lifetime of the dApp.

**Per-cycle** (state cycles between rounds):
```typescript
name: `myapp-${gameId}`
```
Best for: per-game state, per-auction state. Avoids stale-ACP failures when state rotates.

## ACP expiration — Unix seconds, not milliseconds

`Date.now()` returns ms. The SDK expects seconds.

```typescript
expiration: Math.floor(Date.now() / 1000) + 30 * 24 * 3600   // 30 days from now
```

Forgetting the `/1000` gives you an instantly-expired ACP and a rejection on the first decrypt (`ACPExpired`).

## `acpVersion` re-render trick

ACPs live in the client store. Hooks that depend on "is there a valid ACP?" need a way to re-run when the ACP changes (or use `@cofhe/react`'s `useCofheActiveACP()`). Pattern for custom hooks:

```typescript
// in a Zustand store
acpVersion: 0,
bumpACPVersion: () => set(s => ({ acpVersion: s.acpVersion + 1 })),

// in a hook
useEffect(() => {
  void acpVersion;   // referenced for the dep list
  // ... re-read ACP state
}, [acpVersion]);
```

Bump `acpVersion` after `createSelf` / `removeACP` / `revokeACP`.

## Sharing ACPs

Use a sharing ACP when one user (issuer) needs to authorize another (recipient) to decrypt the issuer's data — selectively, either off-chain via `ACPUtils.export()` or on-chain via `client.acp.shareOnChain()`. Full flow, concrete code, and gotchas in `sharing-permits.md`.

## Canonical examples

Note: older example repos may still show pre-0.7 `client.permits.getOrCreateSelfPermit` — translate to `client.acp.getOrCreateSelfACP`:

- **Equle — per-game naming.**
  https://github.com/FhenixProtocol/miniapp-equle
  → `packages/cofhe-nextjs/src/app/hooks/usePermit.ts`.

- **Secret Santa — app-wide naming.**
  https://github.com/FhenixProtocol/encrypted-secret-santa
  → `packages/nextjs/hooks/useSecretSanta.ts`.

- **Selective disclosure — sharing ACP scoping.** Concrete code is in `sharing-permits.md`. Canonical repo:
  https://github.com/FhenixProtocol/selective-disclosure-demo

## Gotchas

- **No auto-ACP.** Calling `decryptForView` without an ACP fails (`ACPNotFound`). Always `client.acp.getOrCreateSelfACP` first.
- **`expiration` is absolute (Unix seconds), not duration.** Use `Math.floor(Date.now() / 1000) + DURATION_SECONDS`.
- **Config key names moved too.** `defaultPermitExpiration` → `defaultACPExpiration`; unknown or old keys now throw `InvalidConfig` at client construction.
- **Sharing ACPs cross trust boundaries.** Treat exported JSON as a capability token. Don't post it publicly and expect it to remain private.
- **`name` is part of the self-ACP's identity** — changing `name` invalidates lookup via `getActiveACP`. (Note: as of `@cofhe/sdk` 1.0, shared ACPs no longer carry a `name`.)
