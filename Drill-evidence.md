# Drill evidence

The simulation asks whether the declared recovery path can start. A drill asks whether a real isolated business transaction succeeded. Choose a safe environment and a synthetic transaction that your business owner understands. Never import customer payloads or credentials into the evidence file.

## Record an observation

1. Run `check PLAN --format json`. Select the scenario and goal and retain the fingerprint with the exact source commit used for the exercise.
2. Exercise that outage in a separately managed test environment. Submit the transaction, query it by ID, and evaluate every declared acceptance check. For the warehouse, confirm the same order can be read and exactly one pick ticket exists.
3. Record the observation time with a timezone, elapsed seconds, a witness or trusted producer identity, and a reference to the controlled evidence record.
4. Import this record from a trusted producer distinct from the change author when your control procedure requires independence.

| Required field | Value |
| --- | --- |
| version, service, goal, scenario | Integer 1 and exact IDs of the target. |
| commit, fingerprint | Full source Git object ID and the 64-character model fingerprint. |
| observed_at, elapsed_seconds | ISO timestamp with timezone and finite nonnegative duration up to one year. |
| witness, reference | Bounded plain-text attribution and locator. The CLI does not fetch the reference. |
| checks | Boolean result for each declared acceptance check. Missing, extra or failing checks cannot verify a drill. |

```bash
# Format demonstration only. This script creates synthetic observations.
python3 scripts/example_observation.py > /tmp/example-observation.json
python3 -I dist/restart-rehearsal.pyz evidence examples/warehouse/ready.yaml /tmp/example-observation.json --max-age-days 30
```

## Interpret the result

`verified_in_drill` requires matching scope and fingerprint, acceptable age, all and only declared checks passing, and a ready model. `stale` means the relevant model changed or age exceeded the selected threshold. `failed_in_drill` and `incomplete` retain the distinction between a failed and a missing check. `model_conflict` means the supplied passing observation contradicts the current model. An invalid record, unrelated target or future timestamp is an input error.

The verifier records the commit and checks its format. It does not authenticate a witness, verify an external signature or contact a cloud. It intentionally allows an observation to remain current across commits when its dependency fingerprint is identical. Enforce signer identity, commit ancestry, trusted time and evidence retention at your trusted CI or record store as needed. Treat an observation submitted by an untrusted PR as unverified input.
