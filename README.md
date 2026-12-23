# Hybrid Cryptographic E-Voting System (`E_voting.ipynb`)

A Python prototype and benchmarking notebook simulating a 5-phase hybrid cryptographic e-voting protocol, including Paillier additive homomorphic encryption with `(3,5)` Shamir threshold secret sharing, blind RSA signatures, constituency-partitioned Merkle trees, ZKP/Feistel-8 ballot sealing, latency/memory benchmarking, and operation-count complexity analysis.

## Overview

* **Protocol Phases:**
  1. **Setup & Registry (`Phase 1`):** Key generation, `(3,5)` Shamir secret sharing, voter commitments, and Merkle tree construction (including constituency-partitioned trees in scaled benchmarks).
  2. **Auth & Center Validation (`Phase 2`):** One-time session authorization for `NID` and polling center validation.
  3. **Encryption & Blind Signing (`Phase 3`):** One-hot vote vector encryption via Paillier and blind/unblind RSA signature verification.
  4. **ZKP & Ballot Sealing (`Phase 4`):** Nullifier generation, Merkle proof checks, ZKP verification, and Feistel-8 sealing.
  5. **Homomorphic Tally & Decryption (`Phase 5`):** Encrypted tally aggregation, signature checks, and threshold decryption.
* **Cryptographic Abstractions:** Domain-separated SHA-256 acting as a Poseidon-style hash abstraction (`POSEIDON_DOMAIN_SEP_V1`), modular prime generation, Paillier threshold encryption, and operation counters (`ComplexityCounter`).

## Sample Benchmark Highlights (From Notebook Outputs)

* **National-Scale Benchmark (`V=500`, `k=4`, `Constituencies=10`):**
  * Phase 1 Setup: `362.33 ms` (Peak Mem: `277.77 KB`)
  * Avg Auth Latency: `0.0367 ms / voter`
  * Avg Enc+Blind Latency: `4.6363 ms / voter`
  * Avg ZKP+Seal Latency: `0.8816 ms / voter`
  * End-to-End Per-Vote Latency: `5.5577 ms` (`StdDev: 2.9015 ms`)
  * Single-Node Throughput: `179.93 votes/sec`
* **Complexity Scaling (`k=4`, `C=5`):**
  * `n=100`: `2309` ops (`23.09` ops/voter)
  * `n=200`: `4809` ops (`24.05` ops/voter, `2.08x`)
  * `n=400`: `10009` ops (`25.02` ops/voter, `2.08x`)

## Notebook Structure

* **Cell 0:** Core cryptographic primitives and 5-phase simulation (`BD_NAT_2026` example).
* **Cell 1:** End-to-end timing and `tracemalloc` benchmark harness (`BENCH_2026`).
* **Cell 2:** Standalone prototype with parallel tallying (`ThreadPoolExecutor`) and constituency-partitioned Merkle benchmark.
* **Cells 3–5:** Exact primitive operation counters and `T(n)` scaling analysis across voter counts.

## Usage

1. Open `E_voting.ipynb` in Jupyter Notebook or Google Colab (Python 3.10+, standard library only).
2. Run the cells to reproduce the simulations, latency measurements, and operation counts.

## Security & Research Note

This notebook is an **academic/prototype simulation**, not a production-hardened election system (for example, default prime sizes in the prototype are small for fast notebook execution, and ZKP/Poseidon components use prototype abstractions).
