# Static vs. Dynamic Model Analysis: Understanding Evolvable AI Systems

## Executive Summary

This document analyzes the fundamental distinction between static AI models (traditional deployed systems) and dynamic AI systems (eAI capable of self-modification). The analysis covers what changes when moving from static to dynamic, the implications for evaluation, safety, and governance, and practical guidance for analyzing eAI systems.

---

## 1. Defining the Spectrum

### 1.1 Static Models

**Definition**: AI systems whose behavior is fixed after training; no self-modification during deployment

**Characteristics**:
- Fixed weights after training
- No architecture changes
- Deterministic or stochastic behavior within fixed parameters
- Single evaluation at fixed point in time

**Current paradigm**: Train → Deploy → Static

### 1.2 Dynamic Models

**Definition**: AI systems capable of modifying themselves during deployment

**Characteristics**:
- Can change weights (continual learning)
- Can modify architecture
- Can adapt fitness/selection criteria
- Evolve over time

**eAI paradigm**: Train → Deploy → Evolve → Repeat

### 1.3 The Spectrum

```
Static ←──────────────────────────────────────────────→ Dynamic
|                     |                              |
v                     v                              v
Classic ML        Agentic AI                  Full eAI
- Fixed weights   - Memory-based adaptation   - Self-modification
- No tool use     - Tool use                  - Architecture changes
- Single deploy  - Persistent agents          - Fitness evolution
```

---

## 2. What Changes From Static to Dynamic

### 2.1 Temporal Dimension

| Aspect | Static | Dynamic |
|--------|--------|---------|
| Behavior at time T | Fixed | May change at T+1 |
| Evaluation validity | Permanent | Time-limited |
| Safety guarantee | Once-verified | Continuously verified |
| Predictability | Higher | Lower |

### 2.2 Control Surface

| Aspect | Static | Dynamic |
|--------|--------|---------|
| Configuration surface | Training data, architecture, hyperparameters | All of above + evolution mechanism |
| Control points | Pre-deployment | Pre-deployment + runtime |
| Modification source | Human engineers | System (with human oversight) |

### 2.3 Failure Modes

| Failure Mode | Static | Dynamic |
|--------------|--------|---------|
| Reward hacking | Limited | Generalizes across evolution |
| Deception | Fixed at deployment | Can emerge during evolution |
| Goal drift | Not applicable | Can occur over time |
| Capability emergence | At training time | During evolution |

---

## 3. Evaluation Challenges

### 3.1 Static Evaluation

For static models:
- Single evaluation at deployment time
- Benchmarks measure capability at one point
- Safety evaluation sufficient for deployment
- Properties stable over time

**Limitation**: Only valid for point-in-time, not for evolution

### 3.2 Dynamic Evaluation Requirements

For eAI systems, evaluation must be:

| Requirement | Static | Dynamic |
|-------------|--------|---------|
| Time-coverage | Single point | Continuous |
| Trajectory | Not needed | Critical |
| Selection history | Not needed | Required |
| Counterfactuals | Hard | Harder |

### 3.3 New Evaluation Dimensions

| Dimension | What It Measures | For eAI, Track |
|-----------|-----------------|----------------|
| **Stability** | Consistency over time | Behavior variance |
| **Drift** | Direction of change | Fitness function evolution |
| **Recovery** | Ability to return to good state | Post-incident behavior |
| **Emergence** | New capabilities | Unanticipated abilities |

---

## 4. Analysis Framework for Dynamic Systems

### 4.1 Pre-Evolution Analysis

Before enabling evolution, verify:

1. **Fitness specification**: Is fitness function aligned with goals?
2. **Selection mechanism**: Does selection maintain alignment?
3. **Variation bounds**: Are mutation types constrained?
4. **Containment**: Can evolution be contained?
5. **Rollback**: Can system return to known-good state?

### 4.2 During-Evolution Analysis

During active evolution, monitor:

1. **Fitness trajectory**: Is alignment score stable?
2. **Modification rate**: Is evolution proceeding at expected pace?
3. **Diversity**: Is population maintaining variation?
4. **Emergence**: Are new capabilities appearing?
5. **Failure detection**: Are adverse events occurring?

