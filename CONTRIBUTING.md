# Contributing

Public repo: https://github.com/homayoun-safarpour/trace-gate

## Local loop

These are the commands of the CI `test` job.

```bash
python -m pip install -r requirements-ci.txt
python -m ruff check src tests scripts integrations
rm -rf dist
python -m build --no-isolation
python -m pip install --no-index --no-deps --force-reinstall dist/*.whl
python scripts/verify_distribution.py --dist-dir dist
```

`rm -rf dist` comes first because an old wheel left in `dist/` makes the
install step fail, and `scripts/verify_distribution.py` needs exactly one
wheel and one source archive there. CI starts from a fresh checkout, so it
does not need this step.

The `test` job is not all of CI. `.github/workflows/ci.yml` also runs:

- `promptfoo`: installs the pinned Promptfoo runtime with npm and runs
  `integrations/promptfoo/verify_integration.py` and
  `integrations/opentelemetry-js/verify_integration.py`. It needs Node.
- `loop-engine`: checks out the pinned `agent-loop-engine` and runs
  `integrations/loop-engine/verify_integration.py`.
- `action`: runs the GitHub Action in `action.yml` on a passing and a
  blocked trajectory.
- `release-ready`: passes only when the four jobs above pass.

Two more check workflows run on their own: `consequence-bench.yml` and
`pr-recorded-trace.yml`. `publish.yml` runs only when a release is published.
Read `.github/workflows/` for the exact steps. The local loop above lints
`integrations/` but does not run the integration verifiers or the Action; if
you change anything under `integrations/` or `action.yml`, run that job's
steps too, or let CI run them on the pull request.

## Pull requests

1. One change per pull request.
2. A named pytest lock if you add a README claim.
3. Open a PR against `main`. Do not leave work only on a long-lived branch.
