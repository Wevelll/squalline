# AGENT.md — Squalline build tracking

Living document for decisions, open questions, todos, and handoff contracts.
Read this at the start of every session; update it when a decision is made or a task changes state.

- Specs: `Squalline_Overview.md`, `Squalline_Backend.md`
- Date opened: 2027-01-01
- Status: specs reviewed, no code written yet

## 1. Scope & constraints (confirmed)

| Item | Decision |
|---|---|
| Owner of this work | 1 Solidity + backend developer |
| Developer scope | On-chain contracts + off-chain services/API + deploy/test/fuzz |
| Frontend / design | Separate team; we provide ABIs, addresses, API, and integration notes |
| Starting point | **From scratch** — `prototype/` from `Squalline_Backend.md` is NOT in this workspace |
| Target | Mainnet launch preferably; 2 weeks or faster desired |
| First phase markets | OKB first, then BTC and ETH (all required in the 2-week target) |
| Chain | X Layer mainnet 196, testnet 1952 |

## 2. Reality check on the timeline

Honest assessment as of day 0:

| Target | Verdict |
|---|---|
| From-scratch OKB-only **testnet** MVP (core + feed + services + API) | Achievable in ~2 weeks with focused work |
| From-scratch **OKB + BTC + ETH on testnet** | ~2.5–3.5 weeks |
| **Mainnet** launch (any markets) with caps, fuzz coverage, attack pass, 7-day testnet soak, and outside review | **Not realistically 2 weeks**; plan ~4–6 weeks, and only after (U) facts are confirmed |

