# Trade Search

From the popup, Path of Upgrading can search the official trade site for items
that are better than the one you checked. This page covers the settings and what
each kind of search does. For the listings, see [Trade Results](Trade-Results).

Searches use the official Path of Exile trade site:
https://www.pathofexile.com/trade2

## Betas only

Trade searches are only in the betas. A release has no trade at all: no Trade
page, no search buttons on the popup, no Find an Upgrade or Show Results on the
gear page, no results window and no results hotkey. A release doesn't contact
the trade site or poe.ninja, and it doesn't read the keyring. The league is still set, on the General page under
League, with the Hardcore and Solo self-found switches. The rest of this
page is about a beta.

## Turn trade on or off

On the Trade page, turn trade searches on or off. When they are off, the popup
doesn't offer the search buttons, and the Trade page and the popup say why.

Betas start with trade searches on. Once you change that on the Trade page, your
choice is kept.

Trade is off in these cases:

- You turned it off. The app says "Trade searches are turned off. Turn them on
  with Search the trade site, on the Trade page."
- You play solo self-found. There's no trading in it, so the app says "There's
  no trading in solo self-found, so trade searches are off."

## Choose the league

Set the league you play in on the Trade page. In a release, which has no Trade page, it's
on the General page, under League. Hardcore leagues are in the list,
and so is Standard, which is last.

The currency prices the app uses come from poe.ninja, for the league you
search. Each league's prices are kept in a file. While trade searches are on,
the app asks poe.ninja for them again automatically, every 10 minutes unless
you set another wait. "Update poe.ninja's prices automatically" on the Trade page
sets the wait, from 1 to 60 minutes, with the unit beside the number. It's greyed
out when "Use poe.ninja's currency prices" is off.

Under that row, the Trade page says when the prices were last updated, as in
"Prices updated 5 minutes ago." Before the first prices come in, it says "The
prices haven't come in yet." If poe.ninja can't be reached, it says why, plus
"Last updated 20 minutes ago.", and the app waits twice as long after each
failure, up to an hour, until poe.ninja answers again.

## Sign in with your session ID

Signed out, the trade site takes only simple searches. Upgrade searches then look
for a few key stats from your build, and the results still show what each
listing changes.

To sign in, paste your session ID (POESESSID) on the Trade page and press Enter.
The app keeps it in the system keyring:

- On Linux, the keyring is a secret service, such as KWallet.
- On Windows, it is the Windows Credential Manager.

The session ID is a cookie in your browser, from signing in to the Path of
Exile website. "Where Do I Find It?" on the Trade page's "Signed In" card shows
the steps for Firefox and Chrome, and "Open the Sign In Page" opens the website's
sign in page in your browser.

The app never writes the session ID to a file. To sign out, press Forget on the
Trade page's "Signed In" card. Signed in, the searches can use your whole build, through
Path of Building, as described below.

Never post your session ID in an issue or a chat.

## The kinds of search

The popup has four search buttons for gear. They appear when trade is on.

- Find Upgrades. Looks for items in the same slot that score higher than the one
  you have equipped.
- Same or Better. Looks for items with the same stats or better.
- Search by My Weights. Looks for items that are better by the stat weights you set.
- Bases to Craft On. Looks for base items to craft on, for the slot.

The Gear page has one more. **Find an Upgrade** is on the panel for a slot you
pick on the equipment screen, and on the Recommended Upgrades rows, while trade
is on. It searches for upgrades to the item you have equipped there, and it doesn't
change the popup. Its results open with **Show Results**, as described on
[Trade Results](Trade-Results). See
[Characters and Builds](Characters-and-Builds#the-gear-page).

Each search reports what it's doing. You may see "Searching the trade site", or
"Waiting N seconds for the trade site" when the site asks the app to slow down.

## Upgrade searches and Path of Building

When you're signed in, Path of Building has the build loaded, and it's on, an
upgrade search asks Path of Building what each mod is worth in that slot. It
then searches for the mods that matter most to your build. Path of Building
weighs damage and defences by the slider on its page.

Without a weighing, the search goes by the gear score. Flasks and charms are
never weighed, so they always go by the gear score.

## When a search finds nothing

If a search finds nothing, the app tries again with looser limits. There are
three levels of looseness. When the site says the search is too complex, the app
drops filters and tries again. It remembers the size that worked, and the next
search starts there.

If the site says "The trade site says the search has too many filters.", the
app will still try a smaller search. You can also run a search by hand on the
trade site.

Other errors, such as a search the site couldn't take, end with a message in the
popup that says why, and you can search again from it.

## Sellers

The **Sellers** box on the Trade page picks which listings a search asks for:

- "Instant buyout, or in person while online" (the default)
- "Instant buyout only"
- "In person, while online"
- "Any, even offline"

## Budget

The Budget card on the Trade page has a lowest and a highest price. "Lowest
price" leaves out listings cheaper than it, and "Highest price" leaves out
listings that cost more. Either one shows "Any" when it has no limit.
"Currency" picks what both prices are counted in.

Each search keeps to a budget, in the currency you pick. When poe.ninja has a
price for a Divine Orb and "Use poe.ninja's currency prices" is on in the Budget
card, the budget uses that price, in Exalted Orbs. When that switch is off, or
poe.ninja has no price yet, it uses "Exalted Orbs to a Divine Orb", which you
set.

## Rate limits

The app asks the trade site for its stats, filters and leagues only when you
search and that data is missing or a day old, or when you press Refresh on the
Trade page. Until the site has said what its limits are, it sends one request
at a time.

The trade site limits how fast the app can ask. Signed out, it allows 30
searches in 5 minutes, and it bans the address for 30 minutes after going past
that. The app spaces its requests out to keep under the limit, and it shows the
wait while it does.

Go easy on live searches while you're testing. Each one counts toward the limit.

Currency prices come from poe.ninja, not the trade site. While trade is on, the
app refreshes them on a timer, set by "Update poe.ninja's prices automatically" on the
Trade page, 10 minutes by default.

## Related pages

- [Trade Results](Trade-Results) for the results window.
- [Path of Building](Path-of-Building) for the build that weighs items.
- [Hotkeys and the Overlay](Hotkeys-and-the-Overlay) for the keys that open the
  popup.
- [Troubleshooting](Troubleshooting) for trade messages you may see.
- Source for the trade page: https://github.com/coreydeli/path-of-upgrading/blob/main/src/app/qml/TradePage.qml
- Source for the searches: https://github.com/coreydeli/path-of-upgrading/blob/main/src/app/tradefinder.cpp
