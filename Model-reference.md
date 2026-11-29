# Model reference

A plan is one YAML or JSON mapping with integer `version: 1`. See [the machine-readable schema](https://github.com/Huzefaaa2/restart-rehearsal/blob/main/schemas/recovery-v1.json). Runtime validation is authoritative. Unknown fields, duplicate mapping keys and YAML aliases are rejected.

```yaml
version: 1
service: dispatch
components:
  order-api:
    owner: Fulfilment
    domain: region-b
    all_of: [database]
    any_of: [runner, standby]
  database: {owner: Data, domain: region-b}
  runner: {owner: Platform, domain: region-a}
  standby: {owner: Platform, domain: null}
goals:
  accept-order:
    entry: order-api
    checks: [order-readable, exactly-one-pick-ticket]
scenarios:
  lose-primary: {unavailable: [region-a]}
```

This plan returns **unknown**. The normal runner is unavailable, while the standby’s placement has not been confirmed. Change the standby domain to region-b to produce **ready_for_drill**.

| Field | Contract |
| --- | --- |
| service | Stable lowercase ID for this workload. |
| components | One to 256 named components. Each requires a human-readable owner and one domain or explicit null. Use a shared dependency for a common identity or region-wide prerequisite. |
| all_of | Every listed component must be reachable. An empty list imposes no requirement. |
| any_of | At least one listed component must be reachable when the list is nonempty. Both groups apply when present. |
| goals | One to 32 IDs with an entry component and one or more unique acceptance-check IDs. The expected result for every check is true. |
| scenarios | One to 32 IDs, each naming one or more unavailable domains. Include multiple regions to model correlated loss in one case. |
| review_facts | Optional tags for owner-approved advisory questions. They have no effect on reachability. |

IDs start with a lowercase letter, allow lowercase letters, digits, underscore or hyphen, and have a 64-character limit. ID lists are unique and capped at 128 entries. Use meaningful domain names consistently. A domain that no component uses can legitimately describe an independent workload; a misspelling can do the same, so review the names.

## Comparing versions

`diff BASE HEAD` evaluates the union of scenario/goal pairs. A transition toward blocked is a regression. Removing a pair is removed coverage. A change to a service identity, goal definition, or an existing scenario’s outage scope requires review. Newly added pairs must be ready under the regressions policy. Changes to the reachable subgraph may invalidate evidence even when the status stays green.

The JSON report includes `version`, service and either `results` or `changes`. A result includes goal, scenario, status, blocker or null, and fingerprint. A change includes before/after result objects or null when one side is absent. Integrators should accept additive output fields.
