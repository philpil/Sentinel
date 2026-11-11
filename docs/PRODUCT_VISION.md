# Sentinel — product vision

## Problem

Engineering information is fragmented across requirements spreadsheets, architecture models, source repositories, test tools, CI systems and documents. Teams can maintain each artefact independently while losing confidence that they still describe the same system.

The expensive question is not simply whether tests pass. It is:

**Can we demonstrate that the delivered software satisfies the agreed business and system requirements, and understand what is affected when something changes?**

## Product proposition

Sentinel is a connected engineering assurance workspace. It relates:

Business need → Requirement → Architecture → Implementation → Test → Execution evidence

The platform should make missing and uncertain links visible, support controlled engineering workflows and provide evidence-backed assurance.

## Target users

- Systems engineers managing requirements and architecture
- Software engineers navigating implementation impact
- Test engineers designing and executing verification
- Technical leads reviewing delivery risk
- Assurance and programme stakeholders needing evidence

## Core capabilities

### Requirements management
Structured identifiers, descriptions, rationale, priority, owner, status, acceptance criteria, baselines, revisions and change history.

### Architecture modelling
A visual model of components, interfaces, data structures, behaviours and dependencies. Requirements should be linkable to model elements. Interchange with established modelling tools is important.

### Development intelligence
Connect repositories and commits to model elements and requirements. Start with transparent source indexing and explicit mappings; expand to impact suggestions once confidence can be measured.

### Verification management
Manage test plans and cases, connect them to requirements, run suitable adapters and retain evidence. Playwright is an execution engine for browser tests, not something Sentinel needs to rewrite.

### Assurance and traceability
Show complete, missing, stale, failed and ambiguous paths. Distinguish test design coverage from executed verification and accepted evidence.

## Product principles

1. **Traceability first:** all major artefacts should have stable identities and navigable relationships.
2. **Evidence over assertion:** outcomes need provenance, execution context and reviewable evidence.
3. **Deterministic core:** rules, data integrity, validation and execution must work without AI.
4. **Human approval:** generated mappings and tests remain drafts until reviewed.
5. **Incremental adoption:** import existing artefacts and integrate existing tools rather than demanding a big-bang migration.
6. **Enterprise security:** least-privilege integrations, secrets isolation, auditability and deployment flexibility.

## Differentiation

The aim is not to reproduce every feature of a mature modelling suite or test runner immediately. The initial wedge is a substantially better connected workflow: requirements, models, code changes, tests and evidence in one navigable system.

The platform should coexist with established tools during adoption. It earns replacement status only when its modelling, interchange, governance and verification capabilities are proven in real projects.

## Explicit limitations

A compiled application alone cannot reliably reveal every business rule, data contract or internal decision. Strong verification needs appropriate access to requirements, interfaces, source or instrumentation, a representative environment and test data. Natural-language statements must be converted into testable acceptance criteria before they can be meaningfully verified.
