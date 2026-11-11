# Gear Score and Stat Weights

The app judges an item in one of three ways. Which one it uses depends on your character's build profile and what Path of Building has judged.

- **A build profile**: the item gets a gear score from 0 to 100, with a grade from S to D.
- **Path of Building**: when the build is imported and Path of Building is on, its numbers judge the item.
- **Stat weights**: when the profile is "None, by my stat weights alone", each stat counts for what you set it to be worth.

## Build profiles

A build profile says what a kind of character wants from its gear. The Gear Score page, under Gear Settings in the sidebar, lists these profiles:

- **Life and resistances**: the default. It is a safe all-rounder for any build: life, resistances, Armour or Evasion and movement speed. Weapons are rated by damage per second. It also rates stun threshold, and life regeneration and flask life recovery in the slots that roll them.
- **Energy Shield spellcaster**: spell skill levels, spell and elemental damage, cast speed and critical hits on weapons. Energy Shield and resistances on armour. It also rates Energy Shield recharge, mana regeneration and stun threshold.
- **Energy Shield attacker**: weapon damage, attack speed, critical hits and added damage to attacks, with Energy Shield, resistances and movement speed to stay alive. It also rates Energy Shield recharge and stun threshold.
- **Minion summoner on Energy Shield**: minion skill levels and Spirit first, then ally and minion damage, Energy Shield and resistances. Movement speed on boots. It also rates Energy Shield recharge, mana regeneration, life regeneration and stun threshold.
- **None, by my stat weights alone**: no gear score. Items are judged by your stat weights.

Pick a profile under **Build profile** on the Gear Score page. The page shows what the chosen one wants.

