# Characters and Builds

You can keep several characters. Each has its own gear, build, stat weights, ignored stats, gear score and resistances. You play one at a time, and the app judges items for that character.

Your Gear is shown first when the app opens. You add characters and import builds on the
Characters page, in the Gear Settings group of the sidebar.

## The Characters page

The page is called **Characters** in the sidebar, under **Gear Settings**.

Your characters are listed under **Your Characters**. Each row shows the name and the build, or "No build imported", and where its gear score comes from: weighed by Path of Building for your build, a general start until Path of Building weighs it, or your stat weights alone.

- Pick the radio button on a row to play that character.
- **Rename** changes the name.
- **Remove** deletes the character, with its gear, weights and imported build. The app asks first.
- **View Gear** makes it the character you play and opens **Your Gear**, which shows what it has equipped.

To add one, type a name under **Add a Character** and press **Add**. The new character is the one you play.

## My character

You don't need to add a character before you use the app. If you equip gear or set stat weights with no character yet, the app makes one called **My character** and plays it. Rename it on the Characters page.

## Importing a build

Import a build under **Import a Build**, in one of three ways.

- **Code or link**: paste a Path of Building code, or a link to one, then press **Import**. A link is downloaded first, and the button says "Downloading the Build" while it does.
- **From a File**: choose a `.xml` build file.
- **Saved in Path of Building**: the builds saved in Path of Building's Builds folder are listed. Press one to import it. **Look Again** checks for builds you have saved since the page opened.

The build's gear goes on the character you play. With no character yet, a new one is made. It is named after the file, or else after the build's ascendancy, or else its class.

Items you copied in the game are kept, so the build's gear doesn't replace them.

After an import, a message says what happened, or why the import failed. Some links and files can't be imported. Examples of the reasons:

- "That's a build for Path of Exile 1."
- "That isn't a Path of Building code or a link to one."
- "That link doesn't give a Path of Building code."

## Your Path of Exile account (betas only)

A beta can link your Path of Exile account and import a character from the game. It's the **Your Path of Exile account** section of the Characters page. It only shows in a beta built with the app's registration with Grinding Gear Games, which is set when the build is made. No build has that yet, because Grinding Gear Games isn't registering new apps for now. So this can't be used yet, and the section stays hidden.

- **Link Your Account** opens the Path of Exile sign-in page in your browser. Sign in there. The app never sees your password. It waits for the website to send you back to a port on your own computer, and then it keeps the link. **Cancel** stops a sign-in that's still waiting.
- **Unlink** takes the link away from the app. The app forgets it and removes it from your keyring.
- **Revoke Access** opens your account's applications page on the Path of Exile website, where you can take the link away there as well.
- Once you're linked, the card lists the characters on your account, with **Refresh** to ask for them again. **Import** brings one in as a character of its own, named after it, with its gear, from weapons and armour to jewellery, flasks, charms and jewels. That character is linked to the game character it came from.
- After an import, that character's row says **Update From the Game** in place of Import. Updating puts its gear from the game on the same character, and keeps the name you gave it.
- With Path of Building found, an import also makes a Path of Building build from the character's passive tree and skills. See [Path of Building](Path-of-Building).

The link lasts 7 days from when you sign in, and Grinding Gear Games can refuse it sooner. Then the app drops it and asks you to link again.

The trade site still uses your session ID, which you paste on the Trade page. The account link is separate from it.

The section says the app isn't made or endorsed by Grinding Gear Games.

## Start profile on import

Each import picks the start profile that fits the build:

- Minions, when the build has minion damage.
- Energy Shield attacker, when the build's Energy Shield is over twice its Life and its main skill attacks.
- Energy Shield spellcaster, when the build's Energy Shield is over twice its Life and its main skill doesn't attack.
- Life and resistances, otherwise.

The start profile is used until Path of Building has weighed the build, and for jewels, which it doesn't weigh. Once it has, the gear score comes from your build. Until then, the import message says the gear score is a general start. See [Gear Score and Stat Weights](Gear-Score-and-Stat-Weights#where-the-gear-score-comes-from) for how the gear score is made.

## The Gear page

**Your Gear** shows what the character you play has equipped.

- The **Character** box at the top of the card picks the character you play. Under it is the
  build, or "No build imported". The box is there once you have a character.
- **Overall gear score** is the average of the main slots, with its grade. Outside Dossier and Material it shows in the look's own tile, as each slot's score does. See [Appearance](Appearance).
- **Recommended Upgrades** sits at the top. It lists up to three main slots to upgrade: empty slots first, then the ones with the lowest gear scores. Each shows the slot, the item equipped there with its gear score, and **Look for**, with a minimum for each stat and the most the slot can roll in brackets, such as "Life 55 or more (up to 149)". Stats the equipped item already meets are left out.
- Items that came with the build say "from Path of Building".
- A worn item shows its item level on its tile, in its row and in the panel. The panel
  also shows its quality, or "no quality" when it has none. A fractured or corrupted
  item is marked on its tile, its row and the panel.

