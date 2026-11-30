---
name: ario-developer
description: Build applications on ar.io and Arweave — permanent storage via Turbo, ArNS naming, gateway data access, and Solana-based protocol operations. Use whenever the user asks about uploading or storing data permanently, registering or resolving ArNS names, ANTs, undernames, Turbo credits, fetching data from ar.io gateways, the @ar.io/sdk, @ardrive/turbo-sdk, or wayfinder — including "deploy my site permanently", "buy a name", "point a name at my upload", or testing against the ar.io testnet sandbox.
---

# ar.io Developer Skill — AI Agent Reference

This file gives AI coding agents the knowledge to build applications on ar.io and Arweave. It covers the full stack: permanent storage, naming, gateways, and SDKs.

## What ar.io Is

ar.io is a permanent cloud network: independent gateways serve, index and verify permanent data, and ArNS gives it names. Protocol execution runs on Solana. You use it to:

- **Store data permanently** on Arweave (pay once, stored forever)
- **Name things** with ArNS (human-readable URLs like `myapp.turbo-gateway.com`)
- **Serve content** through decentralized network of gateways worldwide

## Architecture

```
Arweave (Layer 1)     — Permanent data storage
Solana (Protocol)     — ARIO token, ArNS registry, staking, epochs
ar.io Gateways        — Data retrieval, caching, ArNS resolution
Turbo                 — Fast upload service (accepts SOL, ARIO, fiat)
```

Four Solana programs: `ario-core` (token/vaults), `ario-gar` (gateways/staking/epochs), `ario-arns` (names/pricing), `ario-ant` (ANT NFTs/records).

## SDKs and Installation

```bash
# ar.io SDK (ArNS names, gateways, staking): v4 or later (v3 is the retired AO protocol)
npm install @ar.io/sdk @solana/kit

# Turbo SDK (file/folder uploads to Arweave)
npm install @ardrive/turbo-sdk

# turbo-upload (zero-dependency Turbo client: Arweave, Solana and EVM signers, x402)
npm install @ardrive/turbo-upload

# turbo-zora-uploader (an Uploader for the Zora Coins SDK, built on turbo-upload)
npm install @ardrive/turbo-zora-uploader @zoralabs/coins-sdk viem

# Wayfinder (decentralized data fetching with verification)
npm install @ar.io/wayfinder-core @ar.io/sdk
```

## Signer Setup

Two separate signer patterns. The ar.io SDK takes a `@solana/kit` signer plus a Solana RPC connection; Turbo takes the secret key as a base58 string:

```typescript
// === ar.io SDK client (for ArNS, staking, records) ===
import { ARIO, ANT } from '@ar.io/sdk';
import {
  createKeyPairSignerFromBytes,
  createSolanaRpc,
  createSolanaRpcSubscriptions,
} from '@solana/kit';
import fs from 'fs';

const rpc = createSolanaRpc('https://api.mainnet-beta.solana.com');
const rpcSubscriptions = createSolanaRpcSubscriptions('wss://api.mainnet-beta.solana.com');

const keypairBytes = new Uint8Array(
  JSON.parse(fs.readFileSync('./solana-keypair.json', 'utf-8')),
);
const signer = await createKeyPairSignerFromBytes(keypairBytes);

// Writes need the signer and rpcSubscriptions; reads need only rpc.
const ario = ARIO.init({ rpc, rpcSubscriptions, signer });

// === Turbo client (for uploading data to Arweave) ===
import { TurboFactory } from '@ardrive/turbo-sdk';
import bs58 from 'bs58';

const turbo = TurboFactory.authenticated({
  privateKey: bs58.encode(keypairBytes), // the full 64-byte secret key
  token: 'solana',
});

// Browser: TurboFactory.authenticated({ walletAdapter: window.solana, token: 'solana' });
```

A public RPC endpoint is rate-limited; use a dedicated RPC provider for anything beyond testing. In the browser, pass the ar.io SDK a `@solana/kit` transaction signer from your wallet adapter.

## Common Recipes

### Choose the upload path first

