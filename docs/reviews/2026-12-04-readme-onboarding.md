# README onboarding review

Base `00082a3`. The first push follows the full local review order after
the small-change review found an onboarding defect.

## Codex correctness review

The small-change Nit round reviewed code and comments at `d0b8cc2` and
found no lasting changes from the reviewers. Error handling, tests, and
types were outside that documentation snapshot. The comments review
reported the absent Linux token-entry step as Important. It prevents the
first setup from completing, so an interactive read was added in
`553977a`. That finding moved the branch to the full review order, with
the initial run counted as its correctness Nit round.

The first Important round at `4bcbc1b` covered code, errors, tests and
comments. Important findings were taken. The Go install note now names
the binary directory. The fixture stages the README with the manifest,
distinguishes fixture errors from assertions, exercises scripted input
with stdin at EOF, and checks each argument. The validation note and
the script's credential boundary are stated in the README.

The second Important round at `bebe613` found that the Linux prompt
fixture fed the token through a pipe and could pass when the example
bypassed the tool's native prompt. The conductor approved a class
audit of credential checks that supply a sample through a different
channel from the documented command. Both native cases now require
terminal stdin and the scripted case starts with stdin at EOF.
The evidence also covers missing arguments, extra arguments, argument
grouping, empty input, leaked shell state, and lost stdin delivery.
The fixture exists in the evidence only, so its former reproducibility
and diagnostic issues do not affect the branch. The optional simulated
keyring failure was left outside the class audit. The README now names
the Linux package as well as the Secret Service prerequisite.

Correctness end state: ended: fixes changed no behavior in credential
commands after the second Important round.

## Anti-patterns and cleanup

The anti-pattern and four cleanup aspects ran read-only through Codex.

- Nit round, `553977a`. Important shell-state finding taken. A previously
  exported variable could pass the token to `secret-tool` in the child
  environment, and tracing could print it. The next candidate disables
  tracing and clears the inherited variable. Nit findings about the
  macOS confirmation prompt, the Bash prerequisite, the implicit role
  of `fm session`, and the compressed empty-input guard were addressed.
  The duplicate authentication concern was partly addressed by listing
  the commands separately. The existing Claude Code guide's token
  commands and the runbook's draft-preview conflict were reported as
  Important and recorded for follow-up. Both predate the README change.
- Important round, `05dced2`. The anti-pattern review reproduced the
  same child-environment export with Bash `allexport` enabled. This is
  Important because the token enters the external process environment.
  No fix was applied in this round. The review also reported the
  missing `secret-tool` and Secret Service prerequisites as Important.
  The cleanup aspects reported only suggestions below the round
  threshold. No lasting changes were found in that cleanup review.

The Important round stopped on a recurring defect. The conductor
approved the class audit for README token examples that send tokens
through shell state into a child process. Interactive Linux setup
switched to the native prompt, with script input documented separately.
The second Important round found that the checked plant runner needed
the README staged with its manifest. The fixture now handles staging.
The test matrix uses distinct shell modes, and the Linux stubs share
their command contract. Prose-based fixture anchors remain local to
the fixture to keep internal test markers out of the quickstart.

## Validation and pending work

- `make vet fmt lint test` exited 0 on `d0b8cc2`.
- Stubs confirmed that Bash and Zsh read valid sample input, reject empty
  input, clear an inherited export under default shell options, and
  suppress ordinary tracing on `05dced2`. The Bash `allexport` probe
  exited 42 after detecting the sample token in a child environment.
- The non-live `make test-ci` suite was queued behind the shared lock.

## Credential example audit

- macOS Keychain prompt and Linux Secret Service prompt. Checked terminal stdin
  and exact arguments. Each has its own prompt-bypass and argument plants.
- Linux script input. Checked token delivery from the caller's variable,
  child environment, tracing, and empty input.
- `FM_CREDENTIAL_COMMAND` entry. Checked the command string against
  `cmd/root.go`.
- 1Password config example. Checked the unchanged `op://` secret reference
  and credential command alias.
- `fm session` and `fm list`. Checked their options and credential resolution
  against source.

macOS prompt and confirmation were checked against the built-in
`security help add-generic-password` output and
[Apple's Keychain source](https://github.com/apple-oss-distributions/Security/blob/main/SecurityTool/macOS/keychain_add.c#L510-L549).
The [libsecret manual](https://manpages.debian.org/bookworm/libsecret-tools/secret-tool.1.en.html#STORE)
confirms terminal prompting and exact stdin bytes. Both native examples
ran on disposable pseudoterminals. Each example ran under default Bash,
with an explicit export, with `allexport` enabled, and with an explicit
export plus tracing. The scripted example also had to reject an empty
`FM_TOKEN` before calling the stub. No tests used a live credential store.

The archived stage contains the checked runner manifest, the test scripts,
and the exact README used in the checks. The README was byte-compared
with the working copy before the verification files were removed from the
branch. The fixture checkpoint is available on the local pre-tidy branch.
The final prose trim left all Bash examples byte-identical.

<!-- checked-plants:start -->

## Verified plants and controls

plant macos-argv: named assertion reached; red exit 1; restored; green exit 0.

plant linux-argv: named assertion reached; red exit 1; restored; green exit 0.

plant script-export: named assertion reached; red exit 1; restored; green exit 0.

plant script-trace: named assertion reached; red exit 1; restored; green exit 0.

plant script-empty: named assertion reached; red exit 1; restored; green exit 0.

plant macos-word: named assertion reached; red exit 1; restored; green exit 0.

plant linux-word: named assertion reached; red exit 1; restored; green exit 0.

plant script-stdin: named assertion reached; red exit 1; restored; green exit 0.

plant macos-pipe: named assertion reached; red exit 1; restored; green exit 0.

plant linux-pipe: named assertion reached; red exit 1; restored; green exit 0.

Evidence: `/private/var/folders/52/k6wl64d16fb3hf60p98djgxc0000gp/T/tmp.63u5MCp8hV/evidence/results.json`.

<!-- checked-plants:end -->

## Trim pass

The comment pass proposed no changes. The prose pass shortened the
introduction and the session check. Two proposals were declined.

- The Go binary directory text states how Go selects the directory.
  The proposed wording could read as a step to set `GOBIN`.
- The token link identifies Fastmail's instructions. The proposed wording
  could suggest that the link opens the token creation screen.
