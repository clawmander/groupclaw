# GroupClaw — Product Requirements Document (PRD)

## 1. Product Vision
GroupClaw helps individuals and small teams coordinate specialized AI agents to execute real-world workflows safely and reliably.

## 2. Problem Statement
Users can run a single AI assistant, but coordinating multiple role-specific agents (planner, coder, reviewer, ops) is still fragmented and manual.

## 3. Goals (MVP)
1. Launch and manage multiple agents by role.
2. Route tasks to the best-fit agent automatically or manually.
3. Maintain shared project memory and context.
4. Provide execution visibility (status, logs, outcomes).
5. Keep safety controls explicit (approval gates for risky actions).

## 4. Non-Goals (MVP)
- Full enterprise RBAC and SSO.
- Marketplace monetization.
- Native mobile apps.

## 5. Target Users
- Solo builders running multiple agent roles.
- Technical leads coordinating automation workflows.
- Small engineering teams prototyping agent operations.

## 6. Core User Stories
- As a user, I can create agents with distinct roles and tool access.
- As a user, I can submit a task and assign it to one or more agents.
- As a user, I can see execution progress, logs, and final output.
- As a user, I can require approval before sensitive commands run.
- As a user, I can reuse shared memory/context across sessions.

## 7. Functional Requirements
### Agent Management
- Create, edit, and archive agents.
- Per-agent model/tool configuration.
- Per-agent memory scope (private/shared).

### Task Orchestration
- Submit tasks with priority and constraints.
- Manual routing + optional auto-routing.
- Retry/failover policy for failed executions.

### Safety & Governance
- Command risk classification (low/medium/high).
- Approval workflow for elevated/sensitive actions.
- Audit trail of prompts, commands, and outcomes.

### Observability
- Real-time status per task and agent.
- Structured logs.
- Basic run metrics (duration, success/failure).

## 8. Success Metrics (MVP)
- ≥80% successful task completion for supported workflows.
- <10% manual intervention rate on standard tasks.
- Time-to-completion reduced vs. single-agent baseline.

## 9. Technical Scope (MVP)
- Web app + API service.
- Agent runtime abstraction layer.
- Pluggable memory backend.
- Event/log persistence.

## 10. Milestones
1. **M0:** Architecture + repo scaffolding.
2. **M1:** Agent registry + task submission.
3. **M2:** Orchestration + status/log UI.
4. **M3:** Approval gates + audit trail.
5. **M4:** MVP hardening + docs.

## 11. Risks
- Tool execution safety and permission boundaries.
- Prompt drift across multi-agent collaboration.
- Observability complexity as parallelism grows.

## 12. Open Questions
- Preferred default deployment model (local-first vs hosted)?
- Minimal acceptable auth model for v1?
- Memory retention defaults and privacy policy?
