# Installation and quickstart

Use the bundled CLI on a workstation, build agent, or air-gapped Linux host with Python 3.10 or later. The archive contains the application, its pinned pure-Python YAML reader and both licenses. Download it once through your approved software-distribution process. Local checks perform no network requests.

## Reproduce the article

```bash
git clone https://github.com/Huzefaaa2/restart-rehearsal.git
cd restart-rehearsal
git checkout v1.0.0
python3 -I dist/restart-rehearsal.pyz --version
python3 -I dist/restart-rehearsal.pyz check examples/warehouse/ready.yaml
python3 -I dist/restart-rehearsal.pyz check examples/warehouse/blocked.yaml --policy advisory
python3 -I dist/restart-rehearsal.pyz check examples/warehouse/half-fix.yaml --policy advisory
```

The first model can reach order intake. The second stops at the runner. The third gets past the runner’s location and stops at its sign-in dependency. Set the policy to strict to use a nonzero exit for an unresolved business path.

## Install the release asset

```bash
gh release download v1.0.0 -R Huzefaaa2/restart-rehearsal -p restart-rehearsal.pyz -p SHA256SUMS
sha256sum --check SHA256SUMS
gh attestation verify restart-rehearsal.pyz -R Huzefaaa2/restart-rehearsal
python3 -I restart-rehearsal.pyz --help
```

The checksum checks transfer integrity. The attestation ties the artifact to a GitHub build identity. Keep the exact version and verified digest when mirroring it internally.

## Bring your first workload

1. Ask a business owner to choose one observable outcome and its acceptance checks.
2. Copy a sample plan to the root of the workload repository as `recovery.yaml`.
3. Replace sample owners and regions. Give an uncertain component a null domain so the report shows missing knowledge.
4. Introduce a deliberate dependency on the failed region in a test branch. Confirm the report names the correct owner.
5. Enable the [GitHub integration](GitHub-integration). Switch from advisory to enforcement after the team has reviewed its baseline.

For source installations, create a virtual environment and run `python -m pip install .` from the cloned revision. The executable is then `restart-rehearsal`. Contributor installation with `-e .` is documented in the README.
