# Scaffolding refresh review

Base `00082a3` includes the Homebrew cask migration.

## Template audit

- CI grants read-only contents access and cancels superseded runs. Path
  filters keep `docs/CLI-REFERENCE.md` and `tests/` eligible. Scrut uses a
  contained non-live runner and a checksum-pinned download. Checkout leaves
  token persistence disabled. The opt-in `make test-cli-live` runs
  `tests/live.md`.
- Gitleaks grants read-only contents access. Push, pull request, dispatch,
  and scheduled scans can each run to completion. The caller keeps the default
  config lookup and `tool: gitleaks`. The base contains `.gitleaks.toml`.
- The release queue retains up to 100 pending tagged runs during publication.
  The caller passes `go.mod` and keeps GoReleaser 2.20.4, the tap secret
  contract, and the cask's declarative install steps.
- Dependabot checks GitHub Actions and Go modules weekly. Each entry groups
  major updates separately from minor and patch updates.
- EditorConfig, Prettier, and Markdownlint cover the project's text formats.
  Prettier preserves embedded examples and skips Scrut snapshots. The Make
  targets remain the enforced local checks.
- The refresh kept the MIT license, canonical agent config, Go checks, Scrut
  fixture layout, optional scanner selection, project-specific conventions,
  and release changelog.

All three reusable workflows share the v6.0.0 commit. The v5 changes
to npm and Pages inputs do not apply to this repository. The v6 scanner
reads Gitleaks configuration from the PR base, redacts findings, and
logs metadata. This caller passes no custom allowlist or scanner flags.
There are no direct calls to either scanner action.

[v5.0.0 release notes](https://github.com/cboone/gh-actions/releases/tag/v5.0.0)
· [v6.0.0 release notes](https://github.com/cboone/gh-actions/releases/tag/v6.0.0)

GitHub Actions supports `queue: max` to retain multiple pending runs.
The installed Actionlint v1.7.12 predates that key. [GitHub
concurrency documentation][queue].

[queue]: https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency

## Anti-patterns and cleanup

The Nit round found one Important issue. Reruns keep their original ref
and could cancel newer CI runs. CI groups reruns by run ID and initial
runs by ref. The release queue serializes tap writes.
[GitHub rerun behavior][rerun].

Cleanup gave path filters a shared anchor and Go files a shared selector.
Scrut inherits the workflow's read-only grant.

The Important round found that rerunning an older tag can republish an older
Homebrew cask. The same path exists on the base. GitHub orders runs by when
they start waiting for the concurrency group. The queue serializes publication.
The publisher selects the version. The conductor retained it as an Important
follow-up for the cask owner. The release group follows the template. The CI
workflow documents the Markdown inputs its tests read.

End state: ended: fixes changed no behavior in the Important round.

[rerun]: https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs

## Local verification

- Parsed concurrency, permissions and Dependabot settings. Expanded
  the YAML alias and checked that push and PR exclusions match.
- Checked representative ignored prose and eligible CI inputs, including
  CLI reference, Scrut, Go code and workflow edits. Evaluated the
  documented grouping expression for initial runs and older reruns on
  branch and PR refs. GitHub CI will exercise the initial-run path.
- The contained Scrut preflight and all 17 help snapshots passed.
- GoReleaser 2.20.0 validated the unchanged configuration locally.
  The release workflow still pins 2.20.4.

## Correctness review

The Nit round found Important Gitleaks cancellation defects. A replacement
push scan can miss a discarded commit. A push can cancel a scheduled scan.
The conductor approved auditing new concurrency blocks that could cancel
runs whose results are still needed.

- CI keeps same-ref cancellation for initial runs and isolates reruns.
- Gitleaks has no concurrency cancellation across or within event types.
- Release serializes tag runs and retains pending runs with `queue: max`.

The tests reviewer rated the lack of live release-queue validation Important.
The conductor approved recording it as a limitation. Checked the queue
setting against GitHub's syntax, the exact reusable workflow inputs and
release asset names, and the unchanged cask configuration. GitHub PR CI
exercises Go, Scrut, and Gitleaks. The tag-triggered release still needs
separate live validation.

The Important round confirmed the release verification limitation and
clarified the queue order in this record. The code review found no
remaining issues in scope. End state: ended: fixes changed no behavior.

<!-- checked-plants:start -->

## Verified plants and controls

plant ci-rerun: named assertion reached; red exit 1; restored; green exit 0.

plant scan-cancel: named assertion reached; red exit 1; restored; green exit 0.

plant release-queue: named assertion reached; red exit 1; restored; green exit 0.

Evidence: `/private/tmp/fm-concurrency-plants.zsQFDjiM/verified/results.json`.

<!-- checked-plants:end -->

## Trim pass

Shortened the CI path filter and rerun comments and the review prose.
The pass kept version comments, recorded decisions, and generated evidence.
