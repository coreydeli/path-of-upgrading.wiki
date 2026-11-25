# Troubleshooting

Find the problem below, then follow the steps. The Help page, in the sidebar's Settings group,
opens this wiki. If nothing here fits, report it
with the form on the
[issues page](https://github.com/coreydeli/path-of-upgrading/issues/new/choose).
Don't include your session ID, your settings or your builds.

## The hotkey does nothing

Check these in order. The table lists each key and where it works.

| Key | Where it works | If it does nothing |
| --- | --- | --- |
| F2 | Over an item in the game, while the game runs | Check the hotkeys aren't paused, and that no other program has the key |
| Ctrl+Shift+D | Over the game | Betas only. Check the hotkeys aren't paused. It shows the results, so run a search first |
| Ctrl+C | In the game, when "Also check gear you copy yourself" is on | Turn that setting on, on the General page, in the Settings group of the sidebar |
| Ctrl+Alt+C | Sent by the app when "Use advanced copy" is on | Turn "Use advanced copy" off on the General page, and F2 copies with Ctrl+C |

Then check the rest.

- The game isn't running. The keys only work while Path of Exile 2 is running.
- The hotkeys are paused. Look at the tray icon, or at the Pause switch on the
  General page.
- A key was still held down. The app says, "A key was still down after F2, so the
  game wasn't asked to copy. Let go of the other keys, then press F2 again."
- On KDE, the desktop's shortcuts service isn't running. The app says, "KDE's
  global shortcuts service isn't running, so the hotkeys won't work. It comes
  with Plasma." Plasma provides it.
- The hotkeys couldn't be set up. The app sends a notification called "The
  Hotkeys Aren't Working", and says the settings are in the Path of Upgrading
  window.
- The game isn't on a window the app can find. See
  [Linux Desktops](Linux-Desktops) and [Windows](Windows).

## The game is still copying the item

The app waits for the game to copy the item, and this message means it took too
long. Move the mouse over the item, then press the key again.

## That wasn't an item

The popup says "That wasn't an item, the game copied something else." The copy
came back with something that isn't an item. Hover an item until its tooltip
shows, then press the key again.

## The popup doesn't show over the game

- On GNOME's Wayland session, the popup can't be drawn over the game. See
  [Linux Desktops](Linux-Desktops).
- On Windows, the game must be in windowed fullscreen. See [Windows](Windows).

## The popup doesn't go away

The popup hides after the number of seconds set by "Hide the popup after" on the
General page, 60 by default. It stays while the mouse is over it.
Choose "Close" to hide it at once.

## The popup is in the wrong place

Drag the popup by its title to move it. It stays there until you check another
item. See [The Popup](The-Popup).

If it keeps going somewhere you don't expect, start the app from a terminal with
the placement log turned on, then check an item:

```bash
QT_LOGGING_RULES="pathofupgrading.placement.debug=true" path-of-upgrading
```

The log lines show where the popup was placed and why. Leave out your session
ID and your builds if you send them in a report.

## The tray icon is missing

On Windows, see [On Windows](#on-windows).

The tray needs a StatusNotifierItem host, which Plasma has. On GNOME, install a
tray extension. Without one, closing the window leaves the app running with
nothing to show it.

## Path of Building

The "Where Path of Building is installed" card on the Build Review page says what is wrong and what
to do. Press Update after you have fixed it.

- "Path of Building wasn't found." Follow the steps on the page. On Linux,
  install Path of Building from Flathub, with Open in Discover, Open Flathub in
  the Browser, or Copy the Install Command. Open it once for Path of Exile 2,
  then press Update. On Windows, press Open the Download Page, run the
  installer, then press Update. See [Path of Building](Path-of-Building).
- "Path of Building is installed, but not set up for Path of Exile 2 yet." Open
  "Path of Building Community (PoE2)" from your application menu, wait until
  its window shows, then press Update.
- "Path of Building was found, but LuaJIT is missing." On Linux, install the
  luajit package with your package manager, then restart Path of Upgrading. On
  Windows, install Path of Upgrading again to put LuaJIT back.
- "Path of Building was found, but it wouldn't start." The card gives the
  reason. Press Update. If it keeps failing, open Path of Building yourself
  to see whether it works.
- "There's no Path of Building in the folder you chose." or "The folder you
  chose has Path of Building for Path of Exile 1." Pick the right folder, or
  press Use the Usual Places to clear it.
- "The Path of Building in the folder you chose needs LuaJIT." Install the
  luajit package and restart Path of Upgrading, or press Use the Usual Places.
- "Path of Building is there now." Press Update.

These come up while Path of Building is running, and the popup falls back to
the gear score or your stat weights when they do:

- "Path of Building didn't start in time." It waited 90 seconds. Open
  Path of Building once by itself, to see whether it starts.
- "Path of Building didn't answer in time." A request took too long. Try the
  item again.
- "Path of Building stopped while starting." Check that Path of Building opens
  for Path of Exile 2.
- "Couldn't run Path of Building: " followed by the reason. Read the reason, and
  check the folder on the Build Review page.

## Trade

- "Trade searches are turned off." Turn them on with Search the trade site, on
  the Trade page. Only betas have trade searches, so a release has none.
- "There's no trading in solo self-found, so trade searches are off." Trade
  doesn't work in solo self-found, so use a league that allows trading.
- "The trade site says this search has too many filters even at its smallest."
  The app tries smaller searches first, so this shows only when even the
  smallest is too big.
- "Waiting N seconds for the trade site." The trade site asked the app to slow
  down. Wait for it to finish. See [Trade Search](Trade-Search).
- "poe.ninja didn't answer in time." or "Couldn't reach poe.ninja", then "Last
  updated N minutes ago." on the Trade page. The app keeps the prices it had
  and asks again later, waiting longer after each failure, up to an hour.
  Check your connection if it keeps happening.

## Signing in

Only a beta signs in. A release doesn't read the keyring.

- "The system keyring wouldn't let Path of Upgrading in." Allow the app in your
  keyring.
- "There's no system keyring running." Start a secret service, such as KWallet,
  then sign in again.
- "The system keyring failed: " followed by the reason. Read the reason, and
  check the keyring is working.

Your session ID is never written to a file, so a failure here can't leave it
behind.

## Updates

The app doesn't look for updates on its own while "Check for updates when the app starts" is off. Press Check Now on the Updates page, in the Settings group of the sidebar, to look. Each message below is what the Updates page or the update dialog says.

- "GitHub didn't answer in time." Or "Couldn't reach GitHub: " followed by the reason. The check didn't get through. Check your connection, then press Check Now.
- "GitHub says it has been asked too often. Try again in a while." GitHub limits how often a computer can ask. Wait a while, then press Check Now.
- "GitHub's answer couldn't be read (HTTP " followed by a number and ")." The number is the HTTP status GitHub sent. Press Check Now again, and report it if it keeps happening.
- "GitHub didn't send the checksums (HTTP " or "GitHub didn't send the file (HTTP " followed by a number and ")." The download didn't get what it asked for. Press Update Now again.
- "Couldn't download the update: " followed by the reason, or "Couldn't reach
  GitHub: " followed by the reason. The download got no data for 30 seconds, so
  the app gave up. The reason is the network's own message. Press Update Now
  again.
- "The download didn't match its checksum, so it was thrown away." The file was damaged on the way, or the release's file doesn't match its checksums. Press Update Now again. If it happens every time, report it.
- "The release's checksums don't list " followed by the file's name, then ", so
  the download can't be checked." Some older betas, such as v0.7.0-beta.4, list the
  Debian and Fedora files with a `~` in their names, where GitHub has a dot. The
  app can't match them, so it doesn't install them. Wait for the next beta.
- "Couldn't copy the update next to" followed by the AppImage's name, then "Is the folder writable?" The AppImage's folder can't be written to. Move the AppImage to a folder you own, then start it again.
- "Couldn't replace" followed by the AppImage's name and the reason. The old AppImage is still there and still works.
- "The Update Didn't Finish", a notification, when an update the app installed by itself failed while the window was hidden. It names the version and the reason, which is one of the messages above. Its Open button shows the window. You can turn it off in your desktop's notification settings, as "An update didn't finish".
- A file ending in `.old` next to the AppImage. It's the version an update replaced. It goes once the new one has run for a minute. If the new one stopped before then, the next start puts the old one back.
- "pkexec isn't installed, so the app can't ask for your password.", "The password prompt was turned away." or "pacman couldn't install it (it stopped with code N)." On Arch, the install didn't happen. The window shows the `sudo pacman -U` command, so you can run it yourself.
- "PackageKit isn't available here: " followed by the reason. PackageKit, the desktop's software service, isn't running. The dialog shows the install command to run in a terminal.
- "PackageKit wouldn't install it: " followed by the reason, "PackageKit couldn't install it.", "The install was cancelled.", or "PackageKit said: " followed by the reason. The install didn't finish. The dialog shows the install command, so you can run it yourself.
- "PackageKit stopped before the install was done." PackageKit stopped, or
  dropped the install, before it finished. The dialog shows the install command,
  so you can run it yourself.
- "Version N is installed, but the app couldn't restart by itself. Quit it from
  the tray icon, then start it again." N is the new version. It's installed, and
  the app stays open so you can do that. For an AppImage, starting it again
  starts the new file.
- "Couldn't start the setup program." Windows couldn't run the new setup. Run the downloaded setup exe yourself. The app keeps the download in its cache folder.

## On Windows

- SmartScreen says it doesn't know the app. The setup exe and the zip aren't
  signed yet. Choose More info, then Run anyway. See [Windows](Windows).
- The tray icon is in the notification area by the clock. Windows can hide it
  under the arrow there. Drag it out to keep it in view.
- Messages from the app, such as "The Hotkeys Aren't Working", show as tray
  messages from the app's icon.
- The app doesn't start when you sign in. Check the "Start with your desktop"
  switch on the General page. It is a value
  named Path of Upgrading in the Run key for your account. Removing that value
  by hand also keeps the app from starting.

## The item history can't be read

If `history.json` in your data folder can't be read, the app starts an empty
history rather than stopping. It keeps the old file as `history.json.unreadable`
in the same folder, so nothing is lost. A newer unreadable file replaces an
older one. On Windows the folder is `AppData\Roaming\path-of-upgrading`.

## The app starts twice

It doesn't. Starting the app again shows the window that is already running.

## Related pages

- [Hotkeys and the Overlay](Hotkeys-and-the-Overlay) for each key and its settings.
- [Linux Desktops](Linux-Desktops) and [Windows](Windows) for each platform.
- [Your Data and Privacy](Your-Data-and-Privacy) for what to remove and what to keep.
- The bug report form: https://github.com/coreydeli/path-of-upgrading/blob/main/.github/ISSUE_TEMPLATE/bug_report.yml
