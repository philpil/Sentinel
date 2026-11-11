# Sentinel roadmap

## 0.1 — Workspace foundation

- [x] React + TypeScript application shell
- [x] Requirements register and local CRUD
- [x] CSV import/export
- [x] Starter architecture component register
- [x] Test case register
- [x] Requirement-to-test traceability view
- [x] Browser-local persistence
- [ ] Automated build verification in CI

## 0.2 — Real project data

- [ ] Backend API and PostgreSQL persistence
- [ ] Projects, users, roles and workspaces
- [ ] Requirement types, baselines, versions and change history
- [ ] Requirement decomposition and acceptance criteria
- [ ] Robust CSV/XLSX import with mapping and validation
- [ ] Exportable project reports

## 0.3 — Architecture studio

- [ ] Diagram canvas and reusable model elements
- [ ] Component, class and sequence diagram foundations
- [ ] Relationships, interfaces and dependencies
- [ ] Link requirements to model elements
- [ ] Model validation and orphan detection
- [ ] Import/export strategy for EA/XMI and other interchange formats

## 0.4 — Git intelligence

- [ ] GitHub and GitLab connection model
- [ ] Repository, branch, commit and pull-request views
- [ ] Local agent for private/local repository analysis
- [ ] Source structure indexing
- [ ] Map source symbols to architecture elements
- [ ] Change impact analysis

## 0.5 — Verification studio

- [ ] Test plans, cases, steps and acceptance criteria
- [ ] Playwright integration for browser tests
- [ ] API and service-level test adapters
- [ ] Execution workers and isolated environments
- [ ] Evidence capture, logs and result history
- [ ] Requirement verification states based on evidence

## 0.6 — Assurance automation

- [ ] Identify requirements affected by code/model changes
- [ ] Recommend relevant regression tests
- [ ] Generate reviewable test drafts from acceptance criteria
- [ ] Detect requirements with no design, implementation or test links
- [ ] Risk and coverage dashboards
- [ ] CI pipeline integration

## Product quality gates

- Never report a requirement as verified solely because a test exists.
- Never silently infer a code-to-model mapping as fact.
- Preserve source, version, timestamp and execution environment for evidence.
- Keep integrations optional and isolate credentials.
- Support on-premises or private deployment as a future enterprise requirement.
