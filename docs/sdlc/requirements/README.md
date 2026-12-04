# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECHSTACK · approved · source: requirements:tech-stack

Technology stack approved by the product owner; only one layer (frontend) does real work.

- Backend: FastAPI 0.115 -- platform default only; the calculator needs no server, nothing is saved or sent anywhere, so FastAPI will serve the static app and otherwise sit idle.
- Cloud: AWS -- platform default; hosts the single-page app behind a URL, reachable by desktop/mobile browsers, scales to anonymous visitors with no management needed.
- Database: PostgreSQL 16 -- required-default layer only; holds no data since history/accounts/persistence are explicitly ruled out; left unused.
- Frontend: React 19 -- the only layer doing real work; builds the responsive single-page app with on-screen buttons, keyboard input, a live display, and a recoverable error state (e.g. after divide-by-zero), updating without page reloads.

### REQ-SERVICES · approved · source: requirements:tech-stack

No distinct backend services are required beyond static hosting.

- AWS provides static hosting/reachability for the single-page app only.
- FastAPI and PostgreSQL are named as platform defaults to keep the project shape valid but have no processing or storage responsibilities -- all calculation logic runs client-side in the browser.

**Related:** REQ-TECHSTACK

### REQ-SCOPE · approved · source: requirements:scope

Defines what is in and out of scope for this lightweight delivery (requirements version 1).

In scope: add, subtract, multiply, divide; percentage calculation; on-screen keypad input; physical keyboard input; clear/reset to zero; running entry and result display; division-by-zero error state with clear-to-continue; invalid-input error state with clear-to-continue; responsive single-page layout for desktop and mobile; open public access with no login or accounts; no saved history (browser-only); free to use with no payments or subscriptions.
Out of scope -- not to be designed or built: scientific functions (powers, roots, trigonometry, logarithms, parentheses); saved calculation history.

### REQ-FEAT-OPENING · approved · source: requirements:feature:Opening the calculator

Covers immediate, free, account-free access with no persisted history.

- Open without signing in: usable the moment the page loads, no login/sign-up/account prompt, no personal details requested.
- Free to use: all functions available free of charge, no payment/billing/subscription prompt at any point.
- No saved history: calculations run only in the browser and nothing is stored; reloading or revisiting the page shows no previous history and starts fresh at zero.

### REQ-FEAT-ENTERING · approved · source: requirements:feature:Entering numbers

Covers the two input methods: on-screen keypad and physical keyboard.

- Tap the on-screen keypad: digit buttons append to the current entry; operator buttons (plus, minus, multiply, divide, percentage) apply to the running entry.
- Type on the keyboard: digit keys 0-9 enter digits; plus, minus, asterisk, slash keys apply operators; Enter or equals shows the result; Escape or a clear key resets the calculator like the on-screen clear button.

### REQ-FEAT-CALC · approved · source: requirements:feature:Doing calculations

Covers the four basic arithmetic operations, percentage, and decimal handling.

- Add, subtract, multiply and divide: four basic operations (e.g. 8+5=13, 20/4=5).
- Calculate a percentage: applies a percentage to a value (e.g. 10% of 200 = 20); result replaces the running entry so the user can continue with another operation.
- Work with decimal numbers: entry and calculation with decimals; only a single decimal point allowed per number so the entry stays valid.

### REQ-FEAT-DISPLAY · approved · source: requirements:feature:Display and reset

Covers the single running-entry/result display and clear/reset behavior.

- See the running entry and result: a single display shows 0 when empty, updates as each digit is added, and shows the result once an operation completes.
- Clear and reset to zero: selecting clear resets the display to 0, discards any pending operation, and returns to the starting state from any point, including after a result.

### REQ-FEAT-ERRORS · approved · source: requirements:feature:Errors and recovery

Covers recoverable error states for divide-by-zero and invalid input.

- Divide-by-zero error state: dividing by zero shows a clear error state instead of a numeric result, without crashing; selecting clear dismisses the error, resets the display to 0, and lets the user start a new calculation.
- Invalid input error state: an invalid sequence (e.g. consecutive operators that cannot be evaluated) shows a clear on-screen error state instead of crashing; selecting clear dismisses the error, resets the display to 0, and lets the user continue.

### REQ-NFR-001 · approved · source: requirements:NFR-001

Privacy: all calculations run entirely client-side with no persistence.

All calculations run entirely in the user's browser, with no calculation data sent to or stored on any backend; reloading or revisiting the page keeps no history and starts fresh at zero. [privacy]

### REQ-NFR-002 · approved · source: requirements:NFR-002

Privacy: no personal details or credentials are ever requested.

Usable immediately with no login, sign-up or account prompt; no personal details or credentials requested at any point. [privacy]

### REQ-NFR-003 · approved · source: requirements:NFR-003

Usability: responsive single-page layout for mobile and desktop.