On a wide window the main slots are laid out like the equipment screen in the game. The helmet is at the top with the amulet beside it, the weapon and off hand are either side of the body armour, then the gloves, belt and first ring, and the boots and second ring under them. Each slot is a tile with its name, the item's name in its rarity color, and its gear score. An empty slot is a dashed frame that says "Empty". The other equipped slots, weapon swap, flasks, charms and jewels, sit in a row underneath.

- Click a tile to pick it. Tab moves between the tiles in the order the screen reads, and Enter or Space picks the one you're on.
- A panel beside the tiles shows the slot you picked: its item, base type, gear score, the notes, the stats to look for, the Can roll line, and its buttons. Can roll lists up to six
  stats the build wants most there, with the top tier's range and its item level, such as "Life
  100 to 149, item level 82". It's left out for weapons, off hands, jewels, flasks and charms. Until you pick a slot, it says "Pick a slot to see what would improve it." Any slot can be picked, not only the ones under Recommended Upgrades.
- **Mods** in the panel list the item's mods under the headings the game uses: Implicit,
  Prefixes, Suffixes, Runes and Enchants, and Mods for a unique. A mod the app can't
  place as a prefix or a suffix goes under Other mods. A fractured mod has Fractured
  after it. Corrupted is shown on the item, not on its mods. The list is left out when
  the item has no mods, and the narrow list of slots doesn't show mods.
- Each stat in **Look for** and **Can roll** starts with Prefix or Suffix when the
  item's class rolls it only one way, such as lightning resistance as a suffix. A stat
  a class can roll either way has no label. The app reads the kind from the header that
  an advanced copy (Ctrl+Alt+C) puts above each mod. Without one, a rare or magic item
  goes by Path of Building's data for its class.
- **Find an Upgrade** searches the trade site for an upgrade to the item in that slot. It's there in a beta while trade searches are on, and only when something is equipped there. The status reads "Searching the trade site", or "Waiting N seconds for the trade site" while it waits, and then "3 listed in Standard", or why the search failed. **Show Results** opens the results window once a search has listed something. The search doesn't change the popup.
- **Unequip** removes the item from the slot.

On a narrower window the slots are a plain list instead. Each one shows its item, its gear score and its **Unequip** button, with its notes beside the item or under it. The other equipped slots have their own card further down the page. The list has the same notes as the panel, but no Can roll line.

Each slot's notes are labelled lines: **Missing stats** (stats the item lacks that your build wants, with the most the slot can roll in brackets, such as "Life (up to 149)"), **Not counted** (stats on the item that the gear score doesn't rate) and **Weak rolls** (stats under half of an excellent roll, such as "Life 62 of up to 149, Cold Resistance 35% of an excellent roll"). An empty main slot shows **Your build wants**, with the three stats your build wants most there and the most each can roll, such as "Life up to 149".

The stats in a note are outlined chips, one for each stat. Hover a label such as **Weak rolls** or **Next tier** to see what it means. The same chips show in the panel and in the Recommended Upgrades rows.

A unique in a slot has two notes instead of the gear score notes, with chips like the others. **Unique** has Fixed mods and No gear score: uniques have fixed mods, so they don't get a gear score. **Judged by** has Path of Building, Damage and Defences: the item is judged by what it does for your damage and defences in Path of Building, once a build is loaded. Without a build it gets no verdict. Hover either label to see this.

To equip an item you have found, hover it in the game, press the check hotkey, then pick its slot under **Equip as** in the popup.

## Resistances

The **Resistances** card shows what the character resists now. A line under its heading says where the numbers come from. It reads one of these:

- "From your build in Path of Building, with what you have equipped now."
- "Typed in from your character sheet, with what you have equipped now."
- "Typed in by hand, with what you have equipped now."
- "Not known yet. Import a build, or type them in from your character sheet."

Turn on **Type them in from your character sheet** to type them in yourself. That shows a box each for Fire, Cold, Lightning and Chaos, from -200 to 500, with the numbers the game's character sheet shows, over the maximum too. They follow your gear from then on. Turn the switch off to go back to your build's numbers, or to none when there's no build.

Once they're known, these sit under them:

- **Maximum Fire Resistance**, **Maximum Cold Resistance**, **Maximum Lightning Resistance** and **Maximum Chaos Resistance** are the most each resistance can be, from 1 to 100. The Fire one says 75% unless your passive skill tree raises it, and what your gear adds is counted for you. An imported build's maximums are used until you change one. A single maximum saved by an earlier version counts for all four.
- **Safety buffer** is how far over the maximum you want each resistance to stay. Some of what counts towards them, like a charm, isn't always on, so an item that leaves you closer than this gets a warning.

The popup uses these to warn when an item drops a resistance below the cap.

## Item History

**Item History** keeps the items you check, the newest first, up to the last 30: those you check with the hotkey, and gear you copy yourself while the app watches the clipboard. When the list is full, the oldest drops off. The page says this at the top.

- **Check Again** shows the popup for that item again. It is judged for the character you play now.
- **Forget Them** empties the list, after a confirmation. Forgetting the items doesn't forget their stats, which the stat picker still offers.

With no items yet, the page says so, with the check hotkey, which is F2 by default.