Importing a build chooses a profile for it. See [Characters and Builds](Characters-and-Builds#build-profile-on-import) for the rule.

## How the score works

Each slot has its own list of what the profile wants, with how much each stat counts there. An item scores by how much of those stats it has. A roll of a stat that counts for a lot in the slot adds more points than a roll of one that counts for less.

A stat only counts in the slots where it is wanted. For example, movement speed counts on boots.

Utility stats, such as stun threshold and Energy Shield recharge, count for much less than the main stats, so they never outweigh them.

Some things are left out of the score:

- Stats you ignore. See [Ignored stats](#ignored-stats) below.
- Resistances you are already capped on, or nearly capped on.
- Uniques, unidentified items, flasks and charms. These have no gear score.

Under **Show More** on the [popup](The-Popup), **Gear score points** shows the points each stat adds.

## What the gear score tells you

On the Gear page, each slot lists what would raise its score, as labelled lines. On a wide window, pick a slot on the equipment screen to see them in the panel beside it. In the list on a narrower window they sit beside the item, or under it when there's no room.

- **Missing**: the most important stats the item doesn't have, each with the most the slot can roll in brackets, such as "Life (up to 149), Fire Resistance (up to 45)".
- **Not scored**: the stats on the item that the build profile doesn't rate. The gear score adds nothing for them. That doesn't mean your build has no use for them, only that the profile doesn't count them.
- **Weak rolls**: up to three stats rolled under half of an excellent roll, the weakest first, such as "Life 62 of up to 149, Cold Resistance 35% of an excellent roll". Runes aren't rolls, so they are left out.

The panel's **Can roll** line, under Look for, lists up to six of the stats the build wants most in the slot, the same stats Look for uses. Each has the top tier's range and its item level, such as "Life 100 to 149, item level 82", or one number when the low and high are the same, such as "Movement speed 35, item level 82". It goes by the class of the item equipped there, or the slot's own class when nothing is equipped, and it doesn't leave out stats the equipped item already has. There's no Can roll line for weapons, off hands, jewels, flasks or charms, or when the build wants nothing in the slot. It only shows in the panel on a wide window.

The popup's gear notes give the missing and not scored stats as full sentences, such as "Missing what your build wants: Life (up to 149), Fire Resistance (up to 45)." and "Not in the gear score: #% increased Rarity of Items found."

An empty main slot shows **Wants most**, with the three stats the build wants most there, such as "Life up to 149".

The Gear page's **Recommended Upgrades** card names up to three main slots to upgrade, with the stats to look for in each. Empty slots come first, then the lowest gear scores. See [Characters and Builds](Characters-and-Builds#the-gear-page). Each stat to look for has a minimum of a little over half its top roll in that slot, or less for a resistance when that's all it takes to reach the cap.

## Affix Impact

The Gear Score page lists each stat the profile wants, with where it counts. Under **Affix Impact**, each has a box with six levels, from lowest to highest:

1. Not at all (0x)
2. Half (0.5x)
3. Normal (1x)
4. One and a half (1.5x)
5. Double (2x)
6. Three times (3x)

The number is what the stat's points are multiplied by. "Normal (1x)" is the profile's own setting. Changes are saved for this character only. **Reset to the Profile** undoes all of them, and is greyed out until you change one.

## Chaos Inoculation

When Path of Building says the build has Chaos Inoculation, chaos resistance starts at "Not at all (0x)" in the gear score. You can still set it to another level. The app keeps this for the character, so it still applies when Path of Building isn't running.

## Stat weights

Stat weights say what each stat is worth to you, in points. With Life at 1 and Fire Resistance at 1.5, 10% fire resistance counts as much as 15 life.

Weights judge items when the profile is "None, by my stat weights alone". The "By My Weights" trade search uses them too, in a beta.

The defaults are:

- Maximum Life: 1
- Maximum Mana: 0.3
- Fire, Cold and Lightning resistance: 1.5 each
- Chaos resistance: 1
- Strength, Dexterity and Intelligence: 0.4 each
- Movement speed: 3
- Armour (base): 0.05
- Evasion Rating (base): 0.05
- Energy Shield (base): 0.5
- Spirit (base): 1
- Total DPS of a weapon: 1

On the Stat Weights page, under Gear Settings in the sidebar, you can:

- **Edit a weight** in its box. A weight can be from -1000 to 1000, to three decimals. A negative weight counts against the item.
- **Remove** a stat with its button, so it no longer counts.
- **Add a Stat** opens the stat picker. A new stat starts at a weight of 1. The picker lists the stats on your items, the mods the trade site knows, and the stats on items you have checked. Type words to filter it.
- **Back to the Defaults** puts back the defaults.

## Suggested weights

**Suggest from Your Gear** works out weights from the stats on the gear you have equipped. It leaves out uniques and runes. Each weight is set so that your average roll of the stat is worth a number of points: 90 for movement speed, 60 for weapon DPS, 40 for an item's base values such as Armour, and 30 for any other stat on one of your items. A stat on more of your items is worth more, 15 points more for each, up to 90.

The dialog lists each suggestion with its reason, such as "On 2 of your items, 14 on average. Your weight for it is 1". Then:

- **Use These** replaces your weights with the suggested ones.
- **Add the Missing Ones** adds the suggested stats you have no weight for yet.
- **Cancel** closes the dialog.

## Undo

After **Back to the Defaults**, or after using suggestions, a banner at the top of the page says what changed, with an **Undo** button. Undo goes back to the weights from before that change. Any other change to the weights clears the banner.

## Ignored stats

The Ignored Stats page, under Gear Settings in the sidebar, lists the stats your character doesn't want counted.

- An **ignored** stat counts for nothing in the gear score and your weights. Trade searches leave it out.
- An **excluded** stat is ignored too, and trade searches also skip every listing that has it.

Groups come first. Each group has a box with three choices: **Counts**, **Ignored** or **Excluded**. The groups are:

- All resistances.
- Elemental resistances: fire, cold and lightning.
- Chaos resistance.
- Attributes: strength, dexterity and intelligence.
- Maximum Life.
- Maximum Mana.

Under **One by One** are single stats. **Ignore a Stat** opens the stat picker to add one. Each has a box to set it to Ignored or Excluded, and **Remove** lets it count again.

A stat counts as ignored or excluded when any rule says so, so the order of the rules doesn't matter.
