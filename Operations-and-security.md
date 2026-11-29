# Operations and security

## Operating responsibilities

| Role | Owns |
| --- | --- |
| Platform team | Version pin, CI integration, baseline policy, runner image and release upgrades. |
| Workload architect | Recovery assumptions, common dependencies, ownership, scope changes and fallback declarations. |
| Business owner | Acceptance checks and the meaning of a completed transaction. |
| Drill operator | Isolated exercise, evidence source, timestamp, retention and witness. |
| Review owner | Labeled cases, false alarms and approval or removal of candidate questions. |

Start in report-only mode. After owners have dispositioned the baseline, use regressions to prevent backsliding. Strict is appropriate when every in-scope goal must be ready before a change ships. Test the policy by deliberately breaking a fixture in a disposable branch. To roll back the tool, revert the pinned action SHA and keep historical reports with their original versions.

## Inputs, privileges and limits

The offline evaluator needs no cloud keys. Application plans are data only. The bounded YAML reader rejects aliases and duplicate mapping keys. The PR adapter checks relative file paths, rejects symlinked plans and treats a missing base revision as an error. The action writes temporary files and a job summary, without cloud or repository write permissions. On persistent self-hosted runners use isolated workspaces and runner-temp cleanup.

The workload author can still omit a dependency, supply inaccurate facts or edit a workflow. Protect the workflow, owner lists, failure-domain naming conventions and acceptance checks through review. Consider the PR author untrusted for attesting its own drill. Separate the privileged drill workflow from the read-only model check. Avoid passing secrets to jobs that execute pull-request changes. Never publish real architecture inventories or customer transaction identifiers unless authorized.

The YAML/JSON input limit is 512 KiB per file. Component, goal, scenario and edge-list limits are documented in the model reference. The simulator assumes boolean startup availability. It does not infer failure domains from Terraform, check data freshness, measure capacity, orchestrate live failover or certify regulatory compliance.

## Evidence and observability

Track findings by scenario, goal and owner. Monitor evaluator errors separately from blocked or unknown service paths. A result of ready indicates the declared assumptions are internally consistent. A drill report is attributable only to a trusted external evidence producer. Keep business-sensitive reports in a restricted artifact store with an explicit retention period. Avoid copying unredacted evidence into public issue trackers.

Review release provenance when upgrading. Keep the previous version and pin available. The wiki publishing and release workflows carry repository write permissions in this project; consumers need only a read-only check. For support, use a synthetic minimal recovery file, tool version, platform and observed exit code.
