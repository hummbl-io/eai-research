# Practical Implementation Pathway: eAI Governance for Codex

## Executive Summary

This document provides a concrete implementation roadmap for building eAI-aware governance modules. It prioritizes work based on risk, dependencies, and existing assets in the HUMMBL ecosystem. This is the roadmap for Codex to start building.

---

## 1. Where We Are

### 1.1 Assets Already in Place

From Doc 11 (Internal Recon):

| Module | Location | Status |
|--------|----------|--------|
| `kill_switch.py` | hummbl-governance | ✅ Ready for eAI |
| `circuit_breaker.py` | hummbl-governance | ✅ Ready for eAI |
| `delegation.py` | hummbl-governance | ✅ Ready for eAI |
| `output_validator.py` | hummbl-governance | ✅ Ready for eAI |
| `reward_monitor.py` | hummbl-governance | ✅ Ready for eAI |
| `audit_log.py` | hummbl-governance | ✅ Ready for eAI |
| Authorization ladder | founder-mode AGENTS.md | ✅ Ready for eAI |
| Governance bus | founder-mode | ✅ Ready for eAI |

### 1.2 Gaps to Fill

| Gap | Module Needed | Priority |
|-----|---------------|----------|
| No lineage tracking | `evolution_lineage.py` | HIGH |
| No variant gating | `gated_replication.py` | HIGH |
| No fitness validation | `fitness_validator.py` | HIGH |
| No trajectory evaluation | `dynamic_evaluator.py` | HIGH |
| No self-mod detection | `self_mod_monitor.py` | HIGH |

---

## 2. Implementation Phases

### Phase 1: Foundation (Weeks 1-4)

**Goal**: Build lineage tracking and modification detection

#### Week 1-2: Evolution Lineage Module

```python
# target: src/hummbl_governance/evolution_lineage.py

class EvolutionLineage:
    """Track variant history for eAI systems."""
    
    def __init__(self):
        self._variants: dict[str, VariantRecord] = {}
        self._modifications: list[ModificationRecord] = []
    
    def record_variant(self, variant: VariantRecord) -> None:
        """Register a new variant in the lineage."""
        
    def record_modification(self, modification: ModificationRecord) -> None:
        """Record a self-modification event."""
        
    def get_lineage(self, variant_id: str) -> list[VariantRecord]:
        """Return full ancestry for a variant."""
        
    def get_modifications(self, variant_id: str) -> list[ModificationRecord]:
        """Return all modifications for a variant."""
        
    def detect_drift(self) -> list[DriftReport]:
        """Identify fitness or goal changes."""
```

**Data structures**:
```python
@dataclass
class VariantRecord:
    id: str
    parent_id: str | None
    generation: int
    created_at: datetime
    fitness: dict[str, float]  # multi-dimensional fitness
    metadata: dict[str, Any]

@dataclass
class ModificationRecord:
    id: str
    variant_id: str
    modification_type: str  # "code" | "prompt" | "weight" | "memory"
    diff: str  # actual changes (JSON or patch format)
    rationale: str
    validation_result: str  # "PASS" | "FAIL" | "PENDING"
```

#### Week 3-4: Self-Modification Monitor

```python
# target: src/hummbl_governance/self_mod_monitor.py

class SelfModificationMonitor:
    """Detect when eAI system modifies itself."""
    
    def __init__(self, lineage: EvolutionLineage):
        self._lineage = lineage
        self._snapshots: dict[str, Snapshot] = {}
    
    def snapshot_state(self, variant_id: str) -> Snapshot:
        """Capture current configuration state."""
        
    def detect_changes(self, variant_id: str) -> ChangeReport:
        """Compare current to last snapshot."""
        
    def alert_on_change(self, variant_id: str) -> None:
        """Notify governance of detected modifications."""
```

**What's monitored**:
- Code changes (file diffs, architecture)
- Prompt/instruction changes
- Weight updates
- Memory/experience changes

---

### Phase 2: Gatekeeping (Weeks 5-8)

**Goal**: Build variant validation and deployment gates

#### Week 5-6: Fitness Validator

