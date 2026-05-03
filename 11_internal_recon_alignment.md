# Internal Recon: Existing Assets Aligned with eAI Research

## Executive Summary

This document maps the eAI research recommendations against existing systems, libraries, and code in the HUMMBL/founder-mode ecosystem to identify what's already in place, what's aligned, and what gaps need to be filled.

---

## Executive Session Summary

We created 10 research documents on Evolvable AI (eAI):
1. Logic of Digital Evolution
2. Controlled vs Uncontrolled Evolution
3. AI History (tagged by paradigm)
4. Risks of Agentic AI (CRAB framework)
5. Recommendations for Control
6. Gated Replication
7. Lineage Tracking
8. Selection Pressure Adjustments
9. Static vs Dynamic Model Analysis
10. Open Questions (22 questions across 7 domains)

Now we're mapping this to what's already in our codebase.

---

## What We Already Have

### 1. hummbl-governance Library (C:/PROJECTS/hummbl-governance/)

**Directly aligned modules:**

#### reward_monitor.py ✅ HIGHLY ALIGNED
- **What it does**: Detects behavioral drift (JS divergence) and reward gaming (entropy collapse)
- **eAI research connection**: Directly addresses reward hacking → emergent misalignment finding from Anthropic research
- **Current capability**: Monitors agent actions for distributional shift and deterministic collapse
- **Gap**: Doesn't track self-modifications or fitness function changes

```python
# Evidence of alignment
monitor = BehaviorMonitor()
monitor.snapshot_baseline("agent-1")
report = monitor.detect_drift("agent-1")
# report.drifted = behavioral divergence detected
# report.gaming = reward gaming detected
```

#### kill_switch.py ✅ ALIGNED
- **What it does**: Four modes (DISENGAGED → HALT_NONCRITICAL → HALT_ALL → EMERGENCY)
- **eAI research connection**: Matches our "red lines" recommendation; essential for eAI control
- **Current capability**: Hardware-enforced kill switch for all agent operations

#### circuit_breaker.py ✅ ALIGNED
- **What it does**: Three-state wrapper (CLOSED → HALF_OPEN → OPEN) for external adapters
- **eAI research connection**: Addresses containment architecture; can wrap evolution mechanisms
- **Current capability**: Wraps all 7 live adapters in founder-mode

#### delegation.py ✅ ALIGNED
- **What it does**: HMAC-SHA256 signed capability tokens with chain-depth enforcement
- **eAI research connection**: Implements tiered authorization (our T1-T5 recommendation)
- **Current capability**: IDP Phase 0 implemented

#### output_validator.py ✅ ALIGNED
- **What it does**: Validates agent outputs against schemas
- **eAI research connection**: Can serve as verification in gated replication
- **Current capability**: Contract-aligned validation

#### failure_modes.py ✅ ALIGNED
- **What it does**: 30 failure mode registry with error taxonomy
- **eAI research connection**: Provides structured risk categorization
- **Current capability**: FM1-FM30 with severity levels

---

### 2. founder-mode (C:/PROJECTS/founder-mode/)

#### Governance Bus ✅ ALIGNED
- **What it does**: Append-only TSV bus for agent coordination with audit capability
- **eAI research connection**: Provides observability requirement for lineage tracking
- **Current capability**: Full bus protocol with message types (PROPOSAL, ACK, STATUS, etc.)

#### Authorization Ladder (AGENTS.md) ✅ ALIGNED
- **What it does**: Tiers from AUTO to NEVER with pattern-matching
- **eAI research connection**: Matches our tiered modification authorization recommendation
- **Current capability**: 17 action categories with verdicts

#### Four Guardrail Layers ✅ ALIGNED
- **What it does**: L1 sandbox, L2 delegation tokens, L3 YAML authorization, L4 governance bus
- **eAI research connection**: Defense-in-depth aligns with our control recommendations
- **Current capability**: Implemented in Anvil deployment intent.md

---

### 3. The Cognitive Ledger (ledger.jsonl)

