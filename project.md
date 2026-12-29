# React-Login-Signup-page · Project guide

A Create React App exercise implementing login and sign-up form screens with React Router and Bootstrap styling. It is a front-end UI practice project only: the forms render and route between each other, but there is no authentication backend behind them.

[Open the README](./README.md)

## How the pieces fit together

The router selects an account form and Bootstrap supplies presentation. Check which component the route actually imports before editing similarly named files. Real registration would need a server contract and a session strategy.

## Workflow and verification

Load the React app. Select an account route.

| Decision | Yes | No |
| --- | --- | --- |
| New visitor? | Show registration controls | Show the login form |

### Suggested check

Navigate between forms and refresh each route. Check keyboard order and label associations. The screens alone do not establish a server session.

## Package scripts

Use the package directory shown for each script.

- [.github/workflows/package.json](./.github/workflows/package.json) — `start`, `build`, `test`, `eject`
- [package.json](./package.json) — `start`, `predeploy`, `deploy`, `build`, `test`, `eject`
- [src/package.json](./src/package.json) — `start`, `build`, `test`, `eject`

## Source map

| Directory | Files |
| --- | --- |
| `.github/workflows` | [README.md](./.github/workflows/README.md) · [package.json](./.github/workflows/package.json) |
| `.` | [package.json](./package.json) |
| `public` | [index.html](./public/index.html) |
| `src` | [App.js](./src/App.js) · [App.test.js](./src/App.test.js) · [Login.js](./src/Login.js) · [README.md](./src/README.md) · [Signup.js](./src/Signup.js) · [index.js](./src/index.js) |
| `src` | [login.component.js](./src/login.component.js) · [package.json](./src/package.json) · [reportWebVitals.js](./src/reportWebVitals.js) · [setupTests.js](./src/setupTests.js) · [signup.component.js](./src/signup.component.js) |
