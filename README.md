# Squalline ($SQLN)

On-chain contracts and off-chain infrastructure for Squalline on X Layer (mainnet `196`, testnet `1952`).

- Living tracker (decisions, open questions, todos, verified addresses): [`AGENT.md`](AGENT.md) — **start here**
- Product / economics spec (`Squalline_Overview.md`) and backend / contract spec (`Squalline_Backend.md`) are **local-only** (not committed to this repo); `AGENT.md` records the decisions and verified facts derived from them.

## Repo layout

```
.
├── AGENT.md                     # source of truth: decisions, Q&A, todos, on-chain facts
├── foundry.toml                 # Solidity build/test config (evm_version = "prague")
├── .env.example                 # RPCs, deployer key, DB URL, ports
│
├── src/                         # Solidity contracts (Foundry)
│   ├── core/                    #   SquallCore.sol
│   ├── tokens/                  #   PairToken.sol (SQUALL / LULL ERC-20 shares)
│   ├── oracle/                  #   FeedGate.sol (Chainlink + 5-min Uniswap TWAP)
│   ├── market/                  #   CarryBook.sol (variance / carry)
│   ├── swap/                    #   SwapArm.sol (Uniswap v3, ≤0.5%, ≤2 hops)
│   ├── governance/              #   Registry.sol (caps, 48h timelock, 2/3 multisig)
│   ├── mocks/                   #   mock AggregatorV3 / ERC-20 / pool for testnet 1952
│   └── interfaces/              #   IAggregatorV3, IUniswapV3Pool, ISquallCore, ...
├── test/                        # Foundry tests
│   ├── unit/                    #   7 spec cases + share accounting
│   ├── fuzz/                    #   100k-run fuzz (forge profile ci)
│   ├── invariant/               #   solvency, no free shares, in-kind exit
│   └── fork/                    #   X Layer mainnet fork: real feeds, pools, swaps
├── script/                      # Forge deploy / verify / configure scripts
├── lib/                         # Foundry dependencies (git submodules via forge install)
│
├── offchain/                    # Bun + Hono + Postgres + viem services
│   ├── package.json
│   ├── tsconfig.json
│   ├── src/
│   │   ├── shared/              #   viem clients, chain config, ABIs, types
│   │   ├── db/                  #   Postgres pool + repository layer
│   │   ├── index/               #   event ingestion + rebuild-from-chain
│   │   ├── api/                 #   Hono REST API (GET /v1/pairs, /rounds, /quote)
│   │   ├── bellhop/             #   calls round() safely (idempotent, feed guards)
│   │   └── watch/               #   alerts: feed gap, strength, depth, cap advice
│   ├── migrations/              #   SQL schema (rounds, trades, feed_checks)
│   └── tests/
│
├── abis/                        # frontend handoff artifacts (committed)
│   ├── SquallCore.json          #   generated ABI JSON
│   └── deployments/             #   mainnet.json / testnet_1952.json (addresses + config)
├── infra/                       # docker-compose.yml (Postgres), deploy/runbook configs
└── docs/                        # frontend API/event handoff, local fork runbook
```

**Why this split:** contracts and offchain live in one repo so ABI/config changes are atomic; `abis/` holds generated artifacts the frontend team consumes without touching Solidity or Bun; `AGENT.md` keeps the verified on-chain facts and decisions next to the code.

## Setup

```bash
# 1. Dependencies
#    Foundry: https://book.getfoundry.sh/getting-started/installation
#    Bun:     https://bun.sh/docs/installation
forge install foundry-rs/forge-std openzeppelin/openzeppelin-contracts
cp .env.example .env          # fill in PRIVATE_KEY for deploys only

# 2. Contracts
forge build
forge test                    # fast local suite
FOUNDRY_PROFILE=ci forge test # 100k fuzz runs
forge test --fork-url "$XL_RPC_MAINNET" --match-path 'test/fork/*'

# 3. Offchain
cd offchain && bun install
docker compose -f ../infra/docker-compose.yml up -d   # Postgres
bun run dev                   # index + api + bellhop + watch
```

## Key decisions (see `AGENT.md` §3 for full log)

- **Settlement asset:** USDG (6 dec) primary.
- **Caps:** follow spec §1 — 10% of pool depth absorbable at 0.5% cost (~$600 OKB / ~$1,040 xBTC / ~$2,045 xETH on 2027-01-01), **not** §6's $250k/$1M/$1M. Re-measure on fork before deploy.
- **Feed:** Chainlink X Layer feeds have a 24h heartbeat, so `FeedGate` uses 5-min Uniswap `observe()` TWAP + `updatedAt` staleness bound + L2 sequencer uptime.
- **Testnet 1952:** no Chainlink feeds and no Uniswap deployment; use `src/mocks/` plus mainnet fork tests.
- **2-week milestone:** most features built with caps/fuzz along the way; **outside review and 7-day testnet soak are excluded** and remain pre-mainnet gates.
