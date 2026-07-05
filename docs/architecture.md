# MSMA Architecture

The Mathematical Spiral of Memory Access — full specification.

## 1. Generalized Structure

MSMA abstracts any system with a speed/capacity tradeoff into **N abstraction tiers**. The canonical example uses five tiers, but the architecture is tier-count-agnostic:

```
Tier 0  (hottest)   registers / L1 cache         sub-ns latency, KB capacity
Tier 1              L2 / L3 cache                 ns latency, MB capacity
Tier 2              RAM / working memory           ~100 ns, GB capacity
Tier 3              local disk / SSD               us-ms, TB capacity
Tier 4  (coldest)   network / distributed storage  ms-s, PB capacity
```

**Key property:** the architecture does not prescribe a fixed number of tiers. Any layered system — CPU cache hierarchies, tiered cloud storage (S3 Standard / S3 Glacier), database buffer pools backed by disk, AI inference pipelines with KV-cache layers — maps onto this structure by defining its own tier count and boundaries.

## 2. Three States per Tier

Every addressable unit at every tier exists in one of three states:

### State 0: SILENCE

- No allocation, no active computation
- Passive threshold detector only
- Resource draw: < 1%
- Analogues: ACPI C-state C3+, DRAM power-down mode, cold S3 Glacier object

### State 1: VEILLE (Standby)

- Low-resolution polling, periodic refresh
- Maintains enough metadata to detect escalation signals
- Resource draw: 5-10%
- Analogues: ACPI C1 (halt), DRAM self-refresh, warm cache line in LRU tail

### State 2/3: ACTIF

- Full resolution, full resource mobilization
- Transient — the system actively works to return to VEILLE or SILENCE
- Resource draw: up to 100%
- Analogues: CPU at full clock, active DRAM page, hot cache line being read/written

**State transitions are governed by mathematical coherence scoring, not timers.** This is the central departure from conventional power/cache management.

## 3. Core Equations

### Access-State Vector

For any addressable unit `i` (a cache line, a table shard, a tensor block, a file), define:

```
A_i(t) = f( location_i, time_t, tier_i, correlation_structure_i, access_frequency_i, cost_i )
```

This vector encodes everything the system knows about unit `i` at time `t`: where it lives, how often it's accessed, what it correlates with, and what it costs to move.

### Propagation Across Tiers

Access state propagates across tier boundaries according to:

```
dA/dt = nabla(A) + sum(tier-to-tier resonance) + sum(access-pattern perturbations)
```

Where:
- `nabla(A)` captures spatial/logical locality (nearby addresses tend to be co-accessed)
- **Tier-to-tier resonance** propagates activation upward when a coherence threshold is crossed at a boundary
- **Access-pattern perturbations** are external signals (new queries, workload shifts) that inject energy into the system

Activation propagates **upward through tiers only when resonance exceeds a threshold** — this is essentially a generalized event-driven cache coherence protocol.

### Compression via Recurring Patterns

The most concretely valuable equation — this maps directly onto techniques that already work:

```
C_ij ~ sum(k=1..K) alpha_k * Phi_k(i,j) + epsilon,    K << N
```

Where:
- `Phi_k` are **recurring access patterns** — hot key clusters, frequently co-accessed blocks, stride patterns
- `alpha_k` are **activation weights** for each pattern
- `K << N` means the system compresses the full access space into a small number of prototypical patterns

This is a generalization of the "5M connections to K prototypes" idea. It maps cleanly onto:
- **Locality-sensitive hashing (LSH)** — grouping similar access patterns
- **Product quantization** — compressing high-dimensional access vectors
- **Prefetch-pattern mining** — extracting reusable stride/Markov patterns from access traces

## 4. The Decision Algorithm

At every tier boundary, three steps execute in sequence:

### Step 1: Listen

Collect access signals present at this tier:
- Recent access timestamps and frequencies
- Correlation with known patterns (the `Phi_k` prototypes)
- Cross-tier resonance signals from adjacent tiers

### Step 2: Score Coherence

Compute a **coherence score** — do the collected signals represent a genuine, reusable access pattern, or noise?

```
coherence = score(signals, known_patterns, noise_model)
```

This score is the first-class decision variable. In most existing systems, this decision is implicit (buried in prefetcher heuristics or LRU eviction logic). MSMA makes it **explicit, auditable, and tunable**.

### Step 3: Decide

Three outcomes based on coherence thresholds:

| Condition | Action |
|-----------|--------|
| `coherence > threshold_high` | **Escalate** — prefetch/wake the next tier up |
| `coherence < threshold_low` | **Stay dormant** — no action, remain in SILENCE or VEILLE |
| `threshold_low <= coherence <= threshold_high` | **Refine** — sample more at the current tier before deciding |

The **refine** path is critical: it prevents both premature escalation (wasting energy waking cold tiers) and missed prefetch opportunities (staying dormant when a pattern is forming).

## 5. The Spiral

The "spiral" in MSMA refers to the access pattern's trajectory through tier space over time:

1. A new access pattern enters at Tier 0 (hottest)
2. If it persists and coherence builds, it resonates downward — the system preemptively warms deeper tiers
3. If it fades, activation decays back toward SILENCE at each tier
4. Recurring patterns create stable spirals — the system learns to keep them at the optimal tier

This is not a linear escalation chain. Patterns can skip tiers, resonate across non-adjacent tiers, and form stable orbits at intermediate tiers — hence "spiral" rather than "ladder."

## 6. System Applicability

| Domain | Tier Mapping | MSMA Value |
|--------|-------------|------------|
| **OS kernel** | CPU caches, RAM, swap, disk | Content-aware page replacement vs. LRU |
| **Database** | Buffer pool, page cache, tablespace, remote replica | Coherence-gated prefetch for query patterns |
| **Distributed cache** | L1 local, L2 regional, L3 origin | Resonance-based replication decisions |
| **AI inference** | KV-cache (hot), GPU VRAM, CPU RAM, disk checkpoint | Pattern-aware eviction for attention heads |
| **Edge devices** | On-chip SRAM, DRAM, flash, cloud sync | Energy-proportional access for battery life |