- **Small items are free.** On mainnet that is 105 KiB or less per item, within 10 MiB per wallet and 10 MiB per IP range, for life; on the sandbox it is 5 MiB per item within 100 MiB. Any signer, no credits, no payment call: `turbo.upload(...)` or a signed data item posted to `/v1/tx` returns `winc: "0"`. `GET /info` on the upload host reports the current limits.
- **Larger, paying from a Solana wallet (or ETH, ARIO):** `token: 'solana'`, then `topUpWithTokens` or just-in-time funding on the upload. The recipes below use this path.
- **Larger, paying with USDC on Base:** x402, `token: 'base-usdc'`, the `/v1/x402/...` endpoints. See https://docs.ar.io/build/upload/x402-uploading-to-turbo
- **Larger, on someone else's credits:** the funder calls `shareCredits` with a cap and `expiresBySeconds`; the agent signs with its own key and sets `dataItemOpts.paidBy: [funderAddress]`. The funder revokes with `revokeCredits({ revokedAddress })`. A `402` with `paidBy` set means the approval cannot pay for this item (spent, expired, revoked or never created): stop and report to the funder, and do not pay the x402 offer in the body. See https://docs.ar.io/build/upload/give-an-agent-a-budget

When the free allowance is used up, `/v1/tx` answers `402` with the header `X-Free-Tier-Exhausted: true`. The body is usually an x402 payment offer (`{x402Version, accepts: [...]}`); where x402 is not offered it is `{code: "FREE_TIER_EXHAUSTED", topUpUrl}`. Either way the free path is closed for that wallet or IP range: add Turbo credits, or pay the x402 offer. A `402` from an `/x402/` route without that header only means the route wants USDC: for a small upload, use `/v1/tx` instead.

### Upload a file to Arweave

```typescript
const result = await turbo.upload({
  data: fs.readFileSync('./my-file.pdf'),
  dataItemOpts: {
    tags: [
      { name: 'Content-Type', value: 'application/pdf' },
      { name: 'App-Name', value: 'MyApp' },
    ],
  },
});
console.log('TX:', result.id);
// Access: https://turbo-gateway.com/${result.id}
```

Files up to 105 KiB upload free, within a 10 MiB lifetime allowance per wallet and another per IP range. Larger files paid with SOL via just-in-time funding.

### Upload a folder (website deployment)

```typescript
const { manifestResponse } = await turbo.uploadFolder({
  folderPath: './dist',
  dataItemOpts: {
    tags: [{ name: 'App-Name', value: 'MyApp' }],
  },
  manifestOptions: {
    indexFile: 'index.html',
    fallbackFile: '404.html',
  },
});
console.log('Manifest:', manifestResponse.id);
// Access: https://turbo-gateway.com/${manifestResponse.id}
```

### Deploy a website from the command line

For a static site, `@ar.io/deploy` (the `ario-deploy` CLI) does the folder upload, the path manifest and an optional ArNS update in one command. If there is no wallet yet, `keygen` makes one outside the project and prints the command to run next:

```bash
npx @ar.io/deploy keygen
npx @ar.io/deploy upload --sig-type solana --wallet ~/.ar.io/wallets/<address>.json --deploy-folder ./dist --compress gzip
```

- **Never put the wallet inside the folder you deploy.** Everything in that folder is published permanently. The CLI refuses to upload its own wallet and any file that looks like a private key, but keep wallets out of project folders anyway.
- The wallet file is the only copy. Back it up, and never paste its contents anywhere.
- `upload` never touches ArNS; use `deploy --arns-name <name>` to point a name at the result.
- `--compress gzip` shrinks HTML, CSS and JavaScript before upload, so more files fit under the free 105 KiB.
- The result prints the manifest id; the site is at `https://turbo-gateway.com/<manifest id>`.
- `--dev` uploads to the sandbox, which is for testing and is not permanent. Do not use it to get past a `402`.

### Upload from an EVM account (turbo-upload)

`@ardrive/turbo-upload` signs ANS-104 type 3 items through viem. The caller brings viem; a viem account spread with viem's `recoverPublicKey` is a signer.

