# Evidence — Internet Court Dispute Judge

Real, verifiable artifacts. Nothing here is simulated or mocked; every
transaction below happened on a live testnet.

## Contract (live on GenLayer Studio Next)

- **Contract:** `0xDC0090058Fac7986370b4870e07cc3e2fa1BA68f`
- **Chain:** GenLayer Studio Next (chain ID 61997), test GEN only
- **Deploy tx:** `0x60964770ebca8e4f3e4aef014819e472e46acdb1de360f4ce5315191600a5e77`
- **Explorer:** https://explorer-studio-dev.genlayer.com/address/0xDC0090058Fac7986370b4870e07cc3e2fa1BA68f
- **Source:** `contracts/internet_court_dispute.py`

## Two real validator-consensus verdicts

Both disputes were judged by GenLayer validator consensus. Both verdicts:
**split, 50% to buyer** — with distinct reasoning each time.

1. **Judge tx**
   `0x8056414fd36815159e36539ae63cc5604ff89ac3c1c2f70e93bee57ce2ee946a`
   — verdict: split, 50% to buyer.
2. **Judge tx**
   `0x621e73c13ea09e096a6d0c76aca7116240655bf67f6793a38a920a6955cc2767`
   — verdict: split, 50% to buyer. Reasoning begins: "Both accounts
   acknowledge delivery after the deadline, but they conflict on the length
   and quality of the work…"

The evidence files the judges read are in the demo repo:
https://github.com/aam110/internet-court-yellow-demo/tree/main/demo/evidence
(`buyer-claim.md` and `seller-evidence.md`).

## Related

- Full demo (Yellow settlement room + judge + CLI):
  https://github.com/aam110/internet-court-yellow-demo
- Demo video (45 s): in the demo repo at `video/demo-45s.mp4`
