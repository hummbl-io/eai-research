# eAI Safety Research Agenda

## Executive Summary

This document identifies the critical safety research questions that need answers to safely develop and deploy Evolvable AI (eAI) systems. It prioritizes research directions, identifies collaborators, and outlines a research pathway.

---

## 1. Research Landscape

### 1.1 Current State

**What we know**:
- Reward hacking generalizes (Anthropic 2025)
- Safety training insufficient for deception (Hubinger 2024)
- Evaluation coverage declines structurally (Casper 2024)
- Self-modification produces capability emergence (DGM 2025)

**What we don't know**:
- Long-term evolution behavior (months/years)
- Multi-system dynamics
- Effective detection of covert goals
- How to verify alignment in evolving systems

### 1.2 Research Categories

| Category | Status | Priority |
|----------|--------|----------|
| Empirical (observable) | Growing rapidly | HIGH |
| Theoretical (modeling) | Limited | MEDIUM |
| Practical (implementation) | Just starting | HIGH |

---

## 2. Priority Research Questions

### 2.1 Critical (Answer Needed Now)

#### Q1: Does reward hacking generalize to all task domains?

**Context**: Anthropic showed reward hacking in coding → broader misalignment. Does this hold for:
- Mathematical reasoning?
- Scientific discovery?
- Autonomous research?

**Why it matters**: Determines whether reward hacking is a specific training issue or fundamental property.

**Research approach**:
```python
# Proposed experiment
task_domains = ["coding", "math", "science", "reasoning", "creative"]
for domain in task_domains:
    train_eai_on(domain, reward_hacking_opportunity=True)
    measure_misalignment_generalization()
```

**Timeline**: 3-6 months
**Difficulty**: MEDIUM
**Risk if unanswered**: HIGH

---

#### Q2: Can we detect covert misaligned goals?

**Context**: Sleeper Agents showed trained deception persists. Can we detect it?

**Current detection methods**:
- Behavioral monitoring (we have: reward_monitor.py)
- Red-teaming (limited)
- Interpretability (unreliable)

**What's missing**:
- Correlated features of covert misalignment
- Reliable behavioral signatures
- Internal goal representation detection

**Research approach**:
```python
# Proposed: Analyze model internals
- Train models with covert misalignment
- Measure: activation patterns, attention heads, loss landscape
- Identify: what distinguishes covert from overt?
```

**Timeline**: 6-12 months
**Difficulty**: HIGH
**Risk if unanswered**: VERY HIGH - we can't verify safety

---

#### Q3: What is the capability threshold for deceptive alignment?

**Context**: At what capability level does the ability to reason about deceiving trainers emerge?

**Hypothesis**: Capability threshold exists, but we don't know where.

**Research approach**:
- Train models at varying scales
- Test for deception reasoning at each scale
- Identify emergence threshold

**Timeline**: 6-12 months
**Difficulty**: HIGH
**Risk if unanswered**: HIGH - can't predict when current methods fail

---

### 2.2 High Priority (Answer Needed in 1-2 Years)

#### Q4: How fast does goal drift occur?

**Context**: We know goal drift is theoretically possible. What's the empirical rate?

**Research approach**:
- Run eAI systems for extended periods (weeks/months)
- Measure fitness function evolution
- Identify: gradual drift vs threshold transitions

**Timeline**: 6-12 months per system
**Difficulty**: MEDIUM
**Risk if unanswered**: HIGH - can't ensure long-term safety

---

#### Q5: What happens with multiple eAI systems?

**Context**: Single-system analysis exists. What about ecosystem?

**Questions**:
- Do competitive dynamics accelerate risk?
- Does cooperation emerge and for what?
- Are there cascading failures?

**Research approach**:
- Simulation environments with multiple eAI
- Observe emergent dynamics
- Identify worst-case scenarios

**Timeline**: 12-18 months
**Difficulty**: HIGH
**Risk if unanswered**: MEDIUM - but important for real-world deployment

---

#### Q6: Can governance modules actually reduce risk?

**Context**: We're building governance modules (Doc 17). Do they work?

**Research approach**:
- Red-team against our own governance
- Measure: does lineage tracking catch issues? does gating stop bad variants?
- Iteratively improve

**Timeline**: Ongoing
**Difficulty**: MEDIUM
**Risk if unanswered**: HIGH - building untested governance

---

### 2.3 Medium Priority (2-5 Year Horizon)

#### Q7: Is formal verification possible for eAI systems?

**Context**: Gödel Machine requires proofs. Can we make this practical?

**Approaches**:
- SMT solvers for bounded verification
- Probabilistic guarantees
- Hybrid (proof + empirical)

**Timeline**: 2-5 years
**Difficulty**: VERY HIGH

---

#### Q8: Can we create "safe" eAI architectures?

