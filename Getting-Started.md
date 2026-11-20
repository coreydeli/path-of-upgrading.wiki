# Getting Started

This page takes you from a fresh install to checking your first item. Install the app first, from [Installing](Installing).

## The keys

| Key | What it does |
| --- | --- |
| F2 (default) | Checks the item under the mouse, and shows the popup for it. |
| Ctrl+Shift+D (default) | Shows or hides the trade results of your last search. Betas only. |
| Ctrl+C in the game | Also checks gear you copy yourself, when "Also check gear you copy yourself" is on (it is on by default). |
| Ctrl+Alt+C | The copy the app makes when "Use advanced copy" is on. It tells prefixes from suffixes, for crafting. |

The keys are changed on the General page, in the Settings group of the sidebar. The full list is on [Hotkeys and the Overlay](Hotkeys-and-the-Overlay).

## 1. Install Path of Building (optional)

Without Path of Building, items are judged by a gear score or your stat weights. With it, the app judges items by what your build does. On Linux the Flatpak is the easiest:

```bash
flatpak install flathub community.pathofbuilding.PathOfBuilding
```

Open it once for Path of Exile 2 so it downloads what it needs. More is on [Path of Building](Path-of-Building).

## 2. Open Path of Upgrading

Start it from the app menu, or run this in a terminal.

```bash
path-of-upgrading
```

The main window opens on Your Gear. Closing the window doesn't quit the app. The tray icon keeps it running.

## The setup guide

The first time the window opens, a setup guide goes through the first things to set. Press **Set It Up** to go through it, or **Skip** to leave it. In a release there's no trade, so the guide has no **Trade Searches** step. It still asks for your league.

- **Your League** picks the league, with switches for Hardcore and Solo self-found. In a beta, Solo self-found turns trade searches off, so the Trade Searches step is left out. A release has no trade, so there the league is all it sets.
- **Trade Searches** has the **Search the trade site** switch. You can paste your session ID here and press **Save**, or leave it for later. It's kept in your system keyring.
- **Your Character** adds a character or imports a build, as step 3 below does. Once Path of Building is set up, the gear score comes from your build.
- **Pick a Look** shows each of the seven looks with a few of its colors. Press one to use it. It changes right away, and you can change it later on the Appearance page.
- **You're All Set** shows the key that checks an item. Press **Finish** to end the guide.

Skip, Escape and Finish all count as done, so the guide doesn't open again. It doesn't open at all for anyone who already has a character or has changed a setting.

To see the guide again, start the program with `--setup`. If the program is already running, the guide opens in its window. With `--background` as well, it opens the next time the window does.

## 3. Add a character, or import a build

You play one character at a time, and the app judges items for that character. You don't need a build to start. Add a character or import a build on the Import Character
page, in the Gear Settings group of the sidebar.

- To start from nothing, type a name under **Add a Character** and press **Add**. The new character is the one you play.
- To start from your build, copy its code or link from Path of Building, paste it under **Import a Build**, and press **Import**. The gear and the build come with it, and the gear score is a general start until Path of Building weighs the build. If you have no character yet, one is made for the build.
- You can also choose a `.xml` file with **From a File**, or pick a build saved in Path of Building's Builds folder under **Saved in Path of Building**.
- If you equip gear or set stat weights before adding a character, the app makes one called **My character** and plays it. Rename it on the Import Character page.

More on this is on [Characters and Builds](Characters-and-Builds).

## 4. Check the hotkey

The check hotkey is F2 at first. To change it, go to the General page. On KDE the key is also kept in the desktop's shortcut settings, and the app follows what the desktop has. The keys only work while Path of Exile 2 is running, and other programs get them the rest of the time.

## 5. Check an item in the game

Hover an item in the game until its tooltip shows, then press F2. The game needs to be in front, and the app must be running.

If the app can't read the item, the popup says why. For example, "No item under the mouse" means no tooltip was showing where the mouse was.

## 6. Read the popup

The popup shows the item's name, a verdict and a score, then the changes it would make. The rest is on [The Popup](The-Popup).

To keep the item, press **Equip as** and pick its slot. The item then takes the place of what you had there.

## Help

The Help page, in the Settings group of the sidebar, opens this wiki in your browser. It
also has a link to each page here.

## The tray icon

The tray icon has three items:

- **Show Path of Upgrading** brings the window back.
- **Pause the Hotkeys** stops the hotkeys until you turn them back on.
- **Quit** closes the app.

Starting the app again shows the window that is already open, rather than a second copy. The app starts with your desktop from the first time it runs, hidden, with only the tray icon. To turn that off, use the "Start with your desktop" switch on the General page, in the Settings group of the sidebar.
