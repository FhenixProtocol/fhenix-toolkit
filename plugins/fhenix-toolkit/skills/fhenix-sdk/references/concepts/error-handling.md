# Error handling — `CofheError`

## What

`@cofhe/sdk` throws typed `CofheError` instances with discriminated codes (`CofheErrorCode`). No more `Result<T>` tuple-pattern from legacy `cofhejs`. Prefer `isCofheError(err)` over `instanceof CofheError` so errors from dual ESM/CJS copies are recognized reliably.

## The shape

```typescript
import { CofheErrorCode, isCofheError } from '@cofhe/sdk';

try {
  const result = await cofheClient
    .encryptInputs([...])
    .setConsumingContract(contractAddress)
    .execute();
} catch (err) {
  if (isCofheError(err)) {
    // err.code is a CofheErrorCode value (SCREAMING_SNAKE string).
    // err also exposes: shortMessage, cause, hint, context, apiErrorCode, httpStatus, repairGuide.
    switch (err.code) {
      case CofheErrorCode.NotConnected:                  /* user not connected — gate UI */ break;
      case CofheErrorCode.ACPNotFound:                   /* call client.acp.getOrCreateSelfACP */ break;
      case CofheErrorCode.ConsumingContractUninitialized:
      case CofheErrorCode.ConsumingContractInvalid:      /* pass valid contract address to setConsumingContract */ break;
      case CofheErrorCode.UnsupportedChain:              /* wrong network */ break;
      case CofheErrorCode.ACPDenied:
      case CofheErrorCode.NotPubliclyAllowed:            /* ACL mismatch on chain */ break;
      case CofheErrorCode.FetchKeysFailed:               /* transient — retry */ break;
      default:                                           throw err;
    }
  } else throw err;
}
```

**Always verify the live code list** — `CofheErrorCode` is a TypeScript enum in `packages/sdk/core/error.ts`. Run the lookup recipe; don't hard-code without checking.

## Recoverable vs fatal — rough taxonomy

(Map your error codes to one of these buckets at handle-time. Names below are real `CofheErrorCode` values in `@cofhe/sdk` 1.0.)

| Type | Examples | Strategy |
|---|---|---|
| User action | `NotConnected`, `WalletClientAccountMissing`, `ACPNotFound`, `ACPRequired` | Trigger UI (reconnect wallet, create ACP) |
| Network transient | `FetchKeysFailed`, `PublicWalletGetChainIdFailed`, `CtNotFound`, `CtSourceTimeout`, `ACPVerifierTimeout` | Retry with backoff |
| Configuration | `InvalidConfig`, `UnsupportedChain`, `MissingConfig`, `ChainIdUninitialized`, `AccountUninitialized`, `TaskManagerUnresolved`, `ConsumingContractUninitialized`, `ConsumingContractInvalid` | Usually a code or chain config bug — surface clearly |
| Decrypt / ACL | `ACPDenied`, `NotPubliclyAllowed`, `DecryptFailed`, `DecryptReturnedNull`, `InvalidUtype`, `SealOutputFailed` | Contract didn't `allow*` correctly — check the pairing matrix in `decrypt-view-vs-tx.md` (sibling file) |
| ZK / proof | `ZkVerifyFailed`, `ZkPackFailed`, `ZkProveFailed`, `ZkUninitialized` | Encryption-side problem — check consuming contract, chain, and init/config |
| ACPs | `InvalidACPData`, `InvalidACPDomain`, `CannotRemoveLastACP`, `ACPMalformed`, `ACPExpired`, `ACPInvalid`, `ACPRevoked` | ACP state expired, revoked, or malformed — rotate/recreate ACP |
| Init (TFHE) | `InitTfheFailed`, `InitViemFailed`, `InitEthersFailed` | One-time setup failure; surface clearly |

## Gotchas

- **Errors are NOT Result-wrapped.** Use `try`/`catch`. Don't write `if (result.error)` — the API doesn't have that shape.
- **`err.message` is human-readable but not stable** for branching. Branch on `err.code` (and check `err.shortMessage` for user-facing text).
- **Prefer `isCofheError(err)` over `instanceof CofheError`.** `isCofheError` checks a global `Symbol.for` brand so it works even across duplicate SDK bundles.
- **WASM/init errors can surface as generic `Error`** before `CofheError` is in scope. Always have a fallback `else throw err` branch.
- **Async errors propagate through promise chains** — wrap the outer `await` (the `execute()` call), not the builder chain.
- **Don't swallow errors silently.** Show the user something — even just a toast — when an SDK call fails. Silent failures lead to bug reports like "the button doesn't do anything."
