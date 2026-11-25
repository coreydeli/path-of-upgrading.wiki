# Installing

Each [release](https://github.com/coreydeli/path-of-upgrading/releases) has the files for each system. The website, [getpou.app](https://getpou.app), links to the same downloads. Betas are marked as pre-releases. Their files are named with `<version>betaN` for Arch, `<version>.beta.N` for Debian and Fedora, and `<version>-beta.N` for Windows and the AppImage.

| System | File |
| --- | --- |
| Arch Linux, and distros built from it | `path-of-upgrading-*-x86_64.pkg.tar.zst` |
| Debian 13 | `path-of-upgrading_*_amd64.deb` |
| Fedora, with KDE Frameworks 6 | `path-of-upgrading-<version>-1.fc<N>.x86_64.rpm` |
| Most current distros, as an AppImage | `PathOfUpgrading-<version>-x86_64.AppImage` |
| Windows, installed | the setup exe, `path-of-upgrading-<version>-setup.exe` |
| Windows, no install | the zip, `path-of-upgrading-<version>-windows.zip` |
| Any other Linux, to build yourself | `path-of-upgrading-<version>.tar.gz` |

The app runs on Linux with KDE Plasma on Wayland. [Linux Desktops](Linux-Desktops) says what else works.

## Arch Linux

Update the system first, then install the package you downloaded.

```bash
sudo pacman -Syu
```

```bash
sudo pacman -U ./path-of-upgrading-*-x86_64.pkg.tar.zst
```

## Debian 13

apt installs the package with what it needs, when you give it the file's path.

```bash
sudo apt install ./path-of-upgrading_*_amd64.deb
```

If apt can't find what the app depends on, build it from source instead.

## Fedora

The package is built on the newest Fedora, so update first, then install the file you downloaded.

```bash
sudo dnf upgrade
```

```bash
sudo dnf install ./path-of-upgrading-*.rpm
```

dnf installs what the app needs with it. It needs Fedora with KDE Frameworks 6, so CentOS Stream and RHEL aren't covered. There is no package repository yet, so download each new file by hand.

## AppImage

The AppImage runs on most current distros, with nothing installed first. It needs glibc 2.41
or newer. Debian 13, Fedora 42, Ubuntu 25.04 and current Arch Linux have it. Ubuntu 24.04
and Debian 12 are too old, so build from source there.

Make the file executable, then run it.

```bash
chmod +x PathOfUpgrading-*-x86_64.AppImage
./PathOfUpgrading-*-x86_64.AppImage
```

An AppImage mounts itself with FUSE. If it won't start because FUSE is missing, as in a container, start it with `--appimage-extract-and-run`.

```bash
./PathOfUpgrading-*-x86_64.AppImage --appimage-extract-and-run
```

It updates itself. When a newer release is out, the app downloads it and checks it. With "Install updates for me" on, the default, it then puts the new file in place of the file you started and restarts the app. Otherwise Update Now does the same. The new copy waits up to a minute for the old one to quit, then starts anyway. The folder the AppImage is in must be writable, as the new file is written next to it. The old file stays beside it as a file ending in `.old` until the new one has started up properly. If the new one stops before then, the next start puts the old one back. "Start with your desktop" starts the AppImage file itself, so if you move the file, turn that switch off and on again.

## Other Linux distros

Build the app from the source in the release. First install the libraries listed in [Building from Source](Building-from-Source).

Unpack the source.

```bash
tar -xf path-of-upgrading-<version>.tar.gz
```

Go into the folder it made.

```bash
cd path-of-upgrading-<version>
```

Configure the build.

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
```

Build it.

```bash
cmake --build build
```

Install it for you alone.

```bash
cmake --install build --prefix ~/.local
```

To install it for everyone, in `/usr/local`, run `sudo cmake --install build` instead.

## Windows

The setup exe installs the app for you alone, without asking for an administrator. It puts the app in `AppData\Local\Programs\Path of Upgrading`. The zip has the same program, and needs no installing. Unzip it anywhere and open `path-of-upgrading.exe`.

The Windows builds are not signed yet. The first time you open one, SmartScreen says it doesn't know the app. Choose More info, then Run anyway.

More on Windows is on the [Windows](Windows) page.

## Checking a download

Each release has a `SHA256SUMS` file. Put it in the same folder as the files you downloaded. On Linux, run this there.

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

On Windows, in PowerShell, compare the output with the line for the file in `SHA256SUMS`.

```powershell
Get-FileHash path-of-upgrading-<version>-setup.exe
```

## Updates

The app looks for a newer release when it starts, and about once a day while it runs. It asks GitHub for the list of releases. When a newer one is out, a dialog called "There's a New Version" shows what's new, with three buttons:

- Update Now downloads the file for how you installed the app, checks it, and installs it.
- Later leaves it until the next time the app starts.
- Skip This Version doesn't offer that version again. A newer one is still offered.

With "Install updates for me" on, which is the default, an AppImage or Windows update is installed by itself and the app restarts, and a Debian, Fedora or Arch package is downloaded by itself and waits for you to press Install. With the switch off, nothing is installed unless you press Update Now. The dialog waits until the setup guide is finished.

With the window hidden, a notification says a new version is out instead. On KDE, its Update button opens the window, where the dialog is. Windows tray messages have no button, so open the window from the tray icon's menu.

If an update that the app installed by itself fails while the window is hidden, a notification called "The Update Didn't Finish" says which version it was and why. Its Open button shows the window. You can turn this notification off in your desktop's notification settings, under "An update didn't finish".

The Updates page, in the Settings group of the sidebar, has these:

- "Check for updates when the app starts", on by default. Turn it off and the app doesn't ask GitHub on its own, daily check included. Check Now still asks.
- "Include beta builds", on in a beta and off in a release.
- "Install updates for me", on by default. The app downloads a new version, installs it and starts it again. Installs that ask for your password, the Debian, Fedora and Arch packages, wait for you to press Install. Turn it off and nothing is downloaded or installed until you press Update Now.
- "You have version" followed by your version, with what the last check found. Check Now asks again straight away. It also brings back a version you skipped or left for later.

What Update Now does depends on how you installed the app:

- AppImage: replaces the file you started with the new one, in the same folder, and restarts the app.
- Windows: runs the new setup quietly. The setup installs the new version and starts it. A copy you unzipped gets the setup too, so the new version goes into `AppData\Local\Programs\Path of Upgrading`, and the unzipped copy stays as it was.
- Debian 13 and Fedora packages: asks PackageKit to install the file, with your desktop's password prompt. PackageKit may also say the file isn't from a repository. When the package is in, the app restarts by itself, as the AppImage does.
- Arch Linux: downloads the package, then Install asks for your password through `pkexec` and runs `pacman -U`. The app restarts by itself when it's in. If `pkexec` isn't there, you turn away its prompt, or pacman fails, the dialog shows the `sudo pacman -U` command to run instead.
- Built from source: opens the release page on GitHub.

If the new version is in place but the app can't start it by itself, the app
stays open, and the dialog says so. Quit the app from its tray icon, then start
it again.

After an update restarts the app, the window opens on the page you were on, even if the app was started with `--background`.

If PackageKit isn't there, fails, stops partway, or you cancel its prompt, the dialog shows the command to run in a terminal, with Copy the Command and Open the Folder.

Every download is checked against the release's `SHA256SUMS` before it's used. A file that doesn't match is deleted. The download is kept in the cache folder, as [Your Data and Privacy](Your-Data-and-Privacy) says.

## Path of Building

Path of Building judges items with your build. The app doesn't include it, so install it on its own. On Linux, the Flatpak from Flathub is the easiest.

```bash
flatpak install flathub community.pathofbuilding.PathOfBuilding
```

Open it once for Path of Exile 2 so it downloads what it needs. The app finds the Flatpak by itself. Without Path of Building, items are judged by the gear score or your stat weights. See [Path of Building](Path-of-Building).

## Uninstalling

Arch Linux:

```bash
sudo pacman -R path-of-upgrading
```

Debian:

```bash
sudo apt remove path-of-upgrading
```

Fedora:

```bash
sudo dnf remove path-of-upgrading
```

Built from source, run this in the source folder, with `sudo` if you installed it for everyone.

```bash
xargs rm < build/install_manifest.txt
```

For the AppImage, turn off "Start with your desktop" first, then delete the file.

On Windows, open Settings, then Apps, then Path of Upgrading, and uninstall it. If you used the zip, delete its folder.

Settings and characters stay after uninstalling, and on Linux so does the autostart entry, so turn off "Start with your desktop" before you uninstall. [Your Data and Privacy](Your-Data-and-Privacy) says where they are kept.
