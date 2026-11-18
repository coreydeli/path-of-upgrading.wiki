# Windows

Path of Upgrading has a Windows version. It is newer and less tested than the
Linux one. It is built and tested in CI, but hasn't yet been tried with the
game on a real Windows machine, so please report what you find.

## Install it

There are two downloads on each [release](https://github.com/coreydeli/path-of-upgrading/releases).

- The setup exe installs the app for you alone. It doesn't ask for an
  administrator. It puts the app in `AppData\Local\Programs\Path of Upgrading`,
  with an entry in the Start menu.
- The zip has the same program, and needs no installing. Unzip it anywhere, and
  open `path-of-upgrading.exe` in the `Path of Upgrading` folder.

Neither file is signed yet. The first time you open one, SmartScreen says it
doesn't know the app. Choose More info, then Run anyway.

To check a download, see [Installing](https://github.com/coreydeli/path-of-upgrading#checking-a-download)
in the README. In PowerShell, run this and compare the result with the line for
the file in `SHA256SUMS`:

```powershell
Get-FileHash path-of-upgrading-<version>-setup.exe
```

## Path of Building

Install Path of Building with its own installer, from
[Path of Building Community (PoE2)](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/releases).
It goes in `%APPDATA%\Path of Building Community (PoE2)`.

The app comes with the LuaJIT that runs Path of Building, so you don't need to
install that. A copy of Path of Building you unzipped somewhere else can be picked
on the Build Review page, with "Choose a Folder". If the app can't find
Path of Building, the page has an Open the Download Page button. Press
Update once it's installed.

## Play in windowed fullscreen

The popup is drawn over the game. That doesn't work in exclusive fullscreen, so
set Path of Exile 2 to windowed fullscreen.

## Hotkeys

On Windows, the hotkeys are set in the app only. Change them on the General page, in the Settings group of the sidebar. They only work while the
game is running, and the rest of the time other programs get them. The same rules apply
as on Linux: one key or one combination, no
sequences, and "Something else already uses that key." when a key is in use. The results key,
Ctrl+Shift+D, is only in the betas.

The app starts when you sign in, from the first time it runs. That writes an
entry to the Run key for your account, so no administrator rights are needed.
The entry is named Path of Upgrading. To turn it off, use the "Start with your
desktop" switch on the same page. Once you've set the switch, it stays as you
left it, and removing the entry by hand also keeps it off.

## How copying works

The app copies the item by sending the copy key to the game. It brings the game
to the front first, then waits up to 1.5 seconds for the copy.

If a key is still held down, the app doesn't send the copy. With F2 as the hotkey, it
says "A key was still down after F2, so the game wasn't asked to copy." Let go
of the other keys, then press the hotkey again.

## Session IDs

Your session ID (POESESSID) is kept in the Windows Credential Manager in a beta. The app
never writes it to a file. See [Your Data and Privacy](Your-Data-and-Privacy).

## Your settings and characters

The settings, characters and history are in AppData. See
[Your Data and Privacy](Your-Data-and-Privacy) for which folders hold what.

## Uninstall it

- Installed with the setup exe: open Settings, then Apps, then Path of Upgrading.
- From the zip: delete the folder.

The uninstaller takes out the program, its Start menu entry and the Run key
entry. Your settings and characters stay in AppData, so delete those folders
as well if you want them gone.

## Related pages

- [Installing](https://github.com/coreydeli/path-of-upgrading#installing) in the README.
- [Path of Building](Path-of-Building) for importing your build.
- [Hotkeys and the Overlay](Hotkeys-and-the-Overlay) for each key.
- [Troubleshooting](Troubleshooting) for common problems.
- Source for the Windows code: https://github.com/coreydeli/path-of-upgrading/tree/main/src/platform/win
