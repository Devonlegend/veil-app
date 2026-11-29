# Veil

### Private payments and payroll on Solana.

Veil is a payment and payroll platform for vendors, freelancers and small businesses who get paid in stablecoins. It brings payment requests, checkout links, QR codes, WhatsApp checkout, scheduled payroll and opt-in escrow into one place, and uses Umbra's privacy protocol so that what you earn doesn't have to sit on a public ledger.

**Live app:** [www.yourveil.xyz](https://www.yourveil.xyz)

**Demo video (57s, MP4):** [Open the demo release](https://github.com/Devonlegend/veil-app/releases/tag/demo-video)

**Escrow program (devnet):** [`8FD1Wg64zrjWZ75bRU1SMotq3jms1BJU1wtNpLacGfnn`](https://explorer.solana.com/address/8FD1Wg64zrjWZ75bRU1SMotq3jms1BJU1wtNpLacGfnn?cluster=devnet)

> **Status:** Working prototype. Payment links, WhatsApp checkout, payroll, and opt-in escrow are implemented. The escrow program is deployed on devnet; the mainnet deployment is pending. Private checkout and payroll vaults use Umbra where the connected cluster and wallet support it; fiat settlement requires FossaPay credentials. See [Project Status](#project-status) for the full breakdown.

---

## Demo

- **Live app:** https://www.yourveil.xyz
- **Demo video (MP4, 57s):** https://github.com/Devonlegend/veil-app/releases/tag/demo-video
- **What the video shows:** WhatsApp checkout, creating a payment request and QR code, the transaction list, the escrow workspace, and payroll.

## Deployed Program

Veil's escrow program is a Rust program built with **Anchor** and deployed to **Solana devnet**. It is not a generic SPL transfer: it enforces the committed recipients and amounts, gates release by time, supports batched releases, and exposes cancel and refund paths.

| Network | Program ID | Framework |
|---|---|---|
| Devnet | `8FD1Wg64zrjWZ75bRU1SMotq3jms1BJU1wtNpLacGfnn` | Anchor / Rust |

- **Explorer:** https://explorer.solana.com/address/8FD1Wg64zrjWZ75bRU1SMotq3jms1BJU1wtNpLacGfnn?cluster=devnet
- **ProgramData:** `5sHQek81zhnwUmr2kxoQ2dDa5qt7WKsa3PSjjcVts3si`
- **Config PDA:** `3CwD96BYJy1k4LR9grcCkTg76tKyZZSaekVVQJ7gZNqp` (initialized with devnet USDC `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`)
- **Mainnet:** not deployed yet.

---

## The Problem

**Getting paid is hard for small vendors.** For social commerce vendors and independent businesses, collecting payment often means switching between apps, waiting for delayed bank alerts, and dodging fake receipts.

**Crypto fixes speed, but adds friction.** Stablecoins on Solana are fast and resist inflation, but accepting them manually means:
- Generating and sharing long wallet addresses.
- Explaining payment instructions to customers.
- Tracking incoming transactions by hand.
- Coordinating multiple transfers when paying staff or collaborators.

**Public blockchains expose everything.** Every payment is recorded openly. A vendor who accepts crypto exposes their full transaction history, their customers and their balance to anyone who looks up their wallet. A team paid on-chain publishes everyone's salary. For people whose income is their livelihood, that is a real cost, and it keeps many from using crypto payments at all.

## The Solution

Veil provides one interface for collecting payments and paying people, designed so that financial details don't have to be public.

Vendors create payment requests, share a checkout link or QR code in any chat, and let customers pay from their own Solana wallet. For payroll, vendors prepare a list of recipients, import it from a CSV, and schedule a release date.

Veil integrates Umbra for private USDC checkout and encrypted payroll vaults. The public checkout rail remains a standard SPL transfer; the private rail uses Umbra where the connected cluster and wallet support it.

---

## Features

### 1. Privacy

Veil integrates Umbra for private USDC checkout and encrypted payroll vaults. The goal is for payment amounts and balances to stay off the public ledger, and for payroll amounts to stay hidden from other recipients and outside observers.

**Status:** the Umbra integration is implemented in the app (`frontend/src/lib/umbra.ts`). The privacy guarantee depends on the rail used: public checkout is a normal SPL transfer; private checkout uses Umbra shielded notes; fiat settlement is handled by FossaPay. Private flows require a cluster supported by Umbra and a wallet that can sign the required transactions.

### 2. Payment Collection

Vendors generate payment requests containing a description, an amount and a preferred token. Each request is shared as a payment link or QR code. Customers open the link, connect their Solana wallet and complete the payment. Customers do not need a Veil account.

**Implemented:** a WhatsApp bot creates payment intents from chat and replies with a checkout link. The web app exposes the same checkout flow.

**Planned integrations:**
- A Telegram bot for generating payment requests from chat.
- NFC tap-to-pay, allowing compatible phones to act as payment terminals, a point of sale with no extra hardware.

### 3. Multi-token Payments

The prototype supports:
- USDC
- SOL
- USDT on networks where the mint is configured

Stablecoins give vendors a payment option that is less exposed to cryptocurrency price swings.

### 4. Payroll Management

Veil is designed to simplify payments to employees, contractors and other recipients. Vendors specify:
- Recipient names.
- Solana wallet addresses.
- Payment amounts.
- A release date and time.

Recipients can be entered one by one or imported from a CSV file. Payroll funding uses the Umbra encrypted vault where supported; release sends verified USDC payouts to each recipient. FossaPay can settle fiat payouts to Nigerian bank accounts. Recurring schedules (weekly, bi-weekly and monthly) are planned.

### 5. Fund Management

Veil's payroll workflow is designed around a vault that holds funds until their scheduled release, so a payroll can be funded once instead of through many individual transfers. The aim is for individual recipient amounts to stay hidden from other recipients and from outside observers.

**Status:** implemented with the Umbra encrypted payroll vault. Funds are deposited once, then released to recipients. The separate escrow program handles conditional payments and is documented below.

### 6. Escrow

The Anchor escrow program (`programs/veil_escrow`) holds one SPL token per agreement in a PDA-owned vault. The depositor commits a recipient list, amounts and a release time. After the release window, anyone can release recipients in batches; the program enforces destinations and amounts, prevents double payment with a bitmap, and exposes cancel (unfunded) and refund (pre-release) paths. The `/escrow` workspace and the API are included.

---

## How It Works

### Payment Collection

1. A vendor connects their Solana wallet.
2. The vendor creates a payment request.
3. Veil generates a payment link and QR code.
4. The vendor shares it with the customer in any chat.
5. The customer opens the link and connects their wallet.
6. The customer approves and signs the transaction.
7. Funds are transferred to the vendor's wallet.

Private checkout changes step 7 so the payment is routed through Umbra where supported, rather than directly to the vendor's main wallet. The public rail remains a standard on-chain transfer.

### Payroll

1. A vendor prepares a payroll list.
2. Recipient details and amounts are added individually or imported through CSV.
3. The vendor chooses a release date and time.
4. Funds are prepared and held through the vault workflow.
5. Payouts are released on schedule.

---

## Technology Stack

### Frontend
- React, TypeScript, Vite, Tailwind CSS, React Router
- `@solana/web3.js`, `@solana/kit`, Wallet Standard, Solana Wallet Adapter
- `@umbra-privacy/sdk` for private USDC notes and encrypted payroll vaults

### Backend
- Python, FastAPI, SQLModel, SQLAlchemy (async), PostgreSQL, Alembic
- `solana-py` / `solders` for on-chain account parsing and transaction verification
- FossaPay for naira settlement; WhatsApp Cloud API for chat checkout

### Blockchain
- Solana (devnet deployment; mainnet-capable)
- Anchor / Rust escrow program
- SPL Token and Associated Token Accounts
- Umbra privacy protocol

### Authentication

Veil uses wallet-based authentication. Users connect their Solana wallet and sign a challenge message. The backend verifies the signature and issues a JSON Web Token (JWT) for subsequent requests. This avoids requiring a conventional password-based account.

---

## Solana Integrations

Veil uses Solana libraries and SDKs across the stack:

| Area | Implementation |
|---|---|
| Escrow program | `programs/veil_escrow` — Anchor/Rust; PDA accounts, SPL Token CPI, time-gated batched releases, release bitmap, allowlist/pause, cancel/refund |
| Client transactions | `frontend/src/lib/escrow.ts` — manual Anchor instruction encoding with `@solana/web3.js`; `frontend/src/lib/umbra.ts` — Umbra notes, ZK proofs and encrypted payroll vault |
| Wallet authentication | `backend/app/routers/auth.py` — ed25519 challenge signature verification and JWT issuance |
| Backend chain reader | `backend/app/services/solana_escrow.py` — `solders`/`solana-py` account parsing and transaction verification |
| Payments | USDC/SOL SPL transfers, associated token accounts, on-chain confirmation checks |
| Privacy | Umbra shielded USDC checkout and encrypted payroll deposits/withdrawals |

---

## Architecture

Veil separates its frontend, backend and blockchain responsibilities.

```text
                 VEIL
                  |
       +----------+----------+
       |                     |
    FRONTEND               BACKEND
       |                     |
       |                 FastAPI
       |                     |
       |              Authentication
       |              Payment APIs
       |              Payroll APIs
       |              Webhooks
       |                     |
       |                 PostgreSQL
       |
       +-------- Solana --------+
                    |
              Wallets & SPL tokens
                    |
              Anchor escrow program
                    |
              Umbra privacy protocol
```

### Repository Structure

```text
veil/
├── frontend/
│   ├── src/
│   │   ├── lib/escrow.ts
│   │   ├── lib/umbra.ts
│   │   ├── pages/Escrow.tsx
│   │   └── ...
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── alembic/
│   ├── app/
│   │   ├── models/
│   │   ├── routers/
│   │   │   └── escrow.py
│   │   └── services/
│   │       └── solana_escrow.py
│   ├── core/
│   ├── main.py
│   ├── pyproject.toml
│   └── ...
│
├── programs/
│   └── veil_escrow/
│       ├── src/
│       └── tests/
│
├── docs/
│   ├── solana-payroll-escrow.md
│   └── escrow-implementation.md
│
├── Anchor.toml
└── README.md
```

The frontend handles the user interface, wallet interactions, transaction signing and communication with the backend. The backend handles authentication, data persistence, API operations and server-side business logic. The Anchor program enforces escrow rules on-chain. Blockchain transactions are signed by users through their connected wallets.

---

## Getting Started

### Prerequisites

- Node.js 20+
- pnpm
- Python 3.14+
- uv
- PostgreSQL
- Rust, Solana CLI and Anchor (for the escrow program)
- A Solana-compatible wallet, such as Phantom or Solflare

### 1. Clone the Repository

```bash
git clone https://github.com/Devonlegend/veil-app.git
cd veil-app
```

### 2. Set Up the Backend

```bash
cd backend
```

Install dependencies using uv:

```bash
uv sync
```

Create the environment file and set at least the following:

```bash
cp .env.example .env
```

- `DATABASE_URL_DEV` — PostgreSQL connection string
- `JWT_SECRET` — at least 32 characters
- `SOLANA_NETWORK=devnet` and `SOLANA_RPC_URL=https://api.devnet.solana.com`
- `ESCROW_PROGRAM_ID=8FD1Wg64zrjWZ75bRU1SMotq3jms1BJU1wtNpLacGfnn`
- `FOSSAPAY_API_KEY`, `FOSSAPAY_SECRET`, `FOSSAPAY_WEBHOOK_SECRET` — required by the settings model; use placeholders for a crypto-only local demo (fiat calls will not work)

See `core/config.py` for all fields and `backend/.env.example` for a template.

Ensure PostgreSQL is running and the database is configured, then run migrations:

```bash
uv run alembic upgrade head
```

Start the development server:

```bash
uv run uvicorn main:app --reload
```

The API is available at `http://localhost:8000`, with interactive documentation at `http://localhost:8000/docs`.

### 3. Build the Escrow Program

The program is already deployed on devnet at `8FD1Wg64zrjWZ75bRU1SMotq3jms1BJU1wtNpLacGfnn`. To build it locally:

```bash
anchor build
```

To deploy your own instance to devnet:

```bash
anchor deploy --provider.cluster devnet
```

Set the resulting program ID in `ESCROW_PROGRAM_ID` (backend) and `ESCROW_PROGRAM_ID`/`VITE_ESCROW_PROGRAM_ID` (frontend). The devnet config PDA is already initialized with devnet USDC; a fresh deployment must call `initialize_config` with the upgrade authority and the allowed mint list before creating escrows.

### 4. Set Up the Frontend

Open another terminal:

```bash
cd frontend
pnpm install
```

Create the frontend environment file:

```bash
cp .env.example .env.local
```

Set `API_URL=http://localhost:8000`, `SOLANA_NETWORK=devnet`, and `ESCROW_PROGRAM_ID=8FD1Wg64zrjWZ75bRU1SMotq3jms1BJU1wtNpLacGfnn`, then start the development server:

```bash
pnpm dev
```

Vite prints the local development URL in the terminal. The escrow feature is opt-in: leave the program ID empty to disable it.

---

## API

The backend exposes versioned routes under `/v1`.

| Route | Purpose |
|---|---|
| `/v1/auth/challenge` | Generate a wallet authentication challenge |
| `/v1/auth/login` | Verify a wallet signature and issue a JWT |
| `/v1/payments/intents` | Payment intents, checkout links and confirmation |
| `/v1/payroll/groups` | Payroll groups, vault funding and release |
| `/v1/escrow/agreements` | Escrow drafts, on-chain confirmations and reconciliation |
| `/v1/whatsapp` | WhatsApp inbound messages and checkout links |
| `/v1/webhook` | FossaPay/Paj webhook handling |

For complete request and response specifications, see the generated FastAPI documentation at `/docs`.

---

## Project Status

Veil is under active development.

| Component | Status |
|---|---|
| FastAPI backend | Implemented |
| Database models and migrations | Implemented |
| Wallet-based authentication | Implemented |
| Frontend | Implemented |
| Payment requests, links and QR | Implemented |
| USDC and SOL payments | Implemented |
| USDT support | Implemented where the mint is configured |
| WhatsApp checkout bot | Implemented; requires WhatsApp credentials |
| Payroll entry and CSV import | Implemented |
| Payroll vault funding (Umbra) | Implemented; cluster-dependent |
| Escrow program (Anchor/Rust) | Deployed on devnet |
| Escrow API and `/escrow` UI | Implemented |
| FossaPay naira settlement | Implemented; requires production credentials |
| Private settlement (Umbra) | Implemented; cluster-dependent |
| Escrow mainnet deployment | Planned |
| Recurring payroll schedules | Planned |
| Telegram bot | Planned |
| NFC tap-to-pay | Planned |

Feature availability may change as development progresses.

---

## Roadmap

- [x] Support Tether USDT on networks where the mint is configured.
- [x] Complete private checkout and payroll vault integration with Umbra.
- [x] Complete frontend and backend integration.
- [x] Finalise wallet authentication and session persistence.
- [x] Complete payment request and transaction workflows.
- [x] Complete payroll vault funding and scheduled releases.
- [x] Build the WhatsApp payment-request bot.
- [x] Add naira settlement via FossaPay.
- [x] Implement the Anchor escrow program, API and `/escrow` workspace (devnet).
- [ ] Deploy the escrow program to mainnet.
- [ ] Add recurring payroll schedules.
- [ ] Build the Telegram bot.
- [ ] Explore NFC tap-to-pay.
- [ ] Improve transaction tracking and error handling.
- [ ] Prepare for production deployment.

---

## Built With

Veil is an independent project exploring how blockchain infrastructure can simplify everyday financial workflows for vendors and small businesses, without making them give up their financial privacy.

---

## License

License information will be added.
