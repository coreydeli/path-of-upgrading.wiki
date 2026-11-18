# Hotkeys and the Overlay

Path of Upgrading works from the keyboard. You press a key over an item in
Path of Exile 2, and the popup shows what the item would do for your build.
This page lists the keys, how to change them, and how the popup behaves.

## Keys at a glance

| Key | Where | What it does |
| --- | --- | --- |
| F2 | Anywhere over the game | Check an item (the default) |
| Ctrl+Shift+D | Anywhere over the game | Show the trade results (the default, betas only). Does nothing while paused. |
| Ctrl+C | In the game | Checks the gear you copy yourself, when "Also check gear you copy yourself" is on (the default) |
| Ctrl+Alt+C | Sent by the app, not pressed by you | The copy key the app presses in place of Ctrl+C when "Use advanced copy" is on (off by default) |
| Enter | Dialogs and text fields | Confirms what you typed, such as a new character's name |
| Up, Down, Enter | The stat picker | Up and Down move through the stats, Enter picks the one selected |

The first two rows are the hotkeys. The others are the copy keys, and the keys
the app's windows use.

## Check an item (F2)

Hover over an item in the game and press F2. The app copies the item, reads
it, and shows the popup next to it. The popup says whether the item is an
upgrade, and why. The verdict comes from Path of Building if you have a build
loaded, from your stat weights if you judge by them alone, and from the gear
score otherwise. See [Path of Building](Path-of-Building) for how the build
judges items.

If the popup is in the way of the mouse when you press F2, the popup closes and
the item under the mouse is checked. The app waits, for up to 250 ms, until the
pointer is over the game again before it copies, and it moves the mouse a pixel
and back to get the copy started. You don't need to move the mouse yourself.

## Show the trade results (Ctrl+Shift+D)

This opens or closes the results window. The window shows the listings from the
last trade search. It doesn't search anything by itself. Run a search from the
popup first. See [Trade Results](Trade-Results). The key does nothing while the
hotkeys are paused. It is only in the betas.

## Copy gear yourself (Ctrl+C)

With "Also check gear you copy yourself" on, the app also checks an item when
you copy it with Ctrl+C in the game. It doesn't need F2 for that. This is on by
default. Turn it off on the General page, in the Settings group of the sidebar, if the
popup gets in the way of your own copying.

## Advanced copy (Ctrl+Alt+C)

When you press F2, the app asks the game to copy the item with Ctrl+C. Turn on
"Use advanced copy" on the General page to have it copy with
Ctrl+Alt+C instead. The game's advanced copy says which mods are prefixes and
which are suffixes, which helps when crafting. It is off by default.

## Putting back what you copied

When the hotkey copies an item, the app puts back what you had copied before,
so you can still paste it. This is on by default. Turn it off with "Put back
what you had copied" on the General page, in the Settings group of the sidebar.

If you copy something new before the app puts it back, the app leaves your copy
alone. It never touches gear you copied by hand. If the clipboard never shows the
item, the app gives up after a second.

## Changing a key

On the General page, click the key's button and press the key you
want. Then the key is set.

- One key or one combination only. Multi-key sequences are not allowed.
- A key without Ctrl, Alt or Shift is allowed, such as F2 or a letter on its own.
- If another program or the desktop already uses that key, the app says
  "Something else already uses that key." The key you had stays in place.

On KDE, the hotkeys are global shortcuts. You can also change them in System
Settings, under Keyboard, then Shortcuts, then Path of Upgrading. They are
named "Check the item under the mouse" and, in a beta, "Show the trade results for it". The
app follows what you set there. While the game isn't running, the keys aren't in that
list, so set them in the app then.

On Windows, the hotkeys are changed in the app only.

## Only while the game runs

The keys are only taken while Path of Exile 2 is running. The rest of the time other
programs get them, so you can type them as usual.

On KDE, the keys are taken off the desktop while the game is closed. They aren't in
System Settings' shortcut list then, so change them in the app, on the General page. Where
the app can't see the game's windows, such as Wayland without Xwayland, the keys
stay on all the time. If Xwayland restarts, they stay on until the app
connects to it again, which it tries every 5 seconds.

## Pausing the hotkeys

Turn on Pause on the General page, or choose "Pause the Hotkeys" from
the tray icon's menu. While the hotkeys are paused, the app ignores its keys and
doesn't read the clipboard. Turn it off the same way to start again.

## The popup

- The popup hides after a number of seconds, set by "Hide the popup after".
  It is 60 seconds by default, and you can set anything from 2 to 120.
- While the mouse is over the popup, it stays. It hides a few seconds after
  the mouse leaves it.
- When it is next to the mouse and you move the mouse well away from it, it
  hides after about a second.
- "Where the popup shows" on the General page sets where it goes. Next to
  the mouse (the default), it goes on the left of the mouse, 20 pixels away,
  with its top level with the pointer. When there is no room on the left, it
  goes on the right. When there is no room on either side, it goes on the side
  with more room. It stays 4 pixels in from the edges of the screen, so near
  the bottom it moves up. When the app doesn't know where the mouse is, it goes
  at the top of the screen. The other choices are "On the left of the screen",
  "On the right of the screen" and "At the top of the screen".
- "Size" makes it bigger or smaller, from 50% to 200%. "Compact" puts what
  hardly matters behind Show More.
- "Show More" under the verdict shows the stat changes and the gear score
  points. "Show Less" hides them again.
- "Close" hides the popup at once.
- Drag the popup by its title to move it. It stays where you put it until you
  check another item. When you copy an item yourself with Ctrl+C, the popup
  goes by the mouse.

## Keys in the stat picker

The stat picker is the list you use to add a stat to your weights or to the
ignored stats. Type words in the search field to narrow the list.

- Up and Down move the selection through the list.
- Enter picks the selected stat.
- Each new search goes back to the first stat.

## If nothing happens

If a key does nothing, check these first.

- The hotkeys are paused. Look at the tray icon, or the Pause switch on the
  General page.
- The key is used by something else. Pick another key on the General page.
- A key was still held down. The app says, "A key was still down after F2, so the
  game wasn't asked to copy. Let go of the other keys, then press F2 again."
- The game isn't running. The keys only work while Path of Exile 2 is running.
- The game isn't running where the app can read it. On Linux, the game must run
  under XWayland. See [Linux Desktops](Linux-Desktops).

For more, see [Troubleshooting](Troubleshooting).

## Related pages

- [Trade Search](Trade-Search) for the searches the popup starts.
- [Trade Results](Trade-Results) for the results window.
- [Linux Desktops](Linux-Desktops) and [Windows](Windows) for what each
  platform needs.
- Source for the keys and their defaults: https://github.com/coreydeli/path-of-upgrading/blob/main/src/core/settings.h
- Source for the General page: https://github.com/coreydeli/path-of-upgrading/blob/main/src/app/qml/OverlayPage.qml
