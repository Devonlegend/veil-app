# Solana Payroll Escrow Design

## Purpose

Veil currently coordinates payroll through a backend record, an employer wallet, and client-side transactions. The backend records the payroll state and verifies that submitted transactions were confirmed, while the browser withdraws funds and sends recipient payouts.

This document proposes a Solana escrow program for payroll. It is a design proposal only; it does not introduce a smart contract implementation.

The program would hold payroll funds, preserve the approved payout instructions on-chain, and enforce the release rules. The backend and frontend would remain responsible for user experience, indexing, notifications, and transaction coordination.

## Why an escrow contract is useful

The current flow has several trust assumptions:

- The employer wallet must execute the intended payout transactions.
- The backend must correctly associate signatures with the intended payroll group.
- The client must construct transfers for the correct recipients and amounts.
- A release can be recorded after transactions are confirmed, but confirmation alone does not prove that every payout matched the approved payroll.

An escrow program would make the important financial rules executable by Solana rather than relying on application code. Once a payroll is funded and locked, the program—not the browser or backend—would control when funds can leave the vault and where they can go.

This provides:

- Exact recipient and amount enforcement
- Prevention of double release
- On-chain custody until release or refund
- A durable audit trail independent of the Veil database
- Safer retries and recovery after browser, backend, or wallet failures
- A foundation for scheduled and multi-approval payroll

## Proposed responsibilities

### The Solana program would

- Create and own a payroll escrow vault
- Accept one supported stablecoin mint per payroll
- Store the employer, token mint, total amount, release policy, and recipient commitments
- Reject deposits that do not match the approved payroll
- Reject releases before the release conditions are met
- Transfer only the committed amounts to the committed recipient accounts
- Mark each payroll as funded, released, cancelled, or refunded
- Prevent a payroll from being released more than once
- Allow a refund only under the configured cancellation or expiry rules

### The backend would

- Authenticate employers and employees
- Create payroll drafts and collect recipient details
- Calculate and display NGN estimates
- Submit transactions for signing
- Index escrow accounts and program events
- Trigger or coordinate release transactions when eligible
- Send WhatsApp, email, or dashboard notifications
- Reconcile database state with on-chain state
- Integrate external fiat providers where applicable

### The frontend would

- Create and review payrolls
- Show the exact on-chain transaction summary before signing
- Request wallet signatures
- Display escrow funding, lock, release, and refund status
- Show recipient-level payout results
- Never be trusted as the source of payout authorization

## What the escrow lifecycle would look like

```text
Draft
  ↓ approve recipients and amounts
Initialized
  ↓ fund exact total
Funded
  ↓ lock payroll and close registration
Locked
  ↓ release time / approval conditions met
Released
```

Alternative terminal paths:

```text
Initialized or Funded → Cancelled → Refunded
Locked → Failed release attempt → Locked
Released → terminal
```

The program should never infer a release from an off-chain database status. The release instruction must validate the escrow’s own state and policy.

## Suggested on-chain accounts

### Payroll escrow account

One PDA per payroll, derived from a stable seed such as:

```text
["payroll", employer, payroll_id]
```

It would contain:

- Version
- Employer authority
- Token mint
- Vault token account
- Payroll identifier or commitment
- Total committed amount
- Amount released so far
- Recipient count
- Recipient-list hash or Merkle-root hash
- Release timestamp
- Cancellation/refund deadline
- Approval policy
- Current state
- Bump/ PDA metadata

### Vault token account

An associated token account or PDA-owned token account holding the payroll’s USDC or USDT. The escrow PDA, rather than the employer wallet, should be the authority capable of moving funds after deposit.

### Recipient commitment

There are two possible designs:

1. Store every recipient and amount on-chain. This is simpler and easier to audit, but exposes the payroll list and increases account size and rent.
2. Store a Merkle root on-chain. The release transaction supplies recipient proofs and amounts. This reduces storage and supports larger payrolls, but requires proof generation and careful validation.

For the first version, a bounded recipient list is preferable for simplicity. A Merkle-root design can follow when payroll sizes require it.

## Suggested instructions

### `initialize_payroll`

Creates the escrow account and records the employer’s approved payroll configuration.

Validations:

- Employer signs the transaction
- Token mint is an allowed stablecoin
- Payroll identifier is unused for that employer
- Recipient count is within the configured limit
- Every recipient is a valid Solana address
- Every amount is positive
- Total amount equals the sum of recipient amounts
- Release and refund timestamps are valid

