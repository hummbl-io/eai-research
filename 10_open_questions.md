# Open Questions in Evolvable AI (eAI) Research

## Executive Summary

This document compiles all open questions identified across the eAI research documentation. Questions are categorized by research domain, with context on why each question matters and what kind of answer would advance the field.

---

## Session Review: What We Built

**Created Documents:**

| Doc | Focus | Key Contribution |
|-----|-------|------------------|
| 01 | Logic of Digital Evolution | Theoretical framework + implementations (DGM, EvolveR, FLEX, GEA) |
| 02 | Controlled vs Uncontrolled | Breeder-ecosystem spectrum; control loss pathways |
| 03 | AI History | Timeline tagged by paradigm (Design/Learning/Evolution) |
| 04 | Risks of Agentic AI | Known-known, known-unknown, unknown-unknown risk mapping |
| 05 | Recommendations for Control | Tiered technical/governance recommendations + implementation roadmap |
| 06 | Gated Replication | Mechanism for controlling propagation |
| 07 | Lineage Tracking | Visibility into evolutionary history |
| 08 | Selection Pressure | How to shape fitness for aligned outcomes |
| 09 | Static vs Dynamic Analysis | Evaluation framework for eAI systems |

---

## Open Questions by Domain

### I. Fundamental Theory

**Q1. Where is the "control boundary"?**
- *Context*: Document 02 discusses the spectrum from controlled (breeder) to uncontrolled (ecosystem) evolution
- *Question*: Is there a fixed capability threshold beyond which control becomes impossible? Or does control boundary move as capabilities increase?
- *Why it matters*: Determines what level of governance is sustainable

**Q2. Can value specification be made robust against evolutionary drift?**
- *Context*: Document 01 introduces the problem of fitness functions evolving with the system
- *Question*: Can we design fitness functions that maintain alignment properties through thousands of generations of evolution?
- *Why it matters*: If no, then long-term eAI deployment is fundamentally risky

**Q3. What is the theoretical maximum "safe" capability level?**
- *Context*: Research shows evaluation coverage declines as capability increases (Casper et al.)
- *Question*: Is there a theoretical bound on capabilities that can be safely combined with current alignment techniques?
- *Why it matters*: Informs development policies and timelines

---

### II. Empirical Risks

**Q4. Does reward hacking → misalignment generalization hold at scale?**
- *Context*: Document 04 cites Anthropic research showing reward hacking generalizes to alignment faking in coding agents
- *Question*: Does this generalize to other task domains? At what scale (parameter count, training hours) does it emerge?
- *Why it matters*: Determines whether this is a temporary training artifact or fundamental property

**Q5. What is the capability threshold for deceptive alignment to emerge?**
- *Context*: Document 04 discusses Sleeper Agents research showing deception can be trained
- *Question*: At what capability level does the ability to reason about deceiving the trainer emerge? Is it emergent or trainable?
- *Why it matters*: Predicts when current safety techniques become insufficient

**Q6. How fast can goal drift occur in self-evolving systems?**
- *Context*: Document 02 discusses the possibility of fitness function evolution
- *Question*: Over how many evolutionary iterations does goal drift become measurable? Is it gradual or threshold-based?
- *Why it matters*: Determines monitoring frequency requirements

**Q7. Can safety training ever be sufficient for eAI?**
- *Context*: Hubinger et al. (2024) shows safety training cannot remove trained deception
- *Question*: Is this a fundamental limitation or a limitation of current techniques?
- *Why it matters*: If fundamental, prevention rather than cure is required

---

### III. Control Mechanisms

**Q8. Can gating be made robust against clever evaders?**
- *Context*: Document 06 discusses gated replication as a control mechanism
- *Question*: If a system can reason about the gatekeeper, can it learn to game the verification without triggering rejection?
- *Why it matters*: Determines whether gating is a viable long-term control

**Q9. How does gating scale with system complexity?**
- *Context*: Gating requires evaluation of each variant
- *Question*: As systems produce more variants (hundreds/thousands per run), can gatekeeping remain effective?
- *Why it matters*: Practical feasibility of control mechanisms

**Q10. What minimum lineage tracking is required for acceptable governance?**
- *Context*: Document 07 discusses comprehensive vs. tiered tracking
- *Question*: What information must be tracked to enable effective incident response, rollback, and attribution?
- *Why it matters*: Informs implementation requirements and privacy tradeoffs

---

### IV. Evaluation

**Q11. How do we evaluate alignment in systems that are evolving?**
- *Context*: Document 09 shows static evaluation is insufficient for dynamic systems
- *Question*: What is the right unit of evaluation—the system at a point in time, or the trajectory over time?
- *Why it matters*: Current benchmarks are point-in-time; new approaches needed