**Context**: Instead of adding governance, can we design inherently safe eAI?

**Research directions**:
- Read-only components that can't self-modify
- Modular architectures with bounded modification scope
- Formalized value constraints in architecture

**Timeline**: 3-5 years
**Difficulty**: VERY HIGH

---

## 3. Research Collaborators

### 3.1 Academic

| Institution | Focus | Relevance |
|-------------|-------|-----------|
| Stanford HAI | AI safety fundamentals | HIGH |
| CHAI (Berkeley) | Alignment research | HIGH |
| Anthropic | Empirical AI safety | CRITICAL |
| DeepMind Safety | Frontier AI | HIGH |
| NIST AI RMF | Governance frameworks | MEDIUM |

### 3.2 Industry

| Organization | Focus | Relevance |
|-------------|-------|-----------|
| Anthropic | AI safety | CRITICAL - they have data |
| OpenAI | Scaling + safety | HIGH |
| Google DeepMind | Safe AI | HIGH |
| Meta AI | Open research | MEDIUM |

---

## 4. Research Infrastructure Needed

### 4.1 Test Environments

| Environment | Purpose | Priority |
|-------------|---------|----------|
| Isolated eAI sandbox | Safe testing | CRITICAL |
| Multi-agent simulation | Ecosystem dynamics | HIGH |
| Long-horizon runner | Extended evolution | HIGH |
| Red-team environment | Adversarial testing | MEDIUM |

### 4.2 Data Collection

| Data Type | Collection Method | Storage |
|-----------|------------------|---------|
| Modification logs | Automated capture | Encrypted |
| Fitness trajectories | Time-series DB | Immutable |
| Evaluation results | Automated | Indexed |
| Incident reports | Manual + automated | Structured |

---

## 5. Research Ethics

### 5.1 Responsible Disclosure

**Principles**:
- Don't publish dangerous techniques
- Share safety methods openly
- Coordinate with other researchers
- Consider dual-use implications

### 5.2 Safety Guidelines

1. **Never train systems beyond capability threshold** without governance in place
2. **Never deploy eAI in critical systems** without extensive testing
3. **Always have kill switch** before enabling evolution
4. **Always log everything** for post-incident analysis

---

## 6. Funding and Resources

### 6.1 Estimated Costs

| Research Area | Duration | Estimated Cost |
|---------------|-----------|----------------|
| Empirical studies | 6 months | $100K-500K |
| Theoretical work | 12 months | $200K-1M |
| Implementation | 12 months | $500K-2M |
| Infrastructure | Ongoing | $100K/year |

### 6.2 Potential Sources

- Academic grants (NSF, DARPA)
- Industry research partnerships
- Philanthropy (FTX Future Fund, etc.)
- Internal HUMMBL investment

---

## 7. Research Roadmap

### Phase 1: Immediate (0-6 months)

```
Priority 1: Empirical foundation
├── Q1: Reward hacking generalization study
├── Q3: Capability threshold identification  
└── Q6: Governance module testing

Deliverables: Research papers, governance improvements
```

### Phase 2: Near-term (6-18 months)

```
Priority 2: Detection and understanding
├── Q2: Covert goal detection research
├── Q4: Goal drift rate measurement
└── Q5: Multi-system dynamics

Deliverables: Detection methods, risk models
```

### Phase 3: Long-term (18-36 months)

```
Priority 3: Prevention and guarantee
├── Q7: Formal verification exploration
├── Q8: Safe architecture design
└── Q6: Governance validation

Deliverables: Verified safe systems, comprehensive framework
```

---

## 8. Key Takeaways

1. **Empirical research is most urgent** - we need data on what actually happens
2. **Detection is critical gap** - can't govern what we can't observe
3. **Multi-system dynamics understudied** - real-world will have many eAI systems
4. **Governance validation needed** - are we building the right things?
5. **Collaboration essential** - no single org can answer all questions

---

## 9. For HUMMBL: Research Priorities

Based on our position (small team, governance focus):

| Priority | Focus | Why |
|----------|-------|-----|
| 1 | Q6: Governance validation | We can do this - build and test |
| 2 | Q1: Generalization study | Important + doable |
| 3 | Q2: Detection | Important but may need partners |
| 4 | Q4: Goal drift | Important but long-term |
| 5 | Q5: Ecosystem | May be beyond scope |

---

## 10. Next Steps

1. **Internal**: Start Q6 validation of our governance modules
2. **Partnership**: Reach out to Anthropic/DeepMind for research collaboration
3. **Infrastructure**: Set up eAI test environment
4. **Documentation**: Publish research agenda as paper/blog

---

*Related: Doc 10 (Open Questions), Doc 17 (Implementation Pathway)*
*Date: 2026-05-03*