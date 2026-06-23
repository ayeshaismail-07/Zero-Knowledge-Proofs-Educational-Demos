# Zero Knowledge Proofs — Educational Demos

A collection of Jupyter notebooks demonstrating core Zero-Knowledge Proof (ZKP) concepts through hands-on Python implementations. Built for learning and experimentation.

---

## Contents

| Notebook | Concept | Technique |
|---|---|---|
| `colorblind_friend.ipynb` | Proving knowledge of a 4-digit PIN without revealing it | Schnorr + Fiat-Shamir / Hash commitment |
| `merkle_anonymity.ipynb` | Membership proofs and anonymity limits in Merkle trees | SHA-256 Merkle tree with path proofs |

---

## Notebooks

### `colorblind_friend.ipynb`

Implements two complementary approaches to ZKP for a 4-digit PIN:

**Part 1 — Schnorr + Fiat-Shamir (`zk_pin_schnorr.py`)**

A proper non-interactive ZKP using discrete-log hardness:

- Secret `s` = PIN integer; public key `y = g^s mod p`
- Uses a large Mersenne prime (`2^521 - 1`) as modulus
- Applies the **Fiat-Shamir heuristic** to make the interactive Schnorr protocol non-interactive: challenges are derived via SHA-256 instead of a live verifier
- Runs 100 proof rounds; each round publishes `(a, z)` where `z = r + c·s mod (p-1)`
- Verification checks `g^z ≡ a · y^c (mod p)` for every round

**Part 2 — Hash Commitment (`Prover` / `Verifier` classes)**

A simpler conceptual demo using `C = H(PIN || salt)`:

- Illustrates the commit-then-reveal paradigm
- Simulates 100 cheating attempts and reports the empirical success rate
- Clearly annotated where a real ZKP would differ from this simplified model

**Key insight demonstrated:** Even a valid ZKP doesn't hide a secret with low entropy. A 4-digit PIN has only 10,000 possible values — an attacker can brute-force `y = g^s mod p` directly. Zero-knowledge is a property of the *protocol*, not a substitute for *high-entropy secrets*.

---

### `merkle_anonymity.ipynb`

Builds a SHA-256 Merkle tree over 10 deposits and explores the anonymity properties of standard membership proofs.

- `MerkleTree` class builds the full layer-by-layer tree; odd nodes are duplicated
- `generateProof(leafIndex)` returns the sibling-hash path with left/right positioning
- `verifyProof(leaf, proof, root)` recomputes the root from the leaf and path and checks it matches

**Critical finding (answered in the notebook):**

A standard Merkle membership proof reveals the full sibling path, which encodes the leaf's *position* in the tree. An observer who sees the proof can infer exactly which leaf was used — the **anonymity set is effectively 1**. To hide the path (and achieve a meaningful anonymity set), you need a zk-proof *over* the Merkle path (e.g., a zk-SNARK circuit proving membership without revealing which leaf).

---

## Requirements

```
python >= 3.8
jupyter
hashlib   # stdlib
secrets   # stdlib
```

No third-party packages required — all cryptographic primitives use the Python standard library.

---

## Running

```bash
git clone <repo-url>
cd Zero_Knowledge_Proofs
jupyter notebook
```

Open either notebook and run all cells.

---

## Concepts Covered

- **Completeness** — an honest prover who knows the secret always convinces the verifier
- **Soundness** — a cheating prover who doesn't know the secret fails with overwhelming probability
- **Zero-knowledge** — the verifier learns nothing beyond the fact that the prover knows the secret
- **Fiat-Shamir heuristic** — converting interactive proofs to non-interactive using a hash function as a random oracle
- **Schnorr identification scheme** — discrete-log based proof of knowledge
- **Hash commitments** — bind-and-reveal pattern using `H(secret || salt)`
- **Merkle trees** — efficient membership proofs and their anonymity limitations

---

## Disclaimer

These implementations are for **educational purposes only**. The cryptographic parameters (group sizes, parameter generation) are not production-grade. Do not use this code in security-critical systems.
