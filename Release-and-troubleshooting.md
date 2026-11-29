# Release and troubleshooting

## Rebuild and verify

Use a clean Python 3.10+ virtual environment. Install the project with `python -m pip install -e .`, run `python scripts/build.py`, and run `python -m unittest discover -s tests -v`. CI runs this on Linux with Python 3.10, 3.12 and 3.14. The build bundles only project source and the pinned pure-Python YAML reader and licenses in a deterministic zipapp. CI checks that the committed artifact matches the rebuild.

Tests exercise a separate temporary Git repository containing a base commit and a proposed commit. They verify the installed adapter reads the correct base, reports the sign-in regression, fails closed when a file or base disappears, and runs the zipapp without Python site packages.

## Release maintainers

Update the package and CLI versions together, rebuild the archive, update the example pin and changelog, and merge after CI. Dispatch **Attested release** from main. The workflow rebuilds from source, tests, generates SHA256SUMS, signs build provenance through GitHub's attestation service, and creates the GitHub release and tag. The release command refuses an existing release name. Inspect the exact SHA before retrying a partial run. Remove no published asset to force a retry; publish a corrected new version when bytes have changed.

The maintained wiki pages live in docs/wiki. **Publish handbook** copies them to the initialized GitHub Wiki on main changes. It preserves unrelated custom wiki pages. Submit edits to maintained pages through the repository since a later sync replaces their wiki copies. On a new fork first create a Home page in the Wiki tab, then dispatch the publisher.

| Symptom | Interpretation and recovery |
| --- | --- |
| Missing base commit | Checkout with full history. Verify the event base SHA exists before rerunning. |
| Unknown or missing component | Confirm the ID spelling and domain. Add an owner and declaration, or retain null until placement is known. |
| Startup cycle | Trace the path and identify a real independent bootstrap step. A second component inside the same loop cannot start it. |
| Scope changed | A goal, outage definition or service identity changed. Review with the accountable owner and intentionally rebaseline through your change process. |
| Stale evidence | Re-run the isolated drill or review the age policy. Avoid editing the fingerprint or timestamp to make an old record appear current. |
| Model conflict | Compare the actual recovery path with the plan and the witness record. Reconcile the discrepancy before relying on the result. |
| Model unavailable | Supply an installed local model or author a candidate JSON file. The deterministic evaluator works independently. |
| Release verification fails | Re-download from the same version, verify the checksum, repository and workflow identity, and stop rollout if a mismatch remains. |
