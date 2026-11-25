# The Popup

The popup appears next to the item when you press the check hotkey over it. This page goes through what it shows, from the top down.

## Hiding and moving

The popup hides by itself after 60 seconds by default, as long as the mouse isn't over it. Move the mouse onto it to keep it open. Once the mouse leaves it, it hides a few seconds later. The time is set on the General page, in the Settings group of the sidebar, as "Popup
Timeout", from 2 to 120.

Press the check hotkey again while the popup is in the way of the item, and the popup closes first. The app then checks the item under the mouse again.

By default the popup goes next to the mouse, on its left, with its top level with the pointer. When there is no room on the left, it goes on the right. "Where the popup shows" on the General page can put it on the left of the screen, the right of the screen or at the top of the screen instead. See [Hotkeys and the Overlay](Hotkeys-and-the-Overlay).

The popup fades in and rises a little when it opens. It doesn't do that with Plain decorations, or when the desktop has animations off. Decorations is set on the [Appearance](Appearance) page.

To move the popup, drag it by its title, the item's name at the top. It stays where you put it until you check another item. When you copy an item yourself with Ctrl+C, the popup goes by the mouse, as the mouse is where you copied it.

## The header

- A title band across the top, with the item's name in the heading font and in its rarity color.
- **Close** closes the popup.
- A line under the name gives the base type, the item class and the item level.
- With advanced copy on, a line says what is open for crafting, such as "Open affixes: 1 prefix, 2 suffixes" or "No open affixes".

## The verdict

The verdict is the main word, in a banner under the title. The gear score sits in the banner, drawn the way the look you picked draws it, such as a number with five diamonds for its grade in Dossier or a ring in Pocket. See [Appearance](Appearance). When there is no verdict, the gear score is shown as text instead. The verdicts are:

| Verdict | What it means |
| --- | --- |
| Upgrade | Better for you |
| Small upgrade | Better, but not by much |
| Sidegrade | About the same as what you have equipped |
| Downgrade | Worse than what you have equipped |
| Risky upgrade | Better, but it breaks something, such as running out of Spirit or not having the attributes for your gear |
| Loses resistance | A resistance drops off its cap, or further under it |
| Loses damage | It costs a good part of your damage |
| Loses defences | It costs a good part of your Effective HP, Life or Energy Shield |
| Empty slot | You have nothing equipped in that slot to compare it with |
| Equipped | It is the item you have equipped |
| Unique | A unique judged without Path of Building. Uniques have fixed mods, so they don't get a gear score. |

Green is better and red is worse. "Colorblind-friendly colors" on the General page makes them blue and orange. Every other color in the app is on the [Colors](Colors) page.

Under the score, a line says what it replaces, such as "vs Grim Crown", or "in your Helmet slot" for the item you have equipped.

The score is judged one of three ways, depending on what is in use:

- **Path of Building**: the change to your build in percent, "for your build". This is the most exact.
- **Gear score**: the change in gear score, when Path of Building isn't judging it.
- **Stat weights**: the change "by your weights", when you judge by your stat weights alone.

## Losses and risks

A loss is a cost, such as a resistance that falls under the cap, or a drop in damage or defences. A risk is something that may go wrong, such as Spirit running out. Losses show as an error message, and risks as a warning.

The losses are listed biggest first, and the biggest one gives the verdict. They read like this:

- A damage loss: "DPS drops 12%", or "Minion DPS drops 12%" for a minion build. It shows when the drop is 5% or more.
- A defence loss: "Effective HP drops 8%", when it drops 5% or more. Life or Energy Shield can drop too, as "Life drops 300 (8%)", with how much of your Life that is in brackets. That shows when the drop is 5% or more of your Life and Energy Shield together.
- A resistance loss: "Fire Resistance drops below the cap (70% of 75%)", or "Fire Resistance goes further under the cap (from 60% to 50%)".

With "Never lose damage" or "Never lose defences" on, a loss of that kind means the item is never an upgrade. Both are on the Build Review page.

When the item brings a resistance up to its cap, a line reads "Caps your fire resistance", with the resistance named.

## The gear score line

When the gear score is in use, the item's score and grade show with a line under them that reads like "gear score, yours 41", where 41 is the score of what you have equipped in that slot. This line is not shown when Path of Building judged the item.

## Path of Building's figures

When Path of Building has judged the item, three figures sit under the verdict: the change in damage (DPS, or minion DPS), the change in effective HP, and the change in resistances against the caps. Each shows the change and what it is.

## Stats that count

Up to four stat lines show the stats that change and count for you, such as "+30 to maximum Life". A range shows as its average.

## If you equip it in

