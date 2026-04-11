# Concordance Framework

**The open SDLC standard for measuring engineering practice maturity.**

50 protocols across 6 phases. Evidence-based. No surveys. No self-assessments. Free to adopt under CC BY 4.0.

## The problem

AI-accelerated development increases output velocity faster than governance practices can absorb. Code reviews get shallower. Architecture decisions go undocumented. Dependency management drifts. The practices that determine software quality — not the code itself — degrade first.

The Concordance Framework gives engineering teams a shared vocabulary and measurable standard for those practices.

## The standard

| Phase | Protocols |
|-------|-----------|
| Requirements | 8 protocols |
| Design | 6 protocols |
| Development | 11 protocols |
| Testing | 9 protocols |
| Release | 8 protocols |
| Operations | 8 protocols |

**Full reference:** [getconcordance.com/framework](https://getconcordance.com/framework)

## Machine-readable

```bash
curl https://getconcordance.com/api/framework/protocols
```

Returns all 50 protocols with descriptions, phase, data source, and `velocityGovernance` flags for the protocols that degrade fastest under AI acceleration.

## Velocity Governance

10 protocols carry elevated risk when development velocity increases due to AI tooling. Documented at [velocitygovernance.com](https://velocitygovernance.com) and flagged in the API response as `"velocityGovernance": true`.

```json
{
  "id": "3.2",
  "name": "PR Review Quality",
  "phase": "Development",
  "velocityGovernance": true,
  "velocityRisk": "high",
  "description": "Pull requests receive substantive, evidence-based review comments. Review depth degrades under AI-accelerated development as PR volume increases."
}
```

## Maturity levels

| Level | Label | Description |
|-------|-------|-------------|
| 1 | Reactive | No defined process. Ad hoc. Depends on heroics. |
| 2 | Emerging | Some practices exist but inconsistently applied. |
| 3 | Defined | Processes documented and followed. Professional baseline. |
| 4 | Managed | Measured and actively improved. Data-driven. |
| 5 | Optimizing | Continuous improvement embedded in culture. |

Level 3 (Defined) is the professional baseline. Most teams targeting SOC 2 or ISO 27001 should be at 3 or above across all protocols.

## Compliance mapping

The 50 protocols map to SOC 2 Trust Services Criteria and ISO 27001:2022 Annex A controls. See [getconcordance.com/compliance-mapping](https://getconcordance.com/compliance-mapping).

## Adopt it

The framework is licensed CC BY 4.0 — free to use, adapt, and share with attribution.

Add this to your engineering handbook:

```
Engineering practices at [COMPANY] are aligned to The Concordance Framework v1.0
(https://getconcordance.com/framework). All teams target a minimum maturity
level of 3 (Defined) across all 50 protocols.
```

## Scoring

Automated scoring is available via [Concordance](https://getconcordance.com). Scoring logic is proprietary. This framework is open.

## This repo

This repository is itself assessed against the Concordance Framework:

- `CODEOWNERS` — ownership defined
- `docs/decisions/` — architecture decisions recorded
- Branch protection on `main` — PRs required, no direct push

---

**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · **Published by** [Concordance Labs](https://getconcordance.com) · © 2026