### `fund_payroll`

Moves the exact total token amount into the escrow vault.

Validations:

- Escrow is in `Initialized`
- Deposited mint matches the escrow mint
- Deposited amount equals the approved total
- Employer or an explicitly authorized funder signs

The escrow should not become releasable merely because some funds arrived. Partial funding should either be rejected or remain clearly incomplete and refundable.

### `lock_payroll`

Closes recipient registration and moves the escrow from `Funded` to `Locked`.

This is the point after which the recipient list and amounts become immutable. If all recipient details are already known at initialization, this instruction may be combined with initialization.

### `release_payroll`

Pays the committed recipients from the escrow vault.

Validations:

- Escrow is `Locked`
- Release timestamp has passed, or the configured approval threshold is satisfied
- Supplied recipient accounts match the stored list or pass Merkle proofs
- Supplied amounts match the committed amounts
- The total payout equals the escrow total
- The escrow has not already been released

The instruction should atomically complete the payout or fail without partially advancing the escrow state. If transaction size limits prevent all recipients from fitting in one transaction, use a controlled multi-step release with a `released_amount` counter and per-recipient claim markers.

### `claim_recipient_payment` (optional)

Instead of paying every recipient in one employer-signed transaction, each recipient can claim their committed amount using a proof.

This is useful for large payrolls and reduces the employer’s transaction size. It requires:

- A recipient proof or stored recipient account
- A per-recipient claimed flag or bitmap
- Protection against duplicate claims

### `cancel_payroll`

Cancels an unfunded or refundable payroll according to policy.

Possible rules:

- Employer can cancel before funding
- Employer can cancel a funded payroll before locking
- After locking, cancellation requires a configured approval or can be disabled

### `refund_payroll`

Returns remaining escrow funds to the employer after cancellation or an expired refund window.

Validations:

- Escrow is cancellable or expired
- No unrecoverable payout has occurred
- Refund has not already been completed

### `update_authority` (optional)

Changes the employer authority through a two-step transfer. This should not allow changing the token, total, recipients, or release policy after funding.

## Release models

### Time-based release

The simplest model is a release timestamp. Anyone may submit the release transaction after the timestamp, but the funds can only go to the committed recipients.

This avoids requiring Veil’s backend to be online at payday. A lightweight keeper can submit the transaction, and the program enforces the timestamp.

### Employer approval

The employer signs the release transaction after reviewing the final payroll. This provides stronger operational control but keeps the employer involved at release time.

### Multi-approval release

The escrow can require two or more authorities to approve release. This is useful for companies where payroll needs finance and operations approval.

### Hybrid model

The recommended initial model is:

- Employer initializes and funds the payroll
- Employer locks the payroll
- Release is allowed after `release_at`
- Employer or a keeper submits the release transaction
- Optional emergency cancellation is allowed before the release window

## How it integrates with the existing Veil flow

### Current flow

1. Backend creates a payroll group.
2. Frontend prepares an Umbra deposit.
3. Employer signs the deposit.
4. Backend records the vault signature.
5. Frontend withdraws from Umbra and builds recipient transfers.
6. Backend records release and payout signatures.

### Escrow-backed flow

1. Backend creates a payroll draft and recipient commitment.
2. Frontend asks the program to initialize the escrow.
3. Employer signs the exact funding transaction.
4. Employer funds the escrow vault.
5. Backend indexes the confirmed escrow state.
6. Employer locks the payroll.
7. At release time, the employer or keeper submits `release_payroll`.
8. Backend observes the resulting program event and marks the payroll released.
9. Frontend displays the on-chain escrow and payout evidence.

Umbra can remain an optional privacy layer. The escrow program should not assume that it can inspect or control Umbra’s private state unless the integration is explicitly designed around Umbra’s supported interfaces.

## What the contract should not do

The program should not:

- Store phone numbers, bank account numbers, or WhatsApp messages
- Calculate volatile NGN exchange rates
- Call Paj Cash, FossaPay, WhatsApp, or external APIs
- Decide whether a Nigerian bank payout succeeded
- Store large human-readable payroll metadata
- Depend on a backend callback to enforce basic fund safety

Those concerns belong off-chain. The program should receive fixed token amounts and fixed policy values, not prices fetched from an oracle during release.