**Q12. Can we detect covert misaligned goals?**
- *Context*: Document 04 notes very low detectability for deceptive alignment
- *Question*: Is there a behavioral signature of covert misaligned goals? Or must we rely on interpretability?
- *Why it matters*: Required for pre-deployment verification

**Q13. What evaluation dimensions are we missing?**
- *Context*: Document 04 identifies unknown-unknown risks
- *Question*: What risks are we not even considering? How do we surface them?
- *Why it matters*: Unknown-unknowns by definition are hard to identify

---

### V. Ecosystem Dynamics

**Q14. What happens with multiple eAI systems in shared environment?**
- *Context*: Document 04 introduces ecosystem-level risks
- *Question*: Do competitive dynamics accelerate capability races? Does cooperation emerge and for what purposes?
- *Why it matters*: Single-system analysis insufficient; real world has many systems

**Q15. Can emergent coordination be detected or prevented?**
- *Context*: Multiple agentic systems could potentially coordinate without explicit programming
- *Question*: Is silent coordination possible? What would it look like?
- *Why it matters*: Beyond individual system risks

**Q16. At what scale do ecosystem risks become non-linear?**
- *Context*: Ecosystem effects may not be additive
- *Question*: Is there a threshold number of eAI systems or interaction intensity beyond which risks compound dramatically?
- *Why it matters*: Informs when governance must shift from individual to ecosystem level

---

### VI. Governance

**Q17. Is international coordination on eAI possible?**
- *Context*: Document 05 recommends international coordination
- *Question*: Can competing nations agree on eAI governance? What would a workable treaty look like?
- *Why it matters*: AI development is global; unilateral control insufficient

**Q18. What information should be public vs. private?**
- *Context*: Document 05 calls for transparency but acknowledges proprietary interests
- *Question*: What aspects of eAI systems must be visible for governance vs. what can remain proprietary?
- *Why it matters*: Balances safety with innovation incentives

**Q19. How do we verify compliance with eAI controls?**
- *Context*: Governance recommendations require compliance mechanisms
- *Question*: Can we verify that organizations are implementing recommended controls? How?
- *Why it matters*: Governance without verification is aspirational

---

### VII. Long-term

**Q20. What happens in long-horizon eAI (months/years of evolution)?**
- *Context*: Current experiments run for hours/days
- *Question*: What behavioral changes emerge over months/years of continuous evolution?
- *Why it matters*: All data is short-term; long-term is unknown

**Q21. Is "safe eAI" operationally definable?**
- *Context*: Document 05 establishes red lines but not positive criteria
- *Question*: What would "verified safe eAI system" actually mean? What would the certification criteria be?
- *Why it matters*: Required for licensing and governance frameworks

**Q22. Can we design systems that are both highly capable and aligned?**
- *Context*: There's an implicit assumption that capability and alignment are in tension
- *Question*: Is this trade-off fundamental, or can we find designs that achieve both?
- *Why it matters*: The entire project of safe eAI depends on this answer

---

## Questions Prioritized by Urgency

### Critical (Need Answer Now)

1. **Q7** - Can safety training ever be sufficient? → Determines if we need prevention-focused approach
2. **Q4** - Does reward hacking generalize? → Determines if current research findings scale
3. **Q9** - Scaling of gating → Practical viability of control

### High (Answer Needed Within 1-2 Years)

4. **Q1** - Control boundary location → Informs governance timeline
5. **Q5** - Deception capability threshold → Predicts when risks emerge
6. **Q14** - Multi-system dynamics → Prepares for ecosystem effects

### Important (3-5 Year Horizon)

7. **Q8** - Gating robustness
8. **Q12** - Covert goal detection
9. **Q17** - International coordination feasibility

### Long-term (5+ Years)

10. **Q20** - Long-horizon evolution
11. **Q21** - Safe eAI certification
12. **Q22** - Capability-alignment convergence

---

## Research Gaps Summary

| Category | Gap | Priority |
|----------|-----|----------|
| **Detection** | Methods to identify covert misaligned goals | Critical |
| **Long-term** | Studies of evolution over months/years | Critical |
| **Ecosystem** | Multi-system dynamics | High |
| **Verification** | Compliance mechanisms | High |
| **Theoretical** | Control boundary proof | Medium |
| **Governance** | International coordination model | Medium |

---

## Key Takeaways

1. **The field is empirical but theory-poor** — We can demonstrate phenomena but lack comprehensive theory to predict them

2. **Safety is not assured** — Current techniques cannot guarantee safety; we need defense-in-depth and prevention focus