A ring, charm or jewel can fit in more than one place. When you equip something in at least two of them, the popup shows "If you equip it in" under the verdict and the headline figures, above the changes table. It is always shown, not only under Show More. It has one row for each place:

- **The place**, such as "Ring 1".
- **What is equipped there now**, by its name, or "Empty".
- **What changes** if the item goes in that place instead. By gear score that is the change in gear score, such as "+12 gear score", and by your weights it reads like "+3 by your weights". With Path of Building it is the change in DPS and Effective HP in percent, such as "+12.5% DPS" or "-1.2% Effective HP", with "Minion DPS" for a minion build. If Path of Building has nothing to measure damage or Effective HP by, it shows the change "for your build".

The place the verdict is for has a small "Best" tag. By gear score that is the weakest item you have equipped there, and with Path of Building the place it says is best, so the row and the verdict agree.

The "Equip as" buttons work as before. Each one equips the item in the place on the button.

Nothing shows for gear that fits in one slot, or when only one of the places has something in it. By gear score only rings, charms and jewels are compared, not weapon sets.

## The changes table

The table is titled "If you equip it". Its columns are "Now", "With it", and the change.

With Path of Building, the table has DPS and Effective HP before and after, and each resistance. A resistance note says whether it is under the cap, off the cap, or capped by the item.

Without Path of Building, the table has the resistances, the totals that change, and the gear score. The totals are Life, Energy Shield, Armour, Evasion, Mana, Spirit, the three attributes, movement speed and minion skill levels, as far as the item changes them. A resistance note says "under the cap", "barely capped", or how many points it is over the cap.

Each gain or loss has a thin bar under its figure, in its color, longer for a bigger change, measured against the biggest change in the table.

## Show More

With **Compact** on (the default, on the General page), some rows and notes sit behind **Show More**, so the popup stays short. The button shows when there is something behind it. Press **Show More** to see them. **Show Less** puts them back. With Compact off, everything shows and there is no button. Under it are:

- **Stats that change**: every stat that changes, with what you have now and with the item.
- **Gear score points**: what the gear score is made of, with the points each stat adds. The points add up to the score. Each says how close it is, as "80% of an excellent roll", and rune stats say "runes count half".
- **Gear notes**: a resistance note, "Not in the gear score:" with the stats the profile doesn't rate, and "Missing what your build wants:" with the ones the item lacks, each with the most the slot can roll in brackets, such as "Life (up to 149)".

## Path of Building status

While Path of Building is judging the item, the popup says "Checking with Path of Building", and the verdict changes when it answers. If it can't judge the item, the popup says why. When the character has no build imported, it says "Import this character's build from Path of Building for exact verdicts."

## Notes

Notes say why there is no verdict, or add a fact about the item.

## Equip as

When the item isn't the one you have equipped, the popup shows **Equip as** with a button for each slot it can go in, such as "Ring 1" and "Ring 2". Pressing one saves the item as what you have equipped. If the save fails, the reason shows in red under the buttons.

## Waystones and tablets

Press the check hotkey over a waystone or a precursor tablet, and the popup rates its mods instead of judging the item for your gear. This is experimental, and it is in the betas only. A release shows a waystone as it did before.

A small line in the popup says so: "Experimental: checking waystones and tablets is still being tested, and is only in beta versions."

**The verdict.** The banner reads "Good waystone", "Fine waystone" or "Bad waystone", or "Good tablet", "Fine tablet" or "Bad tablet". One line under it sums up the mods:

| Verdict | When | Line under it |
| --- | --- | --- |
| Good | No mod is rated Risky or Can end the run | "Nothing on it is dangerous." |
| Fine | Exactly one mod is rated Risky, and none can end the run | "One mod to watch." |
| Bad | A mod can end the run, or two or more are Risky | "N of its mods are bad." |

N counts the Risky and Can end the run mods together. An item with no mods on it reads "There are no mods on it to rate." and is Fine.

**The mods.** Each mod shows its lines as the game wrote them, without the roll ranges. Under the lines are:

- **Gives**: what the mod adds, such as "Gives 15% more Waystones found, 8% more pack size". The gains the popup names are more Waystones found, item rarity, item quantity, pack size, magic and rare monsters, the chance of rare monster mods, gold and experience.
- **The danger and what it costs**, such as "Mild: Monsters add extra elemental damage to every hit". The danger is Mild, Risky or Can end the run. A harmless mod has no label. The mod's lines are red when it's Risky or Can end the run, in the warning color when it's Mild, and green otherwise.

The danger comes from the number on the mod. "Monsters deal 10% of Damage as Extra Fire" is Mild below 10, Risky from 10 and Can end the run from 20. "maximum Player Resistances" is Mild below 6, Risky from 6 and Can end the run from 9, so the size of the number counts, whatever its sign.

