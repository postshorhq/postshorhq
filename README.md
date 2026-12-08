# POSTSHOR

Peter Shor broke ECDSA in 1994. We build the tools that show what that means for your wallet — and one way out.

**POSTSHOR** is a read-only quantum-exposure scanner and hash-based migration toolkit on Robinhood Chain:

- **Scan** — paste any public `0x` address. No wallet connect, no signature. POSTSHOR finds the first outgoing transaction, recovers the exposed secp256k1 public key, and prints the facts next to every claim.
- **Prove** — every scan can be issued as a verifiable proof page and certificate card.
- **Migrate** — a 151-line Merkle-WOTS+C account contract that spends with hash-based one-time signatures instead of ECDSA.
- **Canary** — a trustless NUMS point on-chain, generated from a public seed. No private key was ever generated; only solving the discrete logarithm can move it.

## Links

- Site: https://postshor.xyz
- Source: https://github.com/postshorhq/postshor
- X: https://x.com/postshor

## Ground rules

- The scanner is read-only. It never asks for a signature, a seed phrase, or a private key — never paste secret material into any web form.
- The migration contract is **not externally audited**. Experimental; test with small amounts only.
- Every number the site shows is printed next to the facts it was computed from. Check without trusting us.

Not affiliated with Robinhood Markets, Pons, or Peter W. Shor. Open utility protocol, not financial advice.
