# Troubleshooting

Find the problem below, then follow the steps. If nothing here fits, report it
with the form on the
[issues page](https://github.com/coreydeli/path-of-upgrading/issues/new/choose).
Don't include your session ID, your settings or your builds.

## The hotkey does nothing

Check these in order. The table lists each key and where it works.

| Key | Where it works | If it does nothing |
| --- | --- | --- |
| F2 | Over an item in the game | Check the hotkeys aren't paused, and that no other program has the key |
| Ctrl+Shift+D | Over the game | Check the hotkeys aren't paused. It shows the results, so run a search first |
| Ctrl+C | In the game, when "Also check gear you copy yourself" is on | Turn that setting on, on the Popup and Hotkeys page |
| Ctrl+Alt+C | Sent by the app when "Use advanced copy" is on | Turn that setting on only if F2 copies nothing |

Then check the rest.

- The hotkeys are paused. Look at the tray icon, or at the Pause switch on the
  Popup and Hotkeys page.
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

The popup hides after the number of seconds on the Popup and Hotkeys page, 12 by
default. It stays while the mouse is over it. Choose "Close" to hide it at once.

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

The tray needs a StatusNotifierItem host, which Plasma has. On GNOME, install a
tray extension. Without one, closing the window leaves the app running with
nothing to show it.

## Path of Building

- "Path of Building wasn't found." Install it, then choose "Look Again" on the
  Path of Building page. See [Path of Building](Path-of-Building).
- "Path of Building didn't start in time." It waited 90 seconds. Open
  Path of Building once by itself, to see whether it starts.
- "Path of Building didn't answer in time." A request took too long. Try the
  item again.
- "Path of Building stopped while starting." Check that Path of Building opens
  for Path of Exile 2.
- "Couldn't run Path of Building: " followed by the reason. Read the reason, and
  check the folder on the Path of Building page.

## Trade

- "Trade searches are turned off in the settings." Turn them on, on the Trade
  page.
- "There's no trading in solo self-found, so trade searches are off." Trade
  doesn't work in solo self-found, so use a league that allows trading.
- "The trade site says the search has too many filters." The app tries a smaller
  search. If it still fails, search on the trade site instead.
- "Waiting N seconds for the trade site." The trade site asked the app to slow
  down. Wait for it to finish. See [Trade Search](Trade-Search).

## Signing in

- "The system keyring wouldn't let Path of Upgrading in." Allow the app in your
  keyring.
- "There's no system keyring running." Start a secret service, such as KWallet,
  then sign in again.
- "The system keyring failed: " followed by the reason. Read the reason, and
  check the keyring is working.

Your session ID is never written to a file, so a failure here can't leave it
behind.

## The app starts twice

It doesn't. Starting the app again shows the window that is already running.

## Related pages

- [Hotkeys and the Overlay](Hotkeys-and-the-Overlay) for each key and its settings.
- [Linux Desktops](Linux-Desktops) and [Windows](Windows) for each platform.
- [Your Data and Privacy](Your-Data-and-Privacy) for what to remove and what to keep.
- The bug report form: https://github.com/coreydeli/path-of-upgrading/blob/main/.github/ISSUE_TEMPLATE/bug_report.yml