```typescript
import { privateKeyToAccount } from 'viem/accounts';
import { recoverPublicKey } from 'viem';
import { TurboUpload } from '@ardrive/turbo-upload';

const account = privateKeyToAccount(process.env.EVM_PRIVATE_KEY as `0x${string}`);
// .testnet() is free and not permanent. .production() is permanent and public; items over the free tier are paid.
const client = TurboUpload.testnet({ signer: { ...account, recoverPublicKey }, token: 'base-eth' });
const { id } = await client.upload({
  data: new TextEncoder().encode('hello'),
  tags: [{ name: 'Content-Type', value: 'text/plain' }],
});
```

- `token` is required with an EVM signer: `'ethereum'`, `'base-eth'` or `'base-usdc'`. The signature is the same for all three; the free tier belongs to the `0x` address.
- Without `recoverPublicKey`, signing throws `TurboSignerError` and nothing is uploaded. A smart-contract wallet cannot sign data items: `TurboSignerError`, nothing uploaded. Use x402 for one.

### Pay in USDC with x402 (turbo-upload)

```typescript
import { privateKeyToAccount } from 'viem/accounts';
import { uploadUnsignedX402, TESTNET } from '@ardrive/turbo-upload';

const signer = privateKeyToAccount(process.env.EVM_PRIVATE_KEY as `0x${string}`);
const { id, payer } = await uploadUnsignedX402({
  data: new TextEncoder().encode('hello'),
  tags: [{ name: 'Content-Type', value: 'text/plain' }],
  signer,                        // { address, signTypedData }; a deployed smart-contract wallet works
  maxUsdc: 50_000n,              // required, USDC base units (6 decimals): 0.05 USDC
  uploadUrl: TESTNET.uploadUrl,  // Base Sepolia. Omit for production, which pays on Base
});
```

- **No free tier on this route**: every upload is paid. For an item within the free tier, sign it instead.
- The service signs the item, so `owner` is the service and your address is `payer`.
- Over `maxUsdc`, the upload throws `TurboPaymentError` before anything is signed. The paid request is never retried; if it fails, check the payer's USDC transfers before uploading again.

### Store Zora coin metadata (turbo-zora-uploader)

`@ardrive/turbo-zora-uploader` is an `Uploader` for `@zoralabs/coins-sdk`. Pass it to `createMetadataBuilder().upload()`; the SDK still creates the coin. The metadata JSON comes back as `https://turbo-gateway.com/ITEM_ID`, the coin's pointer; the image as `ar://ITEM_ID`.

```typescript
import { createCoin, createMetadataBuilder } from '@zoralabs/coins-sdk';
import { createPublicClient, createWalletClient, http, recoverPublicKey } from 'viem';
import { privateKeyToAccount } from 'viem/accounts';
import { base } from 'viem/chains';
import { createTurboUploader } from '@ardrive/turbo-zora-uploader';

const account = privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`);
// Production by default: permanent and public; items over the free tier are paid. Small files signed by an EOA are free.
const uploader = createTurboUploader({ signer: { ...account, recoverPublicKey }, maxUsdc: 500_000n });

declare const imageFile: File; // the coin's image, with its MIME type as `type`

const { createMetadataParameters } = await createMetadataBuilder()
  .withName('My Coin')
  .withSymbol('MYC')
  .withDescription('Metadata and image stored on Arweave')
  .withImage(imageFile)
  .upload(uploader);

