<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-04

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- SQLite
- None

## Decision Outcome

Chosen option: PostgreSQL 16, because Provisioned as the approved default database layer. The product rules out accounts, history and persistence, so the instance holds nothing.

## Consequences

An unused database adds cost and surface area with no data benefit, but it keeps the project aligned with the approved stack without committing to any stored data.
<!-- sdlc:auto:end adr -->