## Stablecoin and token handling

The first version should support exactly one mint per escrow and validate the mint against an allowlist managed by the program authority.

Recommended initial assets:

- USDC
- USDT

The program should explicitly validate:

- Mint address
- Token program owner
- Decimal assumptions
- Vault token account ownership
- Destination token account mint

USDC and USDT should not be mixed within one payroll. A payroll that needs multiple assets should use separate escrows.

## Security requirements

The program design should include:

- PDA authority over the vault
- Checked arithmetic and overflow protection
- Exact total and recipient-sum validation
- Replay protection for release and claim instructions
- Immutable recipient commitments after locking
- Explicit state-transition checks
- Token mint and token-account validation
- Authority checks on employer and approvers
- Refund rules that cannot drain already-paid funds
- Bounded account sizes and recipient counts
- Emergency pause only if its authority and user recovery path are clearly defined
- Events for initialization, funding, locking, release, recipient claim, cancellation, and refund

The release instruction deserves special attention. It must validate payout destinations and amounts itself; a backend endpoint that merely checks whether a transaction is confirmed is not sufficient.

## Operational model

Smart contracts do not wake up at `release_at`. Veil still needs a transaction submitter:

- Employer wallet
- Veil keeper service
- Permissionless caller
- Scheduled infrastructure such as an automation service

The recommended approach is a permissionless release instruction with a Veil keeper. Anyone can call release after the timestamp, but nobody can redirect the funds. This gives Veil reliable automation without making the keeper a custodian.

The keeper should:

- Discover locked escrows whose release time has arrived
- Simulate the release transaction
- Submit it with a bounded priority fee
- Retry safely using the escrow state
- Record the resulting signature and program events

## Failure and recovery scenarios

### Employer closes the browser during funding

The escrow remains `Initialized`. The frontend can reload the PDA state and resume or cancel according to policy.

### Backend is temporarily unavailable after funding

The on-chain escrow remains authoritative. Once the backend recovers, it can re-index the escrow and restore the payroll status.

### Keeper fails at payday

Another keeper or the employer can submit the permissionless release transaction.

### One recipient wallet is invalid or unavailable

Initialization should reject invalid addresses. For later wallet changes, use a controlled update flow before locking; never silently redirect a committed payout.

### Release transaction exceeds size limits

Use recipient claims or bounded release batches with a progress counter. Each batch must be replay-safe and must not allow the total to exceed the commitment.

## Suggested rollout

### Phase 1: Contract-independent hardening

- Add strict payout-intent validation in the backend
- Verify every payout signature’s mint, destination, and amount
- Add reconciliation against on-chain token balances
- Add explicit payroll state transitions and recovery handling

### Phase 2: Devnet escrow prototype

- Implement a minimal USDC-only escrow
- Support initialize, fund, lock, release, and refund
- Use a small recipient limit
- Add program tests for invalid state transitions and duplicate releases
- Use a supported local or Devnet deployment rather than assuming Umbra is available on Devnet

### Phase 3: Production hardening

- Security review and program audit
- Add USDT after USDC behavior is proven
- Add keeper monitoring and retry handling
- Add emergency recovery procedures
- Deploy with immutable program ID and documented upgrade authority

### Phase 4: Scale features

- Merkle-root recipient commitments
- Recipient self-claims
- Multi-approval policies
- Payroll templates and recurring escrows
- Optional privacy integration where protocol support is available

## Success criteria

An escrow implementation is ready for production consideration when:

- The contract enforces the exact token mint, total, recipients, and amounts
- No release can occur twice
- Refund behavior is deterministic and tested
- Backend downtime does not compromise custody or release correctness
- Every state transition emits an indexable event
- The keeper can safely retry failed submissions
- The frontend can reconstruct state from the chain
- Devnet and Mainnet configuration are explicit and cannot be mixed
- Security review covers authority, token accounts, arithmetic, replay, and upgrade paths

## Recommendation

Veil should use a Solana escrow program for payroll custody and payout enforcement, while retaining the existing backend for identity, UI, fiat integrations, indexing, and notifications. Normal payment links should remain direct transfers unless Veil specifically wants escrow semantics such as refunds, milestones, or merchant acceptance.

The first contract should be deliberately small: one stablecoin per escrow, a bounded recipient list, employer-controlled initialization, time-gated release, permissionless execution, and deterministic refund rules.