await createCoin({
  call: { ...createMetadataParameters, creator: account.address, currency: 'ETH' },
  walletClient: createWalletClient({ account, chain: base, transport: http() }),
  publicClient: createPublicClient({ chain: base, transport: http() }),
});
```

- **The pointer is https, media is `ar://ITEM_ID`.** With the default `uri: 'auto'`, a file of type `application/json` (the metadata Zora's builder uploads) returns `https://turbo-gateway.com/ITEM_ID`, and every other file `ar://ITEM_ID`. Zora's create API accepts only an `https://` or `ipfs://` pointer, so `uri: 'ar'` cannot create a coin.
- **Leave `skipMetadataValidation` unset.** turbo-gateway.com serves a fresh item at once as exactly `application/json`, so Zora's check passes. Another `gateway` must do the same: `application/json; charset=utf-8` fails the check.
- **`maxUsdc` is USDC base units per upload**: `500_000n` is 0.50 USDC. In the default `mode: 'auto'`, a file within the free tier is signed and free; a larger one is paid with x402 up to `maxUsdc`. With `mode: 'signed'`, `maxUsdc` is refused.
- **Smart-contract wallet**: signer `{ address, signTypedData }`, `mode: 'x402'` and `maxUsdc`. The wallet must be deployed.
- **Testnet**: `testnet: true` uploads work, but cannot create a coin: the testnet gateway, ar-io.dev, adds a charset to JSON, which fails Zora's check, and Zora's create API refuses Base Sepolia coins (a `coinAddress` revert).
- **Errors**: check `err.name`. `TurboPaymentError`: cannot pay, stop. `TurboSignerError`: the wallet refused or cannot sign; for a smart-contract wallet use `mode: 'x402'`. `TurboConfigError`: a bad option, or tags over 3072 bytes when the uploader can pay with x402.

Full guide: https://docs.ar.io/build/guides/zora-coin-metadata

### Register an ArNS name

```typescript
// `ario` is the signed client from Signer Setup.

// Check cost first (returned in mARIO)
const cost = await ario.getTokenCost({
  intent: 'Buy-Name', name: 'myapp', type: 'lease', years: 1,
});
console.log('Cost:', cost / 1_000_000, 'ARIO');

// Buy (mints an ANT as a Metaplex Core NFT)
await ario.buyRecord({ name: 'myapp', type: 'lease', years: 1 });
// type: 'lease' (1-5 years) or 'permabuy' (forever)
// fundFrom: 'balance' (default), 'stakes', 'withdrawal', 'plan', 'any' or 'turbo'
```

### Set a record on an ANT (point name to data)

```typescript
// `ario`, `rpc`, `rpcSubscriptions` and `signer` are from Signer Setup.
const record = await ario.getArNSRecord({ name: 'myapp' });
const ant = await ANT.init({
  processId: record.processId, // the ANT's MPL Core asset address
  rpc,
  rpcSubscriptions,
  signer,
});

// Point the base name at an upload
await ant.setBaseNameRecord({
  transactionId: manifestResponse.id, // Arweave TX ID
  ttlSeconds: 3600,
});
// Live at: https://myapp.turbo-gateway.com

// Point an undername at another upload
await ant.setUndernameRecord({
  undername: 'docs',
  transactionId: docsManifestId,
  ttlSeconds: 3600,
});
// Live at: https://docs_myapp.turbo-gateway.com
```

### Resolve an ArNS name

```typescript
import { ARIO } from '@ar.io/sdk';
import { createSolanaRpc } from '@solana/kit';

// Read-only: no signer needed
const ario = ARIO.init({ rpc: createSolanaRpc('https://api.mainnet-beta.solana.com') });

// Base name
const result = await ario.resolveArNSName({ name: 'ardrive' });
// { processId, txId, type, owner, name }

// Undername (use underscore separator)
const sub = await ario.resolveArNSName({ name: 'docs_ardrive' });
```

### Fetch data from a gateway

```typescript
import { createWayfinderClient } from '@ar.io/wayfinder-core';

// Direct fetch by TX ID
const byId = await fetch(`https://turbo-gateway.com/${txId}`);

// Fetch via ArNS name
const byName = await fetch('https://ardrive.turbo-gateway.com');

