# Orbit Escrow

**Time-locked milestone escrow on Stellar, built with claimable balances.**
Submission for **Stellar Hacks: Full Orbit**.

## Problem

Freelancers and clients who do not trust each other need a neutral way to lock payment before work starts, release it when a milestone is reached, and reclaim it if the work never happens. Custodial escrow adds cost, delay, and counterparty risk.

## What Orbit Escrow does

Orbit Escrow uses Stellar claimable balances as the escrow primitive:

1. The client creates a claimable balance for the freelancer with a time-based predicate.
2. The freelancer can claim the funds once the milestone condition/time is reached.
3. If the milestone is not reached, the client can reclaim the funds after the refund window opens.
4. Every step is verifiable on Stellar testnet through the transaction hash and claimable balance ID below.

This gives both sides a transparent, non-custodial, zero-capital-to-test escrow flow using native Stellar functionality instead of a custom custody contract.

## Run it

The full source archive is `stellar-orbit-escrow.zip` in this repository. Download and unzip it, then run:

```bash
npm install
npm test
npm run demo
```

## On-chain proof (Stellar testnet)

- Transaction: `febfe8d61e5f438767c848a17a99ab6165d058ae522b6558c335fd618a26673c`
- Claimable balance ID: `f94794d95c14e7b2bd9495764abf1eb37fe67070a577f86abf472af7434ffc1b`

## Why Stellar

Claimable balances, fast settlement, and very low fees make Stellar a natural fit for milestone payments, grants, bounties, and freelancer escrow — especially for users who need predictable, low-cost transfers.

## Roadmap

- Freighter wallet connection and a hosted claim/refund interface
- Multi-milestone escrow templates
- Stablecoin asset support
- Notifications when a claim or refund window opens