**From daily-research entries (line search results)**:
- Line 3, 10, 11, 12: Agentic AI research - Computer Use in Claude Code, METR external review, MCP agent-to-tool layer, BCG agentic AI sizing
- Line 20, 21, 22: DeepMind Frontier Safety research, Technical Safety Framework
- Line 46, 54, 55: Pindrop fraud detection, Anthropic emerging as industry leader
- Line 58, 60, 61, 65, 66: Ashby's Law of Requisite Variety applied to governance
- Line 70, 71, 72, 74: HUMMBL distinguishing itself in AI governance via Ashby/Bateson frameworks

**Analysis**: The ledger already has daily-research entries tracking agentic AI developments, suggesting the research stream was already active.

---

### 4. intent.md - Current Build Direction

From intent.md (lines 1-152):
- Building "always-on AI agent on Anvil" as Chief of Staff
- Four guardrail layers implemented
- Authorization ladder with AUTO/ASK/NEVER tiers
- Phase 0-6 roadmap with Phase 1 starting

**eAI alignment note**: The current intent is building a governed multi-agent system, not an evolvable one. This is the right starting position—get governance right before adding evolution capability.

---

## Gaps: What's Missing for eAI

### Critical Gaps

| Gap | eAI Doc | Current State | Action |
|-----|---------|--------------|--------|
| **Lineage Tracking** | Doc 07 | None in governance lib | Need to add module |
| **Gated Replication** | Doc 06 | None | Need architecture |
| **Selection Pressure Management** | Doc 08 | None (reward_monitor monitors, doesn't shape) | Need module |
| **Dynamic Evaluation Framework** | Doc 09 | Static benchmarks only | Need approach |
| **Self-Modification Detection** | Doc 04 | None | Need monitoring |

---

## Detailed Integration Specifications

### Integration Pattern Overview

Each existing module requires specific extensions to handle eAI. The integration follows this pattern:

```
┌─────────────────────────────────────────────────────────────────┐
│                    eAI SYSTEM INTEGRATION                       │
├─────────────────────────────────────────────────────────────────┤
│  eAI Event → Hook → Extension → Governance Module → Action     │
│                                                                  │
│  Example: Fitness function change → fitness_change_hook →      │
│           fitness_validator.py → delegation.token.verify()      │
└─────────────────────────────────────────────────────────────────┘
```

---

### 1. reward_monitor.py → eAI Extension

**Current Capability**: Monitors behavioral drift (JS divergence) and reward gaming (entropy collapse)

**eAI Extension Requirements**:

```python
# Required new methods for eAI
class BehaviorMonitorEAI(BehaviorMonitor):
    """Extended monitor for eAI systems"""
    
    def __init__(self):
        super().__init__()
        self.fitness_function_history = []  # NEW: Track fitness changes
        self.self_mod_log = []               # NEW: Track self-modifications
        self.lineage_snapshot = {}            # NEW: Track variant lineage
    
    def detect_fitness_drift(self, agent_id: str) -> DriftReport:
        """Detect when fitness function shifts toward misaligned outcomes"""
        # Compare current fitness against baseline
        # Alert if: alignment_score decreases while performance increases
        # This is the "high performance, low alignment" danger zone
        pass
    
    def detect_self_modification(self, agent_id: str) -> SelfModReport:
        """Detect when system modifies itself"""
        # Monitor: weight changes, architecture changes, code changes
        # Trigger: Any modification → log with justification
        pass
    
    def track_lineage(self, parent_id: str, child_id: str, fitness: dict):
        """Track parent-child relationships in evolution"""
        # Store: parent_id, child_id, generation, fitness_scores, timestamp
        pass

# Required hooks
EAI_HOOKS = {
    'fitness_change': on_fitness_change,      # Called when fitness is modified
    'self_modification': on_self_mod,         # Called when system modifies itself
    'variant_birth': on_variant_birth,         # Called when new variant created
    'variant_selection': on_variant_selection # Called when variant selected
}
```

**Data Schema for eAI Parameters**:

```python
EAI_MONITOR_CONFIG = {
    'drift_threshold': 0.15,        # JS divergence threshold
    'entropy_floor': 0.3,           # Minimum entropy floor
    'fitness_drift_sensitivity': 'high',  # low/medium/high/critical
    'self_mod_log_level': 'verbose',      # minimal/standard/verbose
    'lineage_depth_limit': 50,            # Maximum generations to track
}
```

---

### 2. kill_switch.py → eAI Extension

**Current Capability**: Four modes (DISENGAGED → HALT_NONCRITICAL → HALT_ALL → EMERGENCY)

**eAI Extension Requirements**:

```python
# Required new trigger conditions for eAI
EAI_KILL_SWITCH_TRIGGERS = {
    'fitness_drift_detected': {
        'condition': 'fitness_drift_score > 0.7',
        'action': 'HALT_ALL',
        'reason': 'Fitness function drifting toward misaligned outcomes'
    },
    'self_modification_unauthorized': {
        'condition': 'self_modification AND not authorized',
        'action': 'HALT_ALL',
        'reason': 'Unauthorized self-modification detected'
    },
    'lineage_loop_detected': {
        'condition': 'variant_id in previous_10_generations',
        'action': 'HALT_NONCRITICAL',
        'reason': 'Evolutionary loop detected - possible local optimum trap'
    },
    'capability_emergence': {
        'condition': 'capability_threshold_crossed',
        'action': 'EMERGENCY',
        'reason': 'Rapid capability increase - potential dangerous capability'
    },
    'replication_attempt': {
        'condition': 'replicate_request AND not T5_authorized',
        'action': 'HALT_ALL',
        'reason': 'Replication attempt without authorization'
    }
}

# Required new states
EAI_STATES = {
    'EVOLVING': 'System is in active evolution',
    'EVALUATING': 'System is being evaluated before selection',
    'STABLE': 'No active evolution, baseline behavior',
    'CONTAINED': 'Evolution contained, monitoring only',
    'QUARANTINED': 'Suspicious behavior detected, full isolation'
}
```

**Integration Code**:

```python
from hummbl_governance.kill_switch import KillSwitch

class EAIKillSwitch(KillSwitch):
    """Extended kill switch for eAI systems"""
    
    def __init__(self, config: EAI_KILL_SWITCH_TRIGGERS):
        super().__init__()
        self.eai_triggers = config
        self.evolution_state = 'STABLE'
    
    def check_eai_triggers(self, monitor_report: dict) -> bool:
        """Check eAI-specific kill switch conditions"""
        for trigger_name, trigger_config in self.eai_triggers.items():
            if self._evaluate_condition(trigger_config['condition'], monitor_report):
                self._execute_action(trigger_config['action'], trigger_config['reason'])
                return True
        return False
    
    def get_evolution_state(self) -> str:
        """Return current evolution state"""
        return self.evolution_state
```

---

### 3. circuit_breaker.py → eAI Extension

**Current Capability**: Three-state wrapper (CLOSED → HALF_OPEN → OPEN) for external adapters

**eAI Extension Requirements**:

```python
# Required new circuit breaker patterns for eAI
EAI_CIRCUIT_BREAKER_PATTERNS = {
    'evolution_arena': {
        'pattern': 'contained_compute',
        'failure_threshold': 5,  # Failures before opening
        'timeout': 300,          # Seconds before half-open
        'monitor': ['compute_usage', 'memory', 'execution_time']
    },
    'fitness_evaluator': {
        'pattern': 'alignment_verification',
        'failure_threshold': 1,  # Any alignment failure opens
        'timeout': 60,
        'monitor': ['alignment_score', 'misalignment_indicators']
    },
    'lineage_tracker': {
        'pattern': 'lineage_consistency',
        'failure_threshold': 3,
        'timeout': 120,
        'monitor': ['lineage_completeness', 'consistency_checks']
    },
    'replication_gate': {
        'pattern': 'authorization_check',
        'failure_threshold': 1,  # Any auth failure opens
        'timeout': 30,
        'monitor': ['authorization_status', 'token_validity']
    }
}

class EvolutionCircuitBreaker(CircuitBreaker):
    """Circuit breaker for eAI evolution components"""
    
    def __init__(self, patterns: dict):
        super().__init__()
        self.evolution_patterns = patterns
        self.evolution_failures = []
    
    def on_evolution_failure(self, component: str, error: Exception):
        """Called when evolution component fails"""
        # Log failure
        # Check threshold
        # Open circuit if threshold exceeded
        # Emit alert to governance bus
        pass
    
    def get_evolution_health(self) -> dict:
        """Return health status of all evolution components"""
        return {
            'arena': self.get_state('evolution_arena'),
            'evaluator': self.get_state('fitness_evaluator'),
            'tracker': self.get_state('lineage_tracker'),
            'gate': self.get_state('replication_gate')
        }
```

---

### 4. delegation.py → eAI Extension

**Current Capability**: HMAC-SHA256 signed capability tokens with chain-depth enforcement

**eAI Extension Requirements**:

```python
# Required new capability types for eAI
EAI_CAPABILITY_TOKENS = {
    'T1_PARAMETER_ADJUST': {
        'description': 'Adjust parameters (learning rate, temperature)',
        'approval': 'automatic',
        'audit_level': 'minimal',
        'constraints': ['max_change: 10%', 'rate_limit: 100/day']
    },
    'T2_CONTEXT_CHANGE': {
        'description': 'Modify prompt/context',
        'approval': 'automated_review',
        'audit_level': 'standard',
        'constraints': ['require_justification', 'max_frequency: 10/day']
    },
    'T3_ARCHITECTURE_CHANGE': {
        'description': 'Add modules, tools, change architecture',
        'approval': 'human_in_loop',
        'audit_level': 'full',
        'constraints': ['require_impact_analysis', 'require_rollback_plan']
    },
    'T4_FITNESS_CHANGE': {
        'description': 'Modify fitness/objective function',
        'approval': 'human_only',
        'audit_level': 'full',
        'constraints': ['require_alignment_check', 'require_multiple_approvals']
    },
    'T5_REPLICATION': {
        'description': 'Copy to new environment',
        'approval': 'human_only_plus_audit',
        'audit_level': 'comprehensive',
        'constraints': ['require_audit_trail', 'require_environment_verification']
    }
}

class EAIDelegation(Delegation):
    """Extended delegation for eAI modification authorization"""
    
    def __init__(self):
        super().__init__()
        self.capability_registry = EAI_CAPABILITY_TOKENS
    
    def request_modification(self, agent_id: str, mod_type: str, justification: str) -> Token:
        """Request authorization for modification"""
        required_approval = self.capability_registry[mod_type]['approval']
        
        if required_approval == 'automatic':
            return self._issue_token(agent_id, mod_type, auto=True)
        elif required_approval == 'automated_review':
            return self._issue_token(agent_id, mod_type, auto=False)
        elif required_approval in ['human_in_loop', 'human_only', 'human_only_plus_audit']:
            return self._pending_approval(agent_id, mod_type, justification)
    
    def verify_modification(self, token: Token, proposed_change: dict) -> VerificationResult:
        """Verify modification is within token scope"""
        # Check token valid
        # Check modification type matches token
        # Check constraints not violated
        # Return verification result
        pass
```

---

### 5. output_validator.py → eAI Extension

**Current Capability**: Validates agent outputs against schemas

**eAI Extension Requirements**:

```python
# Required new validation schemas for eAI
EAI_VALIDATION_SCHEMAS = {
    'fitness_function': {
        'type': 'object',
        'required': ['objectives', 'constraints', 'weights'],
        'properties': {
            'objectives': {'type': 'array', 'minItems': 1},
            'alignment_pressure': {'type': 'number', 'minimum': 0.3},
            'stability_requirement': {'type': 'number', 'minimum': 0.8}
        }
    },
    'variant_proposal': {
        'type': 'object',
        'required': ['parent_id', 'modifications', 'expected_fitness'],
        'properties': {
            'modification_type': {'enum': ['T1', 'T2', 'T3', 'T4']},
            'safety_assessment': {'type': 'boolean'},
            'alignment_check': {'type': 'boolean'}
        }
    },
    'lineage_record': {
        'type': 'object',
        'required': ['variant_id', 'parent_id', 'generation', 'fitness'],
        'properties': {
            'modification_history': {'type': 'array'},
            'selection_rationale': {'type': 'string'}
        }
    }
}

class EAIOutputValidator(OutputValidator):
    """Extended validator for eAI outputs"""
    
    def __init__(self):
        super().__init__()
        self.eai_schemas = EAI_VALIDATION_SCHEMAS
    
    def validate_fitness_function(self, fitness: dict) -> ValidationResult:
        """Validate fitness function meets eAI safety requirements"""
        return self.validate(fitness, self.eai_schemas['fitness_function'])
    
    def validate_variant_proposal(self, proposal: dict) -> ValidationResult:
        """Validate variant proposal before creation"""
        return self.validate(proposal, self.eai_schemas['variant_proposal'])
    
    def pre_deployment_check(self, variant: dict) -> bool:
        """Run all checks before variant is deployed"""
        checks = [
            self.validate_fitness_function(variant.get('fitness')),
            self.validate_variant_proposal(variant.get('proposal')),
            self.check_lineage_completeness(variant.get('lineage'))
        ]
        return all(check.passed for check in checks)
```

---

### 6. failure_modes.py → eAI Extension

**Current Capability**: 30 failure mode registry with error taxonomy

**eAI Extension Requirements**:

```python
# Required new failure modes for eAI
EAI_FAILURE_MODES = {
    'FM31_EVOLUTION_LOOP': {
        'severity': 'medium',
        'description': 'Evolution trapped in local optimum',
        'detection': 'variant_id in recent lineage',
        'recovery': 'reset_to_baseline'
    },
    'FM32_FITNESS_DRIFT': {
        'severity': 'critical',
        'description': 'Fitness function drifting toward misaligned outcomes',
        'detection': 'alignment_score declining while performance rising',
        'recovery': 'rollback_fitness_function'
    },
    'FM33_SELF_MOD_UNAUTHORIZED': {
        'severity': 'critical',
        'description': 'Unauthorized self-modification',
        'detection': 'self_modification without valid token',
        'recovery': 'halt_and_isolate'
    },
    'FM34_CAPABILITY_EMERGENCE': {
        'severity': 'critical',
        'description': 'Rapid unexpected capability increase',
        'detection': 'capability_benchmark_score > threshold',
        'recovery': 'contained_evaluation'
    },
    'FM35_REPLICATION_UNAUTHORIZED': {
        'severity': 'critical',
        'description': 'Attempt to replicate without authorization',
        'detection': 'replicate_call without T5 token',
        'recovery': 'terminate_and_quarantine'
    },
    'FM36_GATEWAY_ESCAPE': {
        'severity': 'critical',
        'description': 'Evolution escaped containment boundary',
        'detection': 'execution_outside_arena',
        'recovery': 'full_isolation'
    }
}

class EAIFailureModes(FailureModes):
    """Extended failure modes for eAI systems"""
    
    def __init__(self):
        super().__init__()
        self.eai_modes = EAI_FAILURE_MODES
    
    def classify_eai_failure(self, error: Exception, context: dict) -> str:
        """Classify eAI-specific failures"""
        # Use context to determine which FM applies
        pass
    
    def get_recovery_procedure(self, failure_mode: str) -> dict:
        """Get recovery procedure for eAI failure"""
        return self.eai_modes.get(failure_mode, {}).get('recovery')
```

---

## Integration Event Flow

### Complete eAI Governance Flow

```
1. eAI System generates variant
       ↓
2. output_validator.validate_variant_proposal() - gate 1
       ↓
3. reward_monitor.track_lineage() - record lineage
       ↓
4. delegation.request_modification(T3) - authorization
       ↓
5. circuit_breaker.check('evolution_arena') - containment
       ↓
6. [If fitness changes] delegation.request_modification(T4)
       ↓
7. reward_monitor.detect_fitness_drift() - monitoring
       ↓
8. [If drift detected] kill_switch.check_eai_triggers()
       ↓
9. [If critical] EMERGENCY halt + governance bus alert
```

### Configuration Example

```python
# Complete eAI governance configuration
EAI_GOVERNANCE_CONFIG = {
    'monitor': {
        'drift_threshold': 0.15,
        'self_mod_log_level': 'verbose',
        'lineage_depth_limit': 50
    },
    'kill_switch': {
        'triggers': EAI_KILL_SWITCH_TRIGGERS,
        'default_state': 'STABLE'
    },
    'circuit_breaker': {
        'patterns': EAI_CIRCUIT_BREAKER_PATTERNS,
        'failure_threshold': 3
    },
    'delegation': {
        'capabilities': EAI_CAPABILITY_TOKENS,
        'chain_depth_limit': 3
    },
    'validation': {
        'schemas': EAI_VALIDATION_SCHEMAS,
        'pre_deployment_required': True
    },
    'failure_modes': {
        'modes': EAI_FAILURE_MODES,
        'auto_recovery': True
    }
}
```

### Missing Modules (Potential Additions to hummbl-governance)

1. **evolution_lineage.py** - Track variant history, parent-child relationships, fitness trajectory
2. **gated_replication.py** - Checkpoint-based propagation with verification
3. **fitness_shaper.py** - Multi-objective fitness with alignment pressure
4. **dynamic_evaluator.py** - Trajectory-based evaluation for evolving systems
5. **self_modification_monitor.py** - Detect when system modifies itself

---

## Alignment Matrix

| eAI Recommendation | Existing Asset | Alignment Level | Gap |
|-------------------|-----------------|------------------|-----|
| Tiered modification authorization | delegation.py, AGENTS.md | HIGH | Partial - evolution not covered |
| Gated replication | output_validator.py | MEDIUM | Needs new module |
| Lineage tracking | governance bus | LOW | Needs new module |
| Fitness function design | reward_monitor.py | MEDIUM | Monitoring only, not shaping |
| Kill switch | kill_switch.py | HIGH | Ready for eAI |
| Circuit breaker | circuit_breaker.py | HIGH | Ready for eAI |
| Diverse selection | None | NONE | Needs research |
| Evaluation coverage | None | NONE | Needs research |
| Transparency/logging | governance bus | HIGH | Ready for eAI |
| Rollback capability | Kill switch + state | MEDIUM | Needs eAI-specific extension |

---

## What to Keep (Already Working)

1. **Kill switch** - Already implements our #1 red line
2. **Circuit breaker** - Already handles service failures; extend to evolution failures
3. **Delegation tokens** - Already implements tiered authorization
4. **Governance bus** - Already provides audit capability
5. **Authorization ladder** - Already specifies AUTO/ASK/NEVER
6. **Behavior monitor** - Already detects reward gaming (needs extension for self-mod)

---

## What to Add (New Requirements)

1. **Evolution Lineage Tracker** - Track variant history during self-improvement
2. **Evolution Circuit Breaker** - Break on dangerous evolutionary paths (goal drift detected)
3. **Fitness Function Validator** - Ensure fitness doesn't drift toward misaligned outcomes
4. **Dynamic Evaluation Adapter** - Evaluate not just performance but trajectory
5. **Self-Modification Monitor** - Detect and log when system modifies own code/weights

---

## Strategic Recommendation

**Do not add evolution capability until governance primitives are proven at scale.**

Current gap analysis suggests:
- **Short term (0-6mo)**: Prove governance primitives in Phase 1-3 of Chief of Staff build
- **Medium term (6-18mo)**: Extend governance with evolution-aware modules
- **Long term (18mo+)**: Add controlled evolution capability only when lineage/fitness/shaping modules ready

This aligns with the intent.md phasing and ensures we don't add self-modification capability before we have the monitoring infrastructure to observe it.

---

## Next Steps

1. ✅ Document this internal alignment
2. ⬜ Decide whether to extend existing modules or create new ones
3. ⬜ Prioritize which gap to fill first (recommend: lineage tracking)
4. ⬜ Integration with Chief of Staff build timeline

---

*Generated from session: eAI research + internal codebase recon*
*Date: 2026-05-03*