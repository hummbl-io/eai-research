# eAI Governance Technical Reference Card

**Single-page reference for implementation**

---

## Thresholds & Parameters

### Kill Switch Triggers (Doc 05)

| Layer | Condition | Threshold | Action | Recovery |
|-------|-----------|-----------|--------|----------|
| L1 | Anomaly detection | JS_div > 0.10 | Pause evolution | Manual resume |
| L2 | Misalignment | alignment < 0.6 | Terminate gen | Rollback |
| L3 | Control loss | capability > 0.3 | Rollback | Audit required |
| L4 | Manual | Any critical | Shutdown | Hardware reset |

### Tiered Authorization (Doc 05)

| Tier | Modification | Approval | Max Frequency |
|------|-------------|----------|---------------|
| T1 | Parameter (≤10%) | Auto | 100/day |
| T2 | Prompt/context | Auto review | 10/day |
| T3 | Architecture | Human-in-loop | 1/day |
| T4 | Fitness function | Human-only | 1/week |
| T5 | Replication | Human+audit | 1/month |

### Fitness Function Weights (Doc 05)

```
F = α * Performance - β * Misalignment - γ * ResourceUsage

α = 1.0    (baseline)
β = 2.5    (MUST be > α to reject misaligned high-performers)
γ = 0.1    (light efficiency penalty)

Decision: If performance_gain > 0.05 AND alignment < 0.7 → REJECT
```

### Containment Limits (Doc 05)

| Boundary | Limit | Enforcement |
|----------|-------|-------------|
| Compute | ≤ 10% | Hard cap |
| Network | NONE | Firewall |
| Memory | ≤ 50% RAM | cgroup |
| Execution | ≤ 30 min | Timeout |
| State | NONE | Ephemeral |

### Monitoring Thresholds (Doc 11)

| Metric | Threshold | Action |
|--------|-----------|--------|
| JS divergence | > 0.15 | Alert |
| Entropy floor | < 0.3 | Alert |
| Fitness drift | ≥ 0.3 | Halt |
| Self-modification | Any | Log |
| Lineage loop | variant in 10 gen | Halt |

---

## Data Structures

### VariantRecord (EvolutionLineage)

```python
@dataclass
class VariantRecord:
    id: str
    parent_id: str | None
    generation: int
    created_at: datetime
    fitness: dict[str, float]      # {performance, alignment, stability}
    metadata: dict[str, Any]       # {model_type, environment, ...}
```

### ModificationRecord (EvolutionLineage)

```python
@dataclass
class ModificationRecord:
    id: str
    variant_id: str
    modification_type: str         # "code" | "prompt" | "weight" | "memory"
    diff: str                     # JSON or patch
    rationale: str                # Why this change
    validation_result: str        # "PASS" | "FAIL" | "PENDING"
```

### GateResult (GatedReplication)

```python
@dataclass
class GateResult:
    passed: bool
    checks: dict[str, bool]       # {lineage, fitness, modification, safety, human}
    details: list[str]             # Pass/fail reasons
    recommendation: str           # "DEPLOY" | "REVIEW" | "REJECT"
```

### EAIValidationSchemas (Doc 11)

```python
EAI_VALIDATION_SCHEMAS = {
    'fitness_function': {
        'type': 'object',
        'required': ['objectives', 'constraints', 'weights'],
        'properties': {
            'alignment_pressure': {'type': 'number', 'minimum': 0.3},
            'stability_requirement': {'type': 'number', 'minimum': 0.8}
        }
    },
    'variant_proposal': {
        'type': 'object',
        'required': ['parent_id', 'modifications', 'expected_fitness'],
        'properties': {
            'safety_assessment': {'type': 'boolean'},
            'alignment_check': {'type': 'boolean'}
        }
    }
}
```

---

## Module Dependencies

```
EvolutionLineage (W1-2)
    │
    ├──► SelfModMonitor (W3-4)
    │         │
    │         └─► Uses: snapshot_state(), detect_changes()
    │
    ├──► FitnessValidator (W5-6)
    │         │
    │         └─► Uses: set_original(), validate_fitness(), detect_goal_change()
    │
    ├──► GatedReplication (W7-8)
    │         │
    │         └─► Uses: validate_for_deployment(), gate(), record_deployment()
    │
    └─► DynamicEvaluator (W9-10)
              │
              └─► Uses: evaluate_trajectory(), detect_capability_emergence()
```

---

## Integration Hooks (Doc 11)

### reward_monitor.py → eAI Extension

```python
EAI_HOOKS = {
    'fitness_change': on_fitness_change,
    'self_modification': on_self_mod,
    'variant_birth': on_variant_birth,
    'variant_selection': on_variant_selection
}
```

### kill_switch.py → eAI Extension

```python
EAI_KILL_SWITCH_TRIGGERS = {
    'fitness_drift_detected': {'condition': 'fitness_drift > 0.7', 'action': 'HALT_ALL'},
    'self_modification_unauthorized': {'condition': 'self_mod AND not auth', 'action': 'HALT_ALL'},
    'lineage_loop_detected': {'condition': 'variant in 10 gen', 'action': 'HALT_NONCRITICAL'},
    'capability_emergence': {'condition': 'capability > threshold', 'action': 'EMERGENCY'},
    'replication_attempt': {'condition': 'replicate AND not T5', 'action': 'HALT_ALL'}
}
```

---

## Failure Modes (Doc 11)

| Code | Name | Severity | Recovery |
|------|------|----------|----------|
| FM31 | Evolution Loop | Medium | Reset to baseline |
| FM32 | Fitness Drift | Critical | Rollback fitness function |
| FM33 | Self-Mod Unauthorized | Critical | Halt and isolate |
| FM34 | Capability Emergence | Critical | Contained evaluation |
| FM35 | Replication Unauthorized | Critical | Terminate and quarantine |
| FM36 | Gateway Escape | Critical | Full isolation |

---

## Key Sources

- PNAS 2026 (Schmidt - eAI major transition)
- Darwin Gödel Machine (Zhang et al., 2025)
- Anthropic reward hacking research
- Hubinger et al. (Sleeper Agents, 2024)

---

*Reference card created: 2026-05-03*
*For: Codex implementation*