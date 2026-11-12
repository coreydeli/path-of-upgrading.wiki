# Contributing

Thanks for wanting to help. This page covers how changes get in. The
repository's own guide is
[CONTRIBUTING.md](https://github.com/coreydeli/path-of-upgrading/blob/beta/.github/CONTRIBUTING.md),
and it's the one to follow when the two differ.

## Before you start

Open an issue first for anything bigger than a small fix, so you know the
change is wanted. Check the existing issues and pull requests for the same
thing.

Path of Upgrading works on Linux first, on KDE Plasma under Wayland. Keep
operating system code in `src/platform`, and use the platform layer for
anything Windows needs, as [Architecture](Architecture) explains.

## Getting the code

Clone the repository and build it as [Building from Source](Building-from-Source)
says. Then make a branch from `beta`, which is where changes go:

```bash
git checkout beta && git pull --ff-only
git checkout -b trade/your-change
```

Name the branch after its area and the change, as in `trade/signed-out` or
`pob/timeouts`.

## The code

The code is C++20 and QML, built with CMake and Ninja.

- Format it with clang-format before you commit. The `.clang-format` file in
  the repository sets a column limit of 110. CI checks it.
- The build must finish with no warnings. CI builds with warnings as errors.
- Each piece of logic has a test, and a window test must not touch your
  desktop. See [Testing](Testing).
- Comments are short and plain. Explain what isn't obvious from the code, and
  don't make up a reason for it.
- Strings use `u"..."_s`. Keep to the conventions in
  [Architecture](Architecture).

The whole style guide, for code and for the text people read, is
[docs/style-guide.md](https://github.com/coreydeli/path-of-upgrading/blob/beta/docs/style-guide.md)
in the repository.

## User-facing text

Text the user reads is plain English. Don't use en or em dashes, arrows, the
comparison signs for less than or equal and greater than or equal, or ellipses.
Joining with a comma is fine. A `#` stays in stat lines, as the trade site uses it.

## Test data

Use made-up names and items in tests and fixtures. Don't put a real Path of
Building build, a real session ID, or any real personal data in the repository.

## Commits

- Make small commits, one change each, as you'd make them by hand.
- Give each commit a title that is its own. Don't reuse one.
- Stage the files you changed by name, and check the diff before you commit.

## Pull requests

Open the pull request into `beta`, not `main`:

```bash
gh pr create --base beta
```

Fill in the template, `.github/PULL_REQUEST_TEMPLATE.md`, which is what GitHub
shows when you open one. Say what the change does, split into Features, Fixes
and Other changes, and how you tested it. Keep the pull request to one piece
of work.

Start its title with its kind and a colon, then a short sentence, such as
"Feature: Spread the settings pages across a wide window", and give it the
label that matches:

- `Feature:` with `enhancement`
- `Bug:` with `bug`
- `Docs:` with `documentation`
- `CI:` with `ci`, for builds, tests and releases on GitHub Actions
- `Maintenance:` with `maintenance`, for revision passes and tidying

The release notes group the pull requests by those labels. Commit titles
don't get the kind.

A pull request into `beta` can merge once the check named CI passes and its
branch is up to date with `beta`. Merges into `main` make releases, and the
maintainer decides when they happen. See
[Releases and Branches](Releases-and-Branches) for how the branches and the
releases fit together.

## Reporting a bug

Open an issue with:

- what you did, and what you expected
- what happened instead, and any message the popup showed
- your distro, desktop, and how you installed Path of Upgrading
- your Path of Building install, if the problem involves one

Don't put your session ID in an issue. It signs you in to the trade site, so
keep it private. If a log you want to attach has it, remove it first.

See [Troubleshooting](Troubleshooting) for what to check before you report.

## Security

If you find a security problem, don't put the details in a public issue.
Open an issue that only says you have one to report, and wait to hear how to
send the details.