On a narrow mobile screen the keypad and display fit without horizontal scrolling and buttons stay usable by touch; on a wide desktop screen the layout adapts to the larger screen; calculations continue with no full page reload or navigation. [usability]

### REQ-NFR-004 · approved · source: requirements:NFR-004

Compatibility: works as a responsive web app on desktop and mobile browsers.

Works as a responsive web app on both desktop and mobile browsers, supporting both on-screen button taps and physical keyboard input. [compatibility]

### REQ-NFR-005 · approved · source: requirements:NFR-005

Availability: errors are shown as recoverable states, never crashes.

Dividing by zero or entering an invalid sequence shows a clear on-screen error state instead of crashing or freezing; the user can clear from the error state and continue calculating. [availability]

### REQ-NFR-006 · approved · source: requirements:NFR-006

Scalability: open to any number of anonymous visitors with no setup.

As a free public utility with no accounts, the calculator is reachable on the open web and serves any number of anonymous visitors without per-user setup or management. [scalability]
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-04

**Capabilities in scope:** Add, subtract, multiply and divide operations, Percentage calculation, On-screen keypad input, Physical keyboard input, Clear and reset to zero, Running entry and result display, Division-by-zero error state with clear-to-continue, Invalid input error state with clear-to-continue, Responsive single-page layout for desktop and mobile, Open public access with no login or user accounts, No saved history — calculations run only in the browser, Free to use, with no payments or subscriptions

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | Your calculator needs no server: every calculation runs in the browser and nothing is saved or sent anywhere. FastAPI is named here only as the platform default so the project has a valid shape; it will serve the static app and otherwise sit idle. Nothing you described requires it to process or store anything. |
| cloud | AWS | A free public utility like this just needs to be reachable on the open web from desktop and mobile browsers. AWS, the platform default, can host the single-page app behind a URL and scale to as many anonymous visitors as show up without you managing anything. For a static tool with no data, that is all the cloud has to do. |
| database | PostgreSQL | You explicitly ruled out saved history, accounts, and any persistence — so there is genuinely no data to store. PostgreSQL appears only as the required default for this layer; it will hold nothing and can be left unused. Choosing it keeps the project valid without committing you to any stored data. |
| frontend | React | This is the only layer that does real work: you described a responsive single-page app with on-screen buttons plus keyboard input, a live display, and a recoverable error state after things like divide-by-zero. React handles exactly that — one page whose display updates as the user taps or types, with no page reloads — and it is this platform's default, so it builds cleanly without special effort. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Core Arithmetic Operations

The calculator performs basic arithmetic: addition, subtraction, multiplication, division, and percentage. All calculation happens in the browser with no backend. Scientific functions (powers, roots, trigonometry, logarithms, parentheses) are explicitly out of scope at this MVP scope.

### US-001: Perform addition, subtraction, multiplication and division

**Priority:** critical

> As a calculator user, I want to add, subtract, multiply and divide numbers, so that I can perform everyday arithmetic without extra tools.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I have entered the number 8 | I select the plus operator, enter 5 and request the result | the display shows 13 |
| AC-002 | I have entered the number 20 | I select the minus operator, enter 7 and request the result | the display shows 13 |
| AC-003 | I have entered the number 6 | I select the multiply operator, enter 4 and request the result | the display shows 24 |
| AC-004 | I have entered the number 20 | I select the divide operator, enter 4 and request the result | the display shows 5 |

### US-002: Calculate a percentage

**Priority:** high

> As a calculator user, I want to apply a percentage to a value, so that I can work out proportions and discounts quickly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | I have entered the number 200 | I apply the percentage function with 10 | the display shows the percentage result 20 |
| AC-006 | I have entered a value and applied the percentage function | I view the display | the result replaces the running entry and I can continue with another operation |

### US-003: Work with decimal numbers

**Priority:** high

> As a calculator user, I want to enter and calculate with decimal numbers, so that I can handle values that are not whole numbers.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | the display shows 0 | I enter 2 then a decimal point then 5 | the display shows 2.5 with a single decimal point |
| AC-008 | I have already placed a decimal point in the current entry | I attempt to enter a second decimal point in the same number | no additional decimal point is added and the entry remains a valid number |
| AC-009 | I have entered 2.5 | I add 1.5 and request the result | the display shows 4 |

## EPIC-002: Input Methods

Users operate the calculator with both the on-screen keypad and a physical keyboard. This is a responsive single-page web application usable on desktop and mobile browsers.

### US-004: Enter values and operators with the on-screen keypad

**Priority:** critical

> As a calculator user, I want to tap or click on-screen buttons for digits and operators, so that I can use the calculator on touch and pointer devices without a keyboard.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | the calculator is open in a browser | I tap or click an on-screen digit button | that digit is appended to the current entry shown on the display |
| AC-011 | the calculator is open | I tap or click an on-screen operator button (plus, minus, multiply, divide, percentage) | the selected operation is applied to the running entry |

### US-005: Enter values and operators with the physical keyboard

**Priority:** high

