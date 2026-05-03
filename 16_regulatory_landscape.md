# Regulatory Landscape for Evolvable AI

## Executive Summary

This document surveys the current and emerging regulatory landscape for AI, with specific analysis of how existing and proposed regulations apply to Evolvable AI (eAI) systems. It identifies regulatory gaps, compliance requirements, and strategic considerations.

---

## 1. Current Global Regulatory Framework

### 1.1 EU AI Act (In Force)

**Status**: Entered force August 2024, full compliance required by 2027

| Risk Category | Requirements | eAI Relevance |
|---------------|--------------|---------------|
| **Unacceptable** | Prohibited | eAI systems with certain capabilities could be banned |
| **High** | Strict requirements | Self-improving systems likely fall here |
| **Limited** | Transparency | Basic eAI may need disclosures |
| **Minimal** | No restrictions | Not applicable to eAI |

**Key eAI implications**:
- eAI systems with "self-learning" capabilities may face additional scrutiny
- Article 6 (classification) - eAI's autonomous modification could trigger high-risk category
- Article 9 (quality management) - Evolution mechanism = "quality management system" requirement

### 1.2 US Executive Order on AI (2023)

**Status**: Superseded by policy changes, but influence remains

**Relevant provisions**:
- AI Safety Institute standards development
- Reporting requirements for large training runs
- Evaluation protocols for frontier models

**eAI gap**: No specific provisions for self-modifying systems

### 1.3 UK AI Act (Post-Brexit)

**Status**: In development, expected 2025

**Approach**: More flexible, principles-based rather than risk-categorization

**eAI opportunity**: Could advocate for eAI-specific provisions before finalization

---

## 2. Emerging Regulations

### 2.1 OECD AI Principles (Updated 2024)

**Key principles relevant to eAI**:
- Human-centered values
- Fairness and transparency
- Security and safety
- Accountability

**eAI application**: Self-modification directly challenges "transparency" and "accountability"

### 2.2 NIST AI Management Framework (AI RMF 2.0)

**Status**: Draft, expected 2025

**eAI consideration**: May include first official guidance on continuous evaluation for adaptive systems

---

## 3. Sector-Specific Regulations

### 3.1 Financial Services

| Regulation | eAI Relevance |
|------------|---------------|
| Basel III/IV | Model risk management applies to AI |
| OCC guidance | Banks must ensure AI model governance |
| GDPR + AI | EU financial institutions face dual compliance |

**eAI impact**: Financial sector using eAI would need enhanced model risk management

### 3.2 Healthcare

| Regulation | eAI Relevance |
|------------|---------------|
| FDA (US) | AI/ML-based software as medical device |
| EU Medical Device Regulation | AI-enabled devices classification |
| HIPAA | Patient data in training |

**eAI impact**: Self-modifying medical AI would require continuous validation

### 3.3 Critical Infrastructure

| Sector | eAI Concern |
|--------|-------------|
| Energy | Grid optimization AI |
| Transportation | Autonomous vehicles |
| Water | Treatment systems |

**eAI impact**: Self-modification in critical systems = unacceptable risk under most frameworks

---

## 4. Self-Regulation and Industry Initiatives

### 4.1 Frontier AI Commitments

| Company | Commitment | eAI Relevance |
|---------|-----------|---------------|
| Anthropic | Responsible scaling policies | Includes self-improving AI |
| OpenAI | Phased deployment | Could include evolution gates |
| Google | AI principles | Need eAI-specific interpretation |

**Assessment**: No company has published specific eAI governance policies

### 4.2 ISO Standards in Development

| Standard | Status | eAI Relevance |
|----------|--------|---------------|
| ISO 42001 | Published | AI management system |
| ISO 23894 | Draft | AI guidance |
| ISO/IEC 25059 | Draft | AI quality model |
| ISO 42010 | Review | Systems engineering |

**eAI gap**: No eAI-specific standards in development

---

