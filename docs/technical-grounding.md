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
