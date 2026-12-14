# muschipay
Retro 1970s hardware-inspired Solana Pay POS terminal in a single HTML file. Convert IDR/EUR/SGD to USDC, split bills, run an Open Tip Jar, auto-verify payments on Solana Mainnet, and print verifiable thermal-style PNG receipts with zero middleman fees.
# MUSCHIPAY // POS-76

A retro, tactile **Solana Pay (USDC)** point-of-sale terminal built as a zero-dependency, single-file HTML5 web app under the **Der Muschimeister** ecosystem.

Turn any phone or browser into a non-custodial USDC register—enter amounts in local currency, generate Solana Pay QR codes or locked checkout links, automatically verify transactions on Solana Mainnet, and export thermal-style receipt images.

---

## Features

- **Multi-Currency Calculator:** Input prices directly in **USDC**, **IDR**, **EUR**, or **SGD** with live CoinGecko FX rate conversion (plus fallback estimates).
- **Adding-Machine Tape & Bill Splitting:** Queue multiple line items (`+ ITEM`), add quick tips (`+5%`, `+10%`, `+15%`), split totals (`÷2` to `÷5`), or switch to **Open Tip Jar** mode so senders choose their own amount.
- **Solana Pay QR & Checkout Links:**
  - Generates standard `solana:` QR codes (`spl-token=USDC` + unique `reference` key) for Phantom, Solflare, and Backpack.
  - **Browser Wallet Support:** Direct one-click USDC transfer via injected browser wallets (`window.phantom.solana`, `solflare`, `solana`).
  - **Locked Pay Links:** Share a URL (`?to=...&amt=...&ref=...`) that opens straight into locked customer checkout mode.
- **Automatic On-Chain Verification:** Polls Solana Mainnet RPCs every 4 seconds (`AUTO:ON`) to detect the reference key, stamp the receipt **PAID & VERIFIED**, and generate a shareable **Proof URL** (`?sig=...`).
- **Thermal Dot-Matrix Receipt & Tape Log:**
  - Renders a downloadable/shareable high-res PNG receipt complete with a geometric monogram stamp, barcode, and transaction signature.
  - Stores local receipt history in `localStorage` with one-click **CSV export** and optional custom Mainnet RPC support.
- **Zero-Asset Retro Audio & Built-In Guide:** Synthesizes mechanical key clicks, thermal print bursts, and a cash-register bell via the Web Audio API, paired with a collapsible **GUIDE** drawer for first-time users.

---

## Quick Start

1. **Host or Open Locally:** Open `muschipay-terminal-v3.html` directly in any modern browser or host it on **GitHub Pages** (required for camera/wallet deep-links and shareable Pay Links).
2. **Set Your Wallet:** Paste your Solana public address, enter your shop/alias name, and tap **Save Profile**.
3. **Create an Invoice:** Enter an amount (or choose **Open Tip Jar**) and tap **ISSUE & PRINT**.
4. **Get Paid & Verify:** Have the payer scan the QR code inside **Phantom**, **Solflare**, or **Backpack** (or use **Browser Wallet** / **Mobile Wallet App**). Once confirmed on-chain, share the PNG receipt or Proof URL.

---

## Notes & Caveats

- **Non-Custodial:** Funds settle directly peer-to-peer to the configured Solana wallet address with zero platform fees.
- **Network Fees:** Payers need **USDC on Solana** plus a small amount of **SOL** to cover Solana network transaction fees.
- **In-App Wallet Scanning:** For reliable pre-filled USDC amounts, payers should scan the QR code from inside their Solana wallet's built-in QR scanner rather than a default phone camera app.

---

## Tech Stack

- Vanilla HTML5, CSS3, and JavaScript (Single-File Architecture)
- [`@solana/web3.js`](https://github.com/solana-labs/solana-web3.js) (v1.95.3 IIFE)
- [`QRCode.js`](https://github.com/davidshimjs/qrcodejs)
- Web Audio API & H
- TML5 Canvas 2D