// Fetch with Wayfinder (verified, multi-gateway fallback)
const wayfinder = createWayfinderClient();
const viaWayfinder = await wayfinder.request('ar://ardrive');
```

### Query gateways and balances

```typescript
// `ario` can be the read-only client from the previous recipe.
const { items: gateways } = await ario.getGateways();
const gateway = await ario.getGateway({ address: 'solana-pubkey-here' });
const balance = await ario.getBalance({ address: 'solana-pubkey-here' });
const supply = await ario.getTokenSupply();
const epoch = await ario.getCurrentEpoch();
const demandFactor = await ario.getDemandFactor();
```

### Token conversion

```typescript
import { ARIOToken, mARIOToken } from '@ar.io/sdk';

new ARIOToken(1000).toMARIO();     // 1000 ARIO → 1000000000 mARIO
new mARIOToken(1000000).toARIO();  // 1000000 mARIO → 1 ARIO
// All protocol operations use mARIO internally (6 decimals)
```

## ArNS URL Patterns

ArNS names resolve as subdomains on ALL ar.io gateways:

```
https://<name>.<gateway>           → base name
https://<undername>_<name>.<gateway> → undername (UNDERSCORE, not dot)
```

Examples:
```
https://myapp.ar.io                → served by the ar.io gateway
https://myapp.turbo-gateway.com    → same content, different gateway
https://docs_myapp.ar.io           → "docs" undername
https://api_myapp.ar.io            → "api" undername
```

The `ar://` protocol works with Wayfinder: `ar://myapp`, `ar://docs_myapp`

## Gateway API Endpoints

