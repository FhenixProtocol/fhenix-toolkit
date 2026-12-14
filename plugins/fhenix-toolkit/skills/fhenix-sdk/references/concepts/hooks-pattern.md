# Hook pattern — `useCofhe`, `useACP`, `@cofhe/react`, Zustand integration

## What

Fhenix-using dApps either use the official `@cofhe/react` hooks (`useCofheActiveACP`, `useCofheCreateACP`, `useCofheEncrypt`, `useCofheDecrypt`, `useCofheWriteContract`, `<CofheACPScope>`) or decompose `@cofhe/sdk` into a handful of custom React hooks. Following this convention makes code legible across the ecosystem and slots cleanly into wagmi/viem stacks.

## The three canonical custom hooks

### `useCofhe` — init + connect lifecycle

```typescript
export function useCofhe() {
  const { isConnected, address, chainId } = useAccount();
  const publicClient = usePublicClient();
  const { data: walletClient } = useWalletClient();
  const isInitialized = useStore(s => s.isInitialized);
  const setInitialized = useStore(s => s.setInitialized);

  useEffect(() => {
    if (!isConnected || !publicClient || !walletClient) return;
    cofheClient.connect(publicClient, walletClient);
    setInitialized(true);
  }, [isConnected, publicClient, walletClient, chainId, address]);

  return { cofheClient, isInitialized };
}
```

### `useACP` — ACP lifecycle

```typescript
export function useACP() {
  const { address } = useAccount();
  const { isInitialized } = useCofhe();
  const acpVersion = useStore(s => s.acpVersion);
  const bumpACPVersion = useStore(s => s.bumpACPVersion);

  const ensure = useCallback(async () => {
    if (!isInitialized || !address) return null;
    const acp = await cofheClient.acp.getOrCreateSelfACP(
      undefined,
      undefined,
      {
        issuer: address,
        name: 'myapp',
        expiration: Math.floor(Date.now() / 1000) + 30 * 24 * 3600,
      }
    );
    bumpACPVersion();
    return acp;
  }, [address, isInitialized, bumpACPVersion]);

  const remove = useCallback((hash: string) => {
    cofheClient.acp.removeACP(hash);
    bumpACPVersion();
  }, [bumpACPVersion]);

  const active = useMemo(() => {
    void acpVersion;
    return isInitialized ? cofheClient.acp.getActiveACP() : null;
  }, [acpVersion, isInitialized]);

  return { ensure, remove, active };
}
```

### `useDecrypt<flavor>` — task-specific, one per use case

Example for `decryptForView`:

```typescript
export function useDecryptedBalance(ctHash: bigint | undefined) {
  const { isInitialized } = useCofhe();
  const { ensure } = useACP();
  return useQuery({
    queryKey: ['cofhe-balance', ctHash?.toString()],
    enabled: isInitialized && !!ctHash,
    queryFn: async () => {
      await ensure();
      const { decryptedValue } = await cofheClient
        .decryptForView(ctHash!, FheTypes.Uint64)
        .withACP()
        .execute();
      return decryptedValue;
    },
  });
}
```

## Zustand store shape (boilerplate)

```typescript
import { create } from 'zustand';

interface CofheStore {
  isInitialized: boolean;
  setInitialized: (v: boolean) => void;
  acpVersion: number;
  bumpACPVersion: () => void;
}

export const useStore = create<CofheStore>(set => ({
  isInitialized: false,
  setInitialized: (v) => set({ isInitialized: v }),
  acpVersion: 0,
  bumpACPVersion: () => set(s => ({ acpVersion: s.acpVersion + 1 })),
}));
```

## Canonical examples

Note: older commits in demo repos may show pre-0.7 `usePermit` / `client.permits.*` names — translate to `useACP` / `client.acp.*` (or `@cofhe/react`'s `useCofheActiveACP` / `useCofheCreateACP`):

- **Equle — clean hook decomposition.**
  https://github.com/FhenixProtocol/miniapp-equle
  → `packages/cofhe-nextjs/src/app/hooks/{useCofhe,usePermit,useGuessSubmission,useDecryptEquation}.ts`

- **Shielded stablecoin — minimal init + ACP/permit hook.**
  https://github.com/FhenixProtocol/poc-shielded-stablecoin
  → `packages/nextjs/hooks/{useCofhe,usePermit}.ts`

## Gotchas

- **`useEffect` dep list must include all wagmi state** that affects connect (`chainId`, `address`, `walletClient`). Missing deps cause stale clients.
- **In `@cofhe/react` 1.0**, `useCofheEncrypt` requires `{ items, consumingContract }` (the bare-array call form was removed), and `useCofheEncryptAndWriteContract` was removed (compose `useCofheEncrypt` + `useCofheWriteContract`).
- **TanStack Query's `enabled`** is the cleanest way to gate decrypt calls on init readiness.
- **Don't call `ensure()` on every render** — use `useCallback` or trigger from user actions only.
- **Avoid concurrent `ensure()` calls** for the same ACP name — they race and trigger double popups. Deduplicate with a ref promise (see `concepts/permit-dedup.md`).
- **Server Components can't import the SSR-unsafe client** — gate the hooks behind a `'use client'` boundary in Next.js App Router.
