# React Login & Sign-Up UI — Learning Project

A Create React App exercise implementing login and sign-up form screens with React Router and Bootstrap styling. It is a front-end UI practice project only: the forms render and route between each other, but there is no authentication backend behind them.

> **Status:** Learning project (2024). Kept as an early React exercise; not a reusable auth component and not connected to any API.

[Project guide and source map](./project.md)

## Implementation notes

The root route and sign-in route select the login view. The registration screen links back to sign-in. This is a navigation and form exercise with no server session or persisted user account.

[Inspect App.js](./src/App.js)

## Routes

![React-Login-Signup-page — Routes](docs/diagrams/readme-1.png)

[Open full-size diagram](docs/diagrams/readme-1.png) · [Mermaid source](docs/diagrams/readme-1.mmd)

## Workflow and verification

![React-Login-Signup-page — Workflow and verification](docs/diagrams/readme-2.png)

[Open full-size diagram](docs/diagrams/readme-2.png) · [Mermaid source](docs/diagrams/readme-2.mmd)

**Suggested check** — Navigate between forms and refresh each route. Check keyboard order and label associations. The screens alone do not establish a server session.

## What's in it

- React Router routes for `/`, `/sign-in`, and `/sign-up` with a fixed-top Bootstrap navbar
- Class-component forms (`login.component.js`, `signup.component.js`) — these are the ones actually routed: email/password sign-in, and first name / last name / email / password sign-up
- A second, unused hooks-based implementation (`Login.js`, `Signup.js`) with controlled inputs and placeholder submit handlers showing where an API call would go — kept from an earlier iteration of the exercise
- Standard Create React App scaffolding (tests setup, web-vitals, public assets)

## Tech stack

- React 18 (Create React App / react-scripts 5)
- React Router 6
- Bootstrap 5

## Setup

```bash
npm install
npm start
```

Then open `http://localhost:3000`. Other scripts: `npm test`, `npm run build`.

## Project structure

```text
src/
├── App.js               # Router + navbar
├── login.component.js   # Routed sign-in form (class component)
├── signup.component.js  # Routed sign-up form (class component)
├── Login.js             # Unused hooks version with controlled state
├── Signup.js            # Unused hooks version with controlled state
└── index.js             # Entry point
```

## Limitations

- Submitting either routed form does nothing — no validation, state handling, API integration, or session management. Do not treat this as working authentication.
- Two parallel implementations of the same screens are committed; one should be removed.
- A duplicate `package.json`/`package-lock.json` pair sits inside `src/`, and the `homepage` field in the root `package.json` points at a different project's GitHub Pages URL — both are copy-over leftovers.
- Labels are not programmatically associated with inputs in the routed forms.

## Component architecture

![React-Login-Signup-page — Component architecture](docs/diagrams/readme-3.png)

[Open full-size diagram](docs/diagrams/readme-3.png) · [Mermaid source](docs/diagrams/readme-3.mmd)
