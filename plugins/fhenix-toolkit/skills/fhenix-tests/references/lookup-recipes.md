# Lookup recipes — fhenix-tests

## Find current Foundry plugin & mock APIs

Source of truth for `@cofhe/foundry-plugin` (`CofheTest` / `CofheClient`, `createExternal*`, `decryptForTx_withoutACP`) and `@cofhe/mock-contracts` (v1.0) lives in `FhenixProtocol/cofhesdk` (default branch `master`):

```
https://github.com/FhenixProtocol/cofhesdk/tree/master/packages/foundry-plugin
https://github.com/FhenixProtocol/cofhesdk/tree/master/packages/mock-contracts
```

Key files in `packages/foundry-plugin/contracts/`:

- `CofheTest.sol` — the Foundry test base contract exposing `mockAddressBook`, mock setup, and `assertHashValue`.
- `CofheClient.sol` — helpers `createExternalEbool` / `createExternalEuint8..128` / `createExternalEaddress(value, consumingContract)`, `createEuint*sBatch`, `createBaseACP`, `decryptForTx_withoutACP`, `decryptForTx_withACP`.
- `MockZkVerifierSigner.sol` — `zkVerifyBatchSign(..., contractAddress)`.

Fetch raw:

```
WebFetch https://raw.githubusercontent.com/FhenixProtocol/cofhesdk/master/packages/foundry-plugin/contracts/CofheTest.sol
WebFetch https://raw.githubusercontent.com/FhenixProtocol/cofhesdk/master/packages/foundry-plugin/contracts/CofheClient.sol
```

Browse:

```
gh api repos/FhenixProtocol/cofhesdk/contents/packages/foundry-plugin/contracts
gh api repos/FhenixProtocol/cofhesdk/contents/packages/mock-contracts/contracts
```

(Legacy pre-0.7 standalone repo `FhenixProtocol/cofhe-mock-contracts` used `createInEuintXX`; new projects should use `@cofhe/foundry-plugin` + `@cofhe/mock-contracts` from `cofhesdk`.)

## Find current Hardhat plugin tasks / API

```
https://github.com/FhenixProtocol/cofhesdk/tree/master/packages/hardhat-plugin
https://www.npmjs.com/package/@cofhe/hardhat-plugin
```

Locally:

```
find node_modules/@cofhe/hardhat-plugin -name '*.d.ts' | head
cat node_modules/@cofhe/hardhat-plugin/package.json
```

For task list:

```
npx hardhat --help
```

Real entrypoints to look up:

- `hre.cofhe.createClientWithBatteries(signer)` — SDK client construction.
- `task:cofhe-mocks:deploy` — Hardhat task that deploys the mock contracts.
- `cofhe` config block in `HardhatUserConfig` (e.g. `logMocks`, `gasWarning`).

## Find canonical test patterns

| Repo | What to look at |
|---|---|
| `cofhe-hardhat-starter` | Complete starter: fixture → `task:cofhe-mocks:deploy` → `createClientWithBatteries` → encrypt → tx → decrypt → assert |
| `poc-sealed-bid-auction/packages/hardhat/test/` | Decrypt-and-settle test pattern (`allowPublic` + `decryptForTx().withoutACP()` + `verifyDecryptResult`; pre-0.7 repos show `.withoutPermit()`) |
| `miniapp-equle/packages/hardhat/test/` | Multi-input encrypt + verify-on-claim pattern |
| `encrypted-secret-santa/packages/hardhat/test/` | User-contributed entropy + `decryptForView` pattern |
| `cofhe-mock-contracts/test/` | The mock repo's own tests — minimal usage of `CoFheTest` |

Fetch:

```
WebFetch https://raw.githubusercontent.com/FhenixProtocol/cofhe-hardhat-starter/main/test/Counter.test.ts
```

## Find the installed plugin version

```
npm list @cofhe/hardhat-plugin
cat node_modules/@cofhe/hardhat-plugin/package.json | grep '"version"'
```

For the latest published:

```
npm view @cofhe/hardhat-plugin version
npm view @cofhe/foundry-plugin version
npm view @cofhe/mock-contracts version
```

## Reference docs

- https://cofhe-docs.fhenix.zone/get-started/ (local development setup section)
- https://github.com/FhenixProtocol/cofhe-hardhat-starter#readme
- https://github.com/FhenixProtocol/cofhe-mock-contracts#readme (canonical README for `CoFheTest`)