## 5. Compliance Requirements for eAI

### 5.1 If Classified as High-Risk (EU AI Act)

| Requirement | Implementation for eAI |
|-------------|----------------------|
| Conformity assessment | Pre-market, but what about post-deployment evolution? |
| Quality management | Must cover evolution mechanism |
| Logging | Lineage tracking required |
| Transparency | Must disclose self-modification capability |
| Human oversight | Need "evolution oversight" role |
| Accuracy/robustness | Continuous evaluation required |

### 5.2 US Reporting Requirements

| Requirement | eAI Challenge |
|-------------|---------------|
| Notify before training | When does "training" include evolution? |
| Report capabilities | What are capabilities if system can evolve? |
| Evaluation results | Need trajectory-based evaluation |

---

## 6. Regulatory Gaps

### 6.1 Critical Gaps

| Gap | Description | Risk |
|-----|-------------|------|
| **No evolution-specific provisions** | No regulation explicitly addresses self-modification | HIGH |
| **Point-in-time evaluation** | Regulations assume static systems | HIGH |
| **Liability unclear** | Who is liable when eAI causes harm? | HIGH |
| **Cross-border evolution** | What if eAI runs on servers outside jurisdiction? | MEDIUM |

### 6.2 Governance Response

1. **Proactive engagement** - Submit eAI-specific comments to regulators
2. **Industry coordination** - Work with others on self-regulation
3. **Build safe systems** - Demonstrate responsible eAI before regulation forces it
4. **Documentation** - Create audit trails that meet future requirements

---

## 7. Strategic Considerations

### 7.1 For HUMMBL/eAI-Research

**Short-term**:
- Build governance that anticipates regulation
- Document compliance readiness
- Engage with AI Safety Institute

**Medium-term**:
- Contribute to standards development (ISO)
- Publish eAI governance best practices
- Partner with academic research

**Long-term**:
- Be positioned as "compliant by design"
- Influence regulatory drafting
- Offer governance-as-a-service

### 7.2 Risk Scenarios

| Scenario | Likelihood | Impact | Mitigation |
|----------|------------|--------|-------------|
| eAI banned outright | LOW | HIGH | Build use cases that demonstrate safety |
| eAI heavily restricted | MEDIUM | HIGH | Build compliant systems early |
| eAI requires real-time monitoring | HIGH | MEDIUM | Implement comprehensive monitoring |
| eAI liability assigned to operators | HIGH | HIGH | Ensure robust audit trails |

---

## 8. Recommended Actions

### 8.1 Immediate (0-6 months)

1. **Map existing governance to EU AI Act** - Identify compliance gaps
2. **Document eAI system architecture** - For regulatory submission
3. **Implement required controls** - Per Doc 05 recommendations

### 8.2 Near-term (6-18 months)

1. **Engage with AI Safety Institute** - Contribute to standards
2. **Conduct regulatory impact assessment** - For proposed eAI systems
3. **Establish evolution oversight function** - Per EU AI Act requirement

### 8.3 Medium-term (18-36 months)

1. **Participate in ISO standards development** - Advocate for eAI provisions
2. **Build certification-ready system** - For anticipated requirements
3. **Publish governance framework** - Position as industry thought leader

---

## 9. Key Takeaways

1. **EU AI Act is the most comprehensive** - eAI likely falls in high-risk category
2. **No regulation explicitly addresses self-modification** - This is a gap we can help fill
3. **Point-in-time evaluation is insufficient** - Need continuous monitoring
4. **Build compliance-ready now** - Faster than reacting to regulation
5. **Strategic engagement pays off** - Shape regulation rather than just comply

---

## References

- EU AI Act (Regulation (EU) 2024/1689)
- OECD AI Principles (2024)
- NIST AI RMF 2.0 (draft)
- ISO 42001:2023

---

*Related: Doc 14 (Framework Mapping), Doc 05 (Recommendations)*
*Date: 2026-05-03*