# Characters and Builds

You can keep several characters. Each has its own gear, build, stat weights, ignored stats, gear score profile and resistances. You play one at a time, and the app judges items for that character.

The Characters page is shown first when the app opens.

## The Characters page

Your characters are listed under **Your Characters**. Each row shows the name and the build, or "No build imported".

- Pick the radio button on a row to play that character.
- **Rename** changes the name.
- **Remove** deletes the character, with its gear, weights and imported build. The app asks first.
- **View Gear** makes it the character you play and opens **Your Gear**, which shows what it wears.

To add one, type a name under **Add a Character** and press **Add**. The new character is the one you play.

## My character

You don't need to add a character before you use the app. If you wear gear or set stat weights with no character yet, the app makes one called **My character** and plays it. Rename it on this page.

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

## Build profile on import

Each import chooses a gear score profile for the build, unless you picked one yourself:

- Minions, when the build has minion damage.
- Energy Shield attacker, when the build's Energy Shield is over twice its Life and its main skill attacks.
- Energy Shield spellcaster, when the build's Energy Shield is over twice its Life and its main skill doesn't attack.
- Life and resistances, otherwise.

The message says which profile it chose. If you change the profile on the Gear Grade page, under Gear in the sidebar, a later import leaves it alone. See [Gear Score and Stat Weights](Gear-Score-and-Stat-Weights) for what each profile wants.

## The Gear page

**Your Gear** shows what the character you play wears.

- **Overall gear score** is the average of the main slots, with its grade.
- **Recommended Upgrades** sits at the top. It lists up to three main slots to upgrade: empty slots first, then the ones with the lowest gear scores. Each shows the slot, the item worn there with its gear score, and **Look for**, with a minimum for each stat, such as "Life 60 or more, Cold res 25 or more, Movement speed 15 or more". Stats the worn item already meets are left out.
- Items that came with the build say "from Path of Building".

On a wide window the main slots are laid out like the equipment screen in the game. The helmet is at the top with the amulet beside it, the weapon and offhand are either side of the body armour, then the gloves, belt and first ring, and the boots and second ring under them. Each slot is a tile with its name, the item's name in its rarity color, and its gear score. An empty slot is a dashed frame that says "Empty". The other worn slots, weapon swap, flasks, charms and jewels, sit in a row underneath.

- Click a tile to pick it. Tab moves between the tiles in the order the screen reads, and Enter or Space picks the one you're on.
- A panel beside the tiles shows the slot you picked: its item, base type, gear score, the notes, the stats to look for, and its buttons. Until you pick a slot, it says "Pick a slot to see what would improve it." Any slot can be picked, not only the ones under Recommended Upgrades.
- **Find an Upgrade** searches the trade site for an upgrade to the item in that slot. It's there in a beta while trade searches are on, and only when something is worn there. The status reads "Searching the trade site", or "Waiting N seconds for the trade site" while it waits, and then "3 listed in Standard", or why the search failed. **Show Results** opens the results window once a search has listed something. The search doesn't change the popup.
- **Take Off** removes the item from the slot.

On a narrower window the slots are a plain list instead. Each one shows its item, its gear score and its **Take Off** button, with its notes beside the item or under it. The other worn slots have their own card further down the page. The list has the same notes as the panel.

Each slot's notes are labelled lines: **Missing** (stats the item lacks that your build wants), **Not scored** (stats on the item that the build profile doesn't rate) and **Weak rolls** (stats under half of an excellent roll). An empty main slot shows **Wants most**, with the three stats your build wants most there, such as "Life, Fire res, Movement speed".

To wear an item you have found, hover it in the game, press the check hotkey, then pick its slot under **Wear as** in the popup.

## Your Resistances

The resistances card shows what the character resists now. They come from one of two places:

- Your build in Path of Building, with what you wear now. This is used once a build is imported.
- Numbers you type in off your character sheet. Turn on **Typed in off your character sheet** to do this. Type Fire, Cold, Lightning and Chaos in. Each takes a number from -200 to 500.

Two more settings sit under them:

- **Maximum resistance** is the cap. It is 75 unless your passive tree raises it.
- **Margin over the maximum** is the buffer above the cap that you want to keep.

The popup uses these to warn when an item drops a resistance below the cap.

## Item History

**Item History** keeps the items you check, the newest first, up to the last 30: those you check with the hotkey, and gear you copy yourself while the app watches the clipboard. When the list is full, the oldest drops off. The page says this at the top.

- **Check Again** shows the popup for that item again. It is judged for the character you play now.
- **Forget Them** empties the list, after a confirmation. Forgetting the items doesn't forget their stats, which the stat picker still offers.

With no items yet, the page says so, with the check hotkey, which is F2 by default.
