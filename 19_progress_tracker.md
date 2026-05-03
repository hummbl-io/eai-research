# eAI Research Progress Tracker

**Last Updated:** 2026-05-03
**Agent:** claude-code (apex)

---

## ✅ Completed Work

### eAI-Research Documentation (18 docs)

| Doc # | Title | Status |
|-------|-------|--------|
| 01 | The Logic of Digital Evolution | ✅ Done |
| 02 | Controlled vs Uncontrolled Evolution | ✅ Done |
| 03 | AI History (tagged by paradigm) | ✅ Done |
| 04 | The Risks of Agentic AI (CRAB) | ✅ Done |
| 05 | Recommendations for Control | ✅ Done |
| 06 | Gated Replication | ✅ Done |
| 07 | Lineage Tracking | ✅ Done |
| 08 | Selection Pressure Adjustments | ✅ Done |
| 09 | Static vs Dynamic Model Analysis | ✅ Done |
| 10 | Open Questions (22 questions) | ✅ Done |
| 11 | Internal Recon Alignment | ✅ Done |
| 12 | AAR After Action Report | ✅ Done |
| 13 | Structure Comparison | ✅ Done |
| 14 | Governance Framework Mapping (NIST/ISO/SOC2) | ✅ Done |
| 15 | Technical Deep-Dive: Darwin Gödel Machine | ✅ Done |
| 16 | Regulatory Landscape for eAI | ✅ Done |
| 17 | Practical Implementation Pathway | ✅ Done |
| 18 | eAI Safety Research Agenda | ✅ Done |
| 23 | Codex Handoff | ✅ Done |
| 24 | Codex Quick-Start | ✅ Done |
| 25 | Technical Reference Card | ✅ Done |

### Git & Infrastructure

- [x] Git initialized locally
- [x] Multiple commits made
- [x] AGENTS.md created

---

## 🔴 Weaknesses Analysis (Doc 22)

| Area | Hardness | Key Gap |
|------|----------|---------|
| Regulatory (Doc 16) | MEDIUM | Surface survey, no specific compliance guidance |
| Research Agenda (Doc 18) | MEDIUM | Lists questions, doesn't answer them |
| Open Questions (Doc 10) | MEDIUM | Comprehensive list, not actionable |
| Internal Recon (Doc 11) | HIGH | Detailed integration specs with API signatures, data schemas, event hooks, and code examples |
| Recommendations (Doc 05) | HIGH | Tactical parameters added - thresholds, decision trees, weight values, containment limits |

*See Doc 22 for detailed analysis.*

---

## 🔴 Open Questions (Requires Answers)

### Critical (Blocking Progress)

| # | Question | Context | Status |
|---|----------|---------|--------|
| 1 | How do we detect covert misaligned goals? | Doc 04 (risks) - no reliable detection | UNANSWERED |
| 2 | What is the capability threshold for deceptive alignment? | Doc 04 - unknown emergence point | UNANSWERED |
| 3 | Can governance modules actually reduce risk? | Doc 18 - need validation | UNANSWERED |

### High Priority (Should Answer in 1-2 Years)

| # | Question | Context | Status |
|---|----------|---------|--------|
| 4 | Does reward hacking generalize to all task domains? | Doc 04 - only tested in coding | UNANSWERED |
| 5 | How fast does goal drift occur? | Doc 02 - theoretical risk | UNANSWERED |
| 6 | What happens with multiple eAI systems? | Doc 04 - ecosystem dynamics | UNANSWERED |
| 7 | Is international coordination on eAI possible? | Doc 16 - regulatory challenge | UNANSWERED |

### Medium (Long-term Research)

| # | Question | Context | Status |
|---|----------|---------|--------|
| 8 | Can formal verification be practical for eAI? | Doc 15 - Gödel machine limitation | UNANSWERED |
| 9 | Can we create inherently safe eAI architectures? | Doc 18 - prevention vs cure | UNANSWERED |
| 10 | Where is the "control boundary"? | Doc 02 - fixed or moving? | UNANSWERED |

---

## 🛑 Bottlenecks (Blocking)

| # | Bottleneck | Impact | Workaround |
|---|------------|--------|------------|
| 1 | **Gitea push blocked** - no credentials in env | Can't push to remote | Keep local, wait for creds |
| 2 | **Bus coordination** - coordinate with fleet via bus | Required for multi-agent work | Post to bus for visibility |
| 3 | **Self-modification detection** - no existing module | Need to build from scratch | Start with Doc 17 roadmap |
| 4 | **Evaluation for dynamic systems** - no existing framework | Point-in-time insufficient | Build dynamic_evaluator.py |

---

## 💡 Recommendations (Actionable Items)

### Immediate (This Session)

| # | Recommendation | Rationale | Owner |
|---|----------------|-----------|-------|
| 1 | Continue extending research docs | Build foundation before building code | claude-code |
| 2 | Focus on Codex-ready content | Doc 17 is implementation roadmap | claude-code |

### Near-term (Next 1-4 Weeks)

| # | Recommendation | Rationale | Owner |
|---|----------------|-----------|-------|
| 3 | Codex starts `evolution_lineage.py` | Foundation for all governance | Codex |
| 4 | Build `self_mod_monitor.py` | Detects self-modification | Codex |
| 5 | Validate existing primitives (kill switch, circuit breaker) for eAI | Ensure readiness | claude-code |
| 6 | Add missing files: CLAUDE.md / pyproject.toml | Match standard repo structure | claude-code |

### Medium-term (1-3 Months)

| # | Recommendation | Rationale | Owner |
|---|----------------|-----------|-------|
| 7 | Build `fitness_validator.py` | Ensure goal alignment | Codex |
| 8 | Build `gated_replication.py` | Control variant propagation | Codex |
| 9 | Build `dynamic_evaluator.py` | Trajectory-based evaluation | Codex |
| 10 | Submit eAI research to academic venues | Establish thought leadership | tbd |

---

## 🎯 Goals Status

### Goal 1: Complete eAI Research Documentation ✅ DONE
- **Status:** 18 docs complete
- **Next:** Maintain as field evolves

### Goal 2: Align with Existing Governance Assets ✅ DONE
- **Status:** Doc 11 mapped to hummbl-governance
- **Next:** Build missing modules

### Goal 3: Codex Builds eAI Governance Modules 🔄 PENDING
- **Status:** Doc 17 provides roadmap
- **Next:** Codex starts implementation

### Goal 4: Publish/Share Research 🔄 PENDING
- **Status:** Local only, no Gitea push
- **Next:** Get credentials, push to Gitea

---

## 📋 Action Items (Next Session)

1. **Continue extending research** - add more technical depth
2. **Add CLAUDE.md** - for agent context
3. **Check for Gitea token** - retry push
4. **Coordinate via bus** - post to bus for visibility, wait for ACK where required
5. **Start Codex handoff** - share Doc 17 roadmap

---

*Tracking started: 2026-05-03*
*Last update: 2026-05-03*