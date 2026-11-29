# Architecture and design

The unit of recovery is a business action. A component can mean a service, a human approval function, an identity issuer, a runner or an artifact source. Teams record the assumptions required to bootstrap the action and evaluate them under a named loss scenario.

```mermaid
flowchart TD
  B["Base from Git"] --> V["Bounded YAML validation"]
  H["Proposed workload file"] --> V
  V --> E["Two reachability passes"]
  E --> D["Compare scenario and goal"]
  D --> P["PR finding and owner"]
  E --> F["Model fingerprint"]
  F --> C["Compare drill observation"]
  O["Independent drill"] --> C
```

## Why there are two passes

The evaluator starts with components whose prerequisites are already reachable. Each pass repeatedly adds components until no more can start. A node needs all mandatory predecessors and at least one declared alternative when alternatives exist. A failed region prevents a component there from joining either set.

The first pass admits only declared, known placements. The second allows missing components and unknown placements to act as possible providers. A goal in the first set is ready for a drill. A goal only in the second is unknown. A goal outside both is blocked. A cycle with no bootstrap path stays blocked, while a usable external alternative can break a cycle.

When several prerequisites prevent startup, the report follows one witness path in declared order. For unknown alternatives it selects a plausible path that actually accounts for uncertainty. The next run can expose another dependency after the first one is fixed.

## Data and execution boundaries

The GitHub Action adapter reads files from the consumer checkout and an immutable base commit. The CLI reads files, evaluates the graph, and produces JSON or terminal output. It never deploys, performs cloud discovery, scans hosts, or executes commands declared inside a plan. The drill producer is a separate system with its own permissions.

The fingerprint includes the service, goal and acceptance checks, failure scenario, and transitively reachable component definitions including fallback paths. Unrelated components and advisory facts do not invalidate past drills. Field order within a YAML mapping is normalized. Dependency-list order is preserved because the explanation follows that order.

## Design limits

The model describes startup availability. It has no throughput, queue-backlog, data-loss, timing, or IAM simulation. A team can represent a capacity reservation or trusted identity as a prerequisite, then verify it in a drill. Use real measurements for restart time or financial impact. A diagram with missing edges can still appear healthy. An operator who exercises the business action supplies a different kind of evidence.
