# Filepact maintenance

Read the README and CONTRIBUTING.md before changing behavior.

- Runtime code is Python 3.11+ and standard-library only.
- Keep the existing report schema, reason codes and exit codes compatible.
- A declaration check never establishes that a target script was run.
- Treat repository roots and input files as read-only; do not execute target code.
- Keep private paths and values out of reports and committed examples.
- Use synthetic fixtures for regression tests.

Run targeted tests for the changed behavior, then the existing suite:

```sh
PYTHONPATH=src python3 -m unittest discover -s tests
python3 examples/walkthrough.py
```

For packaging changes, build and install the wheel into an isolated environment.
Verify both filepact and repo-contract-check from outside the source tree.
Record the commit or working-tree diff, command, runtime and exit code.
A local pass does not replace the current GitHub Actions result.
