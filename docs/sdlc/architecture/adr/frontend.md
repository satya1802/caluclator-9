<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-04

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because The only layer doing real work: a responsive single-page app whose display updates live as the user taps on-screen buttons or types on the keyboard, with no page reloads. React 19 handles the keypad, keyboard event handling, live display and recoverable error state cleanly as component state.

## Consequences

React is heavier than a hand-written vanilla-JS calculator, but it is the approved default and gives a maintainable, testable component structure for the small UI.
<!-- sdlc:auto:end adr -->