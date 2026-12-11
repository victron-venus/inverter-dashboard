# Toolkit CI pin alignment

## Problem

Every consumer repo pins the shared `venus-os-ci-toolkit` reusable workflow in two places:

1. `.release-policy.json` — `versioning.toolkit_revision` (and `fuzzing.toolkit_ref`)
2. `.github/workflows/*.yml` — `uses: victron-venus/venus-os-ci-toolkit/.github/workflows/<name>.yml@<sha>`

When the toolkit releases a new revision, both places must be updated together. If they drift, `test_typescript_ci_pin.py` fails and **every PR in that repo fails** (the test asserts the workflow `uses:` SHA equals `versioning.toolkit_revision`).

## Symptom

```
FAIL: test_ci_browser_matrix_uses_versioned_toolkit_revision
AssertionError: '...typescript-ci.yml@<old>' != '...typescript-ci.yml@<new>'
```

## Fix

Align both locations to the latest **released** toolkit revision (`28ff8fea` — the most recent commit on toolkit `main` whose subject starts with `release:`).

## Verification

Run the pin test in the consumer repo:

```bash
python3 .github/workflow-tests/test_typescript_ci_pin.py
```

## Bulk alignment tool

`align-toolkit-pin.py` (kept at the `victron` parent dir, not inside any git repo) rewrites every consumer repo at once:

```bash
# dry-run — shows what would change
python3 align-toolkit-pin.py

# apply — rewrites policy + all toolkit workflow pins to the latest released revision
python3 align-toolkit-pin.py --apply
```

It is idempotent and only touches `.release-policy.json` and `.github/workflows/*.yml`. It skips `artifacts/`, `output/`, `.local/`, and the toolkit repo itself.

## Procedure for a future toolkit bump

1. Merge the new released revision into `venus-os-ci-toolkit/main`.
2. Run `python3 align-toolkit-pin.py --apply` from the `victron` parent dir.
3. For each repo with changes: create a feature branch (never push direct to `main`), commit only toolkit files, push, open a PR targeting `main`.
4. Confirm `test_typescript_ci_pin.py` passes in each repo before merging.

## Files touched per repo

- `.release-policy.json` (`versioning.toolkit_revision`, `fuzzing.toolkit_ref`)
- `.github/workflows/*.yml` (every `victron-venus/venus-os-ci-toolkit/.github/workflows/*.yml@<sha>`)
