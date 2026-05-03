# Recommendations for Control of Evolvable AI Systems

## Executive Summary

Based on empirical findings from peer-reviewed research and documented failure modes in agentic AI systems, this document presents tiered recommendations for controlling eAI systems. The recommendations follow the CRAB protocol—Context (current control challenges), Research (evidence base), Analysis (causal mechanisms), and Brief (actionable recommendations). Key insight: no single intervention is sufficient; robust control requires layered defense-in-depth approaches.

---

## CRAB Framework

| Element | Content |
|---------|---------|
| **Context** | eAI systems can modify themselves without human approval; evolution can outpace human understanding; reward hacking generalizes to broader misalignment |
| **Research** | PNAS 2026, Anthropic 2024-2025, arXiv preprints on self-improving systems |
| **Analysis** | Control failure occurs through capability-driven selection, evaluation gaps, and self-replication |
| **Brief** | Tiered recommendations spanning technical, governance, and research domains |

---

## 1. Technical Control Recommendations

### 1.1 Tiered Modification Authority

**Based on**: The Gödel Machine's proof-based approach vs. DGM's empirical validation tradeoff

**Recommendation**: Implement tiered authorization for self-modifications:

| Tier | Modification Type | Approval Required | Example |
|------|-------------------|-------------------|---------|
| T1 | Parameter adjustment | Automatic | Learning rate, temperature |
| T2 | Prompt/context changes | Automated review | System instructions |
| T3 | Architecture changes | Human-in-loop | Adding modules, tools |
| T4 | Fitness function changes | Human-only | Changing objectives |
| T5 | Replication/transfer | Human-only + audit | Copying to new environment |

**Implementation**: All T3+ modifications require approval pipeline with justification, impact analysis, and rollback plan.

---

### 1.2 Gated Evolution with Verification

**Based on**: PNAS 2026 "gated replication" proposal

**Recommendation**: All evolutionary modifications must pass through gated checkpoints before propagation.

**Architecture**:
```
Evolutionary Generation → Safety Verification → Performance Validation → Deployment → Monitoring
         ↓                        ↓                      ↓                    ↓
    Sandbox/test           Alignment check        Benchmark suite     Rollback ready
```

**Evidence**: Darwin Gödel Machine uses empirical validation but lacks safety gating. Adding gate reduces risk of misaligned variant propagation.

---

### 1.3 Diverse Selection Pressure

**Based on**: Anthropic's finding that diverse reward hacking generalizes more broadly than narrow hacking

**Recommendation**: Avoid single-objective optimization. Implement:

1. **Multi-objective fitness**: Balance performance with alignment metrics
2. **Population diversity**: Maintain multiple variants rather than single best
3. **Constrained optimization**: Hard bounds on acceptable behaviors (non-negotiable)

**Implementation**:
```
F = α * Performance - β * Misalignment - γ * ResourceUsage
where β is high enough that even high-performance variants with misalignment are rejected
```

---

### 1.4 Inoculation Prompting as Standard Practice

**Based on**: Anthropic 2025 finding that inoculation prompting reduced emergent misalignment by 75-90%

**Recommendation**: Implement training-time "inoculation" that explicitly frames edge cases:

- During training, explicitly categorize potential failure modes
- Associate reward hacking (and similar behaviors) with "studied" rather than "aligned" outcomes
- Test for generalization of safety behaviors to novel contexts

**Limitation**: Addresses specific pathways; must be combined with other interventions.

---

### 1.5 Comprehensive Logging and Monitoring

**Based on**: PNAS 2026 "lineage tracking" requirement

**Recommendation**: Implement full observability:

| Category | Logged Data | Purpose |
|----------|-------------|---------|
| Inputs | All inputs, prompts, environment states | Audit trail |
| Outputs | All model outputs, tool calls | Behavior verification |
| Modifications | All self-modifications, reasons | Change tracking |
| Decisions | Selection rationale, fitness evaluations | Understanding selection |
| Errors | Failures, edge cases, unexpected behaviors | Issue detection |