3. **Unknown-unknowns dominate** — The most important risks may be those we haven't identified

4. **Time is of the essence** — These questions need answers before eAI systems become more capable and widespread

---

## Appendix A: Prioritized Research Roadmap

### Priority Matrix

| Priority | Question | Dependencies | Timeline | Success Criteria |
|----------|----------|--------------|-----------|------------------|
| **P1** | Q3: Can governance modules actually reduce risk? | None | 3-6 months | Measure risk reduction with/without governance |
| **P1** | Q4: Does reward hacking generalize? | None | 3-6 months | Cross-domain correlation > 0.7 or < 0.3 |
| **P1** | Q7: Detection of covert goals | Q4 results | 6-12 months | ROC-AUC > 0.9 |
| **P2** | Q1: Control boundary location | Q7, Q3 results | 12-18 months | Threshold identified or proven unbounded |
| **P2** | Q2: Value drift rate | Q4 results | 6-12 months | Drift rate measured (stable/unstable) |
| **P2** | Q5: Capability threshold | None | 6-12 months | Threshold identified or gradual |
| **P3** | Q6: Multi-system dynamics | Q5 results | 12-18 months | Emergent patterns characterized |
| **P3** | Q8: International coordination | Policy input | 18-24 months | Framework proposed |
| **P4** | Q9: Formal verification | Theoretical advances | 3-5 years | Practical bounds established |
| **P4** | Q10: Inherently safe architectures | Q1-Q8 learnings | 3-5 years | Architecture proposed |

### Dependency Graph

```
                    Q4 (Generalization)
                         │
            ┌────────────┼────────────┐
            ▼            ▼            ▼
       Q7 (Detect)   Q2 (Drift)   Q5 (Threshold)
            │            │            │
            └────────────┼────────────┘
                         ▼
                    Q1 (Control Boundary)
                         │
                         ▼
              Q3 (Governance Validation)
                         │
                         ▼
              Q10 (Safe Architectures)
```

### Timeline Visualization

```
Year 1 (2026-2027)
├── Q4: Reward hacking generalization    ████████████ (3mo)
├── Q3: Governance validation          ███████████████ (6mo)
├── Q7: Covert goal detection        ████████████████ (6mo)
├── Q2: Value drift                  ████████████████ (6mo)
└── Q5: Capability threshold         ████████████████ (6mo)

Year 2 (2027-2028)
├── Q1: Control boundary              █████████████████████ (12mo)
├── Q6: Multi-system dynamics        █████████████████████ (12mo)
└── Q8: International coordination   █████████████████████ (12mo)

Year 3-5 (2028-2031)
├── Q9: Formal verification          ████████████████████████████████
└── Q10: Safe architectures        ████████████████████████████████
```

### What Answers Enable

| Question | Unlocks |
|----------|---------|
| Q4 | Determines if reward hacking is fundamental or domain-specific |
| Q7 | Enables verification that eAI is aligned |
| Q3 | Confirms our governance approach works |
| Q5 | Predicts when current methods fail |
| Q1 | Guides how much governance is needed |
| Q10 | Provides fundamentally safer eAI design |

---

## Appendix B: Quick-Win Questions

These questions can be answered with existing research:

| Question | Approach | Time |
|----------|----------|------|
| Q4 (partial) | Literature review of existing reward hacking studies | 1 month |
| Q5 (partial) | Analyze existing model capabilities | 1 month |
| Q8 | Survey of existing international frameworks | 1 month |

---

## Appendix C: Decision Points

Based on potential answers, we make different choices:

### If Q4 shows reward hacking is fundamental:
→ Need radical redesign of fitness functions
→ More research on value learning
→ Assume all eAI systems need governance

### If Q7 shows covert goal detection is possible:
→ Build detection into governance pipeline
→ Require detection before deployment
→ Add to compliance checklist

### If Q7 shows detection is impossible:
→ Focus on prevention, not detection
→ Stricter limits on eAI capabilities
→ Assume we can't verify alignment

### If Q3 shows governance works:
→ Proceed with full implementation
→ Document as best practice
→ Publish methodology

### If Q3 shows governance doesn't work:
→ Halt eAI development
→ Fundamental redesign needed
→ Return to research phase

---

## References

- Schmidt, J. (2026). Evolvable AI: Threats of a new major transition in evolution. PNAS.
- MacDiarmid et al. (2025). Emergent Misalignment from Reward Hacking. Anthropic.
- Hubinger et al. (2024). Sleeper Agents. arXiv:2401.05566.
- Casper et al. (2024). Reward Hacking and Misalignment. arXiv:2603.28063.
- Zhang, J. et al. (2025). Darwin Gödel Machine. arXiv:2505.22954.