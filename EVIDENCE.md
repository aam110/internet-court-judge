# Evidence — Internet Court Dispute Judge

Real, verifiable artifacts. Nothing here is simulated or mocked; every
transaction below happened on a live testnet.

## Contract — v2 (live on GenLayer Studio Next, current, 28 Nov 2026)

- **Contract:** `0x9d886f66a042Ce1d96Bd32e58360c7233F4370b9`
- **Chain:** GenLayer Studio Next (chain ID 61997), test GEN only
- **Deploy tx:** `0x692c3b1c7ac2cd61a4dddd16bd8ee555320318dabd1f89eb086440d0495b4246`
- **Explorer:** https://explorer-studio-dev.genlayer.com/address/0x9d886f66a042Ce1d96Bd32e58360c7233F4370b9
- **Source:** `contracts/internet_court_dispute.py`
- **What changed in v2 (steward response, Projects submission
  `3f9e08fb…`, 28 Nov 2026):** the equivalence principle is now *"The
  values of verdict and split_buyer_pct have to match"* — validators
  agree on the percentage that controls payment, not just the verdict
  label. Strict validation: percentage must be a JSON integer 0–100;
  `release` must carry 0, `refund` must carry 100; anything else is
  rejected, never silently rewritten.

## Two real validator-consensus verdicts on v2

Both disputes were judged by GenLayer validator consensus. Both verdicts:
**split, 50% to buyer** — with distinct reasoning each time.

1. **Judge tx**
   `0x7aa1ec9b47c1e96834d074a0d4933d4d0610c85773e019a9955d424684957c4e`
   — verdict: split, 50% to buyer. Reasoning: "The parties give directly
   conflicting accounts of word count, translation quality, and delay, and
   the room evidence does not resolve which account is accurate. Because
   delivery is disputed and may be partial or late, a 50/50 split is the
   fairest outcome."
2. **Judge tx** (settlement-gate checks run)
   `0xaf0a4f92ad61b3d7f0a2f56bc9a0693d132a4b49d28c5bc2d3c925ec44196586`
   — verdict: split, 50% to buyer. Reasoning: "Both accounts indicate late
   delivery, but they conflict on the word count and extent of the delay.
   With no evidence resolving those differences, an equal split fairly
   reflects admitted lateness and disputed completion."

## Settlement-gate checks — 18/18 passed (28 Nov 2026)

The demo repo's `scripts/check-settlement-gates.ts` (`npm run
check:gates`) proves settlement cannot trigger on a failed court tx, a
verdict without a valid percentage, or an unjudged dispute — and that a
successful judge tx + valid percentage allows it (stopping at the Yellow
boundary: sandbox faucet down, HTTP 503). Full detail + tx hashes in the
demo repo's `EVIDENCE.md`:
https://github.com/aam110/internet-court-yellow-demo/blob/main/EVIDENCE.md

## Contract — v1 (superseded, kept for the record)

- **Contract:** `0xDC0090058Fac7986370b4870e07cc3e2fa1BA68f`
- **Deploy tx:** `0x60964770ebca8e4f3e4aef014819e472e46acdb1de360f4ce5315191600a5e77`
- **Verdicts (both split, 50% to buyer):** judge txs
  `0x8056414fd36815159e36539ae63cc5604ff89ac3c1c2f70e93bee57ce2ee946a`
  and
  `0x621e73c13ea09e096a6d0c76aca7116240655bf67f6793a38a920a6955cc2767`.

The evidence files the judges read are in the demo repo:
https://github.com/aam110/internet-court-yellow-demo/tree/main/demo/evidence
(`buyer-claim.md` and `seller-evidence.md`).

## Related

- Full demo (Yellow settlement room + judge + CLI):
  https://github.com/aam110/internet-court-yellow-demo
- Demo video (45 s): in the demo repo at `video/demo-45s.mp4`
