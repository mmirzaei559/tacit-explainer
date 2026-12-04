# Tacit in One Page

A single, self-contained page that explains [Tacit](https://tacit.finance) — a confidential asset layer
for Bitcoin with an immutable Ethereum pool and a zero-knowledge bridge.

**Live:** https://mmirzaei559.github.io/tacit-explainer/

Built for [POIDH bounty base/1578](https://poidh.xyz/base/bounty/1578).

## What it covers

- The note model: Taproot envelopes, Pedersen commitments, Bulletproofs+ range proofs, Schnorr kernels.
- The immutable Ethereum `ConfidentialPool`: Merkle note trees, nullifiers, SP1 batches.
- Reflection: a proof-of-work Bitcoin light relay and an Ethereum sync-committee light client — no signer.
- The Tacit chain: a validity zk-rollup settled on Ethereum with per-block SP1 proofs.
- TAC: fixed 21M supply, gas relay, collateral, tiered ZK governance.
- An honest "public vs private" breakdown and the protocol's real limitations.

## Sources

Everything is checked against the protocol's own documents:

- https://tacit.finance
- https://tacit.finance/tacit-v1.pdf
- https://github.com/src-company/tacit/blob/main/SPEC.md
- https://github.com/src-company/tacit/blob/main/docs/BRIDGE.md
- https://github.com/src-company/tacit/blob/main/docs/TAC.md
- https://tacit.finance/docs/chain

This page is independent and not affiliated with Tacit; it is a summary built for a bounty.

## Stack

Plain HTML + CSS (no build step, no runtime dependencies). `og.png` is a static Open Graph image that
references the bounty number.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## License

MIT