Base URL: `https://<gateway>/`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/{txId}` | Fetch transaction/data-item content |
| GET | `/raw/{txId}` | Raw content (no manifest resolution) |
| GET | `/ar-io/resolver/{name}` | Resolve an ArNS name |
| GET | `/ar-io/info` | Gateway info (wallet, release, config) |
| GET | `/ar-io/healthcheck` | Health status |
| GET | `/ar-io/indexes` | Signed index publication: shared index bands, with file digests and BitTorrent magnet links, on gateways that publish. Verify before use: /build/advanced/index-publications |
| GET | `graphql` | GraphQL endpoint for querying transactions |

Public gateways: `turbo-gateway.com`, `perma.online`

## Key Constants

| Constant | Value |
|----------|-------|
| ARIO decimals | 6 (1 ARIO = 1,000,000 mARIO) |
| Total supply | 1,000,000,000 ARIO (fixed, non-inflationary) |
| Token standard | SPL Token on Solana |
| Min operator stake | 10,000 ARIO |
| Gateway registry cap | 3,000 |
| Name registry cap | 50,000 |
| Name characters | a-z, 0-9, hyphens (1-51 chars, no 43-char names) |
| Default undernames | 10 per name (up to 10,000) |
| Max lease duration | 5 years |
| Lease grace period | 2 weeks |
| Epoch duration | 24 hours |
| Solana TX fees | < 0.01 SOL per operation |
| Free upload limit | 105 KiB per item via Turbo, 10 MiB lifetime per wallet and per IP range |

### ArNS Pricing (Genesis Base Fees)

| Name Length | Fee (ARIO) |
|-------------|-----------|
| 1 char | 1,000,000 |
| 2 chars | 200,000 |
| 3 chars | 20,000 |
| 4 chars | 10,000 |
| 5 chars | 2,500 |
| 6 chars | 1,500 |
| 7 chars | 800 |
| 8 chars | 500 |
| 9 chars | 400 |
| 10 chars | 350 |
| 11 chars | 300 |
| 12 chars | 250 |
| 13+ chars | 200 |

Actual price = Base Fee x Demand Factor. Use `ario.getTokenCost()` to check live pricing.

## Critical Rules for Code Generation

- **Use `fetch` not `axios`** for HTTP requests
- **Create clients with `ARIO.init({ rpc })` from `@ar.io/sdk` v4.** Add `signer` and `rpcSubscriptions` for writes. `ARIO.mainnet()`, `new ARIO()` and the `@ar.io/sdk/node` import are v3 (AO) APIs and do not exist in v4
- **`ANT.init` is async** (`await ANT.init({ processId, rpc, rpcSubscriptions, signer })`)
- **ArNS undernames use underscores**: `docs_myapp.turbo-gateway.com` (NOT dots)
- **Set records on ANT instances** (`setBaseNameRecord`, `setUndernameRecord`), not on the ARIO client
- **All token amounts are in mARIO** (multiply ARIO by 1,000,000)
- **SOL is needed** for every write operation (Solana transaction fees)
- **`processId` in API responses** refers to the ANT's Metaplex Core NFT mint address (legacy field name)
- **Do NOT use `@solana/web3.js`** — it is deprecated. Use `@solana/kit`
- **Turbo and ar.io SDK use different signer formats** — Turbo takes `privateKey` as the base58 encoding of the full 64-byte secret key, with `token: 'solana'`; ar.io SDK takes a `@solana/kit` KeyPairSigner
- **Files up to 105 KiB upload free** via Turbo, within a 10 MiB lifetime allowance per wallet and another per IP range: no payment needed
- **ArNS names are NOT case-sensitive** — always lowercase at submission

## Full API Method Reference

### ARIO Read Methods (no signer needed)
`getInfo()`, `getTokenSupply()`, `getBalance({ address })`, `getBalances()`, `getArNSRecord({ name })`, `getArNSRecords()`, `getArNSRecordsForAddress({ address })`, `resolveArNSName({ name })`, `getGateway({ address })`, `getGateways()`, `getCurrentEpoch()`, `getEpoch({ epochIndex })`, `getDemandFactor()`, `getTokenCost({ intent, name, type, years? })`, `getCostDetails({ intent, fromAddress, fundFrom, name, type })`, `getPrimaryName({ address })`, `getPrimaryNames()`, `getArNSReturnedNames()`, `getArNSReturnedName({ name })`, `getRedelegationFee({ address })`

### ARIO Write Methods (require signer)
Amounts are mARIO (`number` or `mARIOToken`). Name purchases accept `fundFrom` (`'balance'` default, `'stakes'`, `'withdrawal'`, `'plan'`, `'any'`, `'turbo'`).

`transfer({ target, qty })`, `buyRecord({ name, type, years?, processId?, fundFrom? })`, `upgradeRecord({ name })`, `extendLease({ name, years })`, `increaseUndernameLimit({ name, increaseCount })`, `joinNetwork({ operatorStake, observerAddress?, allowDelegatedStaking?, minDelegatedStake?, delegateRewardShareRatio?, label?, note?, fqdn?, port?, protocol?, properties? })`, `leaveNetwork()`, `updateGatewaySettings({...})`, `increaseOperatorStake({ increaseQty })`, `decreaseOperatorStake({ decreaseQty, instant? })`, `delegateStake({ target, stakeQty })`, `decreaseDelegateStake({ target, decreaseQty, instant? })`, `redelegateStake({ source, target, stakeQty, vaultId? })`, `instantWithdrawal({ gatewayAddress?, vaultId })`, `cancelWithdrawal({ gatewayAddress?, vaultId })`, `setPrimaryName({ name })`, `requestPrimaryName({ name })`, `createVault({ quantity, lockLengthMs })`, `extendVault({ vaultId, extendLengthMs })`, `increaseVault({ vaultId, quantity })`, `revokeVault({ vaultId, recipient })`, `saveObservations({ reportTxId, failedGateways })`

### ANT Methods
`await ANT.init({ processId, rpc, rpcSubscriptions?, signer? })` — initialize an ANT client (`rpcSubscriptions` and `signer` for writes)
`ANT.spawn({ rpc, rpcSubscriptions, signer, state: { name, ... } })` — mint a new ANT (Metaplex Core NFT); returns `{ processId, mint, signature }`
`getInfo()`, `getState()`, `getRecord({ undername })`, `getRecords()`, `getOwner()`, `getControllers()`
`setBaseNameRecord({ transactionId, ttlSeconds })`, `setUndernameRecord({ undername, transactionId, ttlSeconds })`, `removeRecord({ undername })`, `transfer({ target })`, `addController({ controller })`, `removeController({ controller })`, `setName({ name })`, `setTicker({ ticker })`

### Turbo Methods
`TurboFactory.authenticated({ privateKey, token })` or `TurboFactory.unauthenticated()`
`upload({ data, dataItemOpts? })`, `uploadFile({ fileStreamFactory, fileSizeFactory, dataItemOpts? })`, `uploadFolder({ folderPath, dataItemOpts?, manifestOptions? })`, `getBalance()`, `getUploadCosts({ bytes: [size] })`, `topUpWithTokens({ tokenAmount })`, `shareCredits({ approvedAddress, approvedWincAmount, expiresBySeconds? })`, `revokeCredits({ revokedAddress })`, `getCreditShareApprovals({ userAddress })`; `dataItemOpts: { tags?, paidBy?: string[] }` on every upload method

## Testnet Sandbox (test without spending real value)

Build and test the full stack — upload, payment, ArNS, and gateway — on **Solana devnet** with a
faucet-funded staging ARIO token. Nothing costs real money and nothing is permanent.

| Service | URL |
|---|---|
| Upload API | `https://upload.services.ar-io.dev` |
| Payment API | `https://payment.services.ar-io.dev` |
| Gateway (serve / resolve / GraphQL) | `https://ar-io.dev` |
| ARIO faucet | `https://faucet.services.ar-io.dev` |

