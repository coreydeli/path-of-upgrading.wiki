# Linux Desktops

Path of Upgrading is built for KDE Plasma on Wayland. That is the desktop it is
tested on. Other desktops may work, but some parts of the app depend on what
the desktop provides.

## KDE Plasma on Wayland

This is the first supported setup. The popup is a layer shell surface. The
hotkeys are KDE global shortcuts. The tray icon is a StatusNotifierItem. Plasma
has all three.

The game runs under Proton as an X11 window, so the app reads it through
XWayland. Nothing needs to be set for that.

## The popup over the game

The popup is drawn with layer shell, which needs a compositor that supports it,
like KWin. On a layer shell surface, the popup sits above the game and doesn't
take the keyboard. The overlay needs LayerShellQt's Wayland plugin, `layer-shell-qt`.
The Arch, Debian and Fedora packages install it, and so does the AppImage.

## The hotkeys

The hotkeys are KDE global shortcuts. Plasma keeps them, so you can change them
in System Settings, under Keyboard, then Shortcuts, as well as in the app.

They're only taken while the game runs. While it's closed, they aren't in that list, so
change them in the app. Where the app can't see the game's windows, they stay on all
the time. If Xwayland restarts, they stay on until the app connects to it again,
which it tries every 5 seconds.

If the desktop's shortcuts service isn't running, the app says "KDE's global
shortcuts service isn't running, so the hotkeys won't work. It comes with
Plasma." It also sends a notification called "The Hotkeys Aren't Working". The
service comes with Plasma, so start the Plasma shell, or log in again, to get
it back.

## The tray icon

The tray icon is a StatusNotifierItem. It has three items: "Show Path of
Upgrading", "Pause the Hotkeys" and "Quit". When the hotkeys are paused, the
tooltip says "The hotkeys are paused."

Closing the window doesn't quit the app. It stays in the tray, so the hotkeys
keep working.

## Start with your desktop

The app starts with your desktop from the first time it runs. It writes an
entry to `~/.config/autostart`, and the app starts with only the tray icon, as
`path-of-upgrading --background` does. The switch for it is "Start with your
desktop" on the General page, in the Settings group of the sidebar. Once you've set the switch, it stays as
you left it, and removing the entry by hand also keeps it off. If the entry
can't be written the first time, the page says why, and the app tries again at
the next start. You can also turn it off in System Settings, under autostart. If you run the app from
an AppImage, the entry starts that file, so if you move the file, turn the switch off
and on again.

## Remote control permission

When the app uses XTest through XWayland to press the copy key, KDE may ask for
"remote control" permission. This is KWin's way of asking before one program
sends input to another. The request comes from the copy keys, not from the
hotkeys.

The request is open upstream. See the KWin merge request
https://invent.kde.org/plasma/kwin/-/merge_requests/9123, and the discussions
at https://discuss.kde.org/t/agressive-remote-control-requested-prompt/34668
and https://discuss.kde.org/t/remote-control-requested-still-an-issue/24733/16.
The Xwayland man page is at https://man.archlinux.org/man/Xwayland.1.txt.

## GNOME and other desktops

GNOME's Wayland session has no layer shell. So the popup can't be drawn over the
game there. You can still open the window and use the tray, if you have a tray
extension, but the popup won't show over the game.

On an X11 session, the popup is an override-redirect window instead. That works
without layer shell.

On a desktop with no tray, nothing shows that the app is still running. Starting
it again brings the window back.

## What to check if something is wrong

- The hotkeys don't work. Check the shortcuts service, and check whether the
  hotkeys are paused, and that the game is running.
- The popup doesn't show over the game. Check the desktop. GNOME's Wayland
  session can't show it.
- The copy doesn't work. Check the remote control prompt, and check that the
  game is running under XWayland.

More in [Troubleshooting](Troubleshooting).

## Related pages

- [Hotkeys and the Overlay](Hotkeys-and-the-Overlay) for each key.
- [Windows](Windows) for the Windows version.
- [Your Data and Privacy](Your-Data-and-Privacy) for where the settings live.
- Source for the overlay: https://github.com/coreydeli/path-of-upgrading/blob/main/src/platform/overlay.cpp
- Source for the tray: https://github.com/coreydeli/path-of-upgrading/blob/main/src/platform/kde/kdetray.cpp