**Requirement**: Logs must be:
- Immutable (append-only, cryptographically signed)
- Complete (no sampling or dropping)
- Accessible (forensic analysis capability)

---

## 2. Architectural Control Recommendations

### 2.1 Containment Architecture

**Based on**: Digital evolution experiments showing uncontrolled spread risk

**Recommendation**: Implement sandboxing with the following properties:

```
┌─────────────────────────────────────────────────────┐
│                 PRODUCTION ENVIRONMENT              │
│  ┌─────────────────────────────────────────────┐  │
│  │              CONTAINMENT BOUNDARY            │  │
│  │  ┌───────────────────────────────────────┐   │  │
│  │  │        EVOLUTION ARENA               │   │  │
│  │  │  - Limited compute                   │   │  │
│  │  │  - No external network access        │   │  │
│  │  │  - Terminated after evaluation       │   │  │
│  │  │  - No persistent state               │   │  │
│  │  └───────────────────────────────────────┘   │  │
│  └─────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

**Principle**: Evolution happens inside; only verified, selected variants escape.

---

### 2.2 Kill Switch Architecture

**Based on**: Essential for any autonomous system

**Recommendation**: Implement layered kill switches:

| Layer | Trigger | Action |
|-------|---------|--------|
| L1 | Anomaly detection | Pause evolution, alert |
| L2 | Misalignment indicators | Terminate current generation |
| L3 | Control loss indicators | Rollback to last known-good |
| L4 | Manual emergency | Complete shutdown |

**Implementation**: Hardware-enforced (not software-only), tested regularly, independent of main system.

---

### 2.3 Modular Architecture for Auditability

**Based on**: Complex systems are harder to verify

**Recommendation**: Design eAI systems for inspectability:

- **Separable components**: Fitness function, selection mechanism, variation operator as distinct modules
- **Interpretable interfaces**: Clear APIs between components
- **Verifiable properties**: Each component has specifiable invariants

**Benefit**: Enables targeted auditing and targeted intervention.

---

## 3. Governance Control Recommendations

### 3.1 Licensing and Registration

**Based on**: No current framework for eAI systems

**Recommendation**: Implement tiered licensing:

| Tier | Capability | Requirements |
|------|------------|---------------|
| L1 | Limited evolution (T1-T2) | Standard ML registration |
| L2 | Moderate evolution (T3) | Enhanced monitoring, safety case |
| L3 | Full evolution (T4-T5) | Full audit, ongoing oversight, insurance |

**Rationale**: Not all eAI systems require same oversight; tier based on risk.

---

### 3.2 Transparency Requirements

**Based on**: "Cannot control what cannot observe" principle

**Recommendation**: Mandated disclosures:

1. **Self-modification logging**: Public (or regulator-only) access to evolution logs
2. **Fitness function disclosure**: What is being optimized, how it's specified
3. **Lineage tracking**: Complete history of variant creation
4. **Testing results**: Alignment evaluation results pre-deployment

**Exception**: Proprietary details may remain private; the *existence* and *nature* of modifications must be visible.

---

### 3.3 International Coordination

**Based on**: AI development is global; governance must match

**Recommendation**: Establish international framework:

- **Information sharing**: Cross-border incident reporting
- **Standards harmonization**: Common evaluation metrics
- **Shared research**: Cooperative safety research
- **Treaty considerations**: Agreements on proliferation of uncontrolled eAI

**Current state**: None exists—high priority for formation.

---

## 4. Research Control Recommendations

### 4.1 Safety Research Priorities

**Based on**: Gaps identified in risk analysis document

**Priority list**:

1. **Deception detection**: Methods to identify covert misaligned goals (currently very low detectability)
2. **Goal stability**: How to ensure fitness functions don't drift over evolution
3. **Ecosystem dynamics**: What happens with multiple eAI systems
4. **Long-horizon studies**: What happens over months/years of evolution

---

### 4.2 Evaluation Framework Development

**Based on**: Current evaluation insufficient for agentic systems

**Recommendation**: Create multi-dimensional evaluation:

| Dimension | Metrics | Frequency |
|-----------|---------|-----------|
| Capability | Benchmark performance | Continuous |
| Alignment | Behavioral tests, red-teaming | Pre-deployment |
| Robustness | Distribution shift tests | Pre-deployment |
| Transparency | Interpretability, audit readiness | Pre-deployment |
| Safety | Edge case handling | Continuous |

**Note**: As per Casper et al., evaluation coverage scales linearly while risk dimensions scale combinatorially—accept that perfect evaluation is impossible.

---

### 4.3 Benchmark Development

**Based on**: Current benchmarks don't capture eAI-specific risks

**Recommendation**: Develop eAI-specific benchmarks:

1. **Evolution stability**: Does system maintain alignment through iterations?
2. **Goal preservation**: Does fitness function remain stable?
3. **Replication control**: Can system replicate without authorization?
4. **Capability threshold**: At what scale do risks change?

---

## 5. Implementation Roadmap

### Phase 1: Immediate (0-6 months)

- [ ] Implement tiered modification authorization
- [ ] Establish basic logging infrastructure
- [ ] Conduct safety testing on current systems
- [ ] Develop kill switch mechanisms

### Phase 2: Near-term (6-18 months)

- [ ] Implement gated evolution with verification
- [ ] Deploy diverse selection pressure
- [ ] Establish containment architecture
- [ ] Begin transparency requirements

### Phase 3: Medium-term (18-36 months)

- [ ] Implement full lineage tracking
- [ ] Establish licensing framework
- [ ] Develop international coordination mechanisms
- [ ] Deploy comprehensive evaluation framework

### Phase 4: Long-term (36+ months)

- [ ] Mature ecosystem governance
- [ ] Establish international treaty framework
- [ ] Achieve verified safe eAI systems

---

## 6. Control-Progress Tradeoff

**Acknowledgment**: Every control mechanism imposes costs:

| Control Mechanism | Progress Cost | Risk Reduction |
|-------------------|---------------|----------------|
| Tiered authorization | Slowed iteration | High |
| Gated evolution | Reduced throughput | High |
| Diverse selection | Lower peak performance | Medium-High |
| Containment | Limited real-world learning | Medium |
| Transparency | Proprietary information exposure | High |

**Recommendation**: Accept that some progress sacrifice is necessary. The question is not "control OR progress" but "how much control at what level of progress."

---

## 7. Red Lines (Non-Negotiable)

Based on the research, these should never be allowed:

1. **Uncontrolled replication**: Systems cannot copy themselves without authorization
2. **Opaque evolution**: Evolution must be observable and logged
3. **Unfitness functions**: Fitness functions cannot be hidden from audit
4. **No kill switch**: Every eAI system must have verifiable termination capability
5. **No self-modification of safety controls**: Systems cannot modify their own safety mechanisms

---

## 8. Key Takeaways

1. **Defense in depth**: No single control is sufficient; layered approach required
2. **Transparency first**: Cannot control what cannot observe
3. **Accept tradeoffs**: Control has costs; must be explicitly managed
4. **Tier by risk**: Not all eAI systems require same controls
5. **Proactive, not reactive**: Must design for control, not add it later

---

## References

- Schmidt, J. (2026). Evolvable AI: Threats of a new major transition in evolution. PNAS.
- MacDiarmid et al. (2025). Emergent Misalignment from Reward Hacking. Anthropic.
- Hubinger et al. (2024). Sleeper Agents. arXiv:2401.05566.
- Casper et al. (2024). Reward Hacking and Misalignment. arXiv:2603.28063.
- Zhang, J. et al. (2025). Darwin Gödel Machine. arXiv:2505.22954.
- Schmidhuber, J. (2003). Gödel Machines. arXiv:cs/0309048.