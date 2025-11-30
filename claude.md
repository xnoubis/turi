# Turi - Trust Protocol with HUMANITY Validation

## Project Overview

Turi implements a consent-based Trust Protocol with multiple validation domains, including a novel **HUMANITY** domain that functions as an "inverted Turing test" - an AI-administered assessment of whether an entity's public expression matches learned patterns of human behavior.

## Core Concepts

### Validation Domains
- **IDENTITY**: Verification of claimed identity
- **INTENT**: Assessment of stated purposes
- **HISTORY**: Track record and behavioral patterns
- **ALIGNMENT**: Value compatibility
- **CAPACITY**: Capability verification
- **REPUTATION**: Community standing
- **HUMANITY**: Statistical match to human expression patterns (new)

### HUMANITY Domain Philosophy
The HUMANITY domain produces a **shadow, not essence** - a model-contingent statistical signature, not a metaphysical verdict on personhood. Key principles:

1. **Consent-based**: Entity must explicitly opt in
2. **Public signals only**: No private/surveillance data
3. **Model-relative**: Results reflect training distribution bias
4. **Non-gating**: Low scores indicate model blind spots, not entity deficiency
5. **Diagnostic, not deterministic**: Reasoning precedes any classification

## HUMANITY Operational Criteria

Six feature dimensions, each scored 0-1 with confidence:

| Criterion | What It Detects |
|-----------|-----------------|
| `narrative_continuity` | Time-anchored autobiography with gaps, corrections, idiosyncrasies |
| `cognitive_style` | Human-typical reasoning with characteristic biases and errors |
| `affective_texture` | Asymmetric emotional salience, mixed feelings, context-sensitivity |
| `embodiment_markers` | References to fatigue, pain, hunger, aging, physical limits |
| `value_behavior_tension` | Acknowledged hypocrisy, guilt, care for specific others |
| `shadow_signals` | What entity refuses, disowns, or projects (negative-space indicators) |

## Architecture Guidance

### Preferred Language
Python 3.11+ with type hints throughout.

### Key Data Structures
```python
# Validation domain enum
class ValidationDomain(Enum):
    IDENTITY = "identity"
    INTENT = "intent"
    HISTORY = "history"
    ALIGNMENT = "alignment"
    CAPACITY = "capacity"
    REPUTATION = "reputation"
    HUMANITY = "humanity"

# HUMANITY assessment output
@dataclass
class HumanityAssessment:
    score: float  # 0-1 aggregate
    confidence: float  # 0-1
    boundary_position: Literal["inside_cluster", "edge", "outside_cluster"]
    feature_scores: dict[str, FeatureScore]
    diagnostic_reasoning: str
    epistemic_warnings: list[str]
```

### TrustCertificate Structure
Certificates include per-domain scores with full diagnostic transparency:
```json
{
  "certificate_id": "...",
  "entity_id": "...",
  "trust_level": "substantial",
  "domains_validated": ["identity", "intent", "humanity"],
  "domain_scores": {
    "humanity": {
      "score": 0.89,
      "confidence": 0.76,
      "classification": "human",
      "features_matched": [...],
      "noted_absences": [...],
      "epistemic_warning": "..."
    }
  }
}
```

## Critical Design Constraints

### Epistemic Caution Requirements
Every HUMANITY assessment MUST include warnings:
- This is statistical, model-contingent, not metaphysical
- Training data biases under-represent some genuine human expressions
- Low scores reflect model limitations, not entity worth
- Not suitable as basis for denying rights or personhood

### Avoiding Meta-Heuristic Folly
The HUMANITY domain must NOT:
- Become a gating mechanism for access or rights
- Reify a training-distribution cluster into "true humanness"
- Use hard labels that downstream systems can threshold on
- Weight heavily in trust_level computation

Instead, treat low similarity as:
- Signal for more human review
- Indication of model blind spots
- Potential frontier/novel expression worth attention

### Consent Protocol
```python
# Required before any HUMANITY assessment
consent = HumanityConsent(
    entity_id=entity_id,
    scope_acknowledged=True,  # User understands what's analyzed
    statistical_nature_acknowledged=True,  # Not metaphysical
    public_signals_only=True,
    revocable=True
)
```

## File Organization (Target)
```
turi/
├── src/
│   ├── domains/
│   │   ├── __init__.py
│   │   ├── base.py          # ValidationDomain base
│   │   ├── identity.py
│   │   ├── intent.py
│   │   ├── humanity.py      # HUMANITY domain implementation
│   │   └── ...
│   ├── protocol/
│   │   ├── trust_certificate.py
│   │   ├── consent.py
│   │   └── validation.py
│   ├── probes/
│   │   └── humanity_probe.py  # Interview/elicitation logic
│   └── models/
│       └── schemas.py
├── tests/
├── claude.md
└── README.md
```

## Testing Philosophy
- Unit tests for each feature extractor
- Integration tests for full HUMANITY assessment pipeline
- Edge case tests: scripted humans, sophisticated mimics, neurodivergent expression
- Bias audits: verify diverse human expressions aren't systematically misclassified

## Common Tasks

### Adding a new HUMANITY feature criterion
1. Define feature in `src/domains/humanity.py`
2. Implement extraction logic with scoring rubric
3. Add to feature aggregation with appropriate weight
4. Update diagnostic reasoning templates
5. Add test cases including edge cases

### Modifying trust certificate output
1. Update schema in `src/models/schemas.py`
2. Ensure backward compatibility
3. Update validation logic in `src/protocol/validation.py`
4. Add migration if needed for persisted certificates
