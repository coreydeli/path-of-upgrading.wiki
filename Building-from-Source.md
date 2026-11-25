# Building from Source

This page is for building Path of Upgrading yourself. If you only want to use
it, get a release from the
[releases page](https://github.com/coreydeli/path-of-upgrading/releases)
instead, as [Installing](Installing) says.

## Requirements

Path of Upgrading needs these to build. The minimum versions are the ones
Debian 13 has.

- A C++20 compiler, CMake 3.21 and Ninja
- Qt 6.8 or newer, with Core, Gui, Network, Widgets, Qml, Quick, Quick
  Controls 2 and DBus. Test and QuickTest are for the tests.
- KDE Frameworks 6.13 or newer: Kirigami, Declarative, ColorScheme, I18n,
  GlobalAccel, GuiAddons, Notifications, StatusNotifierItem, WindowSystem,
  DBusAddons and Config. GuiAddons is for the clipboard on Linux, and Windows
  doesn't need it. Config is for the style plugin and the tests. Windows also
  needs IconThemes.
- Kirigami Addons 1.7 or newer
- LayerShellQt 6
- Qt6Keychain
- The xcb libraries: xcb, xcb-keysyms, xcb-randr, xcb-xfixes and xcb-xtest
- zlib, which the build finds for Path of Building codes
- The QML module `QtQuick.Shapes`, which the app loads when it runs. On Debian
  13 it's `qml6-module-qtquick-shapes`.

The scripts in
[`.github/scripts`](https://github.com/coreydeli/path-of-upgrading/blob/beta/.github/scripts)
list the package names on Arch Linux and Debian 13:
[install-arch.sh](https://github.com/coreydeli/path-of-upgrading/blob/beta/.github/scripts/install-arch.sh)
and
[install-debian.sh](https://github.com/coreydeli/path-of-upgrading/blob/beta/.github/scripts/install-debian.sh).
[install-fedora.sh](https://github.com/coreydeli/path-of-upgrading/blob/beta/.github/scripts/install-fedora.sh)
installs what the RPM spec needs on Fedora. Other distros call the packages by
close names.

To run it, you need a secret service for the keyring (KWallet on Plasma), a
system tray that shows StatusNotifierItem icons, and Path of Building if you
want to import builds. See the [README](https://github.com/coreydeli/path-of-upgrading/blob/beta/README.md#requirements).

## Getting the code

Clone the repository from GitHub. Work on `beta`, which is where branches are
merged, or on `main` for the last release:

```bash
git clone https://github.com/coreydeli/path-of-upgrading.git
cd path-of-upgrading
git checkout beta
```

Or unpack the source tarball from a release, which is named
`path-of-upgrading-<version>.tar.gz`.

## A debug build

A debug build has the symbols and the checks you want while you change code.
Configure it into a folder called `build`, then build:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

The build must finish with no warnings, as CI treats them as errors. See
[Testing](Testing) for how to run the tests.

## A release build

A release build is the one you install or hand to someone else:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Pass `-DBUILD_TESTING=OFF` to leave out the tests.

## A beta build

A beta is built with one more option:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DPOU_BETA=ON
cmake --build build
```

`-DPOU_BETA=ON` makes the build a beta, which starts with trade searches on. The
option is off by default, so a build without it has no trade at all: no Trade
page and no results window. The beta releases are built with it. A build without it still has the league, on the
General page.

## Path of Exile account options

Linking a Path of Exile account needs three settings from Grinding Gear Games.
They're empty by default, and the account section on the Characters page
stays hidden until all three are set, in a beta. Grinding Gear Games isn't
registering new apps for now, so no build has them yet, and you can leave them
out:

- `POU_POE_CLIENT_ID` is the OAuth client id that Grinding Gear Games gave the app.
- `POU_POE_CONTACT` is a contact that Grinding Gear Games can reach about the
  app. It goes in the User-Agent of the requests to them.
- `POU_POE_REDIRECT_PORTS` is the loopback ports on 127.0.0.1 that are registered
  as redirects, separated by commas, such as `49082,49083,49084`. The sign-in
  hears back on one of them.

They go on the configure step with the beta option:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DPOU_BETA=ON \
    -DPOU_POE_CLIENT_ID=<client id> -DPOU_POE_CONTACT=<contact> \
    -DPOU_POE_REDIRECT_PORTS=49082,49083,49084
```

See [Characters and Builds](Characters-and-Builds#your-path-of-exile-account-betas-only)
for what the card does.

Two more are for trade searches as the linked account, once Grinding Gear
Games offers them:

- `POU_POE_TRADE_SCOPE` is the OAuth scope that allows trade searches.
- `POU_POE_TRADE_URL` is the API address the searches go to. It has to be an
  https address.

There's no such scope or address yet, so both stay empty, and the Trade page
only offers the session ID. With both set, it has a Search with choice
between the session ID and the account.

## Running it from the build folder

The program is in the build folder, so you can run it without installing:

```bash
build/src/path-of-upgrading
```

It takes these options:

- `--background` starts with only the tray icon, without the window
- `--help` lists the options
- `--setup` shows the setup guide again
- `--version` prints the version

Starting it while it's already running shows the window that is open, rather
than a second copy.

## Installing to ~/.local

Install it for you alone, with its entry in the application menu:

```bash
cmake --install build --prefix ~/.local
```

That installs the program, the Kirigami style plugin, the desktop file, the
icon, the AppStream metainfo, the notifications file, the color scheme and the
font licenses. To install for everyone, use `sudo cmake --install
build`, which puts it in `/usr/local`.

To remove an install made this way, run this in the source folder, with `sudo`
if you installed it for everyone:

```bash
xargs rm < build/install_manifest.txt
```

## The Arch Linux package

The package is in `packaging/arch`. Its PKGBUILD downloads the release's source
tarball from GitHub, unless a file with that name is already in the folder. To
build from your own copy, make the tarball from the repository first, then run
`makepkg` in the folder. `makepkg` won't run as root, and `-s` installs
what the package needs with pacman:

```bash
git archive --prefix=path-of-upgrading-0.7.0/ -o packaging/arch/path-of-upgrading-0.7.0.tar.gz HEAD
cd packaging/arch
makepkg -s
```

Use the version in `CMakeLists.txt` and the PKGBUILD in place of `0.7.0`.
The release builds set the version this way, and check that the four say
the same, the RPM spec's `Version` included. The PKGBUILD also turns on
`POU_BETA` when `pkgver` contains `beta`, as the beta packages do. See
[Releases and Branches](Releases-and-Branches).

## The Debian package

On Debian 13, make the package with `cpack` in the build folder, after a
release build:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
cd build
cpack
```

`cpack` makes a `path-of-upgrading_*.deb` file in the build folder. Install it
with apt, which installs what it depends on:

```bash
sudo apt install ./path-of-upgrading_*.deb
```

The package lists the QML modules the app loads at run time, which the libraries
don't show, such as `qml6-module-qtquick-shapes` for `QtQuick.Shapes`. It also lists `layer-shell-qt`, the Wayland plugin the overlay
uses, which Debian keeps apart from the library the app links. See
`packaging/debian.cmake` in the repository for the details.

## The Fedora package

On Fedora, `install-fedora.sh` installs what the RPM needs. It runs `dnf`, so
run it as root:

```bash
sudo sh .github/scripts/install-fedora.sh
```

`rpmbuild` builds the package from `packaging/rpm/path-of-upgrading.spec`. It
reads the source from `~/rpmbuild/SOURCES`, so make the tarball there first,
from the repository, as CI does:

```bash
mkdir -p ~/rpmbuild/SOURCES
git archive --prefix=path-of-upgrading-0.7.0/ -o ~/rpmbuild/SOURCES/path-of-upgrading-0.7.0.tar.gz HEAD
rpmbuild -bb packaging/rpm/path-of-upgrading.spec
```

Use the version in `CMakeLists.txt` in place of `0.7.0`. Add `--with werror`
to fail the build on a warning, as CI does, and `--without check` to skip the
tests, which need an X server and a bus. The package is in
`~/rpmbuild/RPMS/x86_64`.

## The AppImage

On Debian 13, `package-appimage.sh` makes the AppImage from a release build, as the
release does. The script is made for Debian 13, where CI runs it in a container with the
tools it needs installed: curl, binutils, file, qt6-wayland, qt6-svg-plugins and
layer-shell-qt. Give it the build folder and the version, from an empty folder:

```bash
mkdir dist
cd dist
sh ../.github/scripts/package-appimage.sh ../build 0.7.0
```

That makes `PathOfUpgrading-0.7.0-x86_64.AppImage` in `dist`. The script downloads two
tools, linuxdeploy and its Qt plugin, and checks each one's SHA-256 checksum before it
runs it.

## Building on Windows, in MSYS2

Windows builds in the UCRT64 shell of [MSYS2](https://www.msys2.org). Open the
UCRT64 shell, go to the source folder, and install what the build needs. The
script installs the Qt, Kirigami and KDE packages, LuaJIT and NSIS:

```bash
sh .github/scripts/install-msys2.sh
```

Then configure and build, in Release as the CI does:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

On Windows the program is `build/path-of-upgrading.exe`, at the top of the
build folder.

To make the installer and the zip, as the release does, run the packaging
script from an empty folder in the UCRT64 shell. It takes the build folder,
the version, and the label the files are named with:

```bash
mkdir dist
cd dist
sh ../.github/scripts/package-windows.sh ../build 0.7.0 0.7.0-local
```

That makes `path-of-upgrading-0.7.0-local-setup.exe` and
`path-of-upgrading-0.7.0-local-windows.zip` in `dist`. The script copies in
the libraries the program loads from MSYS2, the QML modules, the icons, and
LuaJIT for Path of Building. The installer is built with NSIS, which the
install script installs.

The Windows code is in `src/platform/win`, and the Windows packaging is in
`packaging/windows`.

These steps are the ones the CI runs. They're checked there, on each push.
