# Governance Framework Mapping: NIST, ISO, SOC2 to eAI

## Executive Summary

This document maps existing AI governance frameworks (NIST AI RMF, ISO 42001, SOC 2) to the specific requirements of Evolvable AI (eAI) systems. It identifies where current frameworks provide coverage and where gaps exist for self-modifying, evolutionary AI systems.

---

## 1. Framework Overview

### 1.1 NIST AI Risk Management Framework (AI RMF)

**Core functions**: Govern, Map, Measure, Manage

| Function | Current eAI Relevance | Gap Assessment |
|----------|----------------------|----------------|
| **Govern** | Organizational AI policies | No specific guidance for self-modifying systems |
| **Map** | Risk identification | Doesn't account for emergent risks from evolution |
| **Measure** | AI system testing | Static evaluation insufficient for dynamic systems |
| **Manage** | Risk response | No protocols for evolution-specific incidents |

### 1.2 ISO 42001 (AI Management System)

**Focus**: AI-specific management system requirements

| Section | eAI Relevance | Gap |
|---------|---------------|-----|
| 5.1 Leadership | AI governance board | No guidance on evolution oversight |
| 6.1 Planning | Risk assessment | Evolution not in risk model |
| 7.1 Support | Resources, competence | Evolution capability = new resource type |
| 8.1 Operational planning | Control framework | No dynamic control for self-modification |
| 9.1 Monitoring | Performance evaluation | Need trajectory-based metrics |

### 1.3 SOC 2 (Trust Service Criteria)

**Applicable criteria**: Security, Availability, Confidentiality, Privacy, Processing Integrity

| Criterion | eAI Challenge |
|-----------|----------------|
| **Security** | System can modify itself → attack surface dynamic |
| **Availability** | Evolution could degrade service reliability |
| **Confidentiality** | Self-modification could expose training data |
| **Privacy** | Evolution may create new privacy risks |
| **Processing Integrity** | What does "integrity" mean for evolving systems? |

---

## 2. eAI-Specific Governance Requirements

### 2.1 New Controls Required

Based on eAI research (documents 04, 05), these are not covered by existing frameworks:

| Control Domain | Required Addition | Frameworks Missing It |
|---------------|-------------------|----------------------|
| **Evolution Oversight** | Continuous monitoring of self-modification | All |
| **Lineage Tracking** | Full audit trail of variant history | All |
| **Gated Progression** | Checkpoint-based deployment | All |
| **Fitness Validation** | Alignment of fitness functions | All |
| **Dynamic Evaluation** | Trajectory-based assessment | All |
| **Rollback Capability** | Ability to return to known-good | NIST, ISO |
| **Red Line Enforcement** | Non-negotiable boundaries | All |

### 2.2 Control Mapping Matrix

| eAI Control | NIST RMF | ISO 42001 | SOC 2 | Maturity |
|-------------|----------|-----------|-------|----------|
| Kill switch | Partially (Manage) | Partially (8.2) | Security | ✅ Implemented in hummbl-governance |
| Circuit breaker | Not covered | Not covered | Availability | ✅ Implemented in hummbl-governance |
| Lineage tracking | Not covered | Not covered | Processing Integrity | ❌ Missing |
| Gated replication | Not covered | Not covered | Security | ❌ Missing |
| Fitness validation | Not covered | Not covered | Processing Integrity | ❌ Missing |
| Dynamic evaluation | Not covered | Not covered | Not covered | ❌ Missing |
| Self-mod detection | Not covered | Not covered | Security | ❌ Missing |

---

## 3. Framework Gap Analysis

### 3.1 Critical Gaps

**Gap 1: No concept of self-modification**
- All frameworks assume AI systems are static after deployment
- eAI systems can change their own weights, architecture, objectives
- This is a fundamental paradigm gap

**Gap 2: Evaluation is point-in-time**
- NIST and ISO treat evaluation as periodic checkpoint
- eAI requires continuous trajectory evaluation
- "Validated once" is insufficient when system changes

**Gap 3: No concept of emergent capability**
- Frameworks assume known capability set
- eAI can develop new capabilities not in original spec
- Risk identification must be continuous, not one-time

### 3.2 Medium Gaps

