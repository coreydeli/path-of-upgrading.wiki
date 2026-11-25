# Your Data and Privacy

This page says where Path of Upgrading keeps your data, what it sends out, and
what to keep private.

## Where the data is

On Linux:

- `~/.config/path-of-upgradingrc` has the settings.
- `~/.local/share/path-of-upgrading` has your characters, in a `characters`
  folder, and your history of checked items, in `history.json`. If
  `history.json` can't be read, it's kept beside it as `history.json.unreadable`,
  and a new history is started. See [Troubleshooting](Troubleshooting).
- `~/.cache/path-of-upgrading` has what the app learned from the trade site and
  poe.ninja, such as the trade data and the currency prices. Updates it downloads go in the
  `updates` folder there, and are kept until the next download.
- `~/.config/autostart` has an entry for the app, written the first time it
  starts, unless you've turned off "Start with your desktop".

On Windows:

- `AppData\Local\path-of-upgradingrc` has the settings.
- `AppData\Roaming\path-of-upgrading` has your characters and history. A
  history that can't be read is kept there as `history.json.unreadable`.
- `AppData\Local\path-of-upgrading\cache` has what the app learned from the
  trade site and poe.ninja. Updates it downloads go in `updates` in that folder.
- "Start with your desktop" adds a Path of Upgrading entry to the Run key for
  your account.

## What is not in those folders

Your session ID (POESESSID) is not in any of them. It is in the system keyring:

- On Linux, a secret service such as KWallet.
- On Windows, the Windows Credential Manager.

The app has no insecure fallback. If the keyring isn't running, the app can't
keep your session ID, and it says so.

A beta that can link a Path of Exile account keeps that link in the same
keyring, under the name `poe-oauth`. The link is a refresh token and when it
runs out. The access token is kept in memory only, and it's gone when the app
closes.

## What the app sends

The app talks to these places, and only these.

- GitHub, for the list of releases, when the app starts and about once a day
  while it runs. When an update is out, it also downloads the release's file and
  its `SHA256SUMS` from GitHub, by itself with "Install updates for me" on,
  or when you press Update Now. The requests carry the app's version in
  their User-Agent. Like any web request, GitHub sees your IP address. Nothing
  else about you is sent. Turn off "Check for updates when the app starts" on
  the Updates page, in the Settings group of the sidebar, to stop the checks. Check Now still asks.
- The official trade site, for searches and listings, in a beta. It sends your
  session ID
  to the trade site only, and only when you're signed in.
- poe.ninja, for currency prices, in a beta. While trade is on, the app asks for
  them every
  10 minutes by default, and you can change that on the Trade page.
- The Path of Exile website and its API, for linking your account, in a beta
  built with the app's registration. Linking opens the sign-in page in your
  browser, so the app never sees your password. With the link, the app asks
  for your account's characters, and for the one you import, its gear and
  passive tree and skills. The link only goes to the Path of Exile website. The
  requests name the app's version and the contact the build was made with, in
  their User-Agent. Like any web request, they show your IP address to the
  website. Revoke Access on the Characters page opens the website's page
  where you can take the link away.
- Path of Building, which runs on your computer with no network access. The
  Flatpak runs with `--unshare=network`, so it can't send anything out.

The app doesn't send your settings, your characters or your history anywhere.
The About and Help pages open a link in your browser only when you press it.
A release doesn't contact the trade site or poe.ninja, and it doesn't read the
keyring. The update check runs in a release and in a beta alike.

## Keep private

Don't post these in an issue, a chat or a screenshot:

- your session ID (POESESSID),
- your Path of Exile link, the `poe-oauth` entry in your keyring,
- your settings file, or
- your own Path of Building builds.

Check any logs and screenshots for them before you post. See
[the bug report form](https://github.com/coreydeli/path-of-upgrading/issues/new/choose)
for what to include instead.

## Session ID

In a beta, paste your session ID on the Trade page to sign in. The app saves it to the
keyring, and it doesn't show it again. To sign out,
press Forget in the Trade page's "Signed In" card, which removes it from the
keyring.

It's a cookie in your browser, from signing in to the Path of Exile website,
and "Where Do I Find It?" on the Trade page has the steps.

Your session ID is like a password for your account. Treat it that way.

## Start over (betas only)

In a beta, the General page has a Start Over card. Its "Start over as a new
user" row has a Start Over button, which asks first: Wipe It All goes ahead, and
Cancel leaves everything as it is.

Starting over removes your settings, your characters and imported builds, your
gear, weights and item history, the saved site data and downloads, your session
ID and your Path of Exile link in the keyring, the autostart entry, and the
app's hotkeys on your desktop.
It can't be undone.

On Windows the cache is in `AppData\Local\path-of-upgrading`, and Start Over removes that whole folder.

Path of Building, its builds and the game are left alone. The app opens again on
the setup guide.

## Remove your data

To remove everything the app keeps, close the app, then remove the folders above.
Remove the autostart entry as well if it's there. The session ID stays in
the keyring until you sign out, or remove it with your keyring tool. Unlink
your Path of Exile account on the Characters page first, so its link
goes too.

On Linux, removing the package doesn't remove these folders or the autostart
entry, so turn off "Start with your desktop" before you uninstall. See
[Installing](https://github.com/coreydeli/path-of-upgrading#uninstalling) in the
README.

## Related pages

- [Trade Search](Trade-Search) for signing in.
- [Windows](Windows) for the Windows locations.
- [Linux Desktops](Linux-Desktops) for the autostart entry.
- Source for the paths: https://github.com/coreydeli/path-of-upgrading/blob/main/src/app/app.cpp
