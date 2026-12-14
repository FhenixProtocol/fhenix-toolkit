# Decision trees — fhenix-sdk

## Decryption mode: which of the three?

```
Does the user need to call a contract function using this value?
├── Yes  →  decryptForTx
│           ├── Is the value FHE.allowPublic'd on-chain?
│           │   ├── Yes  →  decryptForTx(ctHash).withoutACP().execute()
│           │   └── No   →  decryptForTx(ctHash).withACP().execute()
│           │              (getOrCreateSelfACP first if no ACP)
│           └── Returns { decryptedValue, signature }
│              Contract calls FHE.verifyDecryptResult(decryptedValue, signature)
│
└── No   →  decryptForView(ctHash, FheTypes.<type>).withACP().execute()
            Requires an ACP (getOrCreateSelfACP if none)
            Returns { decryptedValue } only
```

## ACP creation: which API call?

```
Do you already have a valid cached ACP?
├── Yes  →  client.acp.getActiveACP()
└── No   →  Are you generating once and forgetting (most apps)?
            ├── Yes  →  client.acp.getOrCreateSelfACP(undefined, undefined, {issuer, name, expiration})
            └── No, recreate every time   →  client.acp.createSelf(...) or ACPUtils.createSelf(...) — verify shape via lookup recipes
```

## ACP name scoping: app-wide or per-cycle?

```
Does the encrypted state cycle (per-game, per-auction, per-round)?
├── Yes  →  Name per-cycle:    name: `myapp-${gameId}`
│           Why: stale ACPs from previous rounds will fail
└── No   →  App-wide name:      name: 'myapp'
```

## ACL pairing matrix — the single most important decision

| Off-chain SDK call | Requires on-chain `allow*` |
|---|---|
| `decryptForView(...).withACP().execute()` | `FHE.allow(ct, user)` + valid ACP |
| `decryptForTx(...).withACP().execute()` | `FHE.allow(ct, user)` (the ACP binds the user) |
| `decryptForTx(...).withoutACP().execute()` | `FHE.allowPublic(ct)` |

Pairing wrong → rejection by the threshold network (`ACPDenied` / `NotPubliclyAllowed`).

## SSR strategy: which framework?

```
Are you using Next.js / Remix / any SSR-rendering React framework?
├── Yes  →  Wrap cofheClient in a Proxy (see concepts/init-singleton.md)
│           Plus: gate access in hooks with isConnected + isInitialized flags
└── No   →  Plain createCofheConfig + createCofheClient is fine
            But still call .connect after wallet is ready
```
