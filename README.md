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

technical-grounding.md
docs

+92
Added

Mark as viewed


# Technical Grounding
 
Where MSMA stands on established vs. novel territory — an honest assessment for contributors and reviewers.
 
## Established Territory
 
These aspects of MSMA map directly onto well-understood, production-proven techniques:
 
### Multi-Tier Caching with Wake/Sleep States
 
Standard practice across the stack:
- **CPU C-states (ACPI):** hardware idle states from C0 (active) through C6+ (deep sleep), each trading wake latency for power savings
- **DRAM self-refresh:** memory maintains data with minimal power when not actively accessed
- **Tiered cloud storage:** S3 Standard vs. S3 Intelligent-Tiering vs. S3 Glacier, each with different access latency and cost profiles
- **Database buffer pools:** PostgreSQL shared_buffers, MySQL InnoDB buffer pool — hot pages in RAM, cold pages on disk
 
MSMA's tier structure is a direct abstraction of these existing hierarchies.
 
### Compression via Recurring Pattern Extraction
 
The compression equation (`C_ij ~ sum alpha_k * Phi_k(i,j)`) is how existing systems already work:
- **Dictionary compression** (LZ77/LZ78, zstd) — find recurring byte patterns, replace with references
- **Locality-sensitive hashing (LSH)** — group similar items by hashing them into buckets that preserve similarity
- **Product quantization** — compress high-dimensional vectors by splitting into subspaces and quantizing each
- **Vector quantization in ML** — represent activation patterns with a codebook of prototypes (exactly the K-prototype idea)
 
### Confidence-Gated Prefetching
 
Real prefetchers already use threshold-based escalation:
- **Stride prefetchers** — detect constant-stride access patterns, prefetch when confidence in the stride exceeds a threshold
- **Markov-chain prefetchers** — build transition tables from access history, prefetch the most likely next access
- **ML-based prefetchers** — Google's learned prefetcher ("Fetch"), AMD's neural-network-based prefetchers — use trained models to predict future accesses with confidence scores
 
## Novel Contributions
 
These aspects are genuinely new framings that need validation:
 
### Explicit Coherence Score as First-Class Decision Variable
 
Most existing systems bury the escalation decision in implicit heuristics:
- LRU eviction doesn't ask "is this access part of a reusable pattern?" — it just evicts the least-recently-used item
- Timer-based power states don't ask "is something likely to need this tier soon?" — they just count idle time
- Prefetchers compute confidence internally but don't expose it as a tunable, auditable parameter
 
**MSMA's contribution:** making the coherence score explicit at every tier boundary. This means:
- The decision to wake or sleep a tier is **auditable** — you can inspect why the system chose to escalate
- The thresholds are **tunable** — different workloads can set different coherence thresholds per tier
- The decision is **content-aware** — it considers what's being accessed, not just when
 
This is worth prototyping and measuring.
 
### Resonance-Based Propagation
 
The "resonance" model — activation propagates upward through tiers only when a coherence threshold is crossed — is a generalized event-driven cache coherence protocol.
 
Existing cache coherence (MESI, MOESI) is about maintaining consistency across caches. MSMA's resonance is about **propagating access intent** — telling deeper tiers "something is building here, prepare to serve."
 
This is conceptually related to:
- **Speculative execution** in CPUs — acting on predicted future state
- **Write-ahead logging** in databases — preparing downstream systems for incoming work
- **Gossip protocols** in distributed systems — propagating state change signals through layers
 
But the specific formulation (coherence-scored, tier-cascading, with a refine/wait middle path) is novel.
 
## Where to Be Cautious
 
### Workload Dependency
 
The energy/speed gains depend on whether real-world access patterns are compressible — whether `K << N` actually holds for a given workload.
 
**Strong locality (MSMA should help):**
- LLM inference — attention patterns have strong temporal locality in KV-cache access
- Database OLTP — hot rows and index pages are accessed repeatedly
- Web application caching — Zipf-distributed key popularity
 
**Weak locality (MSMA may not help, could hurt):**
- Random-access workloads — hash table lookups with uniformly distributed keys
- Cold storage scans — full-table scans, backup reads
- Adversarial access patterns — deliberately cache-unfriendly workloads
 
For weak-locality workloads, every access must "climb" through the coherence checks at each tier boundary before reaching its data. If there's no pattern to detect, the coherence scoring is pure overhead.
 
**Validation plan:** stress-test against both highly-clustered workloads (LLM KV-cache, OLTP) and genuinely random-access workloads before committing to the architecture as a universal approach.
 
### Performance Claims
 
Claims like 70-80% energy savings and O(log n) vs O(n) complexity originated in the neural pattern-matching use case. For a general memory system:
- Actual savings depend on workload compressibility
- The O(log n) claim requires that the pattern codebook (K prototypes) grows logarithmically with the data size — this needs empirical validation per domain
- Some workloads will see no benefit; some could see regression
 
We commit to **measuring, not assuming** — every claimed gain will be backed by benchmark results on representative workloads.
