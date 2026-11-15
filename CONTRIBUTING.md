# Contributing to sync2kindle

Bug reports, documentation improvements, tests, and code changes are welcome.
Please read these guidelines before opening an issue or pull request.

## Before you begin

- Read the [user guide](docs/guide.md) and relevant documentation.
- Search existing [issues](https://github.com/rupor-github/sync2kindle/issues)
  and [pull requests](https://github.com/rupor-github/sync2kindle/pulls) for the
  same problem.
- **Open or join an issue before changing code**, even for a small bug fix.
  Discuss the problem and your proposed approach there first.
- Documentation-only corrections do not need an issue.

Explain what is wrong and what a good outcome would look like. This gives
maintainers a chance to discuss the approach before anyone spends time on code
and review.

## Reporting bugs

The most useful diagnostic is the complete **`sync2kindle-report.zip`** archive.
Add **`--debug`** (or `-d`) before the command to create it. For example:

```sh
s2k --debug mtp
```

Use the same command, configuration, and options as the failing run, with these
precautions:

- **Keep backups.** Debug mode is not a dry run. USB and MTP sync can still copy
  or delete books. Add `--dry-run` if a preview is enough to show the problem.
- **For `mail`, debug mode saves messages instead of sending them.** Without
  `--dry-run`, it can still update history, so later runs may skip those books.
  It does not test the SMTP connection.
- **Review the archive before sharing it.** It can contain configuration,
  history, device identifiers, book names, local paths, cover images, and saved
  e-mails with book attachments. Remove private information, including
  credentials and e-mail addresses. If necessary, reproduce the problem with
  shareable data and generate a new report.

Attach the full reviewed archive rather than selected files or log excerpts.
It contains most technical details, so you do not need to repeat those in the
issue.

Also tell us:

- What you expected and what happened instead.
- How to reproduce the problem, including anything the report cannot show.
- Your Kindle model, connection method, and firmware version if relevant.
- For sync problems, which books you added, changed, or deleted on each side
  before the failing run.

If no report was created, include `s2k --version`, your operating system and
processor architecture, the exact command, relevant settings with secrets
removed, and any error messages. If the problem affects a particular book,
provide a small sample you have permission to share.

The report defaults to `sync2kindle-report.zip` in the current directory. Change
its location with `reporting.destination`; check the log for the actual path.
See [Troubleshooting](docs/guide.md#troubleshooting) for more detail.

## Suggesting features

Describe what you are trying to do, what gets in the way, and what you would
like to happen. Examples and alternatives help.

The project focuses on simple, reliable day-to-day Kindle synchronization.
Opening an issue starts a discussion; it does not guarantee that a feature
will be added.

## Development and testing

### Prerequisites

The main development tasks run on Linux and macOS. The cross-release tasks run
on Linux.

- Install the Go version specified in [`go.mod`](go.mod). Tasks use
  `GOTOOLCHAIN=local+path`, so the matching toolchain must already be installed.
- Install [pre-commit](https://pre-commit.com/). The default build uses it to
  install the repository's Git hooks.
- For full Linux and macOS builds, install a C toolchain, `pkg-config`, and the
  libmtp development files. On Ubuntu, the libmtp package is `libmtp-dev`.
  On macOS, use `brew install pkg-config libmtp` and the Xcode command-line tools.
- For Go changes, have `goimports-reviser` and `gopls` available on your `PATH`.

The project includes [Task](https://taskfile.dev/) as a Go tool; there is no need
to install Task separately.

The Linux and macOS MTP drivers use CGO and libmtp. Windows MTP uses native
COM/WPD and does not require CGO. The macOS USB mass-storage driver uses native
Disk Arbitration and IOKit APIs.

### Build and test

From the repository root:

```sh
# Build build/s2k, compile tests, and run static analysis.
go tool task

# Run tests.
go tool task test

# Run static analysis.
go tool task lint

# Run focused synchronization tests.
PACKAGES='./sync' go tool task test -- -run=TestPrepareActions
```

The default task compiles tests but does not run them; use `go tool task test`
to run them. Tasks generate `misc/version.go`, so do not edit that file manually.
See [`Taskfile.yaml`](Taskfile.yaml) and
[`.pre-commit-config.yaml`](.pre-commit-config.yaml) for the task and hook definitions.

Maintainers use [Jujutsu (`jj`)](https://jj-vcs.dev/) for version control.
Git-based forks and pull requests are welcome too.

### Check your changes

Follow the surrounding code style. Format each changed Go file with
`goimports-reviser`, then check it with `gopls`. Replace `path/to/changed.go`
with your file paths:

```sh
GOFLAGS=-mod=mod goimports-reviser -format -set-alias -company-prefixes github.com/rupor-github path/to/changed.go
gopls check -severity=hint path/to/changed.go
```

If `goimports-reviser` is unavailable, use `gofmt` and check imports manually.
Fix all `gopls` diagnostics, then run the relevant tests and static analysis.

- Add or update tests when behavior changes. For a bug fix, add a regression
  test where practical.
- Update documentation when a change affects users.
- For sync changes, test action planning and history handling. Check that books
  found only on the device and absent from history are left alone.
- For driver changes, say which operating systems, connection methods, and
  devices you tested. Preview with `--dry-run` before testing deletions.
- After changing dependencies, run `go tool task tidy` and `go tool task vendor`.
  Release builds use the vendored dependencies.

## Submitting a pull request

For code changes, link the issue where you discussed the problem and approach.
Only documentation-only corrections are exempt.

1. Fork the repository and create a branch for your change.
2. Keep the pull request focused on one issue; avoid unrelated refactoring or formatting changes.
3. Use clear commit messages explaining the purpose of the changes.
4. Run the relevant tests and checks. Say what you ran and explain any failures
   or checks you could not run.
5. Open a pull request explaining the problem, your solution, and any
   compatibility changes. Include before-and-after examples when helpful.
6. Respond to review feedback and update your branch as needed.

Do not include compiled binaries, private data, or unrelated generated files.

Maintainers may request changes or decline work that does not fit the project's
scope or maintenance needs. Reviews happen as time permits; there is no
guaranteed response time.

## AI-assisted contributions

You may use AI tools, but you must stay involved and take responsibility for
everything you submit.

- Review and fully understand all submitted code, documentation, and tests.
- Check that the result works and addresses the issue; do not rely on the tool's claims.
- Be ready to explain your choices, discuss trade-offs, and respond to review feedback.
- The issue-first requirement for code changes applies equally to AI-assisted contributions.

Do not submit generated work you cannot understand or explain. You must be its
first human reviewer, not leave that responsibility to the maintainers.

## Community conduct

Be respectful and constructive in issues, pull requests, and reviews. Discuss
ideas and code, not people. Harassment and abusive behavior are not acceptable.

## Licensing

By submitting a contribution, you agree that it may be distributed under the
project's [GNU General Public License v3.0](LICENSE). Only submit work you have
the right to contribute, and preserve copyright notices and third-party license
information.
