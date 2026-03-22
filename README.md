# soroban-token-vesting

> A HorizonForge primitive — production-ready Soroban token vesting contracts with
> cliff + linear release schedules, a CLI management tool, and a visual dashboard.

## Overview

`soroban-token-vesting` gives protocols, DAOs, and startups a fully on-chain token
vesting system on Stellar. Set cliff periods, linear release durations, and
revocation rights — all enforced by a trustless Soroban contract. Comes with a
CLI for ops teams and a visual frontend for beneficiaries.

---

## 🏗️ Technical Architecture

### Smart Contract (`/contracts/vesting`)
- **Rust/Soroban** — cliff detection, linear per-second release math, revocation logic
- Modules: `schedule.rs` (vesting params), `cliff.rs` (cliff enforcement),
  `events.rs` (on-chain audit trail), `errors.rs` (typed error handling)
- Supports multiple concurrent schedules per beneficiary address

### CLI Tool (`/cli`)
- **Node.js** + **Commander.js** — four core commands:
  - `create` — deploy a new vesting schedule
  - `claim` — withdraw vested tokens
  - `revoke` — cancel unvested portion (admin only)
  - `info` — inspect any schedule's current state
- Uses `@stellar/stellar-sdk` for RPC calls; config via `.env`

### Frontend (`/frontend`)
- **Next.js 14** + **Tailwind CSS** + **Recharts** for the `VestingTimeline`
- `ClaimPanel` shows real-time claimable amount; `ScheduleBuilder` lets admins
  configure new schedules visually

---

## 🌊 Drips Wave Program

This repository participates in the **[Drips Wave Program](https://www.drips.network/)**
under **HorizonForge** — streaming token rewards to contributors who solve labeled issues.

### How to Earn Rewards

1. **Register** at [drips.network](https://www.drips.network/) and connect your wallet
2. **Find this project**: search `HorizonForge / soroban-token-vesting` on Drips
3. **Pick a labeled issue** from the [Issues tab](../../issues):
   - 🟢 `drips:trivial` — Error message improvements, doc fixes, minor tests (~$25–$50)
   - 🟡 `drips:medium` — New CLI command, frontend component, integration test (~$100–$250)
   - 🔴 `drips:high` — Vesting math audit, multi-token support, contract upgrade path (~$300–$800)
4. **Comment `/claim`** — do not start work before maintainer approval
5. **Merge = Pay** — your reward streams automatically on PR merge

---

## 📁 Project Structure
```
soroban-token-vesting/
├── contracts/vesting/src/
│   ├── lib.rs            # Entry points
│   ├── schedule.rs       # Vesting schedule params
│   ├── cliff.rs          # Cliff period logic
│   ├── events.rs         # On-chain events
│   └── errors.rs         # Typed errors
├── frontend/
│   ├── components/
│   │   ├── VestingTimeline/   # Recharts visual timeline
│   │   ├── ClaimPanel/        # Live claimable amount
│   │   └── ScheduleBuilder/   # Admin schedule config UI
│   ├── hooks/
│   └── lib/
├── cli/src/
│   ├── index.ts
│   ├── commands/
│   │   ├── create.ts
│   │   ├── claim.ts
│   │   ├── revoke.ts
│   │   └── info.ts
│   └── utils/
├── tests/
├── scripts/
└── README.md
```

## Getting Started
```bash
# Build contract
cargo build --manifest-path contracts/vesting/Cargo.toml \
  --target wasm32-unknown-unknown --release

# Deploy
npx ts-node scripts/deploy.ts --network testnet

# Use the CLI
npx horizonforge-vest create --beneficiary GXXX --amount 10000 --cliff 90 --duration 365

# Run frontend
cd frontend && npm run dev
```

## License
Tidebuilders
