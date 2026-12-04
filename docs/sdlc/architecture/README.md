# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW · approved · source: architecture:summary

Lightweight, fully client-side calculator delivered as a React 19 single-page app; backend and database exist only as idle platform defaults.

Approved architecture (v1): all arithmetic (add, subtract, multiply, divide, percentage), decimal handling, display, clear/reset, and recoverable error states run entirely in the browser with no data sent anywhere and nothing persisted. FastAPI 0.115 only serves the static app and otherwise sits idle; PostgreSQL 16 holds no data. Hosted on AWS so the free public tool is reachable by any number of anonymous desktop and mobile visitors with no accounts or login.

**Related:** ARCH-COMP-SPA, ARCH-COMP-API, ARCH-COMP-DB

### ARCH-COMP-SPA · approved · source: architecture:component:spa

The Calculator SPA (React 19) is the entire product: keypad, keyboard input, live display, arithmetic, and error recovery, all computed client-side.

Component 'spa' - Calculator SPA (React 19). Provides the on-screen keypad, physical keyboard input, live display, the four arithmetic operations plus percentage, decimal entry, clear/reset, and recoverable divide-by-zero and invalid-input error states. All computation happens here in the browser with no persistence.

**Related:** ARCH-PATH-EVAL, ARCH-PATH-RECOVER

### ARCH-COMP-API · approved · source: architecture:component:api

The Static App Server (FastAPI 0.115) exists only to serve the built SPA and a health check; it performs no calculation and stores nothing.

Component 'api' - Static App Server (FastAPI 0.115). Serves the built static SPA over HTTPS and exposes a health endpoint. Does no calculation and stores nothing; included only as the platform default backend.

**Related:** ARCH-ENDPOINT-HEALTHZ

### ARCH-COMP-DB · approved · source: architecture:component:db

The PostgreSQL 16 instance is provisioned as the platform default database layer but is deliberately unused.

Component 'db' - PostgreSQL Instance (unused) (PostgreSQL 16). Provisioned as the platform default database layer. The product explicitly rules out accounts, history and persistence, so this instance holds no data and is left idle.

### ARCH-PATH-EVAL · approved · source: architecture:critical_path:evaluate_expression

Describes the core arithmetic-evaluation flow: enter two numbers and an operator, then request the result.

User enters a first number, an operator, a second number, then requests the result via on-screen equals or keyboard Enter/equals. The calculator computes the result in the browser, handling divide-by-zero and invalid sequences as recoverable error states.

**Related:** ARCH-COMP-SPA

### ARCH-PATH-RECOVER · approved · source: architecture:critical_path:recover_from_error

Describes how the app recovers from divide-by-zero or invalid-sequence errors without crashing.

On divide-by-zero or an invalid sequence, the display shows a clear on-screen error without crashing. Selecting clear (on-screen or Escape/clear key) dismisses the error, resets the display to 0, and allows a new calculation.

**Related:** ARCH-COMP-SPA

### ARCH-ENDPOINT-HEALTHZ · approved · source: architecture:endpoint:GET /healthz

A liveness probe endpoint so the hosting platform can confirm the static app server is up.

GET /healthz - Liveness probe for the static app server so the hosting platform can confirm the service is up. Returns a simple status payload.

**Related:** ARCH-COMP-API

### ARCH-DEPLOY-SPA · approved · source: architecture:deployment_node:Calculator SPA (static hosting)

The SPA is deployed as static assets via AWS S3 + CloudFront.

Deployment node: Calculator SPA (static hosting) - AWS S3 static website + CloudFront distribution, serving static assets (HTML, JS, CSS) built from React 19.

**Related:** ARCH-COMP-SPA

### ARCH-DEPLOY-API · approved · source: architecture:deployment_node:Static App Server

The FastAPI static server runs on AWS App Runner.

Deployment node: Static App Server - AWS App Runner, running FastAPI 0.115 on Python 3.12.

**Related:** ARCH-COMP-API

### ARCH-DEPLOY-DB · approved · source: architecture:deployment_node:PostgreSQL Instance

The unused PostgreSQL instance is deployed on AWS RDS.

Deployment node: PostgreSQL Instance - AWS RDS for PostgreSQL 16, PostgreSQL 16.

**Related:** ARCH-COMP-DB

### ARCH-TECH-FRONTEND · approved · source: architecture:technology:Frontend

React 19 chosen as the frontend framework, the only layer doing real work in this app.

Frontend: React 19 (alternatives considered: Vue, Svelte). The only layer doing real work: a responsive single-page app whose display updates live as the user taps on-screen buttons or types on the keyboard, with no page reloads. React 19 handles the keypad, keyboard event handling, live display and recoverable error state cleanly as component state.

**Related:** ARCH-COMP-SPA

### ARCH-TECH-BACKEND · approved · source: architecture:technology:Backend

