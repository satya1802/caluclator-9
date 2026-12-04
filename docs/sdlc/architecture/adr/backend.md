<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-04

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Flask
- Express

## Decision Outcome

Chosen option: FastAPI 0.115, because Serves the built static SPA and a health endpoint only. Nothing described requires server-side processing or storage, so FastAPI sits idle beyond static serving.

## Consequences

Running a backend for a purely client-side tool is more than strictly needed, but it is the approved default and provides a valid, deployable project shape.
<!-- sdlc:auto:end adr -->