# Jetton Creator — token creation web app for TON

A static web page that lets anyone create a standard TON token (Jetton, TEP-74)
from their own wallet: fill in name / symbol / supply, connect a TON Connect
wallet, approve one transaction — the official Jetton master contract is
deployed and the full supply is minted to the creator, who stays admin.

**Current stage: TON testnet, service fee off.** Test tokens have no value.

## What's inside

- `dist/` — the built site (this is what gets hosted): `index.html`, `app.js`,
  `tonconnect-manifest.json`, `icon.png`.
- `src/jetton.js` — deploy logic: TEP-64 on-chain metadata cell, minter data
  cell, mint message (mirrors the official `JettonMinter` wrapper).
- `src/config.js` — the only file to touch for the mainnet switch (below).
- `contracts/` — Jetton master + wallet code, compiled from the official
  sources in `vendor/token-contract` (ton-blockchain/token-contract).
- `scripts/compile-contracts.mjs` — recompiles the contracts (`npm run compile`).
- `test/verify.mjs` — offline checks of the deploy logic (`npm test`).

## Run locally

```bash
npm install
npm run build
npx serve dist        # or any static file server
```

## Host on GitHub Pages

1. Create a public repo and upload the contents of `dist/` to its root.
2. Repo Settings → Pages → deploy from branch `main`, folder `/ (root)`.
3. **Edit `tonconnect-manifest.json`**: set `url` to the Pages URL and
   `iconUrl` to `<Pages URL>/icon.png`. TON Connect needs these to match the
   real site, otherwise wallets may refuse to connect.
4. Rebuild not needed — the manifest is read at runtime.

## Test it (testnet)

1. Install Tonkeeper and switch it to **testnet** (Settings → Dev settings /
   network), or use any testnet-capable TON Connect wallet.
2. Get free test TON from **@testgiver_ton_bot** on Telegram.
3. Open the site, connect the wallet, create a token, approve.
4. After ~30 s the token appears in the wallet; the master address shown on
   the page opens in https://testnet.tonviewer.io.

## Go mainnet + turn on the fee (later, deliberate step)

In `src/config.js`:

```js
export const NETWORK = 'mainnet';
export const SERVICE_FEE_TON = 1;          // charged per creation
export const FEE_WALLET = 'UQ…';           // fee collector address
```

Then `npm run build` and re-upload `dist/`. The fee is collected as a separate
message inside the same wallet transaction the user approves — the page never
custodies anything. Also update the testnet wording/badge in
`public/index.html` before rebuilding.

## Safety notes

- The page never asks for a seed phrase or private key; all signing happens in
  the user's own wallet via TON Connect.
- Contracts are the unmodified official TON token contracts, compiled from
  source in this repo — no custom contract code.
