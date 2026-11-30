# Architecture

## Monorepo layout
```text
accessibility-audit/
├── client/                 # Vite + React frontend
│   ├── src/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── index.html
├── server/                 # Express REST API
│   └── src/
│       └── index.js
├── docs/
│   ├── audit-report.md
│   └── architecture.md
├── tests/
│   └── smoke.test.js
├── screenshots/            # Lighthouse + keyboard evidence
└── README.md
```

## Responsibilities
- Client: accessible UI, semantic HTML, visible focus states, responsive layout.
- Server: API endpoints and validation; no UI rendering.
- Docs: audit evidence, decisions, setup instructions.
- Tests: basic API smoke checks and future accessibility tests.

## Data flow
Browser → React client → Express API → data/service layer (to be added).

## Maintainability decisions
- Separate frontend and backend dependencies.
- Keep audit evidence and architecture documentation under `docs/`.
- Add automated tests before adding production features.
- Use semantic HTML and keyboard-operable controls by default.
