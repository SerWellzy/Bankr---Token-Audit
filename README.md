# pretrade-risk-auditor

A Bankr skill that runs a pre-flight security audit on any ERC-20 token BEFORE you trade it.

## What it checks

1. **Code** — source verification, live owner, proxy/upgradeable pattern, and dangerous functions (mint, blacklist, setTax, pause, trading gates)
2. **Honeypot / tax simulation** — can you actually sell? buy/sell/transfer tax measured via simulation
3. **Liquidity** — pool depth, and whether LP is locked/burned or sitting in the deployer's wallet
4. **Holder concentration** — top holder and top-10 share of supply (pools and burn addresses excluded)
5. **Age & activity** — deploy date, 24h volume, fresh-launch flags

Every audit ends in a hard verdict: **PASS / CAUTION / FAIL** — with the specific reasons bulleted. A token that can't be sold is an instant FAIL.

## Install

Tell [@bankrbot](https://bankr.bot) (on X, Telegram, or the Bankr terminal):

```
install skill <this repo URL>
```

## Use

```
audit token 0x...
rug check 0x...
is this token safe 0x...
```

Default chain is Base; any EVM chain Bankr can read is supported.

## Hard rules baked in

- Never calls a token "safe" — best case is "no red flags found in this scan"
- Never hides a failed or errored check
- Never auto-executes a swap after a PASS

## Disclaimer

This is an automated heuristic scan, not a formal audit. A PASS is not a guarantee of anything. Always size positions responsibly.
