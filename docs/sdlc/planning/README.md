# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

The calculator performs basic arithmetic: addition, subtraction, multiplication, division, and percentage.

All calculation happens in the browser with no backend. Scientific functions (powers, roots, trigonometry, logarithms, parentheses) are explicitly out of scope at this MVP scope.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Users operate the calculator with both the on-screen keypad and a physical keyboard.

This is a responsive single-page web application usable on desktop and mobile browsers.

**Related:** US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

A running entry and result display that users can read and reset to zero at any time.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

Division by zero and invalid input sequences display a clear on-screen error state rather than crashing.

The user can clear from the error state and continue. Open assumption: errors are shown as a recoverable on-screen state.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

The calculator is a responsive single-page web application that adapts to desktop and mobile browsers.

Open assumption: responsive web app for desktop and mobile browsers supporting both on-screen and keyboard input.

**Related:** US-010

### EPIC-006 · approved · source: planning:EPIC-006

The calculator is an open public utility: no login, no user accounts, no stored data, and no payments.

All calculation runs in the browser with no backend data store, and no calculation history is saved. Open assumptions: single-user public tool with no login; no persistence; free to use with no payments. Saved calculation history is explicitly out of scope.

**Related:** US-011, US-012, US-013
<!-- sdlc:auto:end narrative -->
