# AGENTS.md — eAI Research

## Project

**eAI-research** — Evolvable AI research documentation and analysis.

Documentation repo capturing research on AI systems capable of self-modification through evolutionary processes. Pure documentation—zero code.

## Research Focus

- Digital evolution theory and implementations
- Controlled vs uncontrolled evolution dynamics
- Agentic AI risk mapping
- Governance mechanisms for self-improving systems
- Alignment with existing HUMMBL/founder-mode governance primitives

## Research Sources

- PNAS 2026 (Schmidt - eAI as major transition)
- Darwin Gödel Machine, EvolveR, FLEX, GEA papers
- Anthropic reward hacking / emergent misalignment research
- Hubinger et al. (Sleeper Agents)
- Jürgen Schmidhuber (Gödel Machines)
- Ben Goertzel (Value Evolution)

## Documents

| # | Document | Focus |
|---|----------|-------|
| 01 | The Logic of Digital Evolution | Theory + implementations |
| 02 | Controlled vs Uncontrolled Evolution | Control spectrum |
| 03 | AI History | Timeline tagged by paradigm |
| 04 | The Risks of Agentic AI | CRAB risk mapping |
| 05 | Recommendations for Control | Technical/governance (HARDENED with tactical params) |
| 06 | Gated Replication | Propagation control |
| 07 | Lineage Tracking | Visibility |
| 08 | Selection Pressure Adjustments | Fitness design |
| 09 | Static vs Dynamic Model Analysis | Evaluation framework |
| 10 | Open Questions | 22 questions (PRIORITIZED) |
| 11 | Internal Recon Alignment | Maps to existing assets (INTEGRATION SPECS) |
| 12 | AAR After Action Report | Session receipts |
| 13 | Structure Comparison | Repo comparison |
| 14 | Governance Framework Mapping | NIST/ISO/SOC2 gaps |
| 15 | Technical Deep-Dive: Darwin Gödel Machine | DGM implementation details |
| 16 | Regulatory Landscape for eAI | EU AI Act compliance checklist |
| 17 | Practical Implementation Pathway | Codex roadmap (12 weeks) |
| 18 | eAI Safety Research Agenda | Research priorities + methodologies |
| 20 | Glossary | eAI terminology |
| 21 | Biological Evolution Analogy | Comparison to natural evolution |
| 22 | Weaknesses Analysis | Hardened areas |
| 23 | Codex Handoff | Implementation handoff to Codex |
| 24 | Codex Quick-Start | 5-min orientation for Codex |
| 25 | Technical Reference Card | One-page implementation reference |

## Codex Handoff (Doc 23-25)

For Codex agent ready to implement eAI governance modules:

1. **Doc 23** - Full handoff with open questions, recommendations, thresholds
2. **Doc 24** - Quick-start guide (5 min read)
3. **Doc 25** - Technical reference card (single-page)

**Implementation order:**
- `evolution_lineage.py` (W1-2) - Foundation
- `self_mod_monitor.py` (W3-4)
- `fitness_validator.py` (W5-6)
- `gated_replication.py` (W7-8)
- `dynamic_evaluator.py` (W9-10)

## Alignment with Existing Assets

This research maps to existing governance primitives in `hummbl-governance`:

- `reward_monitor.py` → Detects behavioral drift and reward gaming (directly addresses eAI risk)
- `kill_switch.py` → Red lines for eAI control
- `circuit_breaker.py` → Containment for evolution
- `delegation.py` → Tiered authorization

See doc 11 (Internal Recon Alignment) for full mapping.

## Access

- **Local**: `C:/Users/Owner/PROJECTS/eAI-research/`
- **Remote**: Gitea (https://anvil.tail0ff7b3.ts.net/hummbl/eai-research)

## For Agents

- Read-only by default—these are research documents, not code
- No execution required (documentation only)
- Use this repo for reference when working on governance for agentic AI systems
- Cross-reference with `hummbl-governance` library for implementation patterns

## Maintenance

- Research updates as new eAI developments emerge
- Open questions document (doc 10) tracks unresolved research gaps
- AAR (doc 12) tracks session work and receipts