# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Core arithmetic operations: addition, subtraction, multiplication, division and percentage, all computed client-side with no backend.

Goal: deliver basic arithmetic (add, subtract, multiply, divide, percentage) entirely in the browser. Scientific functions (powers, roots, trigonometry, logarithms, parentheses) are explicitly out of scope for this MVP.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Support two parallel input methods: on-screen keypad and physical keyboard.

Goal: let users operate the calculator via tap/click on-screen buttons or via physical keyboard keys, as a responsive single-page web app usable on desktop and mobile browsers.

**Related:** US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Single display for running entry and result, with a clear/reset path back to zero.

Goal: provide one display that shows the current entry as it is built and the result once produced, plus a clear function that resets the calculator to its initial zero state from any point, including after an error or result.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

Graceful handling of division-by-zero and invalid input sequences via a recoverable on-screen error state.

Goal: ensure division by zero and invalid sequences (e.g. consecutive operators) surface a clear on-screen error state rather than crashing, and that clear dismisses the error and resets to 0. Noted as an open assumption: errors are shown as a recoverable on-screen state (not yet confirmed by development).

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

Responsive single-page layout that adapts to desktop and mobile screen sizes.

Goal: deliver the calculator as a single page that works without horizontal scrolling or full page reloads on both narrow mobile-width and wide desktop-width screens. Noted as an open assumption: responsive web app for desktop and mobile supporting both on-screen and keyboard input.

**Related:** US-010

### EPIC-006 · approved · source: planning:EPIC-006

Public, anonymous, stateless and free-to-use utility with no login, no stored history, and no payments.

Goal: operate as an open public tool -- no login or accounts, no backend data store, no saved calculation history, and no payment or subscription barrier. Open assumptions recorded: single-user public tool with no login; no persistence; free to use with no payments; saved calculation history explicitly out of scope.

**Related:** US-011, US-012, US-013

### SPRINT-1 · approved · source: planning:Sprint 1

Sprint 1 goal: build the core calculation engine, display, on-screen keypad, percentage, decimal support, and confirm no data is persisted.

Plan v1, approved. Capacity 20 points. Items: EPIC-001 Core Arithmetic Operations (epic, unassigned); US-001 Perform addition/subtraction/multiplication/division (5 pts, frontend-agent); US-002 Calculate a percentage (3 pts, frontend-agent); US-003 Work with decimal numbers (3 pts, frontend-agent); EPIC-002 Input Methods (epic, unassigned); US-004 Enter values with the on-screen keypad (5 pts, frontend-agent); EPIC-003 Display, Clear and Reset (epic, unassigned); US-006 See the running entry and result (3 pts, frontend-agent); US-012 No saved history or persisted data (1 pt, qa-agent). Points sum to the 20-point capacity.

**Related:** EPIC-001, US-001, US-002, US-003, EPIC-002, US-004, EPIC-003, US-006, US-012

### SPRINT-2 · approved · source: planning:Sprint 2

Sprint 2 goal: add keyboard input, clear/reset, error handling, responsive layout, public access deployment, and confirm free access.

Plan v1, approved. Capacity 20 points. Items: US-005 Enter values with the physical keyboard (3 pts, frontend-agent); US-007 Clear and reset to zero (2 pts, frontend-agent); EPIC-004 Error Handling and Recovery (epic, unassigned); US-008 Handle division by zero (3 pts, frontend-agent); US-009 Handle invalid input sequences (3 pts, frontend-agent); EPIC-005 Responsive Single-Page Layout (epic, unassigned); US-010 Use the calculator on desktop and mobile (5 pts, frontend-agent); US-011 Access the calculator without logging in (3 pts, devops-agent); US-013 Free to use with no payments (1 pt, qa-agent). Points sum to the 20-point capacity.

**Related:** US-005, US-007, EPIC-004, US-008, US-009, EPIC-005, US-010, US-011, US-013
<!-- sdlc:auto:end narrative -->
