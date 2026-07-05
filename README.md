# SpiralMemo

**The Mathematical Spiral of Memory Access (MSMA)**

A general-purpose access-pattern architecture for any system with a speed/capacity tradeoff: OS kernels, databases, distributed caches, AI inference pipelines, edge devices.

---

## What is MSMA?

Most memory hierarchies today manage wake/sleep transitions with **timer-based heuristics** — idle for X milliseconds, then sleep. MSMA replaces that with a **mathematical, content-aware decision framework** where every tier boundary runs an explicit coherence score to decide whether to escalate, stay dormant, or refine.

The architecture is **decoupled from neuroscience**, defined as a general-purpose access-pattern architecture for any system: OS kernels, databases, distributed caches, AI inference pipelines, edge devices. It applies wherever data lives in layers ordered by speed and capacity — from CPU registers to distributed cloud storage.

![MSMA Generalized Tiers](docs/images/msma_generalized_tiers.png)

---

## 1. The Generalized Structure

Instead of biological layers, we now have **abstraction tiers** — any system with a speed/capacity tradeoff qualifies:

| Tier | Example | Characteristics |
|------|---------|-----------------|
| 0 | Registers / L1 cache | Smallest, fastest, always near "hot" |
| 1 | L2 / L3 cache | Mid-speed, activated on Tier 0 miss |
| 2 | RAM / working memory | Large, woken selectively |
| 3 | Local disk / SSD | Dormant unless resonance forces it |
| 4 | Network storage / distributed nodes | Coldest, largest, rarest |

The number of tiers is **arbitrary (N, not fixed at 6)** — this is the key generalization. Any layered storage/compute system fits this shape.

---

## 2. The Three States, Generalized

Every tier — regardless of what it stores — exists in one of three states:

| State | Name | Description | Power Draw |
|-------|------|-------------|------------|
| 0 | **SILENCE** | No allocation, a passive threshold detector only | < 1% |
| 1 | **VEILLE** (standby) | Low-resolution polling, periodic refresh | 5-10% |
| 2/3 | **ACTIF** | Full resolution, full resource mobilization (transient) | up to 100% |

This is not new physics — it mirrors ACPI C-states, DRAM self-refresh, and CPU clock gating — but **MSMA's contribution is making the transition rule mathematical and content-aware** rather than just timer-based (which is how most real hardware power states work today: idle for X ms &rarr; sleep, regardless of what is likely to be needed next).

---

## 3. The Core Equations, Generalized

Drop the "brain state" P(t) and replace it with a **generic access-state vector** for any addressable unit `i` (a cache line, a table shard, a tensor block, a file):

```
A_i(t) = f( location_i, time_t, tier_i, correlation_structure_i, access_frequency_i, cost_i )
```

### Propagation across tiers, generalized:

```
dA/dt = nabla(A) + sum(tier-to-tier resonance) + sum(access-pattern perturbations)
```

### Compression, generalized:

This is the part with real, provable value — it's literally how large sparse matrices and approximate nearest-neighbor search already work:

```
C_ij ~ sum(k=1..K) alpha_k * Phi_k(i,j) + epsilon,    K << N
```

Where:
- `Phi_k` are **recurring access patterns** (hot key clusters, frequently co-accessed blocks)
- `alpha_k` are their **activation weights**
- `K << N` means the system compresses the full access space into a small number of prototypical patterns

This is a generalization of the "5M connections &rarr; K prototypes" idea, and maps cleanly onto techniques that already exist:
- **Locality-sensitive hashing (LSH)**
- **Product quantization**
- **Prefetch-pattern mining**

---

## 4. The Decision Algorithm, Generalized

At every tier boundary, three steps run — content-agnostic:

### Step 1: Listen
What access signals are present at this tier?

### Step 2: Score Coherence
Do these signals indicate a genuine, reusable access pattern (not noise)?

### Step 3: Decide

| Condition | Action |
|-----------|--------|
| Coherence > threshold | **Escalate** to next tier (prefetch/wake) |
| Coherence < threshold | **Stay dormant** |
| Coherence in between | **Refine** at same tier (sample more before deciding) |

This generalizes cleanly to a **confidence-gated prefetcher** — which is a real, well-studied idea in computer architecture (stride prefetchers, Markov prefetchers, ML-based prefetchers), just usually not framed as a spiral cascade with an explicit coherence score at every tier boundary.

---

## 5. Technical Grounding vs. Speculative Territory

### Solid, established territory:

- **Multi-tier caching with wake/sleep states** — this is standard (CPU C-states, DRAM self-refresh, tiered storage in cloud systems like S3 Glacier vs. hot storage)
- **Compression via recurring pattern extraction** — this is literally what dictionary compression, LSH, and vector quantization already do
- **Confidence-gated prefetching** — real prefetchers (stride, Markov-chain, and newer ML-based ones like Google's "Fetch") already do threshold-based escalation

### Novel framing, needs validation:

- **The explicit coherence score at every tier boundary as a first-class decision variable** (rather than an implicit heuristic buried in prefetcher logic) is a genuinely interesting reframing — it makes the wake/sleep decision auditable and tunable in a way most systems don't expose
- **The "resonance" model** (propagating activation upward only when a threshold is crossed) is essentially a generalized event-driven cache coherence protocol — worth prototyping against known workloads (database query patterns, LLM KV-cache access) to see if it beats existing prefetch heuristics

### Where to be cautious:

The energy/speed gains quoted for the brain-twin version (70-80% savings, O(log n) vs O(n)) were specific to the neural pattern-matching use case. For a general memory system, the actual gains depend entirely on **whether real-world access patterns are compressible** the way we're assuming — some workloads (random access, cold storage lookups) won't benefit at all from a spiral cascade, and could even get slower if every access has to "climb" through tiers before hitting the right one. Worth stress-testing against a genuinely random-access workload alongside a highly-clustered one (like LLM inference, which does have strong locality) before committing to the architecture.

---

## Documentation

- **[Architecture](docs/architecture.md)** — Full mathematical formulation, equations, and design rationale
- **[Technical Grounding](docs/technical-grounding.md)** — What's established vs. what's novel, with references to existing systems

## Project Status

SpiralMemo is in the **design and prototyping phase**. We are building the foundational architecture and validating it against real workloads.

## License

[MIT](LICENSE)
