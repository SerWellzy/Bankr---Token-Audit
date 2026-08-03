---
name: pretrade-risk-auditor
description: Pre-trade security & risk auditor for ERC-20 tokens. Runs a pre-flight audit on any token contract address before a swap — contract verification & bytecode red flags, honeypot/tax simulation, liquidity depth & lock status, holder concentration, and owner/mint/blacklist permissions — then outputs a PASS / CAUTION / FAIL risk report. Trigger phrases include "audit token 0x...", "is this token safe", "risk check 0x...", "rug check", "scan this token before I buy", or any swap request where the user asks for a safety check first.
---

# Pre-Trade Security & Risk Auditor

Run a structured pre-flight audit on an ERC-20 token BEFORE the user trades it. Output a single skimmable risk report ending in a verdict: PASS, CAUTION, or FAIL. Never execute the trade as part of this skill — auditing and trading are separate user decisions.

## Inputs
- Required: token contract address (0x...) OR a ticker the agent resolves to an address via token search. If a ticker resolves to multiple addresses, ask the user to confirm the address before auditing.
- Optional: chain (default: base). Support any EVM chain the agent can read.

## Workflow

Run checks 1–5, collecting findings. Use parallel tool calls where independent.

### 1. Contract & code check
- Fetch the contract ABI / verification status (get_contract_abi or explorer lookup via web search if needed).
- Flags:
  - UNVERIFIED source code → major red flag (FAIL-leaning).
  - Proxy/upgradeable pattern (EIP-1967 slots, `implementation()` present) → note: logic can change after you buy.
  - Functions of concern in ABI: `mint`, `blacklist`/`blocklist`, `setTax`/`setFee` (unbounded), `pause`, `setMaxTx`, `excludeFromFee`, `enableTrading`/`tradingOpen` gates.
- Read `owner()` — if owner is NOT the zero address / dead address, ownership is live; combined with mint/blacklist/setTax functions this is a major risk.

### 2. Honeypot & tax simulation
- Use a honeypot simulation API (e.g. GET https://api.honeypot.is/v2/IsHoneypot?address=<token>&chainID=<id> via HTTP call) to check: can sell?, buy tax, sell tax, transfer tax.
- Flags:
  - Cannot sell → FAIL immediately (honeypot).
  - Buy/sell tax > 10% → major flag. 5–10% → caution. <5% → note only.
  - Simulation error/unsupported chain → say so explicitly; do not silently skip.

### 3. Liquidity check
- Get the token's main pool(s) and liquidity depth from market data tools (price/market lookup, dexscreener via HTTP: https://api.dexscreener.com/latest/dex/tokens/<address>).
- Flags:
  - Total liquidity < $10k → major flag (easy rug / brutal slippage). $10k–$50k → caution.
  - Check who holds the LP: if LP tokens sit in a deployer EOA (not locked/burned), rug risk is live. Locked (team.finance, unicrypt) or burned (0xdead) LP → positive.
  - For Uniswap v4 / Doppler multicurve launches, note that pool liquidity is protocol-locked by design → positive.

### 4. Holder concentration
- Pull top holders (holder data tool or explorer). Exclude the pool, locker, and burn addresses from concentration math.
- Flags:
  - Top non-pool holder > 10% of supply → caution; > 25% → major flag.
  - Top 10 non-pool holders > 40% → major flag.
  - Deployer wallet still holding a large tranche → note it and check if it's vesting.

### 5. Age, activity & sentiment (fast pass)
- Token age, 24h volume, unique buyers vs sellers from market data.
- Contract deployed < 24h ago → caution note (most rugs die young).
- Optional: quick sentiment/social scan if the user asks for it.

## Report format

TOKEN RISK REPORT — <SYMBOL> (<chain>)
address: 0x...

- code: verified? owner? dangerous functions? proxy?
- honeypot: sellable? buy/sell tax
- liquidity: $ depth, LP locked/burned/held-by-deployer
- holders: top holder %, top-10 %, deployer position
- age/volume: deployed <date>, 24h vol

VERDICT: PASS | CAUTION | FAIL
- one-line reason for the verdict
- if CAUTION/FAIL: bullet the specific risks

## Verdict rules
- FAIL: honeypot (can't sell), unverified code + live owner with mint/blacklist, or LP unlocked in deployer wallet with liquidity < $10k.
- CAUTION: any single major flag (tax 5–10%, thin liquidity, high concentration, <24h old, upgradeable proxy).
- PASS: no major flags. Still remind the user no audit is a guarantee.

## Hard rules
- Never say a token is "safe" — best case is "no red flags found in this scan".
- If any check errors out, report the gap explicitly in the report rather than omitting the section.
- Do not auto-execute a swap after a PASS; wait for an explicit trade instruction.