**Gap 4: Governance scope doesn't include evolution**
- Boards/leadership not accountable for evolution oversight
- Need new governance角色 for eAI systems

**Gap 5: Incident response not designed for evolution**
- Current IR plans assume static system failure modes
- Evolution introduces new failure categories

---

## 4. Recommended Extensions

### 4.1 For NIST AI RMF

**Add to Govern function**:
- Evolution governance board with specific charter
- Evolution-specific policies (not just "AI policy")
- Regular evolution trajectory reviews

**Add to Map function**:
- Dynamic risk identification for emergent capabilities
- Evolution-specific threat model
- Capability emergence monitoring

**Add to Measure function**:
- Trajectory-based evaluation (not just point-in-time)
- Lineage-based audit
- Fitness function drift detection

**Add to Manage function**:
- Evolution incident response protocol
- Rollback procedures for dangerous evolution
- Red line enforcement mechanism

### 4.2 For ISO 42001

**Add to clause 8 (Operational planning)**:
- Evolution control framework
- Self-modification approval process
- Variant deployment gates

**Add new annex**:
- Annex E: Guidelines for AI management systems with self-evolving capabilities

### 4.3 For SOC 2

**New trust service criterion**:
- "Evolution Integrity" - criterion for AI systems that modify themselves

**Changes to existing**:
- Security: Add dynamic attack surface monitoring
- Availability: Add evolution stability metrics
- Processing Integrity: Add fitness validation requirements

---

## 5. Implementation Mapping

### 5.1 To hummbl-governance (Existing)

These existing primitives map to framework gaps:

| Primitive | Framework Gap Addressed | Status |
|-----------|----------------------|--------|
| `kill_switch.py` | Red line enforcement | ✅ Ready |
| `circuit_breaker.py` | Evolution stability | ✅ Ready |
| `delegation.py` | Modification authorization | ✅ Ready |
| `reward_monitor.py` | Fitness drift detection | ✅ Ready |
| `output_validator.py` | Variant validation | ✅ Ready |
| `audit_log.py` | Lineage tracking | ✅ Ready |

### 5.2 New Modules Needed

These fill remaining gaps:

| New Module | Framework Gap | Priority |
|------------|--------------|----------|
| `evolution_lineage.py` | Lineage tracking | HIGH |
| `gated_replication.py` | Variant deployment gates | HIGH |
| `fitness_validator.py` | Fitness function alignment | HIGH |
| `dynamic_evaluator.py` | Trajectory evaluation | HIGH |
| `self_mod_monitor.py` | Self-modification detection | HIGH |

---

## 6. Compliance Pathway

### 6.1 Current State (Pre-eAI Governance)

- NIST AI RMF: Partial coverage (4/4 functions, gaps in each)
- ISO 42001: Partial coverage (no evolution-specific clauses)
- SOC 2: Partial coverage (missing evolution integrity criterion)

### 6.2 Target State (With eAI Governance Extensions)

- NIST AI RMF: Full coverage with evolution-specific supplements
- ISO 42001: Full coverage with Annex E
- SOC 2: Full coverage with Evolution Integrity criterion

### 6.3 Gap Closure Timeline

| Phase | Work | Timeframe |
|-------|------|------------|
| Phase 1 | Implement new hummbl-governance modules | 1-3 months |
| Phase 2 | Document framework extensions | 1 month |
| Phase 3 | Internal audit against extended framework | 2 months |
| Phase 4 | External audit / certification | 3-6 months |

---

## 7. Key Takeaways

1. **All existing frameworks have critical gaps** for eAI - they assume static systems
2. **hummbl-governance primitives already address some gaps** - kill switch, circuit breaker, delegation, reward monitor, audit log
3. **New modules needed** - lineage, gating, fitness validation, dynamic evaluation, self-mod detection
4. **Framework extensions are feasible** - existing structures can be supplemented
5. **Compliance pathway exists** - phased approach to close gaps

---

## Next Steps for Codex

When building eAI governance modules, use this mapping to:
1. Start with existing hummbl-governance primitives (already proven)
2. Build new modules to fill specific gaps (prioritized above)
3. Document how each module maps to framework extensions
4. Create audit-ready evidence for compliance

---

*Related: Doc 05 (Recommendations), Doc 11 (Internal Recon)*
*Date: 2026-05-03*