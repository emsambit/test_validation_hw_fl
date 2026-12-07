# Validation specification v0.1 (draft — not approved)

## Scope
Generic hardware verification framework. The design under test is supplied by the owner as a pinned repository commit; no design files or operational capabilities are assumed or validated here.

## Normative rules
- GOV-001: Every required test SHALL reference an approved requirement and acceptance criterion.
- GOV-002: Every result SHALL identify source commit, specification revision, method and evidence.
- GOV-003: Missing mandatory evidence SHALL block the relevant release gate.
- GOV-004: No unresolved critical/major finding SHALL be accepted for fabrication.
- GOV-005: Only an authorized qualified human SHALL approve release and exceptions; agent recommendations are not sign-off.
- GOV-006: Revision changes SHALL invalidate affected evidence pending regression.
- GOV-007: Public repository SHALL contain only authorized non-confidential content.
- GOV-008: Physical results SHALL never be inferred from simulation.

## Product requirement register (owner to populate before validation)
| ID | SHALL statement | Limit / units | Conditions | Source | Method | Gate | Approval |
|---|---|---|---|---|---|---|---|
| PROD-TBD | TBD | TBD | TBD | TBD | TBD | TBD | Pending |

Use applicable supplier specifications and approved standards editions; do not invent numeric acceptance limits. Record conflicts and unresolved TBDs as blockers. Gates: G0 requirements baseline; G1 design review (01–12); G2 manufacturing readiness (13–18, 21–22); G3 post-fabrication (19); G4 integration evidence (20). Gate 18 aggregates G0–G2 and does not require later physical evidence unless the approved specification requires it before fabrication.
