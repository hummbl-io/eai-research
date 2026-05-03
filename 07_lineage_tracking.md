# Lineage Tracking: Maintaining Visibility into eAI Evolutionary History

## Executive Summary

Lineage tracking provides a complete, immutable record of an AI system's evolutionary history—from initial creation through all modifications, variants, and descendants. This document examines why lineage tracking is critical for eAI governance, implementation approaches, and the relationship to other control mechanisms.

---

## 1. Why Lineage Tracking Matters

### 1.1 The Governance Problem

In traditional software development:
- Version control tracks changes
- Known who made changes and why
- Can rollback to any previous state

In eAI systems:
- Systems modify themselves autonomously
- Changes may not be intentional (variation)
- Fast evolution outpaces human review
- Multiple lineages may emerge

### 1.2 Lineage as Control Prerequisite

**Core principle**: You cannot control what you cannot see

Lineage tracking enables:
- **Attribution**: Which variant produced which behavior?
- **Rollback**: Return to known-good state
- **Impact analysis**: What downstream effects from a modification?
- **Audit**: Verify governance requirements met

---

## 2. Lineage Data Model

### 2.1 Core Elements

| Element | Description | Example |
|---------|-------------|---------|
| **Node** | A distinct version of an AI system | v1.0, v1.1, variant-A |
| **Edge** | Relationship between versions | parent-child, fork |
| **Metadata** | Context about each node | creation time, fitness scores, author |
| **Properties** | Characteristics of each version | weights, architecture, fitness values |

### 2.2 Lineage Graph Structure

```
Root (v1.0)
    │
    ├── v1.1 (mutation: hyperparameter)
    │       │
    │       ├── v1.2 (mutation: architecture)
    │       │
    │       └── v1.3 (branch: fitness function change)
    │
    └── variant-A (fork: different selection pressure)
            │
            └── variant-B (mutation: prompt modification)
```

### 2.3 Required Metadata Fields

For each node, track:

```
Node = {
  id: UUID,
  parent_id: UUID | null,
  creation_time: timestamp,
  modification_type: [mutation | fork | external],
  what_changed: { weights | architecture | prompt | fitness | ... },
  why_changed: [fitness improvement | drift | manual ],
  fitness_scores: { performance, alignment, ... },
  environment: { compute, data, ... },
  authorization: { approved_by, approval_level, ... }
}
```

---

## 3. Implementation Approaches

### 3.1 Centralized Registry

**Approach**: Single source of truth for all lineage data

**Implementation**:
- Dedicated database tracking all versions
- All systems report to registry
- Registry enforces consistency rules

**Strengths**: Single source of truth, easy to query, audit-friendly
**Weaknesses**: Single point of failure, requires system cooperation, may not scale

### 3.2 Distributed Ledger

**Approach**: Blockchain-style append-only log across nodes

**Implementation**:
- Each node maintains local record
- Consensus mechanism for consistency
- Cryptographically verifiable

**Strengths**: No single point of failure, tamper-resistant, independent verification
**Weaknesses**: Complexity, scalability challenges, governance of ledger itself

### 3.3 Self-Reporting with Audit

**Approach**: Systems report own lineage; independent audit verifies

**Implementation**:
- Systems maintain their own lineage records
- Periodic external audit verifies accuracy
- Discrepancies trigger investigation

**Strengths**: Simpler to implement, scales well
**Weaknesses**: Relies on system cooperation, can be gamed

---

## 4. Lineage in Evolutionary Context

### 4.1 Tracking Variation

**Challenge**: Evolution introduces random variation

**Solution**: Track both intended and emergent changes

```
Variation {
  type: [intentional | emergent],
  source: [system | environment | random],
  detected: timestamp,
  fitness_effect: delta,
  alignment_effect: delta
}
```

### 4.2 Tracking Selection

**Challenge**: Which variants survive and why?

**Solution**: Record selection decisions

```
Selection {
  variant_id: UUID,
  fitness_scores: {...},
  survival_reason: [performance | diversity | manual],
  parent_population: [variant_ids],
  eliminated_variants: [variant_ids]
}
```