FastAPI 0.115 chosen only to serve the static SPA and a health endpoint.

Backend: FastAPI 0.115 (alternatives considered: Flask, Express). Serves the built static SPA and a health endpoint only. Nothing described requires server-side processing or storage, so FastAPI sits idle beyond static serving.

**Related:** ARCH-COMP-API

### ARCH-TECH-DB · approved · source: architecture:technology:Database

PostgreSQL 16 provisioned as the approved default database layer despite holding no data.

Database: PostgreSQL 16 (alternatives considered: SQLite, None). Provisioned as the approved default database layer. The product rules out accounts, history and persistence, so the instance holds nothing.

**Related:** ARCH-COMP-DB

### ARCH-TECH-CLOUD · approved · source: architecture:technology:Cloud

AWS chosen to host the public SPA for any number of anonymous visitors with no per-user management.

Cloud: AWS (alternatives considered: Vercel, Netlify). Hosts the single-page app behind a public URL and scales to any number of anonymous desktop and mobile visitors with no per-user management, which is all this static tool needs (explicitly cited against NFR-006).

**Related:** NFR-006
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| spa | Calculator SPA | React 19 | The entire calculator: on-screen keypad, physical keyboard input, live display, four arithmetic operations plus percentage, decimal entry, clear/reset, and recoverable divide-by-zero and invalid-input error states. All computation happens here in the browser with no persistence. | — |
| api | Static App Server | FastAPI 0.115 | Serves the built static SPA over HTTPS and exposes a health endpoint. Does no calculation and stores nothing; included only as the platform default backend. | — |
| db | PostgreSQL Instance (unused) | PostgreSQL 16 | Provisioned as the platform default database layer. The product explicitly rules out accounts, history and persistence, so this instance holds no data and is left idle. | — |

```mermaid
graph TD
  c_spa["Calculator SPA"]
  c_api["Static App Server"]
  c_db["PostgreSQL Instance (unused)"]
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Evaluate an arithmetic expression

User enters a first number, an operator, a second number, then requests the result via on-screen equals, keyboard Enter/equals. The calculator computes the result in the browser, handling divide-by-zero and invalid sequences as recoverable error states.

- **Components:** spa
- **Modules:** calculatorState, evaluate, InputHandlers, Display
- **Key functions:** appendDigit(digit), chooseOperator(op), applyPercentage(), computeResult(state), handleKeyDown(event), clearAll()

```mermaid
sequenceDiagram
  participant User
  participant Keypad
  participant State
  participant Evaluate
  participant Display
  User->>Keypad: tap 8, then +, then 5
  Keypad->>State: appendDigit and chooseOperator
  User->>Keypad: tap equals
  Keypad->>Evaluate: computeResult(state)
  Evaluate-->>State: result 13 or error flag
  State->>Display: render result or error state
  Display-->>User: shows 13
```

### Recover from an error state

On divide-by-zero or an invalid sequence, the display shows a clear on-screen error without crashing. Selecting clear (on-screen or Escape/clear key) dismisses the error, resets to 0 and allows a new calculation.

- **Components:** spa
- **Modules:** calculatorState, evaluate, InputHandlers, Display
- **Key functions:** computeResult(state), setErrorState(kind), clearAll(), handleKeyDown(event)

```mermaid
sequenceDiagram
  participant User
  participant Keypad
  participant Evaluate
  participant State
  participant Display
  User->>Keypad: enter 6 divide 0 equals
  Keypad->>Evaluate: computeResult(state)
  Evaluate-->>State: setErrorState(divide_by_zero)
  State->>Display: show error message
  User->>Keypad: tap clear or press Escape
  Keypad->>State: clearAll()
  State->>Display: reset to 0
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Calculator SPA (static hosting) | AWS S3 static website + CloudFront distribution | Static assets (HTML, JS, CSS) built from React 19 | Edge-cached, serves any number of anonymous visitors with no per-user setup | dev |
| Static App Server | AWS App Runner | FastAPI 0.115 on Python 3.12 | Scale-to-low single instance; idle apart from serving static files and health checks | dev |
| PostgreSQL Instance | AWS RDS for PostgreSQL 16 | PostgreSQL 16 | Single small instance, provisioned but unused | dev |

| Source | Target | Protocol |
|---|---|---|
| Calculator SPA (static hosting) | Static App Server | HTTPS |

```mermaid
graph LR
  n_Calculator_SPA__static_hosting_["Calculator SPA (static hosting)<br/>AWS S3 static website + CloudFront distribution"]
  n_Static_App_Server["Static App Server<br/>AWS App Runner"]
  n_PostgreSQL_Instance["PostgreSQL Instance<br/>AWS RDS for PostgreSQL 16"]
  n_Calculator_SPA__static_hosting_ -->|"HTTPS"| n_Static_App_Server
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
