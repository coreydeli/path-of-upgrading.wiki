# Releases and Branches

Work goes through two long-lived branches, `main` and `beta`, and short
branches cut from `beta`.

## The branches

- `beta` is long-lived and is cut from `main`. It's where the work comes
  together.
- Short branches are cut from `beta`, for one piece of work each. Each goes
  back into `beta` through a pull request.
- `main` gets `beta` through a pull request, when the owner wants a release.

Merges into `beta` are normal. Merging `beta` into `main` makes a public
latest release, so that's the owner's decision, and not part of a pull request
into `beta`.

## Naming branches

Name a short branch for the change, with a prefix that says what kind it is:
`app/`, `core/`, `fix/`, `pob/`, `trade/`, `review/`, `ci/`, `docs/` or
`windows/`, as the existing branches do. Examples from the history are
`pob/timeouts` and `fix/changes-comment`.

Delete a branch once it's merged and has nothing `main` lacks. Delete it on
your computer and on origin:

```bash
git branch -d <branch>
git push origin --delete <branch>
```

## What a beta release is

A beta is only made when it's asked for: by hand, with Run workflow on the
Release workflow, or each night when `beta` has new code that the last release
or beta didn't. Changes to the docs alone don't count, and a merge into `beta`
doesn't make one. A beta is named `v<version>-beta.N`, where `N` counts up from
1 for each beta of the same version. The workflow
`.github/workflows/release.yml` builds the packages for it:

- the Arch package as `<version>betaN`, the form pacman needs
- the Debian package as `<version>~beta.N`, which sorts before the release
- the Fedora package as `<version>~beta.N`, the same way
- the Windows setup exe and the zip
- the AppImage, named `PathOfUpgrading-<version>-x86_64.AppImage`, made on Debian 13
- the source tarball

The beta jobs build with `-DPOU_BETA=ON`, so trade searches start on in a beta.
`release-tag.sh` prints `beta=true` or `beta=false`, and `release.yml` passes
that to the `beta` input of `ci.yml`. `ci.yml` adds `-DPOU_BETA=ON` to the
Debian and Windows configure steps, and `packaging/arch/PKGBUILD` turns the
option on when `pkgver` contains `beta`. `packaging/rpm/path-of-upgrading.spec`
turns it on when the version has a `~` part, as a beta's does.

## What a main release is

Each push to `main` makes the latest release, named `v<version>`. It goes out
once, as `.github/scripts/release-tag.sh` only tags a version that doesn't
exist yet. The release shows as the latest, not as a pre-release.

The release is built without `POU_BETA`, so it has no trade at all: no trade
searches, no Trade page and no results window. The league stays, on the Settings page.

After a main release, raise the version before the next beta. The version
lives in four places, and they must agree:

- `CMakeLists.txt`, on the `project(... VERSION ...)` line
- the newest `<release version>` entry in the AppStream metainfo
- `pkgver` in `packaging/arch/PKGBUILD`
- `Version:` in `packaging/rpm/path-of-upgrading.spec`

`.github/scripts/check-version.sh` checks that they say the same, and CI runs
it.

## The scripts

- `release-tag.sh` works out the version, the tag, whether it's a pre-release,
  whether it's a beta, and the package versions. It prints `beta=true` or
  `beta=false`, and it warns when the tag already exists.
- `release-notes.sh` writes the notes. GitHub's own list of pull requests
  comes first, since the previous tag, then a list of every commit under
  "Every commit". The previous tag is the last beta when the release is a beta,
  and the last main release otherwise. `.github/release.yml` sorts GitHub's
  list into Features, Fixes, Documentation, CI, Maintenance and Other
  changes, by each pull request's label.
- `check-version.sh` checks the four version numbers.

## The release workflow

`release.yml` runs on pushes to `main`, each night at 06:00 UTC (where a beta
is made only when there's new code), by hand, and on pull requests that change
how releases are made, `ci.yml` among them. A pull request only checks
them and doesn't release. The jobs run in this order:

1. Source works out the version and the tag, and makes the source tarball.
2. Build runs the CI workflow, `ci.yml`, with a job for each platform that
   builds and tests it. When there is something to release, or on a pull
   request, each job also makes its package from the same build, so the
   packages are what the tests ran on. On Arch Linux, `makepkg` builds, tests
   and packages in one go, and on Fedora `rpmbuild` does the same. A branch
   that changes nothing but Markdown files, the `docs` folder or the issue
   forms skips these jobs, and they show as skipped, which counts as a pass. Pushes to `main` always build. A merge into `beta` isn't built again, as its
   pull request was.
3. Release makes the GitHub release with `gh release create`, and a
   `SHA256SUMS` file for every file in it. It runs only when every platform
   has passed.

## Commit titles

Commit titles aren't reused. Each commit gets its own title, so the release
notes list each change once. If a title is used already, change the wording.

Keep commits small, as one change each, and push the branch often.

## Pull requests

Open a pull request from your branch into `beta`:

```bash
gh pr create --base beta
```

Merge it as a merge commit, and keep the branch's history:

```bash
gh pr merge <number> --merge
git checkout beta && git pull --ff-only
```

A pull request into `beta` can merge once the check named CI passes, and its
branch is up to date with `beta`. The CI check is the last job in `ci.yml`,
and passes once every other job has passed or been skipped, as they are for
a change to the docs only.

After it's merged, check that `beta` builds with no warnings and that
`ctest -j8` passes on it. See [Testing](Testing).

## Checking a release

Before a main release, check that:

- the newest beta's release run is green, on Arch Linux, Debian 13, Fedora and Windows
- the four version numbers agree
- the release notes list the changes you expect
- the packages install and run, at least on Arch, Debian 13 and Fedora
- the AppImage starts on a clean Fedora and a clean Arch Linux

The owner decides when a main release goes out.
