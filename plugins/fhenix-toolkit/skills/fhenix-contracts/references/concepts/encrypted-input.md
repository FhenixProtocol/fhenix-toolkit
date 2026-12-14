# Encrypted input — `externalEuintXX` + batch proof handling

## What

User-supplied encrypted values enter the contract as `externalEuintXX` (or `externalEbool`, `externalEaddress`) — plain `bytes32` handle types — paired with a single `bytes` batch `proof` (verifier signature) that covers all encrypted inputs in the call and is bound to the consuming contract (`msg.sender` at `batchVerifyInputs`). The on-chain library verifies the batch signature and registers the handle(s) when you call `FHE.asEuintXX(inHash, proof)` (single input) or `FHE.asEuintXXs(inHashes, proof)` (multi-input batch of the same type).

> **Removed in `@fhenixprotocol/cofhe-contracts` ≥ 0.2.0 / 1.0.0:** the legacy `InEuintXX` / `InEbool` / `InEaddress` structs and `FHE.asEuintXX(InEuintXX)` overloads were deleted. Always use `external*` + `bytes` proof.

## The Solidity parameter shapes

### Single encrypted input

```solidity
function takeInput(externalEuint64 inVal, bytes calldata proof) external {
    euint64 v = FHE.asEuint64(inVal, proof);   // verifies batch-of-1 signature, registers handle
    // v is now usable — operate, store, allow* as needed
    FHE.allowThis(v);
    FHE.allowSender(v);
}
```

Extra non-encrypted arguments may follow the `(external*, bytes proof)` pair (for example ERC-7984's `confidentialTransferAndCall(to, externalEuint64, bytes proof, bytes data)`).

### Multiple encrypted inputs (one shared batch signature)

Because one batch signature covers all encrypted inputs in the call, do **not** call `FHE.asEuintXX(hash, proof)` twice with two separate pairs. Verify the batch once via `FHE.asEuintXXs`:

```solidity
function takeTwo(
    externalEuint64 a,
    externalEuint64 b,
    bytes calldata proof
) external {
    externalEuint64[] memory packed = new externalEuint64[](2);
    packed[0] = a;
    packed[1] = b;
    euint64[] memory v = FHE.asEuint64s(packed, proof);
    // v[0] is a, v[1] is b
}
```

For mixed encrypted types in a single batch (e.g., `externalEuint32` + `externalEbool`), assemble an `UnsignedEncryptedInput[]` and call `ITaskManager.batchVerifyInputs(inputs, msg.sender, proof)`.

## The flow

```
Off-chain (client, @cofhe/sdk):
  const [hash, proof] = await client
    .encryptInputs([Encryptable.uint64(secretValue)])
    .setConsumingContract(contractAddress)
    .execute();

Client passes the handle and proof as separate ABI arguments:
  writeContract({ ..., args: [hash, proof] })

On-chain (your contract):
  function takeInput(externalEuint64 inVal, bytes calldata proof) external {
    euint64 v = FHE.asEuint64(inVal, proof);
    FHE.allowThis(v);
    FHE.allowSender(v);
  }
```

## The rule

- **Always declare the handle type explicitly** (`externalEuint64`, not raw `bytes32`) immediately followed by `bytes calldata proof` (or `bytes memory proof`).
- **The batch proof is bound to the consuming contract** — the contract whose function calls `FHE.asEuintXX` / `batchVerifyInputs` (not the user wallet, and not an upstream forwarding router if another contract verifies).
- **`asEuintXX(hash, proof)` reverts on signature mismatch, consuming-contract mismatch, type-tag mismatch, or invalid security zone.** No fallback casting.

## Canonical examples

Note: older demo repositories may still show pre-0.7 `InEuintXX` signatures — translate those to `(externalEuintXX, bytes calldata proof)` when authoring new contracts:

- **Sealed-bid auction — encrypted bid input.**
  https://github.com/FhenixProtocol/poc-sealed-bid-auction
  → `packages/hardhat/contracts/SealedBidAuction.sol`, bid submission pattern.

- **Equle — multi-input guess.**
  https://github.com/FhenixProtocol/miniapp-equle
  → `packages/hardhat/contracts/Equle.sol`, two different-width encrypted inputs in one function.

- **Secret Santa — user-contributed entropy.**
  https://github.com/FhenixProtocol/encrypted-secret-santa
  → `packages/hardhat/contracts/SecretSantaFactory.sol`, function `joinGame` XOR-combining user entropy.

## Gotchas

- **`trivialEncrypt` (via `FHE.asEuintXX(literal)`) is NOT the same as `FHE.asEuintXX(externalEuintXX, proof)`.** The literal version passes the plaintext through calldata in cleartext.
- **Consuming contract mismatch reverts.** If a router forwards `(hash, proof)` into a vault that calls `FHE.asEuint64`, the client must call `.setConsumingContract(vaultAddress)` — binding to the router reverts on chain.
- **Two inputs cannot share separate `FHE.asEuintXX` calls.** A batch signature covers `keccak256(h_0 || h_1)`; verifying `h_0` alone fails signature verification. Use `FHE.asEuintXXs` (same type) or `batchVerifyInputs` (mixed types).
- **`utype` must match the function signature exactly.** Passing an `externalEuint128` hash to a function expecting `externalEuint64` reverts on the signature check.
- **Security zones must match the chain's active range.** If the user's SDK fetched keys from a disallowed zone, `asEuintXX` reverts. Have them refresh the client.
- **A returned handle of zero means "never written," not "encrypted zero."** When you read an encrypted balance / value from another contract (e.g. `FHERC20.confidentialBalanceOf(addr)` returns `euint64.unwrap(handle) == 0`), the slot has never been initialized. Don't pass a zero handle to the decrypt SDK — skip it client-side. See also Rule 8 in `references/hard-rules.md` (uninitialized state acts as zero).
