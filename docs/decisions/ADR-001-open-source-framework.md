# ADR-001: Open Source the Concordance Framework under CC BY 4.0

**Date:** 2026-03-22
**Status:** Accepted
**Authors:** Concordance Labs

## Context

Concordance scores engineering teams against 50 SDLC standards. The scoring engine and assessment logic are proprietary. The framework itself — the 50 standards, their definitions, maturity levels, and phase structure — is a vocabulary and a standard, not a product. Standards derive their value from adoption, not exclusivity.

## Decision

Open source the Concordance Framework under CC BY 4.0.

Publish: all 50 standards, phase structure, Velocity Governance flags, machine-readable JSON API.

Keep proprietary: scoring engine, evidence weighting logic, compliance mappings, assessment data.

## Rationale

1. Standards need adoption to have authority. A framework only two teams use is not a standard.
2. The scoring is the product, not the framework. Competitors can read the standards but cannot replicate the scoring engine.
3. Alignment with SBIR thesis. An open CC BY 4.0 framework can be cited in government-funded research. A proprietary one cannot.
4. Velocity Governance needs community adoption to become the industry reference for AI-accelerated development governance.

## Consequences

- Any team can adopt without procurement
- Framework becomes citeable in academic and government contexts
- Concordance Labs becomes the author and maintainer of a community standard
- Attribution requirement keeps Concordance Labs visible in all downstream uses
