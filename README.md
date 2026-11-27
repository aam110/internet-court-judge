# Internet Court Dispute Judge — GenLayer Intelligent Contract

A GenLayer Intelligent Contract that judges disputes between a buyer and a
seller with validator consensus, for settlement rooms on the Yellow Network.

## What it does

- `file_dispute` — open a dispute between buyer and seller, with both sides'
  evidence.
- `judge_dispute` — ask GenLayer validator consensus (`prompt_comparative`)
  to decide the case.
- `get_verdict` — read the verdict.

## Live deployment

- **Contract:** `0xDC0090058Fac7986370b4870e07cc3e2fa1BA68f`
- **Chain:** GenLayer Studio Next (chain ID 61997), test GEN
- **Explorer:** https://explorer-studio-dev.genlayer.com/address/0xDC0090058Fac7986370b4870e07cc3e2fa1BA68f
- **Deploy tx:** `0x60964770ebca8e4f3e4aef014819e472e46acdb1de360f4ce5315191600a5e77`

## Proof — two real validator-consensus verdicts

Both disputes were judged by GenLayer validator consensus. Both verdicts:
**split, 50% to buyer.**

1. Judge tx `0x8056414fd36815159e36539ae63cc5604ff89ac3c1c2f70e93bee57ce2ee946a`
2. Judge tx `0x621e73c13ea09e096a6d0c76aca7116240655bf67f6793a38a920a6955cc2767`

See `EVIDENCE.md` for the full record.

## Context

This judge is the dispute layer of the
[Internet Court x Yellow demo](https://github.com/aam110/internet-court-yellow-demo)
— two AI agents trade in a Yellow settlement room (0.01 test YUSD escrow);
on dispute, this contract decides, and both agents close with a co-signed
settlement. That demo repo holds the full TypeScript CLI, the demo runner,
and the evidence files the judges read. This repo exists so the contract
itself has its own home, with its own source, evidence, and history.
