# Testing multi-ACP and cross-user flows

## What

Some confidential dApps involve multiple parties holding different ACPs (formerly called permits in `< 0.7`) over the same encrypted state. Tests need to exercise the full permission graph — not just "user A can decrypt their own value."

Patterns:

- Two users each have their own encrypted balance; each can only decrypt their own.
- A **sharing ACP** lets a holder authorise a specific recipient to decrypt their value (off-chain export or on-chain via `ACPShareRegistry`).
- A protocol-public reveal at settle exposes a previously-private value to everyone.

## Pattern: two users, separate ACPs

```typescript
import { loadFixture } from "@nomicfoundation/hardhat-toolbox/network-helpers";
import hre from "hardhat";
import { Encryptable, FheTypes } from "@cofhe/sdk";
import { expect } from "chai";

async function fixture() {
  await hre.run("task:cofhe-mocks:deploy");
  const [alice, bob] = await hre.ethers.getSigners();

  const aliceClient = await hre.cofhe.createClientWithBatteries(alice);
  const bobClient   = await hre.cofhe.createClientWithBatteries(bob);

  // ACPs — verify the current signature via lookup-recipes.
  // Canonical 3-arg form: (publicClient, walletClient, options).
  await aliceClient.acp.getOrCreateSelfACP(undefined, undefined, {
    issuer: alice.address, name: "myapp",
    expiration: Math.floor(Date.now() / 1000) + 3600,
  });
  await bobClient.acp.getOrCreateSelfACP(undefined, undefined, {
    issuer: bob.address, name: "myapp",
    expiration: Math.floor(Date.now() / 1000) + 3600,
  });

  // ... deploy contract, connect Alice, deposit encrypted balance ...
  return { alice, bob, aliceClient, bobClient, contract };
}

it("each user decrypts only their own balance", async () => {
  const { alice, aliceClient, bobClient, contract } = await loadFixture(fixture);

  const [amountHash, proof] = await aliceClient
    .encryptInputs([Encryptable.uint64(100n)])
    .setConsumingContract(await contract.getAddress())
    .execute();
  await contract.connect(alice).deposit(amountHash, proof);

  const aliceBalCt = await contract.balanceOf(alice.address);
  const { decryptedValue: aliceBal } = await aliceClient
    .decryptForView(aliceBalCt, FheTypes.Uint64)
    .withACP()
    .execute();
  expect(aliceBal).to.equal(100n);

  // Bob CANNOT decrypt Alice's balance
  await expect(
    bobClient.decryptForView(aliceBalCt, FheTypes.Uint64).withACP().execute()
  ).to.be.rejected;
});
```

## Pattern: sharing ACP (selective disclosure)

The SDK exposes sharing ACPs via `client.acp.createSharing(...)`, `ACPUtils.export(...)` (or `client.acp.shareOnChain(...)`), and `client.acp.importShared(...)` (or `client.acp.importFromChain(...)`). Exact API shape evolves — verify against `references/lookup-recipes.md` before authoring.

```typescript
import { ACPUtils } from "@cofhe/sdk/acps";

// Holder creates a sharing ACP naming the verifier (does not overwrite holder's active self-ACP):
const sharingACP = await holderClient.acp.createSharing({
  issuer: holder.address,
  recipient: verifier.address,
  expiration: Math.floor(Date.now() / 1000) + 3600,
});

// Off-chain: holder exports the signed sharing ACP (or posts via holderClient.acp.shareOnChain(sharingACP)):
const exported = JSON.stringify(ACPUtils.export(sharingACP));
const recipientACP = await verifierClient.acp.importShared(exported, { activate: false });

// Verifier can now decrypt the holder's value:
const { decryptedValue } = await verifierClient
  .decryptForView(holderBalCt, FheTypes.Uint64)
  .withACP(recipientACP)
  .execute();
expect(decryptedValue).to.equal(expectedBalance);

// A third party (eve) cannot
await expect(
  eveClient.decryptForView(holderBalCt, FheTypes.Uint64).withACP().execute()
).to.be.rejected;
```

## Pattern: protocol-public reveal at settle

```typescript
// Contract calls FHE.allowPublic(winnerCt) inside requestSettlement
await contract.requestSettlement();

const winnerCt = await contract.winnerHandle();
// Any client can decrypt without an ACP because the handle is public
const { decryptedValue: winner, signature } = await eveClient
  .decryptForTx(winnerCt).withoutACP().execute();

// Pass through the contract's verifier (FHE.verifyDecryptResult inside)
await contract.finalizeSettlement(winner, signature);
```

## Canonical examples

Note: older commits in demo repos may show pre-0.7 `permits` / `PermitUtils` names — translate to `client.acp` / `ACPUtils` / `@cofhe/sdk/acps` on `@cofhe/sdk` 1.0:

- **Sealed-bid auction E2E.**
  https://github.com/FhenixProtocol/poc-sealed-bid-auction/blob/main/packages/hardhat/test/ — multi-bidder flow with a single settler.

- **Secret Santa multi-participant.**
  https://github.com/FhenixProtocol/encrypted-secret-santa/blob/main/packages/hardhat/test/ — each participant has a different encrypted target visible only to them.

- **Selective-disclosure demo.**
  https://github.com/FhenixProtocol/selective-disclosure-demo — sharing-ACP creation + recipient import flow.

## Gotchas

- **Clients are per-signer.** Use `hre.cofhe.createClientWithBatteries(signer)` once per user, then re-use; don't expect a single client to "switch user" cleanly.
- **`client.acp.getOrCreateSelfACP` real signature is 3-arg**: `(publicClient, walletClient, { issuer, name, expiration })`. Single-options-object form (`{ ... }` as the only arg) is wrong.
- **ACP `name` collisions cause stale data.** Use distinct `name` strings if two self-ACPs have semantically different purposes. (Shared ACPs no longer carry a `name` as of `1.0.0`.)
- **Pre-0.7 `client.permits.*` and `@cofhe/sdk/permits` were removed** — use `client.acp.*` and `@cofhe/sdk/acps` (`ACPUtils`).
- **Sharing-ACP export JSON is a capability token** — treat it like a secret; do NOT log it in test output or commit it to fixtures.
- **Test isolation matters.** Leftover ACPs from previous tests can affect outcomes; reset via fixture (`loadFixture`) or `beforeEach`.
