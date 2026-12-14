# Testing encrypted input — `externalEuintXX` + batch `proof` fixtures

## What

To test a function accepting `(externalEuintXX, bytes calldata proof)` (or `externalEuintXX[]` + shared `proof`), the test needs to produce handle(s) and a consuming-contract-bound batch signature. Two paths:

1. **Real encryption** via the SDK + Hardhat plugin — exercises the full flow including batch signature + consuming-contract verification by the mocks (in MOCK mode) or the real ZkVerifier (TESTNET).
2. **Mock fabrication** via `@cofhe/foundry-plugin` — fast, on-chain only. `CofheClient` exposes `createExternalEuintXX(value, consumingContract)` and `createEuintXXsBatch(values, consumingContract)` helpers.

## Pattern A: real encryption (Hardhat)

```typescript
import { loadFixture } from "@nomicfoundation/hardhat-toolbox/network-helpers";
import hre from "hardhat";
import { Encryptable } from "@cofhe/sdk";
import { expect } from "chai";

describe("Bidder", () => {
  async function fixture() {
    await hre.run("task:cofhe-mocks:deploy");
    const [signer] = await hre.ethers.getSigners();
    const client = await hre.cofhe.createClientWithBatteries(signer);
    const myContract = await hre.ethers.deployContract("MyContract");
    return { client, myContract };
  }

  it("accepts a valid encrypted bid", async () => {
    const { client, myContract } = await loadFixture(fixture);

    const [hash, proof] = await client
      .encryptInputs([Encryptable.uint64(100n)])
      .setConsumingContract(await myContract.getAddress())
      .execute();

    // Solidity: function bid(externalEuint64 amount, bytes calldata proof)
    await myContract.bid(hash, proof);

    // assert state changed as expected
  });
});
```

## Pattern B: mock fabrication (Foundry)

`CofheTest` + `CofheClient` (`@cofhe/foundry-plugin`) expose typed `createExternalEuintXX(value, consumingContract)` helpers (plus `createExternalEaddress` / `createExternalEbool` and `createEuintXXsBatch`):

```solidity
import { Test } from "forge-std/Test.sol";
import { CofheTest } from "@cofhe/foundry-plugin/contracts/CofheTest.sol";

contract MyContractTest is Test, CofheTest {
    MyContract myContract;

    function setUp() public {
        // deploy MyContract...
    }

    function test_acceptsValidBid() public {
        (externalEuint64 bidHash, bytes memory proof) =
            cofheClient.createExternalEuint64(100, address(myContract));
        myContract.bid(bidHash, proof);
        // assert via assertHashValue(...) on the resulting stored handle
    }
}
```

Look up the exact `createExternalEuintXX` signature in `FhenixProtocol/cofhesdk/packages/foundry-plugin/contracts/CofheClient.sol`.

## Testing rejection paths

Test consuming-contract replay protection and utype mismatches:

```solidity
// Wrong consuming contract — bound to address(this) instead of address(myContract)
(externalEuint64 wrongTarget, bytes memory proof) =
    cofheClient.createExternalEuint64(100, address(this));
vm.expectRevert();
myContract.bid(wrongTarget, proof);
```

This is a critical test class — confirms the contract delegates verification to `FHE.asEuintXX(hash, proof)` / `FHE.asEuintXXs(hashes, proof)`.

## Multi-input fixtures (one shared batch proof)

```typescript
const [eqHash, resultHash, proof] = await client
  .encryptInputs([
    Encryptable.uint128(0xDEADBEEFn),
    Encryptable.uint16(42n),
  ])
  .setConsumingContract(await myContract.getAddress())
  .execute();

await myContract.guess(eqHash, resultHash, proof);
```

Order matters; the returned tuple has `inputs.length + 1` elements: the `external*` handles in input order followed by one shared batch `proof`.

## Gotchas

- **Always call `.setConsumingContract(targetAddress)`** (Hardhat/SDK) or pass `consumingContract` (Foundry `createExternal*`) naming the contract that calls `FHE.asEuint*` / `batchVerifyInputs`. Omitting it is a compile error in TS and passing `address(0)` reverts in Foundry.
- **`Encryptable.uintN` accepts `string | bigint`** — wrap small numbers with `BigInt(...)` or use the `n` literal suffix.
- **Real-encryption tests trigger WASM init on the first call** (~1–3s). Plan around it (e.g., warm up in `before(...)` / fixture).
- **Pre-0.7 `createInEuintXX` and `InEuintXX` structs were removed** — migrate tests to `createExternalEuintXX` and `(externalEuintXX, bytes proof)`.
