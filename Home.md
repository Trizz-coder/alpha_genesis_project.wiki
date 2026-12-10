
# Alpha Genesis Project — Wiki

**Alpha Genesis Crypto Suite** & **Alpha Grid Markets** — a multi-chain
cryptocurrency and trading platform built with Vite, TypeScript, Tailwind CSS
and PWA support.

## Getting Started

1. Install dependencies:
   `npm install`
2. Configure the environment:
   `cp .env.example .env`
   Then fill in `GEMINI_API_KEY` and your RPC endpoints.
3. Start the development server:
   `npm run dev`
4. Build for production:
   `npm run build`
5. Type-check without emitting:
   `npm run lint`

`.env` is gitignored. Never commit it — only `.env.example` belongs in the
repository.

## Architecture

| Module | What it does |
| --- | --- |
| Alpha Genesis Crypto Suite | Multi-chain wrapped asset architecture, vaults, and Zone/testnet connectivity for BTC, ETH and AGW |
| Alpha Grid Markets | AI-assisted trading workflows, market insights, conversion and settlement |
| Client & PWA | Responsive web and mobile-ready interface in Vite, TypeScript and Tailwind |

## Repository Layout

src/          React application and market engine server/       Express server modules contracts/    AlphaGenesisWrapper.sol, AlphaGenesisWrapperBasket.sol pallets/      Substrate pallets ilp/          Interledger protocol router scripts/      Parachain and wallet helpers platform/     Wallet adapter (EVM, Solana, Polkadot, Keplr) three/        3D visual layer

## Market Data

Prices are fetched directly from CoinGecko in the browser — no backend
required. `src/services/marketDataStream.ts` exports `fetchMarketSnapshot()`,
which returns a snapshot tagged `coingecko-live` or `offline-reference`. The
reference list is used only when the network call fails, and is never cached.

The Diagnostics screen shows which source is active. If it reads
`Local Reference` where you expect `CoinGecko Live`, the fetch failed — that
screen names the reason.

The WebSocket path (`MarketDataStream`, `/ws/markets`) is retained for a
streaming provider but is not required for the asset table.

## Chains and Assets

| Chain family | Libraries |
| --- | --- |
| Cosmos | `@cosmjs/stargate`, `@cosmjs/proto-signing`, `@cosmjs/crypto` |
| Substrate / Polkadot | `@polkadot/api`, `@polkadot/keyring`, `@polkadot/extension-dapp` |
| Bitcoin | `bitcoinjs-lib`, `bip32`, `bip39`, `tiny-secp256k1` |
| EVM | `ethers` |
| Solana | `@solana/web3.js` |

Cryptographic primitives come from `@noble/curves`, `@noble/hashes` and
`@noble/post-quantum`.

BTC, ETH, SOL, DOT, ATOM and USDC have live market prices. AGW has none and is
labelled app-assigned until `AlphaGenesisWrapperBasket` is deployed to
Sepolia.

## Post-Quantum Signing

`src/engine/pqCryptoEnvelope.ts` defines hybrid signature envelopes supporting
`HYBRID_ED25519_MLDSA65`, `HYBRID_ECDSA_MLDSA65` and `SLH_DSA_SHA2_256S`.

Envelopes carry a canonical SHA3-256 digest (sorted keys, undefined values
removed), a mandatory classical signature for the hybrid algorithms, and a
`createdAtIso` that verification enforces against a validity window. A stale
envelope is rejected.

The verifier implementation lives in `pqVerifierRegistry.ts`; the types and the
`verifyPqEnvelope` function live in `pqCryptoEnvelope.ts`. The dependency runs
one way only.

## Secrets

Server-side secrets are configured through the deployment's secret store, not
in source. They include `GEMINI_API_KEY`, `KRAKEN_API_KEY`, `KRAKEN_API_SECRET`,
`ALPHA_ZONE_MNEMONIC`, `ALPHA_ZONE_RPC_URL`, `ALPHA_ZONE_COUNTERPARTY_ADDRESS`
and the `IBKR_*` set.

Anything reaching the browser must be treated as public. `firebase-admin`,
`@google/genai` and private key material must never be imported into client
code.

## Alpha Genesis Zone

The zone is a Cosmos chain (`alphagenesiszone`, prefix `alpha`, denom `stake`)
with an IBC counterparty and Hermes v1.13.2 relaying over channel-0. The
rollout panel tracks eight steps; the rebuild runbook in this repository
covers reconstructing the devnet from a bare binary.

The zone requires a running chain and a reachable RPC. The deployed static
frontend has no server, so `/api/zone/*` routes return 404 there by design —
those endpoints need the Express app running.

## Security

See [SECURITY.md](../blob/main/SECURITY.md) for the reporting policy and the
areas in scope.

## Deployment

The frontend deploys to Vercel as a static site. `vercel.json` supplies the SPA
fallback so client routes resolve. There is no API layer in that deployment,
so any feature depending on `/api/*` requires the Express server hosted
separately.