# Agentic Contract-to-Pay (case study)

An LLM agent that checks invoices against contracts and routes the result to automatic resolution, human approval or investigation. A team proof of concept I worked on during an internship, built on a low-code integration platform.

> This is a case study, not source code. The solution lives as low-code automations inside a private workspace, so no automations, data, identifiers, system names or client information are published. The pattern below is generic and can be rebuilt on any integration platform with an LLM agent step.

## Design principle

The LLM chooses what to investigate. It never owns money, thresholds or approvals. When evidence is missing, old or contradictory, the agent gets **less** authority, and evidence is never invented.

## Flow

```mermaid
flowchart LR
  R[Request] --> A[LLM agent]
  A --> S1[Read contract<br/>document extraction]
  A --> S2[Invoice and order evidence<br/>ERP OData API]
  A --> S3[Historical evidence<br/>SQL warehouse]
  S1 & S2 & S3 --> D[Assess resolution]
  D --> T{Route}
  T -- automatic --> X[Execute and verify<br/>idempotent]
  T -- approval --> H[Chat Approve / Reject] --> X
  T -- unclear --> I[Human investigation]
```

A second flow turns a contract clause into a business rule: extract, normalize with an LLM, check governance policy, ask a human in a chat approval, and publish the rule only after approval, traceable to its source text.

## Technologies

A low-code integration platform (Workato: agent, skills, Python steps, data tables), a SQL data warehouse, an ERP OData API (emulator), document extraction, an LLM for clause normalization (temperature 0, JSON output), a team-chat app for approvals.

## My contribution

- **Historical compliance evidence skill:** read-only, parameterized SQL, explicit statuses (verified, stale, not found, ambiguous, unavailable) so the agent does not have to guess.
- **Human approval in chat:** approve and reject buttons, an approver allow-list and protection against double decisions.
- **Clause-to-rule chain:** candidate rule, approval request, callback and publication.
- **Testing and integration:** synthetic contracts, mocked test cases, a guard for pending contract amendments, and end-to-end tests through the agent.

Other skills (for example invoice evidence and decision routing) were built by teammates.

## Engineering lessons

- Return explicit status codes from every tool; free text invites the model to fill gaps.
- Validate inputs before any write, and make writes idempotent: a late check can leave orphan records.
- Test steps that call other systems need mocks with the exact output schema, or the test fails for the wrong reason.
- Verify what an AI builder reports: configuration it "confirmed" still needs checking in the editor.
- Skill versions must be explicit: an agent calling an old version reads the wrong data.

## Status

Proof of concept with synthetic data. It was not run in production and no formal accuracy score was measured.
