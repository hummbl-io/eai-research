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

## Appendix A: EU AI Act Compliance Checklist for eAI Systems

### A.1 Classification (Article 6)

If your eAI system falls into any of these categories, it's HIGH-RISK:

| Category | eAI Relevance | Compliance Note |
|----------|---------------|------------------|
| Biometric identification | May use | Enhanced requirements |
| Critical infrastructure | May use | Sector-specific rules |
| Education/Vocational training | Could use | Bias detection required |
| Employment/Worker management | Could use | Transparency required |
| Essential public/private services | Could use | Algorithmic impact assessment |
| Law enforcement | Likely no | Not applicable |
| Migration/Asylum | Likely no | Not applicable |
| **Self-modifying capability** | **Yes** | **Novel - likely triggers high-risk** |

**eAI-specific classification argument:**
> "eAI systems with autonomous self-modification capabilities exhibit fundamentally different risk profiles than static AI systems. The ability to change behavior post-deployment creates risks not adequately captured by existing high-risk categories. Recommendation: Treat all eAI systems as high-risk pending further guidance."

### A.2 High-Risk Requirements (Chapter III)

| Requirement | eAI-Specific Implementation | Status |
|-------------|-----------------------------|--------|
| **Risk management system** | Continuous risk assessment including evolution risks | 🔲 TODO |
| **Data governance** | Lineage tracking, training data provenance | 🔲 TODO |
| **Technical documentation** | Document self-modification mechanisms, fitness functions | 🔲 TODO |
| **Record-keeping** | Full audit trail of all variants and modifications | 🔲 TODO |
| **Transparency** | Disclose self-modification capability to users | 🔲 TODO |
| **Human oversight** | Evolution oversight function (not just human-in-loop) | 🔲 TODO |
| **Accuracy/robustness** | Dynamic evaluation, trajectory monitoring | 🔲 TODO |

### A.3 eAI-Specific Compliance Items

#### A.3.1 Evolution Oversight Function (Article 29)

| Item | Requirement | Implementation |
|------|--------------|----------------|
| EO-1 | Designated human oversight role | Create "Evolution Oversight Officer" |
| EO-2 | Authority to halt evolution | Integration with kill switch |
| EO-3 | Training on eAI risks | Document training program |
| EO-4 | Independence from development | Separate reporting line |
| EO-5 | Continuous monitoring | Automated alerts + human review |

#### A.3.2 Transparency (Article 50)

| Item | Requirement | Implementation |
|------|--------------|----------------|
| T-1 | Notify users of AI interaction | "This system can modify its own behavior" |
| T-2 | Explain decision-making | For eAI: explain fitness function |
| T-3 | Disclose limitations | "System may evolve in unexpected ways" |
| T-4 | AI-generated content marking | If system generates outputs |

#### A.3.3 Data Governance (Article 10)

| Item | Requirement | Implementation |
|------|--------------|----------------|
| DG-1 | Training data documentation | Full lineage of training data |
| DG-2 | Bias detection | Test for evolved biases |
| DG-3 | Data protection | GDPR compliance for any EU data |
| DG-4 | Data quality | Ongoing quality monitoring |

#### A.3.4 Technical Documentation (Article 11)

For eAI, must include:

| Section | Content |
|---------|----------|
| TD-1 | Self-modification mechanism description |
| TD-2 | Fitness function specification |
| TD-3 | Lineage tracking system design |
| TD-4 | Gating/replication controls |
| TD-5 | Rollback procedures |
| TD-6 | Monitoring and logging architecture |

#### A.3.5 Record-Keeping (Article 12)

| Record Type | Retention | Content |
|-------------|-----------|----------|
| Variant history | 10 years | All variants, their parents, fitness |
| Modification logs | 10 years | All self-modifications |
| Fitness evaluations | 10 years | All fitness assessments |
| Gate decisions | 10 years | All deployment decisions |
| Incidents | 10 years | All safety/alignment incidents |

### A.4 Conformity Assessment (Articles 43-49)

**For high-risk systems, before market entry:**

| Step | Description | eAI Consideration |
|------|-------------|---------------------|
| CA-1 | Self-assessment | May be insufficient for eAI |
| CA-2 | Notified body assessment | Likely required for eAI |
| CE marking | Affix CE mark | Required for EU market |

**Recommendation:** Assume notified body assessment required for eAI until clarified.

### A.5 Post-Market Monitoring (Article 72)

| Requirement | Implementation |
|--------------|------------------|
| Incident reporting | Report any serious incidents within 48h |
| Serious incident definition | Include "unexpected self-modification" |
| Complaint handling | Process for user complaints about evolution |
| Post-market monitoring plan | Document how evolution is monitored |

### A.6 Compliance Timeline

| Phase | Deadline | Deliverables |
|-------|-----------|---------------|
| Classification | Immediate | Document eAI classification |
| Risk assessment | 3 months | Risk management system |
| Documentation | 6 months | Technical documentation |
| Governance setup | 6 months | Oversight function, controls |
| Conformity assessment | 12 months | CE marking |
| Full compliance | 2027 (EU deadline) | Complete |

---

## Appendix B: Compliance Evidence Checklist

Use this checklist to demonstrate compliance during audit:

```
☐ System classified as high-risk (Article 6)
☐ Risk management system operational (Article 8)
☐ Data governance practices documented (Article 10)
☐ Technical documentation complete (Article 11)
☐ Record-keeping system functional (Article 12)
☐ Transparency disclosures prepared (Article 50)
☐ Human oversight function established (Article 29)
☐ Conformity assessment completed (Article 43-49)
☐ CE marking affixed (Article 49)
☐ Post-market monitoring plan in place (Article 72)
☐ Incident reporting procedure defined (Article 73)
```

---

## Appendix C: Mapping to eAI Governance Modules

| EU AI Act Requirement | Our Module | Integration |
|---------------------|-------------|--------------|
| Risk management | fitness_validator.py | Validate fitness functions |
| Record-keeping | evolution_lineage.py | Track all variants |
| Transparency | documentation | Disclose capabilities |
| Human oversight | kill_switch.py | Override capability |
| Technical documentation | All modules | Complete system docs |
| Post-market monitoring | dynamic_evaluator.py | Continuous trajectory monitoring |
| Incident reporting | audit_log.py | Log and report incidents |

---

*See also: Doc 14 (Framework Mapping), Doc 17 (Implementation)*
*Date: 2026-05-03*