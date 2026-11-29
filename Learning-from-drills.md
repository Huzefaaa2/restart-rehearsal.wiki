# Learning from drills

An ARISE-inspired reviewer proposes questions from missed dependencies. The underlying research uses corrections derived from failures and tests general rules against held-out tasks. This implementation adapts that idea to architecture review. The dependency graph remains deterministic. See [the ARISE preprint](https://arxiv.org/abs/2611.23588).

## Try it offline

```bash
python3 -I dist/restart-rehearsal.pyz score examples/review/question.json examples/review/held-out.json
python3 -I dist/restart-rehearsal.pyz review examples/warehouse/ready.yaml examples/review/question.json
```

The bundled synthetic dataset has two healthy and two defective examples. The baseline gets 2/4 correct. The example question produces 4/4 and zero new false alarms on this small fixture. These numbers demonstrate the scoring mechanism. Evaluate locally on representative cases before adopting a question.

A candidate includes version, ID, question text, trigger facts under `when_all`, and training case IDs under `learned_from`. It applies only when every trigger is listed in the workload’s `review_facts`. The review command is advisory. The scoring dataset supplies an independent human label (`needs_review`) and the baseline decision (`baseline_flag`). The candidate adds a flag to the baseline when its conditions hold. Eligibility requires more correct answers and zero newly introduced false alarms. Overlapping training IDs, duplicate held-out IDs and a one-class dataset are rejected.

## Draft a new candidate locally

Author a JSON rule directly, or start an existing Ollama service with an installed model on 127.0.0.1 port 11434. Supply its local model name:

```bash
python3 -I dist/restart-rehearsal.pyz propose examples/review/miss.json --model YOUR_LOCAL_MODEL > candidate.json
python3 -I dist/restart-rehearsal.pyz score candidate.json examples/review/held-out.json
```

Only the training facts and short miss description are sent to the explicitly selected local model. Its output must satisfy the rule schema and use a nonempty subset of the supplied facts. The CLI rejects malformed responses and returns exit 2 when the service is unavailable. It never runs generated code.

An owner reviews the wording, benchmark and intended operating scope in a normal pull request. Store the approved version in your own policy repository and pin it in the review job. Re-evaluate periodically on fresh scenarios and retire noisy questions. No network service or model is used during check, diff, score or review.
