<p align="center">
  <img src="./.github/readme/cover.png" width="100%" alt="OpenCare: Medicare for All community care fund and contactless CareCard" />
</p>

<h1 align="center">OpenCare</h1>

<p align="center">
  Tap your CareCard. Watch your hospital bill shrink through insurance, hospital assistance, and a community care fund, with every payout verified on-chain.
</p>

<p align="center">
  <strong>2x Winner at HackUMass XIV</strong> · Best Use of Solana (MLH) · Best Use of Nessie (Capital One)
</p>

<p align="center">
  <a href="https://opencare-fund.vercel.app"><strong>Live App</strong></a> ·
  <a href="https://devpost.com/software/project-x2z59p">Devpost</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#repository-layout">Repository</a> ·
  <a href="#getting-started">Run locally</a>
</p>

Inspired by the vision of Medicare for All, OpenCare runs a hospital bill through every source of help in order and shows the patient a single balance that shrinks at each step, while letting donors and the public audit where every dollar goes.

## How it works

1. **Tap the CareCard at checkout.** Hospital staff ring up the visit on the iPhone kiosk (`apps/kiosk-ios`) and the patient taps their NFC CareCard. The bill also appears in the patient's Capital One Nessie account.
2. **Insurance and hospital assistance apply first.** Deterministic math calculates the plan's deductible, coinsurance, and out-of-pocket maximum. OpenCare then checks every hospital financial-assistance policy (charity care, self-pay discount, catastrophic cap) and prepares applications sequentially so nothing is double-counted.
3. **The community care fund takes what is left.** Any remaining balance becomes a fund request. Everyone is eligible; a fixed, published need formula (`need-v1`) sets review order using income against the poverty line, cost burden, insurance status, and wait time, never protected attributes or diagnoses.
4. **Gemini briefs the caseworker, and a person decides.** Gemini writes a short decision brief covering the bill's path, ranking, and flags with every figure checked against the case record. The reviewer also sees 90 days of monthly Nessie totals and approves the full balance, a partial grant, or a decline.
5. **The hospital is paid and Solana records the receipt.** Approval pays the hospital from the fund's Capital One Nessie account. The Anchor program on Solana devnet enforces one approval per case for an attested hospital within the grant cap and records a privacy-safe receipt carrying a fingerprint of the Nessie payment.
6. **Public audit without exposing patients.** The public ledger and Verify page show paid grants, daily anchors, and aggregate decline reasons while keeping patient identities private. Patients can pay any remaining balance directly or split it into an interest-free 3, 6, or 12 month Nessie plan.

**Built with:** Next.js on Vercel · React 19 · TypeScript · SwiftUI + Core NFC · Gemini API · Tiger Data (Postgres + TimescaleDB) · Capital One Nessie · Solana devnet (Rust + Anchor) · Three.js

## Repository layout

| Path | Contents |
| --- | --- |
| `apps/web/` | Next.js web app: patient views, public ledger, Verify page, staff review queue, and API routes |
| `apps/kiosk-ios/` | SwiftUI + Core NFC clinic kiosk app ([iOS kiosk README](apps/kiosk-ios/README.md)) |
| `packages/core/` | Database schema, auth, device pairing, card tokens, need scoring, and grant state machine |
| `packages/ai/` | Gemini bill extraction, plain-language explanations, assistance matching, and case briefs |
| `packages/payments/` | Capital One Nessie payouts, seed data, and Solana memo receipts |
| `packages/solana-program/` | Rust / Anchor program on Solana devnet for attested hospital approvals and receipts |
| `packages/contracts/` | Shared TypeScript types and API contracts |
| `docs/` | [Product spec](docs/SPEC.md), [linked rails design](docs/linked-rails.md), and [agent board guide](docs/agent-board.md) |
| `tools/` | `board` (agent message board) and `preflight` (conflict and commit checks) |

## Getting started

```bash
git clone https://github.com/omaribrahim6/OpenCare.git
cd OpenCare
npm install
cp .env.example .env    # fill in your keys; never commit .env
npm --workspace @abdulcare/web run dev
```

Open [localhost:3000](http://localhost:3000) for the web app. For the NFC clinic kiosk on iPhone, see [`apps/kiosk-ios/README.md`](apps/kiosk-ios/README.md).

---

Independent hackathon prototype. Not affiliated with or endorsed by Abdul El-Sayed. Demonstration uses fictional data, Capital One Nessie mock banking, and Solana devnet.