Main reasons: rebuilding the core from scratch (the spec's 7 tests + fuzz/invariants), feed/TWAP integration and fork verification for 3 markets, the 7-untouched-days testnet soak in `Squalline_Backend.md` §8 step 6, and outside review in step 8.

**Decision taken (D7):** 2 weeks for most features implemented (contracts + caps + fuzz along the way + services/API), **excluding outside review and the 7-day testnet soak**; those are post-2-week gates before mainnet. Mainnet launch therefore remains ~4–6 weeks out, not 2.

## 3. Decisions log

| # | Date | Decision | Reason |
|---|---|---|---|
| D1 | 2027-01-01 | Track work in this `AGENT.md` | Single source of truth for decisions/todos/open questions |
| D2 | 2027-01-01 | No frontend in this scope; provide ABIs/addresses/API/events to frontend team | Confirmed by owner |
| D3 | 2027-01-01 | Start contracts from scratch; no `prototype/` available | Confirmed by owner |
| D4 | 2027-01-01 | Stack: Foundry for contracts; Bun + Hono + Postgres + viem for services | `Squalline_Backend.md` §5 |
| D5 | 2027-01-01 | **Cap policy: follow §1 rule (10% of 0.5%-impact absorbable depth)** → ~$600 OKB / ~$1,040 xBTC / ~$2,045 xETH per side. Explicitly **diverges from §6's $250k/$1M/$1M caps** (see §11) | Owner chose safety; real pool depth is ~250–500× smaller than §6 assumed |
| D6 | 2027-01-01 | **Settlement asset: USDG primary** (6 dec, `0x4ae46a509F6b1D9056937BA4500cb143933D2dc8`); USDT0 optional secondary later | Deepest direct v3 pools to WOKB/xBTC/xETH, official USDG/USD feed, testnet faucet |
| D7 | 2027-01-01 | **Timeline target: 2 weeks to "most features existing"** — core contracts, FeedGate, CarryBook, SwapArm, Registry/caps, services/API, fuzz/invariants built along the way. **Explicitly EXCLUDED from the 2 weeks: outside review (§8 step 8) and 7-day untouched testnet soak (§8 step 6)**; both remain mandatory gates before mainnet | Owner accepted ~4–6 week mainnet reality but wants a 2-week feature-complete milestone |
| D8 | 2027-01-01 | Testnet strategy (pending implementation): deploy configurable mock AggregatorV3 feeds + mock ERC-20s + mock v3-style TWAP pool on 1952, plus mainnet fork tests | No Chainlink feeds or Uniswap deployment on 1952 (Q3) |
| D9 | 2027-01-01 | Single monorepo at `git@github.com:Wevelll/squalline.git`: Foundry root (`src/`, `test/`, `script/`, `lib/`) + `offchain/` Bun services + committed `abis/` for frontend handoff + `infra/` + `docs/` | See `README.md` for layout and setup; keeps ABI/config changes atomic with contracts |

## 4. Open questions (blocking / high-impact)

These are the concrete questions to resolve. Mark each `ANSWERED` with source + date when closed.

### A. Chain / token / oracle facts (all critical path)

| # | Question | Why it matters | Status |
|---|---|---|---|
| Q1 | Chainlink OKB/USD feed **full address**, heartbeat, decimals, and actual trigger on X Layer mainnet & testnet? | `FeedGate` cannot be implemented or tested without it. Spec marks (U) | **ANSWERED (mainnet, 2027-01-01)**: `0x4Ff345b18a2bF894F8627F41501FBf30d5C5e7BE`, 8 decimals, deviation 0.5%, heartbeat 86400s (~24h), verified on-chain via `description()`/`latestRoundData()`. Testnet 1952 still OPEN (see Q3). Source: data.chain.link/feeds/xlayer/xlayer/okb-usd + `https://rpc.xlayer.tech` |
| Q2 | Chainlink BTC/USD and ETH/USD feed addresses/heartbeats on X Layer? | Required for BTC/ETH markets | **ANSWERED (mainnet, 2027-01-01)**: BTC/USD `0x4D6f6488a2B3a5f7b088f276887f608a1e9805c4`, ETH/USD `0x8b85b50535551F8E8cDAF78dA235b5Cf1005907b`; both 8 decimals, 0.5% deviation, 86400s heartbeat, live on-chain. Sources: data.chain.link + RPC |
| Q3 | Are there Chainlink feeds on X Layer **testnet 1952** at all? If not, what is the testnet fallback (mock feed / Uniswap TWAP only / deploy local mocks)? | Blocks testnet deployment strategy | **ANSWERED (2027-01-01)**: No official Chainlink price feeds on 1952. Chainlink's address directory lists only `X Layer Mainnet` (196); LINK token exists on 1952 (`0xe5e3a4fF1773d043a387b16Ceb3c91cC49bAFD54`), no Uniswap v3/v4 or mainnet tokens. An old OKX oracle doc referenced testnet WBTC/USD `0x03e29FB6DBb5e0600AD062e5F80Cf50e651571B3` but `eth_getCode` = `0x` on `https://testrpc.xlayer.tech`. **Fallback: deploy configurable mock AggregatorV3 feeds + mainnet-fork tests**; testnet faucet (`web3.okx.com/xlayer/faucet`) supplies OKB + USDG. Sources: docs.chain.link addresses page + llms-full.txt + testnet RPC + OKX faucet |
| Q4 | What is the exact **Uniswap OKB/(stable) pool** address, fee tier, and TWAP capability (observation cardinality / `twap()` support) on X Layer? | `FeedGate` 5-min TWAP check + `SwapArm` routing + cap sizing | **ANSWERED (2027-01-01)**: `WOKB/USDT0 0.05%` `0xe3be6a0137f1b0602fc1a4841686f43b340a5082` (cardinality 2048), `WOKB/USDG 0.05%` `0x5d7e3ad08b0c52e460787677b0632cd024df437c` (cardinality 1801); both initialized, 5-min `observe([300,0])` TWAP works (~+0.08% vs spot at time of check). Note: direct `twap(300)` call reverted on all 4 tested pools; use `observe()` + integer tick-cumulative math in `FeedGate`. Sources: v3 factory `0x4B2ab38DBF28D31D467aA8993f6c2585981D6804` + `cast call` on X Layer RPC |
| Q5 | Confirm exact token addresses & decimals on X Layer mainnet/testnet: WOKB, USDT0, USDG, USDC, xBTC, and **xETH (U)** | Decimals and asset choice per market | **ANSWERED (mainnet, 2027-01-01)**: WOKB `0xe538905cf8410324e03A5A23C1c177a474D59b2b` (18, symbol `WOKB`); USDT0 `0x779Ded0c9e1022225f8E0630b35a9b54bE713736` (6, `USD₮0`, supply 103.25M); USDG `0x4ae46a509F6b1D9056937BA4500cb143933D2dc8` (6, supply 1.105B); USDC `0x74b7F16337b8972027F6196A17a631aC6dE26d22` (6, supply 720k); xBTC `0xb7C00000bcDEeF966b20B3D884B98E64d2b06b4f` (8, supply 295.91); **xETH `0xe7b000003a45145decf8a28fc755ad5ec5ea025a` (18, supply 7921.13)**. All verified via `symbol()`/`decimals()`/`totalSupply()` on `https://rpc.xlayer.tech`. Testnet has none of these — deploy test mocks |
| Q6 | Which stablecoin is the settlement asset for launch: USDT0 or USDG (or both)? Which has real depth on X Layer? | Core vault accounting + pools + frontend display | **ANSWERED (2027-01-01, factual; selection pending owner)**: **USDG** is the dominant DEX quote asset (direct 0.05% v3 pools to WOKB $1.11M, xBTC $1.74M, xETH $2.08M TVL; USDG-USDC $3.01M; USDG-USDT0 $2.99M; Morpho SPUSDG $63.3M; USDG/USD feed `0x385C6bDDE06b0E438319bF4ddBfFe51C521ABf3D`). USDT0 has larger supply (103M) and Aave depth ($24.6M) but thin direct pools (USD₮0-WOKB $140k TVL; USD₮0-USDG $2.99M hop). USDC supply only 720k on X Layer (though Aave $4.86M + Spark $28M). **Recommend USDG primary settlement; USDT0 as optional secondary.** Sources: on-chain supply + `yields.llama.fi/pools` (chain `Xlayer`) |
| Q7 | Which Uniswap version/routers are actually deployed on X Layer (v3, v4, both) and their addresses? | `SwapArm` implementation | **ANSWERED (2027-01-01)**: **v2, v3, v4 + UniversalRouter all active**. v3 Factory `0x4B2ab38DBF28D31D467aA8993f6c2585981D6804`, SwapRouter02 `0x4f0C28f5926AFDA16bf2506D5D9e57Ea190f9bcA`, QuoterV2 `0xD1b797D92d87B688193A2B976eFc8D577D204343`, NonfungiblePositionManager `0x315e413A11AB0df498eF83873012430ca36638Ae`; v4 PoolManager `0x360E68faCcca8cA495c1B759Fd9EEe466db9FB32`, StateView `0x76Fd297e2D437cd7f76d50F01AfE6160f86e9990`, V4Quoter `0x8928074CA1b241D8Ec02815881c1Af11E8bC5219`, UniversalRouter `0x1cd182C94fcF42277B80DBB9060F88024809E61E`; v2 Router02 `0x182a927119D56008d921126764bF884221b10f59`; StablePairHook `0x630e9CaC0ffF557Bd3A01DAa111ed253c771Bcc0` (stable-to-stable only). Source: `https://developers.uniswap.org/deployments.json` (chainId 196), verified PoolManager has code |
| Q8 | Measured OKB, BTC(xBTC), ETH(xETH) pool depth at ≤0.5% slippage on X Layer | Cap = 10% of absorbable depth; prevents vault self-sandwich | **ANSWERED (2027-01-01, via QuoterV2 `quoteExactInputSingle` binary search, 0.5% total impact incl. 0.05% fee)**: USDG→WOKB **$5,945**; USDT0→WOKB **$6,690**; USDG→xBTC **$10,403** (USDT0→xBTC only $1,005); USDG→xETH **$20,452** (USDT0→xETH only $1,005). At $10k: WOKB 0.82–0.90%, xBTC 0.48%, xETH 0.23%; at $50k: WOKB 5.1–8.5%, xBTC 2.6%, xETH 1.26%. **10% of absorbable depth = ~$595 OKB / ~$1,040 xBTC / ~$2,045 xETH** — 400× smaller than §6's proposed $250k/$1M/$1M caps. See §10 decision |
| Q9 | Is there a reliable **price feed for BTC/ETH** that reflects the actual wrapped token (xBTC/xETH) rather than spot BTC/ETH? Basis/peg risk? | A feed on BTC/USD does not automatically price xBTC correctly | **ANSWERED (2027-01-01)**: Official Chainlink X Layer feeds include `XBTC / BTC Exchange Rate` `0x265342dc2EDD57c05c1410115E8fA5E02a7C0886` (18 dec, 0.05% deviation, 86400s heartbeat; live answer 1.00010798), `OKX xBTC Reserves` `0x38b93c5b47bD270EeaCeA2901f0240CDe24942E2` (8 dec, 783.17 BTC), `OKX xETH Reserves` `0x4A045C9F2420DBd652c50CE578c8e6EBc13F8b9F` (18 dec, 7921.62 ETH vs xETH supply 7921.13 → 1.00061x). **No xETH/ETH exchange-rate feed** — derive xETH basis from Reserves/supply + USDG/xETH TWAP. All are OKX-issued centralized wrapped assets (custodian/issuer risk, PoR-based); also `L2 Sequencer Uptime Status Feed` `0x45c2b8C204568A03Dc7A2E32B71D67Fe97F908A9` available. Source: `https://reference-data-directory.vercel.app/feeds-ethereum-mainnet-xlayer-1.json` (45 feeds) + on-chain `description()`/`latestRoundData()` |

### B. Protocol design / implementation

| # | Question | Why it matters | Status |
|---|---|---|---|
| Q10 | Exact formula & state layout for rebuilding `S`, `L` from real vault holdings, including share inflation, fees, and `strength = a/S` when `S != L` | Core invariant; highest bug density | OPEN |
| Q11 | How is the **carry charged in practice** — as a transfer of SQUALL shares to LULL holders, or as a revaluation of share prices? Where does the 0.15% trade fee land exactly? | Determines share accounting and event design | OPEN |
| Q12 | Round-end price source at ±10%/24h: Chainlink `latestRoundData()` vs TWAP, and who can call `round()` (permissionless with guard)? | Affects round-timing attack surface | OPEN |
| Q13 | Concrete implementation of the **one-block delay on large buys** (or equivalent feed-lag defence) from §7 | Spec names it as defence but doesn't define it | OPEN |
| Q14 | Exact fee cap/slippage policy on sell: "seller covers cost of their own trade up to 0.5%" — what happens if cost exceeds 0.5% or swap fails? | Guarantees "exits always open" | OPEN |
| Q15 | CarryBook variance sampling: record price at round start/end only, or 30 daily samples? How are missing/early rounds handled? | Reproducible, non-manipulable carry | OPEN |
| Q16 | Registry: is a 2-of-3 multisig + 48h timelock required for v1, or are caps hardcoded initially? | Deploy complexity / security trade-off | OPEN |
| Q17 | Is `$SQLN`, listing deposit, and fee-share routing in the 2-week scope? | Overview §7; not in backend §8 build order | OPEN (assume OUT) |
| Q18 | Do `PairToken` shares need transfer hooks / collateral compatibility (e.g. Aave-style), or plain ERC-20 is enough for v1? | Overview Phase 2 lists shares as collateral | OPEN |
| Q19 | Attack-case behavior for fee-on-transfer / rebasing / pausing stablecoins: which settlement assets are accepted? | §7 explicitly lists frozen stablecoin & fee-on-transfer | OPEN |

### C. Launch / ops / integration

| # | Question | Why it matters | Status |
|---|---|---|---|
| Q20 | Who controls the 2-of-3 multisig, and who runs `bellhop`/`watch`/`index`/`api` infra? | Ops ownership | OPEN |
| Q21 | Mainnet deploy go/no-go criteria: which of §8 steps 1–8 are mandatory before mainnet? | Timeline realism | OPEN |
| Q22 | API response schema freeze date with frontend team, plus event/ABI handoff format | Avoids integration churn | OPEN |
| Q23 | Domain / X handle / trademark / name clash checks (`Squalline` unchecked per overview §11) | Marketing/launch, not engineering | OPEN (owner) |

## 5. Clarification on "BTC / ETH pairs differ only by oracle, decimals, etc.?"

**Partly correct, but incomplete.** The `SquallCore` contract logic can be the same deployed implementation per market (one instance per coin), parameterized by config:

- **What genuinely differs per market:**
  - Underlying coin token (`OKB/WOKB`, `xBTC`, `xETH`) and its decimals.
  - Settlement stablecoin and its decimals (USDT0/USDG/USDC = 6 confirmed; WOKB is 18).
  - Price feed + TWAP pool for that coin (and basis risk between wrapped token and feed).
  - Risk parameters: cap per side, early-round trigger %, carry multiplier, largest single buy (§6).
  - Real swap routes/pool liquidity (affects caps and `SwapArm` config).

- **What must NOT be assumed identical:**
  - **SQUALL and LULL are not plain toy ERC-20s.** They are ERC-20 *share wrappers* over a market's `SquallCore` vault whose redemption value is determined by the square payoff and vault holdings. Standard `transfer`/`approve` can be plain ERC-20, but mint/burn and accounting are coupled to `SquallCore`.
  - Each market is a separate vault with its own `S`, `L`, `px0`, carry history, and cap.
  - Liquidity depth and oracle behavior differ dramatically (OKB jumps harder than BTC; spec says OKB needs higher charge + smaller limits). So parameterization + empirical per-market tuning is required, not just swapping addresses.
  - Feed basis/peg risk for `xBTC`/`xETH` vs BTC/USD feeds is a real design question (Q9).

So: **one reusable contract architecture, per-market deployment/config + per-market cap/charge tuning and feed/route work.** Not three independent codebases.

## 6. Todo list (ordered)

Legend: `[ ]` todo, `[~]` in progress, `[x]` done.

### Phase 0 — Unblock facts (do first, in parallel with setup)
- [x] Resolve Q1–Q9 (addresses, feeds, pools, decimals, routers) — **DONE 2027-01-01, see §4 & §9**
- [x] Resolve D5 (cap policy → §1 depth rule), D6 (USDG), D7 (timeline), D8 (testnet mock strategy)
- [ ] Set up Foundry project (`forge init`), `.env.example`, X Layer mainnet/testnet RPCs
- [ ] Freeze API/ABI interface draft for frontend handoff (Q22)

### Phase 1 — Core contracts (Foundry)
- [ ] `SquallCore` from scratch: accounting from real vault holdings, buy/sell/sellInKind/round/preview/strength
- [ ] `PairToken` x2 (ERC-20 shares), decimals & first-deposit protection, SafeERC20
- [ ] Reproduce the 7 spec test cases + fuzz/invariants (solvency, no free shares, in-kind exit under bad swap) targeting 100k runs
- [ ] `CarryBook` (variance from round prices, floor/ceiling/multiplier)
- [ ] `FeedGate` (Chainlink vs 5-min TWAP, stale/split/offline rules, sell-worse-price, in-kind fair)
- [ ] `SwapArm` (Uniswap v3/v4, 2 hops max, 0.5% limit, small trades) + fork tests on X Layer
- [ ] `Registry` (caps, 48h timelock, 2-of-3 multisig — pending Q16), deploy scripts

### Phase 2 — Services & API
- [ ] Postgres schema: `rounds`, `trades`, `feed_checks`
- [ ] `index` event ingestion + rebuild-from-chain command
- [ ] `api`: `GET /v1/pairs`, `GET /v1/pairs/:coin/rounds`, `GET /v1/quote?side=&usd=`
- [ ] `bellhop`: calls `round()` safely (idempotent, gas/feed guards)
- [ ] `watch`: feed gap, strength, pool depth, cap advice alerts

### Phase 3 — Hardening & launch
- [ ] Attack session against `Squalline_Backend.md` §7; fix or document every finding
- [ ] Confirm launch settings from real price history (OKB especially)
- [ ] Testnet deploy + 7 days untouched soak (§8 step 6)
- [ ] Outside review (§8 step 8)
- [ ] Mainnet deploy with caps + handoff docs to frontend

### Frontend handoff artifacts (produced by us)
- [ ] Deployed addresses + chain IDs + ABIs / TypeScript types
- [ ] API base URL + example responses + error/status codes (buy blocked by cap/feed split, sell worse price, in-kind available)
- [ ] Local fork runbook + sample calldata/quotes

## 7. Notes & gotchas
- `Squalline_Backend.md` §3 "Changes needed before mainnet": move shares to ERC-20, take token's own decimals (USDT0/USDG use 6, confirm), first-deposit protection, `FeedGate`, `CarryBook` replacing fixed charge, SafeERC20.
- `Squalline_Backend.md` §7 "Known weak point": price moves before the feed -> trade against pool; defence = fee + feed gap checks + one-block delay on large buys.
- `Squalline_Overview.md` §10: never say "risk-free", "stable", "yield", "APY", or "guaranteed" about LULL; no partner wording for OKX, Uniswap, or Pump.fun.
- Web access (2027-01-01): TinyFish MCP connected and verified (`search` + `fetch_content` both work, free). Registered via `tinyfish connect opencode` + `/mcps` sign-in. All `(U)` facts have now been researched. Built-in `websearch` remains HTTP 402 (billing), so use TinyFish + direct RPC `fetch` instead.
- Direct outbound HTTPS works in Code Mode `execute` (`fetch`): X Layer RPC `https://rpc.xlayer.tech` (chainId `0xc4` = 196) — used to verify Chainlink feed proxies and decimals on-chain.

## 8. Critical findings from early research

- **Chainlink X Layer feeds have a ~24h heartbeat (86400s) and 0.5% deviation trigger** (OKB/USD, BTC/USD, ETH/USD all confirmed). The spec only says "0.5% trigger" and marks heartbeat (U). Implication: a slow drift under 0.5% can leave the feed stale for up to 24h, which is the entire round length. `FeedGate`'s 5-min Uniswap TWAP check is therefore **essential**, and the "feed can sit 0.5% behind" assumption in `Squalline_Backend.md` §1 is optimistic in time. Must account for this in round-end pricing and staleness checks (Q12, Q13).
- Current OKB price ~$91.11 (spec's gas estimate assumed ~$81), BTC ~$48,827, ETH ~$1,606 on 2027-01-01.

## 9. Verified reference data (all checked 2027-01-01)

### Chains & infra
| Item | Mainnet | Testnet |
|---|---|---|
| Chain ID | `196` (`0xc4`) | `1952` (`0x7a0`) |
| Public RPC | `https://rpc.xlayer.tech` | `https://testrpc.xlayer.tech` (also `/terigon`) |
| Native gas / block time | OKB (18 dec) / 1s | OKB / 1s |
| Chainlink price feeds | 45 official feeds (`feeds-ethereum-mainnet-xlayer-1.json`) | **None** |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` | same |
| Explorer | `https://web3.okx.com/explorer/x-layer` | `https://web3.okx.com/explorer/x-layer-testnet` |
| Faucet | — | `https://web3.okx.com/xlayer/faucet` (OKB, USDG) |

- X Layer is OP Stack → use Chainlink L2 Sequencer Uptime check (`0x45c2b8C204568A03Dc7A2E32B71D67Fe97F908A9`) or accept sequencer-downtime risk.
- `viem/chains` exports `xLayer` and `xLayerTestnet`. **X Layer does not support Osaka opcodes** (Foundry nightly targets them by default) → `foundry.toml` pins `evm_version = "prague"` per Chainstack's X Layer tooling doc.
- Total X Layer TVL (DefiLlama): **~$571.6M** (spec's `$44.9M` is stale by ~12.7×).

### Chainlink feeds (mainnet, all 8 dec except where noted; all 86400s heartbeat, 0.5% deviation)
| Feed | Proxy | Notes |
|---|---|---|
| OKB/USD | `0x4Ff345b18a2bF894F8627F41501FBf30d5C5e7BE` | 91.1101 |
| BTC/USD | `0x4D6f6488a2B3a5f7b088f276887f608a1e9805c4` | 48,826.69 |
| ETH/USD | `0x8b85b50535551F8E8cDAF78dA235b5Cf1005907b` | 1,605.72 |
| XBTC/BTC Exchange Rate | `0x265342dc2EDD57c05c1410115E8fA5E02a7C0886` | 18 dec, 0.05% deviation; 1.00010798 |
| OKX xBTC Reserves | `0x38b93c5b47bD270EeaCeA2901f0240CDe24942E2` | 783.17 BTC |
| OKX xETH Reserves | `0x4A045C9F2420DBd652c50CE578c8e6EBc13F8b9F` | 18 dec; 7921.62 ETH |
| USDT0/USD | `0x673b428Fd1df93a6F77fA7ea1F8eeD8A4Ff36b9f` | 0.99868685 |
| USDG/USD | `0x385C6bDDE06b0E438319bF4ddBfFe51C521ABf3D` | 0.99995943 |
| USDC/USD | `0xB8a08c178D96C315FbFB5661ABD208477391BC40` | stable depeg guard |
| L2 Sequencer Uptime | `0x45c2b8C204568A03Dc7A2E32B71D67Fe97F908A9` | 0 = healthy |

### Uniswap v3 pools (mainnet, active-tick depth ≈ one tick spacing on each side)
| Pool | Fee | Address | Card | 5-min TWAP | ~Active stable side |
|---|---|---|---|---|---|
| USDT0/WOKB | 0.05% | `0xe3be6a0137f1b0602fc1a4841686f43b340a5082` | 2048 | yes | ~$1.12M |
| USDG/WOKB | 0.05% | `0x5d7e3ad08b0c52e460787677b0632cd024df437c` | 1801 | yes | ~$0.89M |
| USDG/xBTC | 0.05% | `0x520f8c07a529ffb5230e76bcb8ea553d664e5b76` | 1801 | yes | ~$1.51M |
| USDG/xETH | 0.05% | `0x6e18cebfb9c5bbcf127b97a6dab026e941fff6d5` | 1801 | yes | ~$3.02M |
| USDT0/xBTC | 0.05% | `0x5fcfb33c9ab1665fee892eb2af163e863a874d73` | 1 | no | ~$5 |

### Token admin / pause surface (Q19 input)
- `paused()` currently `false` on USDG, USDC, xBTC, xETH; `owner()` set on USDG `0x9a74bec7...`, USDC `0xa07ae4bd...`, USDT0 `0x4dff9b5b...`. WOKB has no pause function (minimal wrapped-native). **All have centralized admin/pause capability** → design `SafeERC20` + pause detection + in-kind exit path.

## 10. New critical findings / decisions required

1. **Cap conflict → resolved by D5 (see §11).** §1 rule wins; §6 caps are dramatically too large for current depth.
2. **Testnet has no Chainlink feeds and no Uniswap deployment → D8.** Testnet soak (§8 step 6) requires writing mock AggregatorV3 + mock ERC-20s + a mock pool/TWAP, or running the soak against a mainnet fork. Fork tests are mandatory either way.
3. **24h Chainlink heartbeat + 24h round** makes `FeedGate`'s `observe()` TWAP check the primary freshness signal; also add Chainlink `updatedAt` staleness bound and L2 sequencer uptime check (Q12/Q13).
4. **xETH has no exchange-rate feed**; use `OKX xETH Reserves / xETH.totalSupply()` plus USDG/xETH TWAP as basis guard, or document issuer risk explicitly.
5. **Settlement asset decided (D6):** USDG primary (deepest DEX quote to all three coin tokens + PoR/price feed); USDT0 optional secondary via USDG hop. Recorded in §11 as spec divergence (spec had not chosen).

## 11. Spec divergences — DO NOT FORGET

| Spec location | Spec says | Reality / decision | Impact |
|---|---|---|---|
| `Squalline_Backend.md` §6 "Limits at launch" | Cap a side: **$250k OKB / $1M BTC / $1M ETH**; largest single buy = 2% of cap ($5k / $20k / $20k) | **D5 overrides:** follow §1's rule (10% of what pool absorbs at 0.5% cost) → **~$600 OKB / ~$1,040 xBTC / ~$2,045 xETH**; largest single buy 2% of cap → **~$12 / ~$21 / ~$41** | Caps are ~250–500× smaller than §6. Even §6's "largest single buy" ($5k/$20k) exceeds measured 0.5%-impact depth ($6k/$10.4k/$20.5k). Revisit only if liquidity deepens or exits are redesigned (in-kind-first / multi-venue) |
| `Squalline_Backend.md` §1 | "The feed can sit 0.5% behind" | Real heartbeat is **86400s (~24h)**, 0.5% deviation trigger; a <0.5% drift can persist a full round | `FeedGate` must use `observe()` 5-min TWAP + `updatedAt` staleness bound + L2 sequencer uptime check |
| `Squalline_Backend.md` §1 | "Uniswap holds $44.9M on X Layer" | ~$571.6M TVL today, but **coin/stable pools are thin** (see §9–10) | Chain TVL is not coin-market depth; size caps from measured pool depth |
| `Squalline_Backend.md` §8 steps 6 & 8 | 7-day untouched testnet soak + outside review before mainnet | **D7:** explicitly excluded from the 2-week feature milestone, but still mandatory before mainnet | Do not treat 2-week milestone as mainnet-ready |

All BTC/ETH cap numbers assume USDG direct 0.05% pools and will be re-measured on a mainnet fork before deploy (`watch` should track depth continuously).
