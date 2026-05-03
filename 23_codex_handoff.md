# Codex Handoff: eAI Governance Implementation

**Date:** 2026-05-03  
**From:** claude-code (apex)  
**To:** Codex  
**Status:** Ready for implementation

---

## Executive Summary

This document hands off 22 research documents on Evolvable AI (eAI) governance to Codex for implementation. The research is now hardened with tactical parameters, integration specs, and prioritized implementation roadmap.

**Key deliverable for Codex:** Build 5 new governance modules for `hummbl-governance` that extend existing primitives for eAI systems.

---

## 1. What We Did

### Research Completed (22 Documents)

| Doc | Title | Status |
|-----|-------|--------|
| 01 | The Logic of Digital Evolution | ✅ Hardened |
| 02 | Controlled vs Uncontrolled Evolution | ✅ Hardened |
| 03 | AI History (tagged by paradigm) | ✅ Hardened |
| 04 | The Risks of Agentic AI (CRAB) | ✅ Hardened |
| 05 | Recommendations for Control | ✅ HARDENED - Tactical params added |
| 06 | Gated Replication | ✅ Hardened |
| 07 | Lineage Tracking | ✅ Hardened |
| 08 | Selection Pressure Adjustments | ✅ Hardened |
| 09 | Static vs Dynamic Model Analysis | ✅ Hardened |
| 10 | Open Questions (22 questions) | ✅ HARDENED - Prioritized |
| 11 | Internal Recon Alignment | ✅ HARDENED - Integration specs |
| 12 | AAR After Action Report | ✅ Complete |
| 13 | Structure Comparison | ✅ Complete |
| 14 | Governance Framework Mapping | ✅ Hardened |
| 15 | Technical Deep-Dive: Darwin Gödel Machine | ✅ Hardened |
| 16 | Regulatory Landscape for eAI | ✅ HARDENED - EU AI Act checklist |
| 17 | Practical Implementation Pathway | ✅ Ready for Codex |
| 18 | eAI Safety Research Agenda | ✅ HARDENED - Methodologies |
| 19 | Progress Tracker | ✅ Updated |
| 20 | Glossary | ✅ Complete |
| 21 | Biological Evolution Analogy | ✅ Complete |
| 22 | Weaknesses Analysis | ✅ Resolved |

### Hardened Areas

1. **Doc 05 (Recommendations)**: Added tactical parameters - thresholds, decision trees, weight values (β=2.5 for misalignment), containment limits
2. **Doc 11 (Internal Recon)**: Added detailed integration specs with API signatures, data schemas, event hooks, code examples
3. **Doc 10 (Open Questions)**: Added prioritization with dependencies and timelines
4. **Doc 16 (Regulatory)**: Added EU AI Act compliance checklist
5. **Doc 18 (Research Agenda)**: Added detailed research methodologies

---

## 2. What's Ready for Codex

### Existing Primitives (Ready to Extend)

| Module | Location | Ready for eAI |
|--------|----------|---------------|
| `kill_switch.py` | hummbl-governance | ✅ Extend with eAI triggers |
| `circuit_breaker.py` | hummbl-governance | ✅ Add evolution patterns |
| `delegation.py` | hummbl-governance | ✅ Add T1-T5 capabilities |
| `output_validator.py` | hummbl-governance | ✅ Add eAI schemas |
| `reward_monitor.py` | hummbl-governance | ✅ Add fitness drift detection |
| `failure_modes.py` | hummbl-governance | ✅ Add FM31-36 eAI modes |
| `audit_log.py` | hummbl-governance | ✅ Ready |

### New Modules to Build

| Module | Priority | Dependencies | Weeks |
|--------|----------|---------------|-------|
| `evolution_lineage.py` | HIGH | None (foundation) | 1-2 |
| `self_mod_monitor.py` | HIGH | EvolutionLineage | 3-4 |
| `fitness_validator.py` | HIGH | EvolutionLineage | 5-6 |
| `gated_replication.py` | HIGH | Lineage + Validator + KillSwitch | 7-8 |
| `dynamic_evaluator.py` | MEDIUM | EvolutionLineage | 9-10 |

---

## 3. Codex Implementation Order

### Phase 1: Foundation (Weeks 1-4)

**Start here:** `evolution_lineage.py`

```python
# Core data structures to implement
@dataclass
class VariantRecord:
    id: str
    parent_id: str | None
    generation: int
    created_at: datetime
    fitness: dict[str, float]
    metadata: dict[str, Any]

@dataclass
class ModificationRecord:
    id: str
    variant_id: str
    modification_type: str  # "code" | "prompt" | "weight" | "memory"
    diff: str
    rationale: str
    validation_result: str  # "PASS" | "FAIL" | "PENDING"
```

**Key methods:**
- `record_variant()` - Register new variant
- `record_modification()` - Log self-modification
- `get_lineage()` - Return ancestry
- `detect_drift()` - Identify fitness/goal changes

**Then:** `self_mod_monitor.py`
- Monitor: code, prompt, weights, memory
- Alert on any modification
- Compare against baseline snapshots

