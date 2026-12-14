# Encrypt input — `Encryptable.uintN` → `externalEuintXX` + batch `proof`

## What

To send encrypted values to a contract, encrypt them off-chain via the SDK with `.setConsumingContract(contractAddress)` before `.execute()`. The SDK returns a tuple `[...hashes, proof]` (`inputs.length + 1` elements): one `0x${string}` ciphertext handle per input in order, followed by a single batch signature (`proof`) authenticating the whole batch for that consuming contract. The contract's `FHE.asEuintXX(hash, proof)` (or `FHE.asEuintXXs(hashes, proof)`) verifies the signature and registers the handle(s).

> **Removed in `@cofhe/sdk` ≥ 0.7.0:** `EncryptedItemInput` structs (`{ ctHash, securityZone, utype, signature }`) and `.asHashPlusProof()` are gone. `execute()` always returns `[...hashes, proof]`, and `.setConsumingContract(address)` is mandatory.

## The pattern — single input

```typescript
const [hash, proof] = await cofheClient
  .encryptInputs([Encryptable.uint64(secretAmount)])
  .setConsumingContract(CONTRACT)
  .execute();

await writeContractAsync({
  address: CONTRACT,
  abi: ABI,
  functionName: 'submit', // Solidity: function submit(externalEuint64 amount, bytes calldata proof)
  args: [hash, proof],
});
```

## The pattern — multi-input (order preserved, one shared batch proof)

```typescript
const [eqHash, resultHash, proof] = await cofheClient
  .encryptInputs([
    Encryptable.uint128(equationGuess),
    Encryptable.uint16(BigInt(resultGuess)),
  ])
  .setConsumingContract(CONTRACT)
  .execute();

// Note: result has inputs.length + 1 elements (handles followed by one shared proof).
await writeContractAsync({
  address: CONTRACT,
  abi: ABI,
  functionName: 'guess',
  args: [eqHash, resultHash, proof],
});
```

## Encryptable types (verify via lookup-recipes)

The factory functions on `Encryptable` accept the value as `string | bigint` (mapped to the corresponding `FheTypes.*`):

- `Encryptable.uint8 / uint16 / uint32 / uint64 / uint128(value: string | bigint)` — encrypted unsigned ints
- `Encryptable.bool(value: boolean)` — encrypted bool (mapped to `ebool`)
- `Encryptable.address(value: string | bigint)` — encrypted address (mapped to `FheTypes.Uint160`, surfaces as `eaddress` on-chain)

Always look up the current exact name list (see `references/lookup-recipes.md`) — the surface evolves.

## Consuming contract binding

`.setConsumingContract(address)` must name the contract whose function calls `FHE.asEuint*` / `batchVerifyInputs` — **not** the user's wallet, and **not** a forwarding router if another contract verifies the batch.

- Omitting `.setConsumingContract(...)` is a TypeScript compile error (`EncryptInputsBuilderUnset` has no `.execute()` method) and throws `CofheErrorCode.ConsumingContractUninitialized` in JavaScript.
- Passing a non-address throws `CofheErrorCode.ConsumingContractInvalid` before TFHE init or proving starts (`@cofhe/sdk` ≥ 1.0.1).
- In `@cofhe/react`, `useCofheEncrypt` takes `{ items, consumingContract }` rather than a bare array.

For functions with mixed plain and encrypted arguments, `@cofhe/abi`'s `extractEncryptableValues` and `insertEncryptedValues` detect `external*` ABI parameters and place `[...hashes, proof]` automatically.

## Canonical examples

Note: older demo repositories may still show pre-0.7 `InEuintXX` struct shapes — use `[...hashes, proof]` + `.setConsumingContract(...)` on `@cofhe/sdk` 1.0:

- **Auction bid input.**
  https://github.com/FhenixProtocol/poc-sealed-bid-auction
  → `packages/nextjs/hooks/useAuction.ts`, encrypted bid submission flow.

- **Equle multi-input guess.**
  https://github.com/FhenixProtocol/miniapp-equle
  → `packages/cofhe-nextjs/src/app/hooks/useGuessSubmission.ts`.

## Gotchas

- **Result length is `inputs.length + 1`.** Destructuring `[a, b]` on two inputs silently drops the trailing `proof`. Always destructure `[a, b, proof]`.
- **`Encryptable.uint128` takes `bigint`**, not `number`. Wrap small values in `BigInt(value)`.
- **Order is preserved** in the returned hash prefix. First input → first hash; trailing element is always the batch `proof`.
- **Encryption is async** — the first call triggers WASM init (one-time cost, ~1–3 seconds).
- **A failed encryption throws `CofheError`** — not Result-wrapped. Wrap `execute()` in try/catch and check with `isCofheError(err)`.
- **`Encryptable.bool(true)` vs `Encryptable.uint8(BigInt(1))`** — pick the right type for the Solidity argument; signature/utype mismatch reverts on-chain.
- **One encrypted batch cannot be reused against two contracts** — the proof binds to one `consumingContract`; encrypt separately per target contract.