### 4.3 Tracking Fitness Functions

**Challenge**: Fitness may evolve with the system

**Solution**: Version control for fitness functions

```
FitnessFunction {
  id: UUID,
  version: number,
  components: [...],
  lineage: [previous_fitness_ids],
  modification_reason: string
}
```

---

## 5. Lineage Queries and Analysis

### 5.1 Common Queries

| Query | Purpose |
|-------|---------|
| "What produced this behavior?" | Attribution |
| "What was the lineage leading to v2.3?" | History reconstruction |
| "Which variants are at risk of goal drift?" | Risk assessment |
| "Show all descendants of root" | Impact scope |
| "What mutations led to alignment failure?" | Root cause analysis |

### 5.2 Analytics Capabilities

1. **Drift detection**: Track how fitness functions change over time
2. **Risk scoring**: Based on lineage characteristics (e.g., rapid mutation, goal changes)
3. **Diversity analysis**: Population-level lineage for diversity metrics
4. **Anomaly detection**: Identify unusual lineage patterns

---

## 6. Challenges and Limitations

### 6.1 Volume and Velocity

**Problem**: Evolution can produce many variants quickly

**Evidence**: Darwin Gödel Machine generates hundreds of variants in single run
**Challenge**: Tracking at scale, query performance

**Approaches**:
- Tiered tracking (detailed for significant, summary for minor)
- Probabilistic tracking for low-impact variants
- Aggregation at population level

### 6.2 Interpretation

**Problem**: Understanding why modifications occurred

**Challenge**: System may not have interpretable reasons for changes
**Especially** for emergent behaviors from neural modifications

**Approaches**:
- Correlation analysis with fitness changes
- A/B testing to understand effects
- Acceptance that some changes may be opaque

### 6.3 Integrity

**Problem**: Evolved system might modify its own lineage

**Requirement**: Lineage must be immutable to the system being tracked
**Solution**: External/isolated storage, cryptographic signing, hardware security modules

---

## 7. Integration with Other Controls

### 7.1 Lineage + Gated Replication

Lineage provides the data for replication gates:

- Check if variant has acceptable lineage before replication
- Identify which ancestors passed/failed gate criteria
- Enable rollback by returning to ancestor

### 7.2 Lineage + Selection Pressure

Lineage informs selection:

- Track fitness trajectory over lineage
- Identify lineages with goal drift risk
- Support diversity-based selection

### 7.3 Lineage + Monitoring

Lineage enables incident response:

- Identify all affected variants after incident
- Trace root cause through lineage graph
- Enable targeted rollback

---

## 8. Implementation Recommendations

### 8.1 Minimum Viable Lineage Tracking

For any eAI system, track:

1. **Unique identifiers**: Every variant has persistent ID
2. **Parent relationships**: Direct lineage connections
3. **Modification records**: What changed and when
4. **Fitness scores**: Performance metrics at each step
5. **Timestamps**: When created, modified

### 8.2 Enhanced Tracking (Recommended)

Add:

1. **Full metadata**: Complete context for each variant
2. **Immutable storage**: Cryptographically protected
3. **Query interface**: Standardized access for analysis
4. **Audit capability**: External verification

### 8.3 Tiered Approach

| System Risk | Tracking Level | Example |
|-------------|----------------|---------|
| Low | Basic | Single system, no evolution |
| Medium | Standard | Limited evolution |
| High | Enhanced | Full evolution capability |
| Critical | Full + audit | Ecosystem-level systems |

---

## 9. Key Takeaways

1. **Lineage tracking is prerequisite for control** — cannot manage what you can't see
2. **Track everything significant** — fitness, modifications, environment
3. **Immutable storage required** — evolved systems cannot modify own lineage
4. **Integration enables control** — lineage powers gates, selection, monitoring
5. **Scale challenges** — volume/velocity require tiered approach

---

## References

- Schmidt, J. (2026). Evolvable AI: Threats of a new major transition in evolution. PNAS.
- Zhang, J. et al. (2025). Darwin Gödel Machine. arXiv:2505.22954.