### Phase 2: Gatekeeping (Weeks 5-8)

**Then:** `fitness_validator.py`
- Validate fitness dimensions remain aligned
- Detect goal drift
- Monitor trajectory

**Then:** `gated_replication.py`
- 5-stage gate: Lineage → Fitness → Modification → Safety → Human
- Required for any deployment

### Phase 3: Evaluation (Weeks 9-10)

**Finally:** `dynamic_evaluator.py`
- Trajectory-based evaluation
- Capability emergence detection
- Alignment over time, not just point-in-time

---

## 4. Open Questions for Codex

These are questions you'll encounter during implementation that need decisions:

### Critical (Block Progress)

| # | Question | Doc | Decision Needed |
|---|----------|-----|-----------------|
| Q1 | How do we detect covert misaligned goals in code? | Doc 04 | Detection algorithm |
| Q2 | What is the capability threshold for triggering emergency halt? | Doc 05 | Threshold value |
| Q3 | How do we handle variants that pass gates but fail in production? | Doc 17 | Rollback procedure |

### Implementation-Specific

| # | Question | Context | Recommendation |
|---|----------|---------|----------------|
| Q4 | Store lineage in-memory or persistent? | EvolutionLineage | Start in-memory, add SQLite later |
| Q5 | How often to snapshot state? | SelfModMonitor | Every modification event + hourly |
| Q6 | What fitness dimensions to track? | FitnessValidator | Start with: performance, alignment, stability |
| Q7 | How long to keep lineage history? | All modules | 90 days rolling, archive to DB |
| Q8 | Sync or async validation in gates? | GatedReplication | Sync for safety, async for performance |
| Q9 | How to handle gate failures? | GatedReplication | Log, alert, block deployment |
| Q10 | Evaluate on what schedule? | DynamicEvaluator | Continuous for production |

### Architecture Decisions

| # | Question | Options | Recommendation |
|---|----------|---------|----------------|
| Q11 | Single class or composition? | Single EAIGovernance vs separate modules | Composition - follow Doc 17 |
| Q12 | Config via env or code? | Environment vars vs config object | Config object (testable) |
| Q13 | Logging to file or bus? | Local file vs governance bus | Both - file for debugging, bus for coordination |

---

## 5. Recommendations for Codex

### Do

1. **Start with lineage** - It's the foundation everything else depends on
2. **Follow existing patterns** - Match style of `kill_switch.py`, `circuit_breaker.py`
3. **Use stdlib only** - Per ADR-001 policy, no third-party deps for this module
4. **Write tests first** - 20+ tests per module
5. **Document as you go** - Docstrings, README updates

### Don't

1. **Don't add evolution capability** - We're building governance, not eAI itself
2. **Don't skip integration with existing modules** - Must work with kill_switch, delegation
3. **Don't hardcode thresholds** - Use config, make tunable
4. **Don't skip audit logging** - Every governance decision must be logged

### Key Thresholds from Research

| Parameter | Value | Source |
|-----------|-------|--------|
| Misalignment weight (β) | ≥ 2.5 | Doc 05 |
| Drift threshold (JS divergence) | > 0.15 | Doc 05 |
| Alignment score minimum | ≥ 0.8 | Doc 05 |
| Fitness change threshold | ≥ 0.3 drift | Doc 11 |
| Containment compute limit | ≤ 10% | Doc 05 |
| Kill switch L1 | JS_div > 0.10 | Doc 05 |
| Kill switch L2 | alignment < 0.6 | Doc 05 |
| Kill switch L3 | capability_emergence > 0.3 | Doc 05 |

### Code Style to Match

- Dataclasses for records
- Type hints throughout
- Docstrings with examples
- Unit tests with pytest
- README in each module

---

## 6. Handoff Checklist

- [x] Research documents complete (22 docs)
- [x] Weak areas hardened (5 areas enhanced)
- [x] Integration specs documented (Doc 11)
- [x] Tactical parameters added (Doc 05)
- [x] Implementation roadmap ready (Doc 17)
- [x] Open questions prioritized (Doc 10)
- [x] This handoff created

---

## 7. Next Steps

1. **Codex reads Doc 15 first** - Technical deep-dive on Darwin Gödel Machine
2. **Codex reviews Doc 11** - Integration specs with existing modules
3. **Codex starts with `evolution_lineage.py`** - Foundation module
4. **Codex matches existing code patterns** - Style, testing, docs

**First PR:** `evolution_lineage.py` - Foundation for all other modules

---

## 8. Contact / Context

- **Research repo:** `C:/Users/Owner/PROJECTS/eAI-research/`
- **Governance repo:** `C:/Users/Owner/PROJECTS/hummbl-governance/`
- **Doc 17** has full implementation details
- **Doc 11** has integration specs
- **Doc 05** has tactical parameters

**For questions:** Check Doc 10 (open questions) - 22 questions across 7 domains documented.

---

*Generated: 2026-05-03*
*From: claude-code (apex)*
*To: Codex*