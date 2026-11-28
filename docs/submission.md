# Veil — reusable submission copy

Neutral copy for hackathons, grants, and demo days. Adapt only the event-specific fields (category labels, partner-track names, build-timing questions). Nothing below names a specific event.

## Project name

```
Veil
```

## One-liner (≤140 chars)

```
Payment links, QR checkout and scheduled payroll for Solana vendors, with Umbra-powered privacy.
```

Stronger alternative, if the private flow demos reliably:

```
Private payment links and payroll for Solana vendors — accept USDC without exposing your income.
```

## Category

Pick the closest option the form offers. Where a DeFi category has subcategories, use **DeFi → Payments & Stablecoins**.

## Tech stack

React, TypeScript, Vite, Tailwind CSS; FastAPI, PostgreSQL; Solana, Anchor/Rust, SPL tokens, Umbra SDK; FossaPay; WhatsApp Cloud API.

## Description

```
Veil is a payments and payroll app for the vendors, freelancers and small teams who get paid in stablecoins on Solana. Accepting USDC today usually means sharing long wallet addresses, matching transfers by hand, and exposing every payment — and every salary — on a public ledger. Veil replaces that with one link.

A vendor connects a Solana wallet, creates a payment request and shares a checkout link or QR code in any chat. The customer pays from any Solana wallet; no Veil account is required. Veil never holds the money in the direct-payment flow — it records a payment intent and verifies the settled transaction on-chain before marking it paid. Payroll works the same way: add recipients manually or import a CSV, set a release date, fund the payroll once, and release payouts when due.

Privacy is the core of the product. Veil integrates Umbra for private USDC checkout and encrypted payroll vaults, so amounts and balances aren't published on-chain. We also built a native Anchor escrow program for conditional, non-custodial settlement: funds sit in a PDA vault and can only be released to the committed recipients at the committed time, with cancel and refund paths. A WhatsApp bot creates payment intents from chat, and FossaPay settles fiat payments to a Nigerian bank account.

Veil is built with React/TypeScript on the frontend, FastAPI/PostgreSQL on the backend, and Anchor/Rust plus the Umbra SDK on Solana. Live at https://yourveil.xyz.
```

## Solana integration blurb

Use for a general "Best App on Solana" / "Solana integration" field.

```
Veil is Solana-native end to end. Merchants authenticate by signing a challenge with their Solana wallet (no passwords), and the backend verifies the signature before issuing a JWT. Payments are USDC (SPL) and native SOL transfers that the payer signs from any wallet; the backend independently verifies each signature against the chain — checking that the transaction succeeded, matches the recipient and mint, and moved at least the requested amount — before marking an intent paid. On the program side, we wrote an Anchor escrow program with PDA-owned vaults that enforces recipients, amounts, release times, batch payouts, cancellation and refunds. We also integrated Umbra's Solana SDK for private USDC checkout and encrypted payroll deposits/withdrawals, plus FossaPay to settle fiat payouts to Nigerian bank accounts.
```

## DeFi integration blurb

Use for a DeFi / payments / stablecoin track.

```
Veil's DeFi layer is a non-custodial settlement and payroll vault system on Solana. The Anchor program creates one escrow PDA per agreement (["escrow", depositor, escrow_id]) and a program-owned token vault (["vault", escrow]). Depositors commit funds with a fixed mint, total amount, recipient list and release_at; once locked, recipients and amounts are immutable. After the release window, anyone can trigger batched payouts, but the program only transfers each recipient's committed amount to their committed wallet, tracks releases with a bitmap to prevent double payment, and exposes cancel (unfunded) and refund (pre-release) paths. The backend reads and parses the on-chain account layout and reconciles it with Postgres, so the database can never authorize a payout on its own. On top of this, Umbra's encrypted payroll vault lets employers deposit USDC once and run the release flow while amounts and balances stay off the public ledger.
```

## Links

- **Live:** https://yourveil.xyz
- **Repository:** https://github.com/Treasure-cd/veil-app
- **Umbra integration:** https://github.com/Treasure-cd/veil-app/blob/main/frontend/src/lib/umbra.ts
- **Escrow program:** https://github.com/Treasure-cd/veil-app/blob/main/programs/veil_escrow/src/lib.rs
- **Escrow backend:** https://github.com/Treasure-cd/veil-app/blob/main/backend/app/services/solana_escrow.py

## Suggested 90-second demo

1. Connect a wallet and create a payment request.
2. Open the checkout link in a second wallet and pay with USDC.
3. Show the transaction confirmed on Solana and the intent marked paid.
4. Create a payroll group from a CSV, fund the vault, and release.
5. Open `/escrow`, create an agreement, initialize, fund, lock, and release after the scheduled time.
6. If the private flow works on the target cluster, show a private USDC checkout.

## Submission notes

- **Program address:** `8FD1Wg64zrjWZ75bRU1SMotq3jms1BJU1wtNpLacGfnn` is deployed on devnet and its config is initialized with devnet USDC. It is not deployed on mainnet, so leave the contract field empty for a mainnet-only submission.
- **Escrow UI:** the Anchor program, backend service, and `/escrow` workspace are all implemented; use the UI for the demo.
- **Privacy claims:** keep the Umbra wording only if the private checkout/payroll flow works on the cluster you demo. Otherwise swap "integrates Umbra" for "is designed around Umbra," and "private USDC checkout" for "private settlement in progress."
- **Build timing:** the repository's first commit is 2026-11-03. Answer each event's build-timing question truthfully and disclose prior work where the form allows it.
