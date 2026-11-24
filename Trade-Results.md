# Trade Results

The results window shows the listings from the last trade search. It has a title,
and each listing is a card with cut corners. It sits over the game, on the side away
from the popup, and it stays on the same screen as the popup.

Betas only. A release has no trade, so it has no results window.

## Open the window

There are three ways to open it.

- Choose "Show Results" on the popup. This is there only after a search has
  listed something.
- Choose "Show Results" on the gear page, in the panel for a slot or on its
  Recommended Upgrades row. This is there only after that slot's **Find an
  Upgrade** search has listed something.
- Press the Results hotkey, Ctrl+Shift+D by default. It toggles the window, so
  press it again to close it. It does nothing while the hotkeys are paused.

The results come from the last search you ran. The window doesn't search by
itself.

## What each listing shows

Each listing is a card in a frame. The card has a strip in the item's rarity
color, and its name is in that color. The frame lights up when the mouse is over
the card. Each card shows:

- The item's name, and its price in a box in the accent color.
- What the price comes to in Divine Orbs or Exalted Orbs, under the listed
  price, when the prices are for the league you searched. For example,
  "about 3 Divine Orbs" or "about 5 Exalted Orbs". The listed price stays
  as it is, such as "3 div".
- The verdict for the character you play, as a small tag. It says whether the
  listing is an upgrade, by how much, and what it changes, in the same way the
  popup does.
- What the listing compares with, such as "vs Grim Crown".
- Whether the seller is online or offline, or whether it's an instant buyout.
- The item level, and the defences or DPS of the base.
- Gear score, when Path of Building isn't used, as a small ring. With Plain
  decorations it's text instead, such as "Gear score 13 D, yours is 5".

Outside Dossier and Material, the verdict and the gear score are one small tile
in the look's own style instead, as the popup draws them. See
[Appearance](Appearance).

A listing that would drop one of your resistances under the cap says so, as
"Caps your fire resistance".

## Load more

The window asks the trade site for ten listings at a time. Choose "Load More"
at the bottom to get the next ten.

The trade site lists only the first hundred of a large search. When you've
loaded them all, the window says so, as in "The trade site lists only the first
100. Open it to see the rest." Use "Open on the Trade Site" to see the rest on
the trade site itself.

## How the verdicts are made

The listings are judged for the character you play, by the same steps the popup
uses. Path of Building judges five listings at a time, and the window says
"Checking with Path of Building" while it works.

The verdicts are made again when you change character, change your build, or
change the Path of Building settings.

If Path of Building can't judge a listing, the row says so, and the gear score
is used where it can be.

## When a search fails

If a search fails, the popup says why. For a search the site couldn't take, it
still offers "Open on the Trade Site" for that search. In the results window,
"Try Again" replaces "Load More" when the first page of listings didn't load.
Choose it to ask for that page again.

## What isn't in the window

The results window only shows the values. It doesn't have saved searches, price
alerts, whisper buttons, a character sheet, "What's it worth?", a custom search,
or sorting and filters. To do any of those, use the trade site.

## Related pages

- [Trade Search](Trade-Search) for how the searches start.
- [Hotkeys and the Overlay](Hotkeys-and-the-Overlay) for the Results key.
- [Path of Building](Path-of-Building) for the verdicts' source.
- [Troubleshooting](Troubleshooting) for what to do when a search fails.
- Source for the results window: https://github.com/coreydeli/path-of-upgrading/blob/main/src/app/qml/ResultsCard.qml
- Source for the rows: https://github.com/coreydeli/path-of-upgrading/blob/main/src/app/qml/ResultRow.qml