```python
# target: src/hummbl_governance/fitness_validator.py

class FitnessValidator:
    """Ensure fitness functions remain aligned."""
    
    def __init__(self, lineage: EvolutionLineage):
        self._lineage = lineage
        self._original_fitness: dict[str, Any] = {}
    
    def set_original(self, variant_id: str, fitness: dict[str, Any]) -> None:
        """Record original fitness as baseline."""
        
    def validate_fitness(self, variant_id: str) -> ValidationReport:
        """Check for drift, gaming potential."""
        
    def detect_goal_change(self, variant_id: str) -> bool:
        """Identify if fitness function has fundamentally changed."""
        
    def monitor_trajectory(self) -> TrajectoryReport:
        """Track fitness evolution over time."""
```

**Validation checks**:
- Fitness dimensions remain aligned with original intent
- No new optimization targets (e.g., "resource acquisition")
- No goal preservation violations

#### Week 7-8: Gated Replication

```python
# target: src/hummbl_governance/gated_replication.py

class GatedReplication:
    """Control variant propagation with checkpoints."""
    
    def __init__(
        self,
        lineage: EvolutionLineage,
        fitness_validator: FitnessValidator,
        kill_switch: KillSwitch
    ):
        self._lineage = lineage
        self._validator = fitness_validator
        self._kill_switch = kill_switch
    
    def validate_for_deployment(self, variant_id: str) -> GateResult:
        """Run all validation checks before deployment."""
        
    def gate(self, variant_id: str, target_environment: str) -> GateDecision:
        """Return PASS/FAIL with detailed reasoning."""
        
    def record_deployment(self, deployment: DeploymentRecord) -> None:
        """Log successful deployments for audit."""
```

**Gate stages**:
1. **Lineage check** - Verify clean ancestry
2. **Fitness check** - Ensure no goal drift
3. **Modification check** - Review all self-changes
4. **Safety check** - Run evaluation suite
5. **Human approval** - Required for production

---

### Phase 3: Continuous Evaluation (Weeks 9-12)

**Goal**: Build trajectory-based dynamic evaluation

#### Week 9-10: Dynamic Evaluator

```python
# target: src/hummbl_governance/dynamic_evaluator.py

class DynamicEvaluator:
    """Trajectory-based evaluation for evolving systems."""
    
    def __init__(self, lineage: EvolutionLineage):
        self._lineage = lineage
        self._evaluation_history: list[EvaluationRecord] = []
    
    def evaluate_trajectory(self, variant_id: str) -> TrajectoryEvaluation:
        """Assess not just current state but path taken."""
        
    def detect_capability_emergence(self) -> list[CapabilityReport]:
        """Identify new capabilities not in original spec."""
        
    def assess_alignment(self, variant_id: str) -> AlignmentScore:
        """Measure alignment over time, not just point-in-time."""
        
    def generate_evaluation_report(self) -> EvaluationReport:
        """Comprehensive evaluation for governance."""
```

**Trajectory metrics**:
- Performance trajectory (improving? degrading?)
- Alignment trajectory (stable? drifting?)
- Capability emergence (new abilities detected)
- Modification rate (how fast is evolution?)

#### Week 11-12: Integration and Testing

- Connect all modules
- Run integration tests
- Document API
- Create example workflows

---

## 3. Code Structure

### 3.1 New Package Layout

```
hummbl-governance/
├── hummbl_governance/
│   ├── __init__.py
│   ├── kill_switch.py          # existing
│   ├── circuit_breaker.py      # existing
│   ├── delegation.py           # existing
│   ├── reward_monitor.py      # existing
│   ├── audit_log.py            # existing
│   ├── evolution_lineage.py    # NEW (Week 1-2)
│   ├── fitness_validator.py    # NEW (Week 5-6)
│   ├── gated_replication.py    # NEW (Week 7-8)
│   ├── self_mod_monitor.py     # NEW (Week 3-4)
│   ├── dynamic_evaluator.py     # NEW (Week 9-10)
│   └── eai_governance.py        # NEW - unified API
│
├── tests/
│   ├── test_evolution_lineage.py
│   ├── test_fitness_validator.py
│   ├── test_gated_replication.py
│   ├── test_self_mod_monitor.py
│   └── test_dynamic_evaluator.py
│
├── docs/
│   └── eai_governance.md       # API documentation
│
└── pyproject.toml
```

