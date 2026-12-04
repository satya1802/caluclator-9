<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-04

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Vercel
- Netlify

## Decision Outcome

Chosen option: AWS, because Hosts the single-page app behind a public URL and scales to any number of anonymous desktop and mobile visitors with no per-user management, which is all this static tool needs (NFR-006).

## Consequences

AWS involves more setup than a one-click static host, but it is the approved default and comfortably covers edge-cached static delivery.
<!-- sdlc:auto:end adr -->