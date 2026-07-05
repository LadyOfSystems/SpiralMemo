# SpiralMemo

**The Mathematical Spiral of Memory Access (MSMA)**

A general-purpose access-pattern architecture for any system with a speed/capacity tradeoff: OS kernels, databases, distributed caches, AI inference pipelines, edge devices.

---

## What is MSMA?

Most memory hierarchies today manage wake/sleep transitions with **timer-based heuristics** — idle for X milliseconds, then sleep. MSMA replaces that with a **mathematical, content-aware decision framework** where every tier boundary runs an explicit coherence score to decide whether to escalate, stay dormant, or refine.

The architecture is **decoupled from any single domain**. It applies wherever data lives in layers ordered by speed and capacity — from CPU registers to distributed cloud storage.

![MSMA Generalized Tiers](docs/images/msma_generalized_tiers.png)

## Core Concepts

### Abstraction Tiers

Instead of fixed hardware layers, MSMA defines **N abstraction tiers** — any layered storage/compute system fits:

| Tier | Example | Characteristics |
|------|---------|-----------------|
| 0 | Registers / L1 cache | Smallest, fastest, always near-hot, sub-nanosecond |
| 1 | L2 / L3 cache | Mid-speed, activated on Tier 0 miss |
| 2 | RAM / working memory | Large capacity, woken selectively |
| 3 | Local disk / SSD | Dormant unless resonance forces access |
| 4 | Network / distributed storage | Coldest, largest, rarest access |

The number of tiers is **arbitrary (N, not fixed)** — this is the key generalization.

### Three States per Tier

Every tier exists in one of three states, regardless of what it stores:

| State | Name | Description | Power Draw |
|-------|------|-------------|------------|
| 0 | **SILENCE** | No allocation; passive threshold detector only | < 1% |
| 1 | **VEILLE** (standby) | Low-resolution polling, periodic refresh | 5-10% |
| 2/3 | **ACTIF** | Full resolution, full resource mobilization (transient) | up to 100% |

This mirrors real mechanisms (ACPI C-states, DRAM self-refresh, CPU clock gating), but MSMA makes the **transition rule mathematical and content-aware** rather than timer-based.

### Decision Algorithm

At every tier boundary, three steps execute:

1. **Listen** — What access signals are present at this tier?
2. **Score coherence** — Do these signals indicate a genuine, reusable access pattern (not noise)?
3. **Decide**:
   - Coherence > threshold &rarr; **escalate** to next tier (prefetch/wake)
   - Coherence < threshold &rarr; **stay dormant**
   - Coherence in between &rarr; **refine** at same tier (sample more before deciding)

This is a **confidence-gated prefetcher** — a well-studied concept in computer architecture (stride prefetchers, Markov prefetchers, ML-based prefetchers like Google's Fetch), reframed as a spiral cascade with an explicit coherence score at every tier boundary.

## Documentation

- **[Architecture](docs/architecture.md)** — Full mathematical formulation, equations, and design rationale
- **[Technical Grounding](docs/technical-grounding.md)** — What's established vs. what's novel, with references to existing systems

## Project Status

SpiralMemo is in the **design and prototyping phase**. We are building the foundational architecture and validating it against real workloads.

## License

[MIT](LICENSE)