> As a desktop calculator user, I want to type digits and operators on my physical keyboard, so that I can enter calculations quickly without using the mouse.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | the calculator is open on a device with a keyboard | I press number keys 0 to 9 | the corresponding digits appear in the current entry |
| AC-013 | the calculator is open | I press the plus, minus, asterisk or slash keys | the matching add, subtract, multiply or divide operation is applied |
| AC-014 | the calculator is open | I press the Enter or equals key | the result of the pending calculation is shown on the display |
| AC-015 | an entry is in progress | I press the Escape or Delete-style clear key | the calculator clears and resets as it would from the on-screen clear button |

## EPIC-003: Display, Clear and Reset

A running entry and result display that users can read and reset to zero at any time.

### US-006: See the running entry and result

**Priority:** critical

> As a calculator user, I want to see my current entry and the result on a single display, so that I can follow what I am calculating and confirm the outcome.

| ID | Given | When | Then |
|---|---|---|---|
| AC-016 | the calculator is open | no input has been entered yet | the display shows 0 |
| AC-017 | I am entering a number | I add each digit | the display updates to show the running entry |
| AC-018 | I have completed an operation | the result is produced | the display shows the result |

### US-007: Clear and reset to zero

**Priority:** critical

> As a calculator user, I want to clear the current entry and reset the calculator to zero, so that I can start a new calculation at any time.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | the display shows a value or a partial calculation | I select clear | the display resets to 0 and any pending operation is discarded |
| AC-020 | the calculator is in any state including after a result | I select clear | the calculator returns to its initial state ready for a new calculation |

## EPIC-004: Error Handling and Recovery

Division by zero and invalid input sequences display a clear on-screen error state rather than crashing. The user can clear from the error state and continue. (Open assumption: errors are shown as a recoverable on-screen state.)

### US-008: Handle division by zero

**Priority:** high

> As a calculator user, I want a clear error message when I divide by zero, so that I understand the calculation is invalid and can continue.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I have entered a number and selected the divide operator | I enter 0 and request the result | the display shows a clear error state instead of a numeric result and does not crash |
| AC-022 | the display is showing the division-by-zero error state | I select clear | the error is dismissed, the display resets to 0 and I can start a new calculation |

### US-009: Handle invalid input sequences

**Priority:** medium

> As a calculator user, I want a clear error state when I enter an invalid sequence, so that I am not left with a frozen or confusing calculator.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | I enter an invalid sequence such as consecutive operators that cannot be evaluated | I request the result | the display shows a clear on-screen error state rather than crashing |
| AC-024 | the display is showing the invalid-input error state | I select clear | the error is dismissed, the display resets to 0 and I can continue entering a new calculation |

## EPIC-005: Responsive Single-Page Layout

The calculator is a responsive single-page web application that adapts to desktop and mobile browsers. (Open assumption: responsive web app for desktop and mobile browsers supporting both on-screen and keyboard input.)

### US-010: Use the calculator on desktop and mobile

**Priority:** high

> As a calculator user on any device, I want the layout to adapt to my screen size, so that I can use the calculator comfortably on a phone or a desktop.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | I open the calculator on a narrow mobile-width screen | the page loads | the keypad and display fit the screen without horizontal scrolling and the buttons remain usable by touch |
| AC-026 | I open the calculator on a wide desktop-width screen | the page loads | the keypad and display are laid out for the larger screen and remain fully functional |
| AC-027 | the calculator is open as a single page | I perform calculations | no full page reload or navigation is required to continue working |

## EPIC-006: Public Access, No Persistence and Free Use

The calculator is an open public utility: no login, no user accounts, no stored data, and no payments. All calculation runs in the browser with no backend data store, and no calculation history is saved. (Open assumptions: single-user public tool with no login; no persistence; free to use with no payments. Saved calculation history is explicitly out of scope.)

### US-011: Access the calculator without logging in

**Priority:** high

> As a any visitor, I want to use the calculator immediately without creating an account or signing in, so that I can calculate without barriers.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | I navigate to the calculator page | the page loads | the calculator is ready to use with no login, sign-up or account prompt |
| AC-029 | I am using the calculator | I perform any operation | no personal details or credentials are requested at any point |

### US-012: No saved history or persisted data

**Priority:** medium

> As a privacy-conscious user, I want my calculations to run only in the browser with nothing stored, so that no record of what I calculate is kept.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | I have performed several calculations | I reload the page or revisit the calculator | no previous calculation history is shown and the calculator starts fresh at 0 |
| AC-031 | I use the calculator | calculations are performed | all computation happens in the browser with no calculation data sent to or stored on a backend |

### US-013: Free to use with no payments

**Priority:** low

> As a any visitor, I want to use the calculator entirely free of charge, so that I never face a payment, subscription or paywall.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | I am using the calculator | I access any of its functions | all functionality is available with no payment, billing or subscription prompt at any point |
<!-- sdlc:auto:end epics -->
