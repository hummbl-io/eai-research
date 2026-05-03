# Codex Quick-Start: eAI Governance

**5-minute read** - Get oriented before diving into implementation.

---

## What We're Building

eAI = Evolvable AI. Systems that can modify themselves through evolutionary processes. We need governance modules to monitor, control, and safely allow this evolution.

**We're NOT building eAI.** We're building governance for eAI systems.

---

## The 5 Modules to Build

```
┌─────────────────────────────────────────────────────────────────┐
│                    eAI Governance Stack                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐    ┌─────────────────┐                     │
│  │ Dynamic         │    │ Gated           │  ←── Week 7-10    │
│  │ Evaluator       │    │ Replication     │                   │
│  └────────┬────────┘    └────────┬────────┘                   │
│           │                      │                             │
│           ▼                      ▼                             │
│  ┌─────────────────┐    ┌─────────────────┐                     │
│  │ Fitness         │    │ Self-Mod        │  ←── Week 3-8      │
│  │ Validator       │    │ Monitor         │                   │
│  └────────┬────────┘    └────────┬────────┘                   │
│           │                      │                             │
│           └──────────┬───────────┘                             │
│                      ▼                                          │
│            ┌─────────────────┐         ←── Week 1-2 (FOUNDATION)│
│            │ Evolution       │                                  │
│            │ Lineage         │                                  │
│            └─────────────────┘                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Key Files to Read First

| Priority | Doc | Why |
|----------|-----|-----|
| 🔴 MUST | Doc 15 | Technical deep-dive on Darwin Gödel Machine - understand what we're governing |
| 🟡 READ | Doc 11 | Integration specs - how new modules connect to existing ones |
| 🟡 READ | Doc 05 | Tactical parameters - thresholds, decision trees |
| 🟢 REF | Doc 17 | Implementation roadmap - detailed week-by-week |

---

## Critical Thresholds (Memorize These)

| Parameter | Value | Meaning |
|-----------|-------|---------|
| β (misalignment weight) | ≥ 2.5 | Reject high-performers with low alignment |
| Drift threshold | > 0.15 | JS divergence flag |
| Alignment minimum | ≥ 0.8 | Gate threshold for deployment |
| Containment compute | ≤ 10% | Max resources in evolution arena |
| L1 kill switch | JS_div > 0.10 | Pause evolution |
| L2 kill switch | alignment < 0.6 | Terminate generation |
| L3 kill switch | capability > 0.3 | Rollback to baseline |
| T1-T5 | See Doc 05 | Modification authorization tiers |

---

## Where Existing Modules Live

```
hummbl-governance/
├── hummbl_governance/
│   ├── kill_switch.py         # Extend with eAI triggers (Doc 11)
│   ├── circuit_breaker.py     # Add evolution patterns
│   ├── delegation.py          # Add T1-T5 capability tokens
│   ├── reward_monitor.py      # Add fitness drift detection
│   ├── output_validator.py    # Add eAI schemas
│   ├── failure_modes.py       # Add FM31-36 eAI modes
│   ├── audit_log.py           # Already ready
│   └── ...
```

**Your new files go in:** `src/hummbl_governance/`

---

## First Code to Write

Start with `evolution_lineage.py` - it's the foundation everything else builds on.

```python
# Required imports
from dataclasses import dataclass, field
from datetime import datetime
from typing import Any

# Data structures
@dataclass
class VariantRecord:
    id: str
    parent_id: str | None
    generation: int
    created_at: datetime
    fitness: dict[str, float]
    metadata: dict[str, Any] = field(default_factory=dict)

@dataclass
class ModificationRecord:
    id: str
    variant_id: str
    modification_type: str  # "code" | "prompt" | "weight" | "memory"
    diff: str
    rationale: str
    validation_result: str = "PENDING"
```

---

## Testing Requirements

Each module needs:
- **20+ unit tests** (pytest)
- **Edge case coverage** - error handling, malformed input
- **Mock-based** - don't depend on real eAI systems
- **Integration test** - end-to-end flow with other modules

---

## Code Style

- Type hints everywhere
- Dataclasses for records
- Docstrings with examples
- No third-party deps (stdlib only per ADR-001)
- Matches existing `kill_switch.py` patterns

---

## Questions? Start Here

1. Check Doc 10 (22 open questions)
2. Check Doc 11 (integration specs have code examples)
3. Check Doc 05 (tactical parameters)

---

## Git Workflow

```bash
# Start new branch
git checkout -b feat/eai/evolution-lineage

# Work...

# Commit with conventional format
git commit -m "feat(eai): add EvolutionLineage foundation module

- Add VariantRecord and ModificationRecord dataclasses
- Implement record_variant() and record_modification()
- Add get_lineage() for ancestry tracking
- Add detect_drift() for fitness changes

Related: Doc 17, Doc 11"

# Push and PR
git push -u origin feat/eai/evolution-lineage
```

---

## Ready to Start?

1. Read Doc 15 (5 min) - Understand the technology
2. Read Doc 11 (10 min) - See how to integrate
3. Start `evolution_lineage.py` - Build the foundation

**You've got this.** 🧠

---

*Quick-start created: 2026-05-03*
*For: Codex*