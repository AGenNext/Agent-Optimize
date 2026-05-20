# Agent-Optimize

Agent-Optimize owns optimization analysis and recommendation generation for AGenNext.

## Decision

Agent-Platform optimizes.

Agent-Optimize recommends optimization candidates, but Agent-Platform owns the final optimization decision and orchestration.

## Scope

Agent-Optimize owns:

- optimization recommendations
- cost/performance improvement candidates
- runtime efficiency suggestions
- capacity optimization analysis
- failure-pattern optimization suggestions
- deployment optimization recommendations
- security posture improvement recommendations
- rollback/remediation optimization options

Agent-Optimize does not own:

- final optimization authority
- deployment execution
- runtime execution
- rollback decisions
- security gate authority

## Boundary

| Component | Responsibility |
|---|---|
| Agent-Platform | Final optimization decision and orchestration |
| Agent-Optimize | Optimization analysis and recommendation candidates |
| Agent-Analytics | Metrics, trends, and aggregated insights |
| Agent-FinOps | Cost data and financial optimization inputs |
| Agent-Health | Health signals |
| Agent-Monitor | Errors, drift, security gaps, operational signals |
| Agent-deploy | Deployment machinery invoked by Platform |
| Agent-Runtime | Executes approved workflow changes |

## Optimization flow

```txt
Agent-Analytics / FinOps / Health / Monitor provide signals
  ↓
Agent-Optimize proposes optimization candidates
  ↓
Agent-Eval evaluates candidate quality
  ↓
Agent-Security checks safety/security impact
  ↓
Agent-Platform approves or rejects optimization
  ↓
Agent-Platform invokes Runtime/deploy if approved
```

## Cloud agent examples

Agent-Optimize may recommend:

- reduce resource requests for idle workloads
- change rollout strategy after repeated failures
- add health checks for unstable components
- improve SurrealDB deployment settings
- adjust k3s add-ons
- harden exposed services
- reduce unnecessary background workers
- improve recovery sequencing

## Rule

Agent-Optimize proposes.

Agent-Platform decides and orchestrates.
