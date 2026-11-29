# Use cases and user stories

## Distribution centre

The shift lead defines recovery as one accepted order and exactly one pick ticket. Platform Engineering owns the runner and registry. Identity Engineering owns the sign-in dependency. Compare the three plans in `examples/warehouse` and watch the first blocker move from the unavailable runner to its identity supplier. Exercise a real order only in a separately authorized isolated environment.

**Acceptance criterion:** a change reintroducing a primary-region sign-in dependency produces a regression and names Identity Engineering. A green design requires an independent drill to record the transaction.

## Azure application platform

The Azure example models logical workloads and placements, rather than assuming how an Azure service is configured. The deployment runner survives East US loss in East US 2. Its required secret store still depends on East US. The cloud architect and workload identity owner can discuss how restore-time authorization would actually work before choosing a fallback.

```bash
python3 -I dist/restart-rehearsal.pyz check examples/azure-orders/recovery.yaml --policy advisory
```

**Acceptance criterion:** the first blocker is secret-store; the owner is Workload Identity. Only change the model after the workload owners can identify a real supported fallback.

## Analytics and data platform

A scheduler can restart in the surviving region but needs an image from the lost registry. A mirror is declared with unknown placement. The data engineering team sees unknown instead of a green result. Once the mirror is located and tested, use the ability to consume a synthetic row as the business check.

```bash
python3 -I dist/restart-rehearsal.pyz check examples/data-platform/recovery.yaml --policy advisory
```

**Acceptance criterion:** the output points to the mirror. Assigning it a surviving domain makes the goal ready. Assigning it the same failed domain makes the goal blocked.

## Adoption pilot

Choose one service with a named owner, a measurable transaction, and an available test environment. Establish the baseline, reproduce one known incident in the model, and have a second engineer onboard the workflow from the handbook. Track how many real regressions were found, how many findings were false alarms, and how many ready models have recent drill records. Expand only after the owning teams can act on the output.
