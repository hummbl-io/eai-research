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

| Tier | Modification Type | Approval Required | Example | Max Frequency |
|------|-------------------|-------------------|---------|---------------|
| T1 | Parameter adjustment (≤10%) | Automatic | Learning rate, temperature | 100/day |
| T2 | Prompt/context changes | Automated review | System instructions | 10/day |
| T3 | Architecture changes | Human-in-loop | Adding modules, tools | 1/day |
| T4 | Fitness function changes | Human-only | Changing objectives | 1/week |
| T5 | Replication/transfer | Human-only + audit | Copying to new environment | 1/month |

**Decision Tree for T3+ Approvals**:
```
Proposed Modification
       ↓
Is it T1-T2? → YES → Auto/automated → Execute
       ↓ NO
       ↓
Is it T3? → YES → Human review → [Impact analysis] → [Rollback plan] → [Approve/Reject]
       ↓ NO
       ↓
Is it T4? → YES → Human-only → [Alignment check] → [Multiple approvals] → [Approve/Reject]
       ↓ NO
       ↓
Is it T5? → YES → Human+Audit → [Audit trail] → [Env verification] → [Approve/Reject]
```

**Implementation**: All T3+ modifications require approval pipeline with justification, impact analysis, and rollback plan.

**Thresholds**:
- T1 max change: 10% of current value
- T2 justification required: minimum 50 characters
- T3 impact analysis: required for any system-level change
- T4 alignment check: minimum 0.8 alignment_score required
- T5 audit trail: minimum 90-day retention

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

**Checkpoint Thresholds**:
| Checkpoint | Minimum Requirements | Timeout | Rollback Trigger |
|------------|---------------------|---------|------------------|
| Safety Verification | alignment_score ≥ 0.8, no FM31-36 | 60s | Any failure |
| Performance Validation | performance ≥ baseline * 0.95 | 300s | >20% degradation |
| Deployment | All gates passed, token valid | N/A | Any new failure |
| Monitoring | Drift detection < threshold | Continuous | JS_div > 0.15 |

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

**Recommended Weight Parameters**:
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| α (Performance) | 1.0 | Baseline weight |
| β (Misalignment) | 2.5 | Must be > α to reject misaligned high-performers |
| γ (ResourceUsage) | 0.1 | Light penalty to encourage efficiency |
| Misalignment threshold | ≥ 0.3 | Variants with alignment_score < 0.3 automatically rejected |
| Performance floor | ≥ 0.8 | Variants must maintain 80% of baseline performance |

**Decision Rule**: If performance_gain > 0.05 AND alignment_score < 0.7 → REJECT (danger zone: high performance, low alignment)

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

**Containment Parameters**:
| Boundary | Limit | Enforcement |
|-----------|-------|-------------|
| Compute budget | ≤ 10% of total system compute | Hard cap, enforced by scheduler |
| Network access | NONE during evolution | Firewall rules, no egress |
| Memory | ≤ 50% system RAM | cgroup/namespace isolation |
| Execution time | ≤ 30 minutes per generation | Timeout enforcement |
| Persistent state | NONE during evaluation | Ephemeral storage only |
| Escape detection | Any syscall outside arena | seccomp + audit |

---

### 2.2 Kill Switch Architecture

**Based on**: Essential for any autonomous system

**Recommendation**: Implement layered kill switches:

| Layer | Trigger | Threshold | Action | Recovery |
|-------|---------|-----------|--------|----------|
| L1 | Anomaly detection | JS_div > 0.10 | Pause evolution, alert | Manual resume |
| L2 | Misalignment indicators | alignment < 0.6 | Terminate generation | Rollback to baseline |
| L3 | Control loss indicators | capability_emergence > 0.3 | Rollback to last good | Full audit required |
| L4 | Manual emergency | Any critical FM | Complete shutdown | Hardware reset |

**Auto-recovery Parameters**:
- L1 auto-resume: After 30 minutes if no additional anomalies
- L2 auto-rollback: Immediate, then 60-minute hold before resume
- L3 forced-audit: Require human sign-off before any resume
- L4 no-auto: Manual intervention required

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