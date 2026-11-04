# Path of Building

Path of Building judges items with your build. The app runs Path of Building
without its window, loads your build, and asks it what an item does for your
character. That's the most accurate verdict the app gives.

Path of Building is a separate program. Path of Upgrading doesn't include it,
and doesn't change it.

## Install Path of Building

On Linux, use the Flatpak from Flathub. It's the easiest route:

```bash
flatpak install flathub community.pathofbuilding.PathOfBuilding
```

Open it once for Path of Exile 2, so it downloads what it needs.

On Windows, use the installer from
[Path of Building Community (PoE2)](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/releases).

Other Linux installs work too, as long as LuaJIT is installed with them. You can
point the app at the folder for those (see below).

## Let the app find it

The app looks for Path of Building when it starts. The Path of Building page
shows what it found under "Where It Is".

If it finds nothing, the page says "Path of Building wasn't found." After you
install it, or after you open it for Path of Exile 2 the first time, choose
"Look Again".

To point the app at a folder, choose "Choose a Folder" on the same page, or type
the path into the Folder field. On Windows, pick the folder of a copy you
unzipped somewhere else. When the Folder field is set, the app looks only
there. Otherwise it looks for the Flatpak first, then the other usual places.

## Turn it on

The first switch on the page is "Judge items with Path of Building". It is on
once you have imported a build, and it does nothing without one. Turn it off to
have items judged by the gear score or your stat weights instead.

Path of Building starts only when the app needs it, so the first item you check
after starting may take a moment. Until it has loaded your build, the app judges
by the gear score.

## Import a build

Import your build on the Characters page. You can use:

- a Path of Building code,
- the XML of a build,
- a link to a build on a build site,
- a file, or
- a build you saved in Path of Building's own Builds folder.

The character takes the name of the build. When you import a build, the app sets
the build profile that fits it, and says which one it chose. You can change the
profile on the Gear Score page.

## What matters most

These settings tell Path of Building how to weigh an item. They only apply while
Path of Building judges items, so they are greyed out until it is on.

- Damage against survivability. The slider runs from Survivability at 0 to
  Damage at 1, in steps of 0.1. Move it toward Damage to favour more damage,
  and toward Survivability to favour defences.
- Cap my resistances first. While a resistance is under the cap, items that fill
  it score much higher.
- Count chaos resistance too. Only when "Cap my resistances first" is on.
- Never lose damage. An item that costs a good part of your damage is never an
  upgrade.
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

- [Trade Search](Trade-Search) uses your build's weights for "By My Weights" and
  for upgrade searches when you're signed in.
- [Troubleshooting](Troubleshooting) has the messages you may see.
- Source for the Path of Building settings page: https://github.com/coreydeli/path-of-upgrading/blob/main/src/app/qml/PobPage.qml
- Source for the Path of Building engine: https://github.com/coreydeli/path-of-upgrading/blob/main/src/services/pobengine.cpp
