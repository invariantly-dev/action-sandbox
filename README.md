# action-sandbox

Public QA fixtures for the [invariantly GitHub Action](https://github.com/invariantly-dev/invariantly). No secrets, read-only workflows.

- `invariants.yml`: the documented setup (`fetch-depth: 0`).
- `shallow.yml`: the same with the default shallow checkout; expected to exit 2 with a `fetch-depth: 0` hint.
- Open PRs `qa/advisory` and `qa/uncovered` are long-lived regression fixtures. After each Action release, update the SHA in both workflows and re-run them.