**Your character.** When the character you play has resistances or an imported build, the mods are checked against it. The resistances are the ones on the gear page, with what you have equipped now. Life and energy shield come from the imported build. A mod your build makes worse goes up one level: Mild becomes Risky, and Risky becomes Can end the run. Its line says why:

- Extra fire, cold or lightning damage, when that resistance is under the cap: "Your fire resistance is 70%, under the cap." On a waystone with an area level that takes resistance off, it goes on: "The area level takes 60% off it there, leaving 10%."
- Monster hits that ignore part of your elemental resistances, when any of the three is under the cap: "Your fire and cold resistances are under the cap." With one under the cap, it names only that one, as "Your cold resistance is under the cap.", and with all three, "Your fire, cold and lightning resistances are under the cap."
- Extra chaos damage, when chaos resistance is under the cap: "Your chaos resistance is 20%, under the cap."
- Monster damage, speed, critical hits and projectiles, when an imported build has life and energy shield under 3,000: "Your life and energy shield come to 2,500, which is low for this."

The popup says whether it counted your character. It reads "Counted against your character: the mods marked below are worse for it." when a mod changed, or "Checked against your character. Nothing here is worse for it." when none did. With no build and no resistances, it says nothing about your character.

On a waystone the area level comes from its Area Level line, or else from its tier: 64 plus the tier, so tier 1 is area level 65 and tier 16 is 80. From area level 65, which every waystone is at, the area takes 60% off your elemental resistances, as poe2db's Level Resist Penalty tab has it.

**What to do.** Under "What to do", the popup suggests one of these:

- With no bad mod: "Run it as it is. Nothing on it is bad enough to be worth removing."
- Corrupted: "It's corrupted, so its mods can't be changed. Run it as it is if you can take the bad mods, or leave it."
- Every mod bad: "Every mod on it is bad, so an Orb of Annulment takes off a bad one whichever it picks. Or leave it."
- Otherwise, the odds of an Orb of Annulment, such as "An Orb of Annulment takes off one mod at random: a 1 in 4 chance it takes off a bad one, otherwise it takes off a good one and the bad ones stay."
- With an advanced copy, which says which mods are prefixes and which are suffixes, and when one side has more of the bad mods, an omen: "With an Omen of Sinistral Annulment it only takes off a prefix: 1 in 2 chance it is a bad one." Dextral Annulment does the same for suffixes.
- A Chaos Orb: "A Chaos Orb takes off a random mod and puts on a new random one: the same 1 in 4 chance to take off a bad one, but the new mod can be bad too."
- Last, "Or run it as it is if you can take the risky mods.", or, when a mod can end the run, "Don't run it as it is unless you are sure you can take the mods that can end the run."

A corrupted item gets its own line and no Orb odds, as its mods can't be changed.

**Where the mods come from.** The mods follow poe2db.tw's Waystones page: its Waystones Mods and Desecrated Waystone Mods tabs, and for tablets the Precursor Towers mods on its Tablet page. They were checked in November 2026. The danger of each mod is the app's own, read from what the mod does, so it can differ from what poe2db says. A mod the app doesn't know is marked "This mod isn't one the app knows yet, so it isn't rated.", and it doesn't count as bad.

It works offline. The popup reads the item's text and the app's own tables, and doesn't ask poe2db or the trade site. It's experimental, so treat the ratings as a guide.

## Trade buttons

These show for gear in a beta, when trade searches are on. They are:

- **Find Upgrades**: better for your build. Signed in, with a build loaded in Path of Building, Path of Building weighs the stats. Otherwise it goes by the gear score.
- **Same or Better**: the same stats or better.
- **Search by My Weights**: better by your stat weights.
- **Bases to Craft On**: rare bases with your build's key stats, and an open prefix or suffix.

In a beta, when trade searches are off, a small note takes the place of the
search buttons and says why: they're turned off, or there's no trading in solo
self-found. It says how to turn them on, on the Trade page. A release shows no
search buttons and no note.

While a search runs, the status reads "Searching the trade site". When the site is busy, it reads "Waiting N seconds for the trade site". A note under it says the site takes only a few searches at a time. When the search is done, it reads something like "3 listed in Standard" or "None listed in Standard right now". Then:

- **Show Results** opens the results window. It shows only when there are listings.
- **Open on the Trade Site** opens the search in your browser, where you can sign in to buy.

When a search fails, the reason shows in red. For some failures, **Open on the Trade Site** is still there, so you can search in the browser.

More on the searches is on [Trade Search](Trade-Search), and on the results window on [Trade Results](Trade-Results).

## The game is still copying the item

If the game takes longer than a quarter of a second to copy the item, the popup says "The game is still copying the item." It goes once the copy is done.
