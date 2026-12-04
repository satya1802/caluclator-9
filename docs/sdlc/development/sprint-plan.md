# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Build the core calculation engine, display, on-screen keypad, percentage, decimal support, and confirm no data is persisted

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Perform addition, subtraction, multiplication and division | 5 | frontend-agent | — |
| US-002 | Story | Calculate a percentage | 3 | frontend-agent | US-001 |
| US-003 | Story | Work with decimal numbers | 3 | frontend-agent | US-001 |
| US-004 | Story | Enter values and operators with the on-screen keypad | 5 | frontend-agent | US-001, US-006 |
| US-006 | Story | See the running entry and result | 3 | frontend-agent | US-001 |
| US-012 | Story | No saved history or persisted data | 1 | qa-agent | US-001 |

## Sprint 2: Sprint 2

Add keyboard input, clear/reset, error handling, responsive layout, public access deployment, and confirm free access

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-005 | Story | Enter values and operators with the physical keyboard | 3 | frontend-agent | US-004 |
| US-007 | Story | Clear and reset to zero | 2 | frontend-agent | US-006 |
| US-008 | Story | Handle division by zero | 3 | frontend-agent | US-001 |
| US-009 | Story | Handle invalid input sequences | 3 | frontend-agent | US-001 |
| US-010 | Story | Use the calculator on desktop and mobile | 5 | frontend-agent | US-004, US-006 |
| US-011 | Story | Access the calculator without logging in | 3 | devops-agent | US-004, US-006 |
| US-013 | Story | Free to use with no payments | 1 | qa-agent | US-011 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
