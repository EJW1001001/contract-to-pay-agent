# Agentic Contract-to-Pay (case study)

An LLM agent that checks invoices against contracts and routes the result to automatic resolution, human approval or investigation. A team proof of concept built on Workato during an internship.

> This is a case study, not source code. The solution is made of low-code recipes inside the private workspace, so no recipes, data, identifiers or client information are published.

## Design principle

The LLM chooses what to investigate. It never owns money, thresholds or approvals. When evidence is missing, old or contradictory, the agent gets **less** authority, and evidence is never invented.

## Flow

```mermaid
flowchart LR
  R[Request] --> A[LLM agent]
  A --> S1[Read contract<br/>document extraction]
  A --> S2[Invoice and order evidence<br/>SAP-style OData]
  A --> S3[Historical evidence<br/>SQL warehouse]
  S1 & S2 & S3 --> D[Assess resolution]
  D --> T{Route}
  T -- automatic --> X[Execute and verify<br/>idempotent]
  T -- approval --> H[Slack Approve / Reject] --> X
  T -- unclear --> I[Human investigation]
```

A second flow turns a contract clause into a business rule: extract, normalize with an LLM, check governance policy, ask a human in Slack, and publish the rule only after approval, traceable to its source text.

## Technologies

Workato (agent, recipes, skills, Python steps, Data Tables), SQL warehouse, ERP OData (emulator), document extraction, an LLM for clause normalization (temperature 0, JSON output), Slack.

## My contribution

- **Historical compliance evidence skill:** read-only, parameterized SQL, explicit statuses (verified, stale, not found, ambiguous, unavailable) so the agent does not have to guess.
- **Human approval in Slack:** approve and reject buttons, an approver allow-list and protection against double decisions.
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