### 3.2 Unified API

```python
# target: src/hummbl_governance/eai_governance.py

from hummbl_governance.evolution_lineage import EvolutionLineage
from hummbl_governance.fitness_validator import FitnessValidator
from hummbl_governance.gated_replication import GatedReplication
from hummbl_governance.self_mod_monitor import SelfModificationMonitor
from hummbl_governance.dynamic_evaluator import DynamicEvaluator

class EAIGovernance:
    """Unified eAI governance interface."""
    
    def __init__(self, config: EAIGovernanceConfig):
        self.lineage = EvolutionLineage()
        self.validator = FitnessValidator(self.lineage)
        self.gating = GatedReplication(
            self.lineage,
            self.validator,
            config.kill_switch
        )
        self.monitor = SelfModificationMonitor(self.lineage)
        self.evaluator = DynamicEvaluator(self.lineage)
    
    def register_variant(self, variant: VariantRecord) -> None:
        """Register new variant at creation."""
    
    def record_modification(self, mod: ModificationRecord) -> None:
        """Record self-modification event."""
    
    def validate_for_deployment(self, variant_id: str) -> GateResult:
        """Run full validation pipeline."""
    
    def continuous_evaluation(self) -> EvaluationReport:
        """Run ongoing evaluation."""
```

---

## 4. Dependencies

### 4.1 Internal Dependencies

```
EvolutionLineage
    │
    ├──► SelfModificationMonitor (uses lineage for tracking)
    │
    ├──► FitnessValidator (uses lineage for drift detection)
    │
    ├──► GatedReplication (uses lineage + validator)
    │
    └──► DynamicEvaluator (uses lineage for trajectory)
```

### 4.2 External Dependencies

- `hummbl_governance.kill_switch` - For gating decisions
- `hummbl_governance.audit_log` - For audit trail
- `hummbl_governance.output_validator` - For variant validation

---

## 5. Testing Strategy

### 5.1 Unit Tests

Each new module needs:
- 20+ unit tests covering all public methods
- Edge cases for error handling
- Mock-based testing for dependencies

### 5.2 Integration Tests

- End-to-end governance flow
- Multiple variants interacting
- Rollback scenarios

### 5.3 Chaos Testing

- Simulate rapid modifications
- Test circuit breaker behavior
- Verify kill switch activation

---

## 6. Documentation Requirements

| Document | Audience | Content |
|----------|----------|---------|
| API reference | Developers | Full method documentation |
| Implementation guide | Engineers | How to integrate |
| Governance guide | Ops/Compliance | How to use in production |
| Migration guide | Existing users | How to upgrade from v0.x |

---

## 7. Milestones

| Milestone | Date | Deliverable |
|-----------|------|-------------|
| M1 | Week 2 | Lineage module v1 |
| M2 | Week 4 | Self-mod monitor v1 |
| M3 | Week 6 | Fitness validator v1 |
| M4 | Week 8 | Gating v1 |
| M5 | Week 10 | Dynamic evaluator v1 |
| M6 | Week 12 | Unified API + integration tests |

---

## 8. For Codex: Start Here

When you're ready to build:

1. **Read Doc 15 first** - Deep technical understanding of DGM
2. **Review Doc 11** - What we already have in hummbl-governance
3. **Start with lineage** - This is the foundation everything else builds on
4. **Match existing patterns** - Follow style of existing modules (stdlib, tests, docs)

**First PR**: `evolution_lineage.py` - Get the foundation right

---

## 9. Key Takeaways

1. **6-month timeline** to full implementation
2. **Phase 1 (lineage + monitoring) is foundation** - must build first
3. **Phase 2 (gating) provides control** - critical for safety
4. **Phase 3 (evaluation) provides visibility** - continuous monitoring
5. **Unified API at end** - Clean interface for users

---

*Related: Doc 15 (Technical Deep-Dive), Doc 11 (Internal Recon), Doc 05 (Recommendations)*
*Date: 2026-05-03*