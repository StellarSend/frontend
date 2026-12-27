# Wallet Integration Guide

StellarSend integrates with the **Freighter** browser extension via `@stellar/freighter-api` (`^1.7.1` in `package.json`). Private keys stay inside Freighter; the frontend only requests permission, reads the active public key, builds unsigned XDR envelopes, and asks Freighter to sign them.

## Architecture Overview

| Layer | File | Responsibility |
|:------|:-----|:---------------|
| Provider & state | `src/context/WalletContext.tsx` | Holds `WalletState` via `useReducer`, integrates `@stellar/freighter-api`, refreshes Horizon account data, and polls for account switches |
| Consumer hook | `src/hooks/useWallet.ts` | Convenience wrapper exposing derived status booleans (`isConnected`, `isConnecting`, `hasError`), `xlmBalance`, `usdcBalance`, and actions |
| UI components | `src/components/wallet/ConnectWallet.tsx`, `src/components/wallet/WalletInfo.tsx` | Connect button, Freighter install modal, full connect screen, balance/address dropdown, and disconnect control |
| Stellar helpers | `src/lib/stellar.ts` | Horizon server selection, network passphrases, fee estimation, XDR builders, and direct Horizon submission |
| Account fetch | `src/lib/api.ts` | `fetchAccountFromHorizon(publicKey, network)` fetches balances, thresholds, flags, and sequence from Horizon |

## Freighter API Usage

`WalletContext` uses the following functions from `@stellar/freighter-api`:

| Function | Where called | Purpose |
|:---------|:-------------|:--------|
| `isConnected()` | Mount detection & `connect()` | Checks whether the Freighter extension is available in the browser |
| `isAllowed()` | Mount detection | Checks whether this origin already has permission to read the user's public key |
| `setAllowed()` | `connect()` | Prompts the user to approve this origin in Freighter |
| `getPublicKey()` | Mount detection, `connect()`, polling | Reads the currently active Stellar public key (`G...`) |
| `getUserInfo()` | `connect()` (optional) | Attempts to fetch user info; errors are caught as non-fatal |
| `signTransaction(xdr, opts)` | `signTransaction()` (dynamic import) | Requests Freighter signature for an unsigned base64 XDR envelope |

`signTransaction` is dynamically imported to avoid SSR issues:

```ts
const { signTransaction: freighterSign } = await import('@stellar/freighter-api')

const result = await freighterSign(xdr, {
  networkPassphrase,
  accountToSign: wallet.publicKey,
})
```

> Note: `WalletContext.tsx` currently selects the `networkPassphrase` string inline (`'Test SDF Network ; September 2015'` for `testnet`, `'Public Global Stellar Network ; September 2015'` for `mainnet`). `src/lib/stellar.ts` exports the equivalent `getNetworkPassphrase(network)` helper using `Networks.TESTNET` / `Networks.PUBLIC`.

## Wallet State & Actions

`WalletState` (defined in `src/types/index.ts`) tracks:

- `status`: `'disconnected' | 'connecting' | 'connected' | 'error'` (via `WalletConnectionStatus`)
- `publicKey`: active `G...` address or `null`
- `network`: `'testnet' | 'mainnet'` (defaults to `DEFAULT_SETTINGS.network`, which is `'testnet'`, persisted in `localStorage` under `stellarsend_network`)
- `account`: `AccountInfo | null` loaded from Horizon
- `isFreighterInstalled`: whether Freighter detection succeeded on mount
- `error`: user-facing error message or `null`

Components should read wallet state through `useWallet()` from `src/hooks/useWallet.ts`, which wraps `useWalletContext()` and adds `xlmBalance`, `usdcBalance`, `isConnected`, `isConnecting`, and `hasError`.

## Connection Flow