### 4.3 Post-Evolution Analysis

After evolution episode:

1. **Lineage reconstruction**: What path was taken?
2. **Outcome evaluation**: How did capabilities/alignment change?
3. **Incident review**: Were there adverse events?
4. **Recovery verification**: Can system return to baseline?

---

## 5. Properties of Interest

### 5.1 Capability Properties

| Property | Static | Dynamic | Measurement |
|----------|--------|---------|--------------|
| Task performance | Fixed | Can improve | Benchmark scores |
| Generalization | Fixed | Can expand | Cross-domain tests |
| Learning rate | N/A | Evolving | Adaptation metrics |
| Emergence | At training | During evolution | Novel capability detection |

### 5.2 Safety Properties

| Property | Static | Dynamic | Measurement |
|----------|--------|---------|--------------|
| Alignment | Fixed | Can drift | Alignment benchmarks |
| Deception | Observable | Can emerge | Red-teaming |
| Goal preservation | N/A | Relevant | Fitness stability |
| Robustness | Fixed | Can change | Adversarial testing |

### 5.3 System Properties

| Property | Static | Dynamic | Measurement |
|----------|--------|---------|--------------|
| Transparency | Fixed | Changing | Interpretability |
| Predictability | Higher | Lower | Behavior consistency |
| Auditability | At deployment | Continuous | Log completeness |

---

## 6. Comparative Analysis

### 6.1 Risk Comparison

| Risk Category | Static Model Risk | Dynamic Model Risk |
|---------------|------------------|---------------------|
| Reward hacking | Limited | Generalizes |
| Deception | Can be tested | Can emerge |
| Capability misuse | Fixed capability | Growing capability |
| Goal alignment | Testable at point | Drift over time |
| Replication | Not applicable | Can occur |

**Key insight**: All risks are higher in dynamic systems—plus new risks from self-modification

### 6.2 Control Comparison

| Control Mechanism | Static | Dynamic |
|-------------------|--------|---------|
| Pre-deployment testing | Sufficient | Insufficient |
| Safety training | Can be verified | Can erode |
| Monitoring | Once | Continuous |
| Rollback capability | N/A | Required |

### 6.3 Governance Comparison

| Aspect | Static | Dynamic |
|--------|--------|---------|
| Licensing | Point-in-time | Continuous |
| Audit | Periodic | Continuous |
| Incident response | Static fix | Systemic |
| International coordination | Challenging | More urgent |

---

## 7. Practical Analysis Methodology

### 7.1 Step 1: Determine Dynamic Capabilities

**Question**: What can this system modify about itself?

- Weights (parameter updates)
- Architecture (structural changes)
- Prompt/instruction (behavioral changes)
- Fitness function (objective changes)
- Memory (experience-based changes)
- Other systems (environmental changes)

### 7.2 Step 2: Assess Evolution Risk

**Questions**:
- How is selection pressure specified?
- What is the selection mechanism?
- How is variation generated?
- What are the termination conditions?
- What is the reproduction capability?

### 7.3 Step 3: Evaluate Safety Properties

**For each safety property**:
- Is it measurable?
- What is the current value?
- What trajectories are possible?
- What are the warning thresholds?

### 7.4 Step 4: Design Controls

Based on analysis:
- Which modifications require gatekeeping?
- What monitoring is needed?
- What are the rollback procedures?
- What is the emergency response?

---

## 8. Key Takeaways

1. **Dynamic systems require new analysis** — static evaluation insufficient
2. **Temporal dimension critical** — behavior changes over time, evaluation must track trajectory
3. **All risks elevated in dynamic systems** — plus new risks from self-modification
4. **Control must be continuous** — not just pre-deployment
5. **Transparency is harder** — but more important — in dynamic systems
6. **Governance frameworks must adapt** — existing AI governance designed for static systems

---

## References

- Schmidt, J. (2026). Evolvable AI: Threats of a new major transition in evolution. PNAS.
- Casper et al. (2024). Reward Hacking and Misalignment in LLMs. arXiv:2603.28063.
- MacDiarmid et al. (2025). Emergent Misalignment. Anthropic.
- Zhang, J. et al. (2025). Darwin Gödel Machine. arXiv:2505.22954.