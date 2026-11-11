# Sentinel

**The engineering assurance platform connecting what software is supposed to do, how it is designed, how it is built and whether it actually works.**

Sentinel is intended to bring requirements management, architecture modelling, source-code intelligence and software verification into one traceable engineering workspace.

## Current milestone: 0.1.0

The first runnable UI foundation includes:

- Project overview and requirement health metrics
- Requirements register with create, edit, delete and search
- CSV import and export
- Starter architecture component register
- Test case register with requirement links
- Requirement-to-test traceability matrix
- Browser-local persistence using localStorage
- Responsive dark interface

The sample test action is deliberately labelled as a demo. It changes a local status; it does **not** execute a real test against an application.

## Run locally

Requirements: Node.js 20 or later and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

To create a production build:

```bash
npm run build
npm run preview
```

## Product direction

The long-term platform is organised around one connected project model:

Business need → Requirement → Architecture → Implementation → Test → Execution evidence

1. **Requirements** — structured requirements, acceptance criteria, ownership, review and change history.
2. **Architecture** — UML-style models, components, interfaces, relationships and design decisions.
3. **Development** — Git repositories, branches, commits, pull requests and source-code structure.
4. **Verification** — manual and automated tests, execution evidence, regression and requirement-level outcomes.
5. **Traceability** — navigable links from requirement to design, implementation, test and evidence.

Playwright and established test runners should initially be integrated as execution engines rather than reimplemented. Sentinel's value is the connected model, orchestration, traceability and reporting around them.

## Initial technical direction

- Frontend: React + TypeScript + Vite
- Persistence in this prototype: browser localStorage
- Planned backend: TypeScript service API
- Planned database: PostgreSQL
- Planned source analysis: Git provider integration and language-aware parsers
- Planned browser automation: Playwright
- Planned execution isolation: containerised workers

These are architectural intentions, not yet implemented integrations.

## Development principles

- A requirement is not verified merely because a test is linked to it.
- Every automated result must retain execution details and evidence.
- Generated tests must be reviewable and traceable to explicit acceptance criteria.
- Analysis must distinguish confirmed facts from inferred or ambiguous relationships.
- AI may assist authoring and analysis, but core data, validation and execution must remain deterministic and explainable.
- Do not place employer-confidential models, source code, credentials or data in this personal project without explicit authorisation.

See [ROADMAP.md](./ROADMAP.md) and [docs/PRODUCT_VISION.md](./docs/PRODUCT_VISION.md).
