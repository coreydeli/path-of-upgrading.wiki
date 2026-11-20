# Path of Building

Path of Building judges items with your build. The app runs Path of Building
without its window, loads your build, and asks it what an item does for your
character. That's the most accurate verdict the app gives.

Its settings are on the Build Review page, the first page under Gear Settings in the sidebar.

Path of Building is a separate program. Path of Upgrading doesn't include it,
and doesn't change it.

## Install Path of Building

On Linux, use the Flatpak from Flathub. It's the easiest route:

```bash
flatpak install flathub community.pathofbuilding.PathOfBuilding
```

Open it once for Path of Exile 2, so it downloads what it needs.

The Build Review page has the same install options. Its buttons open
Discover, open Flathub in your browser, or copy the install command. If Flatpak
itself isn't installed, the page says so first, with a link to
https://flatpak.org/setup/.

On Windows, use the installer from
[Path of Building Community (PoE2)](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/releases).
The page has an Open the Download Page button that goes there.

Other Linux installs work too, as long as LuaJIT is installed with them. Point
the app at the folder for those (see below).

## Let the app find it

The app looks for Path of Building when it starts, and again when you press
Update. The Build Review page has a card called "Where Path of Building is installed" that says what
it found, or what to do.

When it finds Path of Building, the card says which one it is: the Flatpak from
Flathub, the one in your data folder, the one in the folder you chose, or the
one from the installer on Windows. It also shows the folder it runs from, as
"Installed at", and the folder where your builds are kept, as "Where your
builds are".

When it doesn't find Path of Building, or finds it but can't use it, the card
says what is wrong, with numbered steps to fix it. The most common cases:

- Not installed: "Path of Building wasn't found." Install it, open it once for
  Path of Exile 2, then press Update.
- Installed, but not set up for Path of Exile 2 yet: open it once for that game,
  then press Update.
- LuaJIT missing: install the luajit package on Linux, or install Path of
  Upgrading again on Windows.
- It wouldn't start: the card gives the reason. Press Update. If it keeps
  failing, open Path of Building yourself to see whether it works.

Update looks again in the usual places, or in the folder you chose.
"Show Where It Looks" lists every place the app checked, and whether Path of
Building was there.

## Choose a folder

The Folder field, and "Choose a Folder", are only for a Path of Building you
installed some other way, such as from its source, the AUR or a zip. On
Windows, that means a copy you unzipped instead of using its installer. Pick the
folder with HeadlessWrapper.lua in it, or the folder of its repository. Leave
the field empty to use the one found.

When the folder is set, the app looks only there. Press "Use the Usual Places"
to clear it and go back to the usual places. If the folder is no good, the note
under the field says why.

## Turn it on

The first switch on the page is "Judge items with Path of Building". It is on
by default, and it does nothing until you have imported a build. Turn it off to
have items judged by the gear score or your stat weights instead. Turning it on
also has Path of Building weigh your build for the gear score.

Path of Building starts only when the app needs it, so the first item you check
after starting may take a moment. Until it has loaded your build, the app judges
by the gear score. The weighing runs one slot at a time, and waits while you check
an item. See [Gear Score and Stat Weights](Gear-Score-and-Stat-Weights#where-the-gear-score-comes-from).

## Import a build

Import your build on the Import Character page, in the Gear Settings group of the sidebar. You can use:

- a Path of Building code,
- the XML of a build,
- a link to a build on a build site,
- a file, or
- a build you saved in Path of Building's own Builds folder.

The character takes the name of the build. When you import a build, the app picks
the start profile that fits it, and the gear score uses it until Path of Building
has weighed the build. Then the gear score comes from the build itself. See [Characters and Builds](Characters-and-Builds#start-profile-on-import).

## What matters most

These settings tell Path of Building how to weigh an item. They only apply while
Path of Building judges items, so they are greyed out until it is on.

- Damage against survivability. The slider runs from Defences at 0 to
  Damage at 1, in steps of 0.1. Move it toward Damage to favour more damage,
  and toward Defences to favour defences.
- Cap my resistances first. While a resistance is under the cap, items that fill
  it score much higher.
- Count chaos resistance too. Only when "Cap my resistances first" is on.
- Never lose damage. An item that costs a good part of your damage is never an
  upgrade. It is on by default.
- Never lose defences. An item that costs a good part of your Effective HP, Life
  or Energy Shield is never an upgrade. It is on by default.
- Never run short of Spirit. For minions and auras.
- Keep attribute requirements met. The Strength, Dexterity and Intelligence your
  gear and skills need.

## When it can't answer

Path of Building runs in the background, so it can fail. These are the messages
the app can show.

- "Path of Building didn't start in time." It waited 90 seconds.
- "Path of Building didn't answer in time." A request took longer than its limit.
  Loading a build has its own, longer limit of 120 seconds.
- "Path of Building stopped while starting."
- "Couldn't run Path of Building: " followed by the reason from the system.

When it fails, the popup falls back to the gear score or your stat weights, and
says so. The app tries again after a short wait.

## Flatpak notes

The Flatpak runs with no network access, and the app starts it with
`flatpak run --die-with-parent --unshare=network`. That is how it judges items
without sending your build anywhere.

## Related pages

- [Trade Search](Trade-Search) uses your build's weights for "Search by My Weights" and
  for upgrade searches when you're signed in, in a beta.
- [Troubleshooting](Troubleshooting) has the messages you may see.
- Source for the Build Review page: https://github.com/coreydeli/path-of-upgrading/blob/main/src/app/qml/PobPage.qml
- Source for the Path of Building engine: https://github.com/coreydeli/path-of-upgrading/blob/main/src/services/pobengine.cpp
