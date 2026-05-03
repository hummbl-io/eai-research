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
| 05 | Recommendations for Control | Technical/governance |
| 06 | Gated Replication | Propagation control |
| 07 | Lineage Tracking | Visibility |
| 08 | Selection Pressure Adjustments | Fitness design |
| 09 | Static vs Dynamic Model Analysis | Evaluation framework |
| 10 | Open Questions | 22 questions across 7 domains |
| 11 | Internal Recon Alignment | Maps to existing assets |
| 12 | AAR After Action Report | Session receipts |
| 13 | Structure Comparison | Repo comparison |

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