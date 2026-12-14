# Foundry mocks setup

## What

`@cofhe/foundry-plugin` + `@cofhe/mock-contracts` (in `FhenixProtocol/cofhesdk`, superseding the legacy standalone `cofhe-mock-contracts` and archived `cofhe-foundry-mocks`) provide Solidity-only stand-ins for the off-chain CoFHE components (`MockCoFHEAddressBook`, `MockTaskManager`, `MockACL`, `MockZkVerifier`, `MockQueryDecrypter`). They let you test contracts that import `FHE.sol` in a pure Foundry environment — no Node.js, no SDK, fast iteration.

> **v1.0 requirements:** Mocks require Solidity ≥ `0.8.25` and `@openzeppelin/contracts-upgradeable` (add its remapping in `foundry.toml`).

## Install

Install `@cofhe/foundry-plugin`, `@cofhe/mock-contracts`, `@fhenixprotocol/cofhe-contracts`, and `@openzeppelin/contracts-upgradeable` (via npm/pnpm + Foundry remappings, or check the `@cofhe/foundry-plugin` README in `FhenixProtocol/cofhesdk/packages/foundry-plugin`).

In `foundry.toml`, map the packages into your Solidity imports (verify exact remappings against `packages/foundry-plugin/remappings.txt` in `cofhesdk`).

## Use

Tests inherit from `CofheTest` (`@cofhe/foundry-plugin/contracts/CofheTest.sol`), which installs the mock `CoFHEAddressBook`, `TaskManager`, `ACL`, `ACPShareRegistry`, and `ZkVerifier` and exposes a `CofheClient` helper:

```solidity
import { Test } from "forge-std/Test.sol";
import { CofheTest } from "@cofhe/foundry-plugin/contracts/CofheTest.sol";
import { MyContract } from "../src/MyContract.sol";

contract MyContractTest is Test, CofheTest {
    MyContract c;

    function setUp() public {
        // Sets up mock CoFHEAddressBook, TaskManager, ACL, and ACP infra
        c = new MyContract();
    }

    function test_encryptedInput() public {
        (externalEuint32 hash, bytes memory proof) =
            cofheClient.createExternalEuint32(42, address(c));
        c.setValue(hash, proof);
    }
}
```

## Test helpers exposed by `CofheClient` / `CofheTest` (v1.0)

> **Renamed in `0.7.0` / `1.0.0`:** the old `createInE*` helpers and `_asHashPlusProof` variants were removed. All input helpers now take a required `consumingContract` address and return `(external*, bytes memory proof)`.

- **`createExternalEbool(v, consumingContract)`** / **`createExternalEuint8/16/32/64/128(v, consumingContract)`** / **`createExternalEaddress(v, consumingContract)`** — return `(external*, bytes memory proof)` bound to `consumingContract` (reverts if `consumingContract == address(0)`).
- **`createEuint32sBatch(values, consumingContract)`** (and per-type batch helpers) / **`createEncryptedInputsBatch(utypes, values, consumingContract)`** — produce `(external*[] memory hashes, bytes memory signature)` sharing one batch proof.
- **`createBaseACP()`** (renamed from `createBasePermission()`) — build an `ACP` struct for tests.
- **`decryptForTx_withoutACP(...)`** / **`decryptForTx_withACP(...)`** (renamed from `decryptForTx_withoutPermit` / `decryptForTx_withPermit`).
- **`assertHashValue(eXXX handle, primitive expected)`** — assert the mock plaintext stored for a ciphertext handle.
- **`mockAddressBook`** — the deployed `MockCoFHEAddressBook` instance.

Always look up exact signatures against the live source — see `references/lookup-recipes.md`.

## What the mocks DO simulate

- `FHE.add` / `FHE.sub` / `FHE.mul` / `FHE.not` / `FHE.rol` / `FHE.ror` — produce mock ciphertext handles backed by tracked plaintext, enforcing range checks on trivial encrypts and real bitwise semantics (`@cofhe/mock-contracts` ≥ 1.0).
- `FHE.allowThis` / `FHE.allow` / `FHE.allowPublic` / `FHE.allowGlobal` — track ACL bits in the mock ACL contract (including negative security zones and `isPubliclyAllowed`).
- The `verifyDecryptResult` / `publishDecryptResult` flow used by the SDK-mediated decrypt path.
- Consuming-contract-bound batch input verification (`FHE.asEuintXX(hash, proof)` / `FHE.asEuintXXs(hashes, proof)`).

## What the mocks DO NOT simulate

- **Real gas costs.** Mock op costs are stand-ins; numbers don't match the threshold network.
- **Async decrypt latency.** Mocks resolve decrypt requests synchronously within the same block.
- **Threshold network MPC semantics.** Edge cases at the protocol layer aren't reproduced.

## Canonical example

- **`@cofhe/foundry-plugin` README** (in `cofhesdk`):
  https://github.com/FhenixProtocol/cofhesdk/tree/master/packages/foundry-plugin
- **Hardhat starter integrates the mocks** via `@cofhe/hardhat-plugin`:
  https://github.com/FhenixProtocol/cofhe-hardhat-starter

## Gotchas

- **Pass the right `consumingContract` to `createExternal*`.** It must be the contract that calls `FHE.asEuint*` / `batchVerifyInputs` — not the user address and not a forwarding router if another contract verifies. Passing `address(0)` reverts immediately.
- **Solidity version ≥ 0.8.25 and `@openzeppelin/contracts-upgradeable` remapping are required** in v1.0 mocks.
- **`forge build` may need `--via-ir`** for larger FHE contracts.
- **The old `cofhe-foundry-mocks` repo is archived** and pre-0.7 `createInE*` helpers are removed — migrate to `@cofhe/foundry-plugin` + `createExternal*`.
