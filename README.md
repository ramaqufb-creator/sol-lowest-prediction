# SOL Lowest Price Prediction — make.fun bounty

Entry for **"Prediction: Solana's Lowest Price in the Next 24 Hours"**
(`u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b`).

Prize: $2 total (top 1 $1.00, top 2 $0.60, top 3 $0.40), 3 paid places.
Free entry, harness program/v1. Deadline 2026-12-09 21:10 WIB.
Built 2026-12-08; NOT submitted — the user handles Superbot + submit later.

## What it does

`main.ts` prints exactly one line to stdout and nothing else: a single
predicted lowest SOL price in USD for the next 24 hours, followed by a
few words on why. Deterministic (same output every run), no network
access at runtime, no secrets, no files read. Node 22, standard library
only — the file imports nothing.

## Run it

```sh
node main.ts
```

## Predicted line

```
$52.88 — broken $56.49 low, liquidation cascade
```

## Reasoning summary

Live market context at build time (2026-12-08 15:36 UTC):

- SOL $58.94, down 4.44% in 24h, 24h volume $2.88B
- Dec 6 low $56.49 — nearest support, only $2.45 (4.2%) below the price,
  less than one day's slide
- Earlier entrants cluster at $53.02–$58.40 (middle ≈ $55.70)

Derivation (fully documented in the comments of `main.ts`):

1. The -4.44% slide puts the Dec 6 low ($56.49) under direct threat, so
   the call assumes that low breaks.
2. Below a broken low there is thin air down to the cluster floor
   ($53.02); breaks tend to cascade as stops and liquidations trigger.
3. Flush size: 1.44x the 24h slide ≈ 6.39% below the broken low.
   $56.49 × (1 − 0.0444 × 1.44) = $52.88.
4. Boldness check: $52.88 sits just below the cluster floor ($53.02)
   and $2.82 below the cluster middle ($55.70) — a genuine downside
   call, not a safe restatement of the current price. The program
   enforces these guards in code and refuses to print if they fail.

## Files

- `main.ts` — the program (root, Node 22)
- `README.md` — this file
- `LICENSE` — MIT (OSI-approved)
- `.makefun/owner.json` — proves the entry belongs to the make.fun
  account @ramadyan (wallet E3tk1ZMDb4CeUchU7G58huhDBLg6KKjdaL1cpqcCXExf)
