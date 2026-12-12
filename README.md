# Sentez Cloud v3.0 — Silicon-Free Multi-Cloud Cluster

**A post-quantum, multi-cloud cluster architecture that drops Trusted Execution Environments entirely and derives integrity and liveness from how nodes, keys, and freshness responders are distributed across independent cloud providers.**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24447578.svg)](https://doi.org/10.5281/zenodo.24447578)
![Status](https://img.shields.io/badge/status-conceptual%20position%20paper-0f4c5c)

> **Version 3.0 replaces the earlier TEE-based versions (v1–v2) of Sentez Cloud with a silicon-free design.**

---

## Overview

Confidential computing usually shields cloud workloads from untrusted hosts with Trusted Execution Environments (TEEs) such as AWS Nitro Enclaves, AMD SEV-SNP, or Intel TDX. TEEs, however, place a silicon vendor's attestation root and microarchitecture inside the Trusted Computing Base, and they still need external rollback protection and trusted time.

Sentez Cloud v3.0 takes the opposite design pole. It **assumes that every cloud provider has full Byzantine control** over the memory, storage, keys, clocks, and scheduling of the nodes it hosts, and asks a different question: *how must nodes, signing keys, and freshness responders be spread across providers so that no bounded coalition of providers can forge, fork, or stall the cluster?*

The architecture composes two companion specifications into a single root chain:

- **[Dialectic Containment v7](https://doi.org/10.5281/zenodo.24954045)**: PQ/T hybrid TLS 1.3 transport (`X25519MLKEM768`), strict logical-AND dual signatures `{Ed25519, ML-DSA-65}`, additive tier monotonicity, dual-PQ governance, and challenge–response freshness.
- **Evolutionary Proofs v2.2**: unordered implementation and runtime revocation, and node-internal dual sandboxing.

> **Scope in one sentence:** Sentez Cloud v3.0 provides integrity and liveness against up to $c$ colluding providers. It provides **no confidentiality of plaintext data from the hosts** that run the nodes.

---

## Core Model: Provider-Distributed Byzantine Fault Tolerance

Let $h$ be the maximum number of nodes any single provider hosts, and $c$ the number of colluding providers the deployment must tolerate. A BFT cluster of $N$ nodes tolerating $F$ faulty nodes must satisfy:

```math
N \geq 3F + 1, \qquad F \geq h \cdot c
```

| Deployment | Requirement |
|---|---|
| Tolerate one provider ($c = 1$), $F = 1$ | $N \geq 4$ nodes on at least four distinct providers ($h = 1$) |
| Tolerate one provider ($c = 1$), $F = 2$ | $N \geq 7$ nodes, at most two per provider ($h = 2$), at least four providers |

Consequences:

1. **BFT consensus only.** PBFT-style or HotStuff replication. Crash-fault protocols such as Raft are excluded, because one malicious provider hosting the leader can violate safety.
2. **Rollback and forking become ordinary Byzantine faults.** A provider that rolls back or clones its node simply makes that node faulty, which the $F$ bound already absorbs. No hardware monotonic counters are needed.
3. **mTLS / PKI identity, no hardware attestation.** A compromised node identity key is handled by PKI revocation within the $F$ bound.
4. **Pairwise external PSKs.** Hosts can read node memory, so a cluster-wide PSK would be known to every provider. Each node pair gets its own PSK, which means $`\binom{N}{2} = N(N-1)/2`$ PSKs to provision and rotate.

---

## Every Quorum Has a Failure-Domain Cap

| Quorum | Online? | Failure domain | Safety | Liveness |
|---|---|---|---|---|
| Cluster consensus | Yes | Provider | $F \geq h \cdot c$ | $N \geq 3F + 1$ |
| Freshness responders ($`k_f`$-of-$`n_f`$) | Yes | Provider | $`k_f > h_f \cdot c`$ | $`n_f - h_f \cdot c \geq k_f`$ |
| Custody keys ($t$-of-$`n_k`$) | Yes | Provider | $`t > h_k \cdot c`$ | $`n_k - h_k \cdot c \geq t`$ |
| Cold Root governance | No (offline HSMs) | Custodian / site | $`t_{\mathrm{gov}} > (n_{\mathrm{gov}} + f_{\mathrm{gov}})/2`$ | $`n_{\mathrm{gov}} - f_{\mathrm{gov}} \geq t_{\mathrm{gov}}`$ |

---

## Six Composition Rules

Combining the two companion specifications naively creates collisions: two root chains, identical domain-separation labels, conflicting freshness mechanisms, and a tension between additive-only tiers and implementation retirement. Sentez Cloud v3.0 resolves them explicitly:

1. **One root chain.** Dialectic Containment's hash-chained root $`R_t`$ is the single anchor. Revocation and admission records become typed $`\sigma_t`$ transitions in that chain: `REVOKE_IMPL`, `ADMIT_IMPL`, `REVOKE_ISO`, `ADMIT_ISO`.
2. **Separate transcript labels.** `ARCANUM-DC-TRANSCRIPT` for inter-node TLS sessions, `ARCANUM-EP-TRANSCRIPT` for node-internal verification.
3. **Mechanisms vs. implementations.** Cryptographic mechanisms stay strictly additive in the tier $`\tau_{\min} = (S_{\mathrm{KEM}}, S_{\mathrm{SIG}})`$. Library and verifier builds ($`B_t^{\mathrm{impl}}`$) and isolation runtimes ($`B_t^{\mathrm{iso}}`$) live in unordered revocation sets, so a defective ML-DSA verifier build can be retired without re-genesis.
4. **Safe fallback bound to $`\tau_{\min}`$.** A `REVOKE_IMPL` is valid only if every mandatory mechanism in $`\tau_{\min}`$ keeps at least one admitted implementation. A replacement must be admitted before the last defective build can be revoked.
5. **Challenge–response freshness.** Anchor age is measured from the challenge send time $`t_{\mathrm{send}}`$, which closes the delay-queue attack that arrival-based freshness leases are open to.
6. **Sandboxes are defense in depth, never a trust anchor.** The networkless Wasm / Firecracker core contains remote edge exploits inside a node, but offers no protection against a hostile host and no isolation proof to peers.

---

## Two-Speed Governance

| Plane | Signs | Keys | Compromise impact |
|---|---|---|---|
| **Cold Root** (rare) | Genesis root $`R_0`$, Phase 2 commits $`\sigma_t`$, revocations, checkpoints $`CP_t`$ | ML-DSA-65 **AND** SLH-DSA, offline HSMs outside every cloud provider | Requires the full offline quorum |
| **Hot freshness responders** (online) | Challenge–response heartbeats $`HB_t`$ | ML-DSA-65, distributed across providers | Can extend a stale node's window; **cannot** forge $`R_t`$, $`\sigma_t`$, or $`CP_t`$ |

Conflicting canonical Phase 2 commits for the same epoch trigger an immediate fail-closed halt with gossiped fraud evidence.

---

## Key Custody

- **Post-quantum default: $t$-of-$n$ individual ML-DSA-65 signatures.** Each member holds its own complete key, not a share of a common one. No single key and no single host can sign on the cluster's behalf. Signature size grows linearly with $t$. Threshold ML-DSA is not yet standardized; NIST IR 8214C has so far received only candidate previews.
- **Optional: FROST (RFC 9591)**, only for consumers that require a single Schnorr/EdDSA signature. FROST is pre-quantum and not robust (one dishonest participant can stall signing unless wrapped, e.g. by ROAST), and it requires distributed key generation instead of a trusted dealer.

---

## What It Guarantees and What It Does Not

| ✅ Provides | ❌ Does not provide |
|---|---|
| Integrity and liveness against network adversaries and up to $c$ colluding providers | Confidentiality of plaintext data or in-memory state from the hosting providers |
| Cross-session PQC downgrade resistance (additive tiers, 0-RTT disabled, $`R_t`$-bound resumption) | Liveness during prolonged network partitions |
| Retirement of defective verifier builds without re-genesis | Safety if more than $c$ providers collude |
| Rollback and clone resistance through BFT replication | Measured sandbox overhead (not yet benchmarked) |

**Suitable workloads:** BFT control planes, post-quantum multi-signature key custody, ordering or settlement of end-to-end encrypted or public data.
**Not suitable:** proprietary AI inference, plaintext financial scoring, or anything that needs data-in-use confidentiality from cloud hosts. Those require hardware TEEs or physically owned bare metal.

Every residual limitation is named as a *Schranke*, following Kesselring's reconstruction of structural antinomies and Hegel's distinction between a mere limit (*Grenze*) and a limitation that ought to be surpassed (*Schranke*).

---

## Prototype Roadmap

Figures below are **engineering acceptance targets**, not measurements.

| Milestone | Scope | Targets |
|---|---|---|
| **M1:** Composed state machine & dual sandbox | Unified $`R_t`$ chain (DC v7 Layer 0/1 + `REVOKE_IMPL` / `ADMIT_IMPL` / `REVOKE_ISO`) inside a Rust-brokered networkless Wasm or Firecracker core | 100% rejection of revocations that would leave a $`\tau_{\min}`$ mechanism unimplemented; sandbox and IPC overhead measured, no bound claimed in advance |
| **M2:** Four-provider BFT cluster | $N = 4$ nodes on four providers, PBFT-style consensus, pairwise PSKs, $t$-of-$n$ ML-DSA custody, distributed freshness responders | Replicated operations p95 < 500 ms (single continent, RTT ≤ 50 ms); zero safety violations with one fully Byzantine provider; no forged $`R_t`$ or $`\sigma_t`$ under freshness-key compromise |

## Open Review Questions

1. **The silicon-free trade:** is giving up plaintext confidentiality from hosts an acceptable price for removing silicon-vendor trust?
2. **Multi-signature vs. threshold ML-DSA:** should $t$-of-$n$ individual ML-DSA-65 signatures remain the default until threshold ML-DSA is standardized?
3. **Single-chain implementation revocation:** does separating additive mechanisms ($`\tau_{\min}`$) from unordered implementation revocations ($`B_t^{\mathrm{impl}}`$) strike the right balance between downgrade resistance and urgent patching?

Feedback is very welcome via GitHub Issues or by email.

---

## Repository Contents

| File | Description |
|---|---|
| `Sentez_Cloud_Silicon-Free_Cluster_Position_Paper_v3.0.pdf` | Full position paper (v3.0) |
| `README.md` | This overview |

## Companion Work

- M. Atakan, *Dialectic Containment: A Downgrade-Resilient Post-Quantum Containment Stack over ML-KEM and ML-DSA (Position Paper v7)*, Arcanum Research Initiative, 2026. DOI: [10.5281/zenodo.24954045](https://doi.org/10.5281/zenodo.24954045)
- M. Atakan, *Evolutionary Proofs: Antinomy-Driven Ratcheted Verification Escalation, Revocation Semilattices, and Domain-Separated Dual Sandboxing (v2.2)*, 2026.

## Citation

```bibtex
@misc{atakan2026sentezcloud,
  author       = {Atakan, Mert},
  title        = {Sentez Cloud: A Silicon-Free Multi-Cloud Cluster Architecture Composing
                  Post-Quantum Monotonic Anchoring and Implementation Revocation},
  year         = {2026},
  month        = dec,
  version      = {3.0},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24447578},
  url          = {https://doi.org/10.5281/zenodo.24447578},
  note         = {Conceptual position paper, Arcanum Research Initiative}
}
```

## License

Released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Authorship & AI Assistance

Authored solely by **Mert Atakan** (Arcanum Research Initiative, İzmir, Türkiye). Large language model assistance (Google Gemini and Anthropic Claude) was used for sparring, adversarial review, and drafting. All architectural choices and editorial responsibility remain with the author.

**Contact:** mert@arcanumlayer.com
