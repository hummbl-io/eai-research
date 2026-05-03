# CLAUDE.md — eAI Research Repository

## Project

**eAI-research** — Evolvable AI research documentation and analysis.

Pure documentation repository—no code. Research foundation for building eAI-aware governance systems.

## Repository Structure

```
eAI-research/
├── 01-09_*.md          # Core research (theory, risks, controls)
├── 10_open_questions.md
├── 11_internal_recon_alignment.md
├── 12_aar_after_action_report.md
├── 13_structure_comparison.md
├── 14_governance_framework_mapping.md
├── 15_technical_deep_dive_dgm.md
├── 16_regulatory_landscape.md
├── 17_implementation_pathway.md    # <-- Start here for Codex
├── 18_safety_research_agenda.md
├── 19_progress_tracker.md
├── AGENTS.md
├── README.md
└── CLAUDE.md (this file)
```

## Key Documents

### For Building (Start Here)

1. **Doc 17 - Implementation Pathway** — Roadmap for Codex to build eAI governance modules
2. **Doc 15 - DGM Technical Deep-Dive** — Implementation details for governance
3. **Doc 11 - Internal Recon** — Maps existing hummbl-governance primitives

### For Understanding

- **Doc 01-03** — Theory and history
- **Doc 04** — Risk mapping (CRAB framework)
- **Doc 05** — Control recommendations
- **Doc 14** — Framework gaps (NIST/ISO/SOC2)
- **Doc 16** — Regulatory landscape
- **Doc 18** — Research priorities

## Commands

This is a documentation-only repo—no build steps, tests, or deployment.

```bash
# View all docs
ls *.md

# Read specific doc
cat 17_implementation_pathway.md
```

## Dependencies

None — pure markdown documentation.

## Integration with Other Repos

This research maps to `hummbl-governance` library:

| eAI Need | hummbl-governance Module |
|----------|--------------------------|
| Lineage tracking | `audit_log.py` (foundation) |
| Modification detection | New: `evolution_lineage.py` |
| Variant validation | `output_validator.py` |
| Kill switch | `kill_switch.py` ✅ ready |
| Circuit breaker | `circuit_breaker.py` ✅ ready |
| Fitness monitoring | `reward_monitor.py` ✅ ready |

See Doc 11 for full mapping.

## Research Sources

- PNAS 2026 (Schmidt - eAI as major transition)
- Darwin Gödel Machine, EvolveR, FLEX, GEA papers
- Anthropic reward hacking / emergent misalignment research
- Hubinger et al. (Sleeper Agents)
- Jürgen Schmidhuber (Gödel Machines)

---

*For Codex: Start with Doc 17 for implementation roadmap.*