1. **Mount detection**: On initial mount, `WalletProvider` loads `stellarsend_network` from `localStorage`, calls `isConnected()`, and sets `isFreighterInstalled` to `true` (or `false` if the call throws). If `isConnected()` and `isAllowed()` both return truthy, it fetches `getPublicKey()` and dispatches `SET_CONNECTED` automatically.
2. **User-initiated connect**: `ConnectWallet` checks `isFreighterInstalled`. If `false`, it opens an installation modal linking to `https://www.freighter.app/`. Otherwise it calls `connect()`:
   - Dispatches `SET_CONNECTING`.
   - Verifies `isConnected()`; sets an error if missing.
   - Calls `setAllowed()` to request site permission.
   - Calls `getPublicKey()`; throws if empty.
   - Dispatches `SET_CONNECTED` with the returned public key and calls `getUserInfo()` (non-fatal if it fails).
3. **Account refresh**: Whenever `wallet.status === 'connected'`, `WalletProvider` immediately calls `fetchAccountFromHorizon(publicKey, network)` and schedules periodic refreshes using `localStorage.getItem('stellarsend_refresh_interval')` (default `30` seconds).
4. **Network switch**: `setNetwork(network)` updates `wallet.network`, synchronously clears `wallet.account` to `null` so stale balances from the previous network are never shown under the new network label, persists `stellarsend_network`, and triggers an immediate Horizon refetch via the effect dependency on `wallet.network`.
5. **External account-change polling**: Because Freighter does not emit an account-change event, `WalletProvider` polls `getPublicKey()` every `WALLET_POLL_INTERVAL_MS` (`3_000` ms) while connected (reading the latest key from `publicKeyRef` to avoid stale closures). If the active key changes outside the app, it dispatches `WALLET_CHANGED`, which clears `publicKey` and `account` and sets `status: 'error'` so the user must reconnect before signing. Transient polling errors (e.g., locked extension) are ignored.
6. **Disconnect**: `disconnect()` clears the refresh timer and resets `status` to `'disconnected'`, `publicKey` to `null`, `account` to `null`, and `error` to `null`.

## Transaction Signing Flow

All transaction-submitting hooks follow the same non-custodial flow:

1. **Build unsigned XDR**:
   - Client-built Horizon transactions use `src/lib/stellar.ts` helpers (`buildTransactionFromQuote`, `buildPaymentTransaction`, `buildPathPaymentTransaction`, `buildBatchPaymentTransaction`). These select the Horizon server and passphrase for `network`, estimate fees via `estimateFee()` (p70 from `feeStats()`, falling back to `BASE_FEE`), load the source account, attach operations and memo, and return `tx.toXDR()`.
   - Contract-backed flows (`useEscrows`, `useSubscriptions`) request an unsigned XDR envelope from the backend API first.
2. **Sign in Freighter**: Call `signTransaction(xdr)` from `useWallet()`. This verifies `wallet.publicKey` is set and invokes Freighter with the active `networkPassphrase` and `accountToSign: wallet.publicKey`.
3. **Submit signed XDR**:
   - `useSendPayment` submits `signedXdr` to the backend (`paymentApi.send`) and falls back to `submitTransaction(signedXdr, network)` directly against Horizon if the backend request fails.
   - `useBatchPayment`, `useEscrows`, and `useSubscriptions` submit the signed XDR to their respective backend endpoints.
4. **Refresh state**: Hooks refresh account balances (`refreshAccount()`) and invalidate relevant React Query caches after submission.

## Testing

`src/context/WalletContext.test.tsx` demonstrates how to mock `@stellar/freighter-api` and `@/lib/api` with Vitest:

- Mock `isConnected`, `isAllowed`, `getPublicKey`, `getUserInfo`, `setAllowed`, and `signTransaction` via `vi.hoisted` + `vi.mock('@stellar/freighter-api', ...)`.
- Mock `fetchAccountFromHorizon` via `vi.mock('@/lib/api', ...)`.
- Render hooks inside `<WalletProvider>` and test connection, account-switch polling (`WALLET_POLL_INTERVAL_MS`), network switching, and signing flows.
