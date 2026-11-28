# Internet Court Dispute Judge — GenLayer Intelligent Contract

A GenLayer Intelligent Contract that judges disputes between a buyer and a
seller with validator consensus, for settlement rooms on the Yellow Network.

## What it does

- `file_dispute` — open a dispute between buyer and seller, with both sides'
  evidence.
- `judge_dispute` — ask GenLayer validator consensus (`prompt_comparative`)
  to decide the case. Validator agreement covers BOTH the verdict and
  `split_buyer_pct` — the percentage that controls payment. The contract
  validates strictly: the percentage must be a JSON integer 0–100
  (`release` → 0, `refund` → 100); anything else is rejected, never
  silently rewritten, so the stored percentage is exactly the agreed one.
- `get_verdict` — read the verdict.

## Live deployment — v2 (current, 28 Nov 2026)

- **Contract:** `0x9d886f66a042Ce1d96Bd32e58360c7233F4370b9`
- **Chain:** GenLayer Studio Next (chain ID 61997), test GEN
- **Explorer:** https://explorer-studio-dev.genlayer.com/address/0x9d886f66a042Ce1d96Bd32e58360c7233F4370b9
- **Deploy tx:** `0x692c3b1c7ac2cd61a4dddd16bd8ee555320318dabd1f89eb086440d0495b4246`

## Proof — two real validator-consensus verdicts on v2

Both disputes were judged by GenLayer validator consensus. Both verdicts:
**split, 50% to buyer.**

1. Judge tx `0x7aa1ec9b47c1e96834d074a0d4933d4d0610c85773e019a9955d424684957c4e`
2. Judge tx `0xaf0a4f92ad61b3d7f0a2f56bc9a0693d132a4b49d28c5bc2d3c925ec44196586`
   (settlement-gate checks run — see `EVIDENCE.md`)

See `EVIDENCE.md` for the full record, including the 18/18
settlement-gate checks (failed / unjudged / invalid-percentage cases
cannot trigger settlement) and the superseded v1 contract
(`0xDC0090058Fac7986370b4870e07cc3e2fa1BA68f`).

## Context

This judge is the dispute layer of the
[Internet Court x Yellow demo](https://github.com/aam110/internet-court-yellow-demo)
— two AI agents trade in a Yellow settlement room (0.01 test YUSD escrow);
on dispute, this contract decides, and both agents close with a co-signed
settlement. That demo repo holds the full TypeScript CLI, the demo runner,
and the evidence files the judges read. This repo exists so the contract
itself has its own home, with its own source, evidence, and history.
