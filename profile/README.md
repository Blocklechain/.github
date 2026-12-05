## Blockle

**A post-quantum proof-of-work layer 1.** Transactions are signed with
**ML-DSA-44 (FIPS 204)** — the NIST-standardised lattice signature — not
secp256k1. Shielded transfers are STARK-proved. Mainnet is live.

### Why that choice has teeth

Every production chain today signs with elliptic curves, which Shor's algorithm
breaks. Switching to a lattice scheme is not a drop-in: BIP-32 derivation rests
on `pubkey(a + b) == pubkey(a) + pubkey(b)`, an elliptic-curve identity that
lattice keys simply do not have. So Blockle has **no xpub and no watch-only
mode**, by construction rather than by omission — deriving an address requires
the seed.

We did not paper over that, because every workaround is cryptography that does
not exist.

### Repositories

| | |
| --- | --- |
| **[blockle](https://github.com/Blocklechain/blockle)** | The chain, node, miner, four wallets, pool deployment system, SDK and MCP server |

### For integrators

Chain parameters, the complete RPC surface and an honest list of what is still
missing: **[docs/LISTING.md](https://github.com/Blocklechain/blockle/blob/main/docs/LISTING.md)**

### Contact

Integration and listing enquiries: **alex@blockle.org**
Security vulnerabilities: **alex@blockle.org** — never the public issue tracker
([SECURITY.md](https://github.com/Blocklechain/blockle/blob/main/SECURITY.md))
