# ADR-002: Publish Machine-Readable Framework API

**Date:** 2026-03-22
**Status:** Accepted
**Authors:** Concordance Labs

## Context

The framework is published as a human-readable web page. AI agents and workflow tools need structured data to consume standards programmatically. gstack and similar tools need a data source to ground engineering review skills against external standards.

## Decision

Publish a public, unauthenticated JSON API at:
```
https://getconcordance.com/api/framework/standards
```

Returns all 50 standards with id, name, phase, description, velocityGovernance flag, velocityRisk, and deep links. CORS open (*). Cache-Control 1 hour.

## Rationale

1. Agents are primary consumers — they need JSON, not HTML.
2. No proprietary data exposed — only what is already public on the website.
3. Enables ecosystem integrations without Concordance building them.
4. Self-documenting response includes license and source URLs.

## Consequences

- Any agent or tool can fetch the framework at runtime
- Zero friction adoption — no authentication required
- Version field enables future breaking change management
