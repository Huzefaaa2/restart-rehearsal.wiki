# GitHub integration

Copy [the consumer workflow](https://github.com/Huzefaaa2/restart-rehearsal/blob/main/examples/consumer-workflow.yml) to `.github/workflows/recovery.yml` in the workload repository. The plan defaults to `recovery.yaml`. The example runs on pull requests, merge groups and manual dispatch. The runner needs Git, Bash and Python 3.10+. The evaluator is shipped with the action.

## Base and proposed revisions

Use checkout with `fetch-depth: 0` and `persist-credentials: false`. On a pull request the adapter reads the base SHA recorded in the event and the plan in the checked-out working tree (normally the proposed merge result). On a merge group it uses the event’s base SHA. On manual dispatch and ordinary pushes it checks the working tree alone. If the plan is newly introduced it evaluates the head directly. A missing head, missing base commit, unsafe file path or unreadable model is an error.

| Policy | Effect |
| --- | --- |
| advisory | Report valid results and return success even when findings exist. Input and operational errors still fail. |
| regressions | Fail on a worse outcome, lost coverage, changed goal/outage scope, or an unhealthy new pair. Pre-existing blockers alone do not fail a comparison. |
| strict | Also fail when any current pair is unknown or blocked. Use for critical workloads with a clean baseline. |

For a single-plan check, regressions and strict both require all current pairs to be ready. CLI and action exit codes are 0 for policy pass, 1 for policy findings, and 2 for invalid input or an operational error. Under advisory, read the row statuses in the report even when the job passes.

## Make the result consumable

The action writes a GitHub job summary and exposes `report` (path in runner temp) and `outcome` (pass, findings or error). An artifact or ticketing integration can read that path in a later step with `if: always()`. Keep access and retention appropriate to the workload. The action itself needs only `contents: read`. No pull request comment or code-scanning permission is necessary.

Pin the action to a reviewed full commit SHA. Protect the workflow, policy and plan changes through normal code review or CODEOWNERS. Once the deliberate regression is detected reliably, select the uniquely named `recovery-check` job in the repository’s branch rules. Keep the required job running on relevant events, including merge groups when using a merge queue. Retain an accountable process for approving intentional changes of scope.

## Other CI systems

Use the same zipapp in Azure DevOps, GitLab or Jenkins. Check out both revisions, pass explicit plan files to `diff`, and route the return code and stdout to the pipeline. The JSON output requires no GitHub API. Keep stdout separate from stderr. The CLI consumes data files and never fetches revisions itself.
