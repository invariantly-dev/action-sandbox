# action-sandbox

Public QA fixtures for the [invariantly GitHub Action](https://github.com/invariantly-dev/invariantly). No secrets, read-only workflows.

- `invariants.yml`: the documented setup (`fetch-depth: 0`).
- `shallow.yml`: the same with the default shallow checkout; expected to exit 2 with a `fetch-depth: 0` hint.
- Open PRs `qa/advisory` and `qa/uncovered` are long-lived regression fixtures. After each Action release, update the SHA in both workflows and re-run them.
- Both workflows are self-asserting: the Action runs with `continue-on-error`, then an `expect` job reads the Action job's log and checks the outcome, exit code and text expected for the PR branch (`expect: …` steps). Green means the Action behaved as expected; a branch with no expectation fails. To re-run after a change on `main`, merge `main` into each `qa/*` branch (a `pull_request` run uses the workflow from the PR merge ref).