Staging ARIO mint: `6vTw5CysRXQ4ybbHkDUiisHWVsBeMtUzYvJqs2iqHyaN` (Solana devnet, 6 decimals).

```typescript
// Turbo SDK against the sandbox (Solana devnet signer)
const turbo = TurboFactory.authenticated({
  signer,
  token: 'solana',
  gatewayUrl: 'https://api.devnet.solana.com', // Solana RPC to verify funding txs — NOT the ar.io gateway
  uploadServiceConfig:  { url: 'https://upload.services.ar-io.dev' },
  paymentServiceConfig: { url: 'https://payment.services.ar-io.dev' },
});
// Read bytes back from the gateway: https://ar-io.dev/raw/<id>
```

Rules that will bite you:
- **Data is ephemeral** — purged after ~3 days, never posted to mainnet Arweave.
- `x-ar-io-verified: false` on sandbox data is **expected**, not an error.
- Uploads are free up to **5 MiB per item** (100 MiB lifetime per wallet and per IP), far more than mainnet's 105 KiB; max item **10 MiB**. `GET https://upload.services.ar-io.dev/info` reports the current limits.
- ArNS names bought **through the bundler** must be **≥ 8 characters**; buying directly via
  `@ar.io/sdk` has no such floor.
- Only testnet funding tokens are accepted (`ario`, `solana`, `base-eth`); mainnet tokens are rejected.
- **The sandbox needs no USDC.** Its x402 endpoints answer `402` asking for Base Sepolia USDC; that is the x402 path, not the free tier. Upload with the devnet Solana signer through `upload` or `/v1/tx` and an item under 5 MiB is free.
- **Stay on the sandbox hosts.** `upload.ardrive.io`, `turbo.ardrive.io` and `upload.services.ar.io` are mainnet. Other bundlers that accept devnet SOL do not land data on the ar.io sandbox gateway or under its ArNS names.
- **The faucet needs a human once** — its GitHub OAuth can't be completed headlessly. Have a person
  claim to the agent's wallet, then everything else is scriptable.

Full guide: https://docs.ar.io/build/testnet

## Documentation

Full docs: https://docs.ar.io
- Agent entry points (llms.txt, SKILL.md, per-SDK llm.txt): https://docs.ar.io/build/agents
- SDK reference: https://docs.ar.io/sdks/ar-io-sdk
- Turbo SDK: https://docs.ar.io/sdks/turbo-sdk
- turbo-upload: https://docs.ar.io/sdks/turbo-upload
- Zora coin metadata: https://docs.ar.io/build/guides/zora-coin-metadata
- Gateway API: https://docs.ar.io/apis/ar-io-node
- ArNS guide: https://docs.ar.io/learn/arns
- Wayfinder: https://docs.ar.io/sdks/wayfinder
- Testnet sandbox: https://docs.ar.io/build/testnet
