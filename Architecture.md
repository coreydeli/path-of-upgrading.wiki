# Architecture

Path of Upgrading is a Qt 6 application in C++20, with the window in QML and
Kirigami. The code is in the `pou` namespace and split into layers. Each layer
only uses the ones below it, and the layers are built as separate static
libraries, apart from the style plugin.

## The layers

- `src/core` is pure logic with no I/O. It has item parsing, stats, scoring,
  gear score, resistances, trade query building, budgets, leagues, the Path of
  Building build import and verdicts, the settings keys and their defaults, and
  the character data.
- `src/services` does the network, the processes and the files. That's the trade
  client and searcher, the trade data and currency prices from poe.ninja, the Path
  of Building engine (`pobengine`), which runs Path of Building headless, the
  search for Path of Building (`pobfinder`), and reading and saving the settings
  file, the characters and the kept trade and rates data.
- `src/platform` is everything that depends on the operating system. That's
  the overlay windows, the global shortcuts, the secret store (the keyring),
  the tray, the notifier, autostart, opening links and copying text (`Opener`),
  and reading the game.
- `src/app` is the QML module `PathOfUpgrading` (the static library `pou_app`,
  and the plugin `pou_appplugin`). It has the item reader, the judge, the
  report, the popup, and the App object that ties it all together. Its QML is
  in `src/app/qml`.
- `src/style` is the app's own Qt Quick Controls style, the `PouStyle` QML
  module, and the Kirigami platform plugin that gives Kirigami the app's colors.
  It's the same on every desktop.

Keep OS code in `src/platform`. When a feature needs a Windows version, add it
behind the platform layer, not in `src/app`.

## Libraries

| Library | Folder | What it holds |
| --- | --- | --- |
| `pou_core` | `src/core` | Pure logic, no I/O |
| `pou_services` | `src/services` | Network, processes and files |
| `pou_platform` | `src/platform` | Overlays, shortcuts, keyring, tray, game input |
| `pou_app` | `src/app` | Classes the QML uses, and the App object |
| `pou_appplugin` | `src/app` | The QML module, registered for the app and tests |
| `pou_style` | `src/style` | The app's Qt Quick Controls style, the `PouStyle` QML module |
| `pou_stylekirigami` | `src/style` | The Kirigami platform plugin, built beside the program |

Each test links only the libraries it needs. See `pou_add_test` and friends in
`tests/CMakeLists.txt`.

## How an item gets checked

The main steps, from a hotkey press to the popup:

1. `Hotkeys` (in `src/app`) emits `pressed` for the check key, which `App`
   connects to `ItemChecker::check()`.
2. `ItemChecker` closes the popup if it's in the way of the mouse, then asks
   the reader to copy the item.
3. The reader copies the item through `GameInput` (on Linux, XTest through
   XWayland), then parses it in `core`.
4. `ItemJudge` gives the verdict. It goes by the gear score, by your stat
   weights, or by Path of Building once a build is loaded, which calls
   `PobEngine::evaluate`.
5. `ItemReport` turns the verdict into the text and tone the popup shows.
   The popup is `PopupCard.qml`, drawn by an overlay window from `platform`.

Trade searches start from the popup. `TradeFinder` does the four kinds of
search (upgrades, similar items, weighted, and craft bases), and its results
go to `TradeResults`, which the results window shows.

## Path of Building

Path of Building runs headless through `pobbridge.lua`, which the engine starts
with LuaJIT. The two talk over stdin and stdout, as JSON lines. The bridge
takes commands such as `load`, `equip`, `eval`, and `weigh`, and answers each
one, on a line that starts with `@@`. The engine has timeouts for start (90
seconds), load (120 seconds), and
each request (30 seconds, plus 3 seconds per item).

`src/services/pobfinder.cpp` looks for Path of Building. A folder you set is the only
place it looks. Otherwise, on Windows, it checks the AppData install, then it
checks the Flatpak (`community.pathofbuilding.PathOfBuilding`), then the folder
rusty-path-of-building keeps for Path of Exile 2, which needs LuaJIT too.
`src/core/pobguide.cpp` has the text of the Path of Building card on the Build
Review page for each result. The Path of Building
engine only starts when a check needs it.

## Settings and characters

`SettingsStore` reads the settings once and writes each change straight away.
Settings are in `~/.config/path-of-upgradingrc`. Characters and checked items
are in `~/.local/share/path-of-upgrading`, and the trade and rates caches are
in `~/.cache/path-of-upgrading`. `App::defaultPaths()` gives these folders,
and `main.cpp` passes them in.

The session ID is never in these files. `SecretStore` keeps it in the system
keyring, through Qt6Keychain on Linux and Windows.

## The App object

`App` (`src/app/app.h`) owns the settings, the characters, Path of Building,
the active character, the item checker, the hotkeys, the history, and the trade
side. Its constructor wires these together, and `followSettings`,
`followKeys` and `followTrade` keep them in step with the settings.

Tests build `App` with fakes in place of the platform and the network: a
`FakeGameInput`, `FakeGlobalShortcuts`, `FakeOpener`, `FakeNetwork`, and a fake
Path of Building. See [Testing](Testing).

## Desktop integration

`Desktop` (`src/app/desktop.h`) joins the tray, the notifier, the overlay
options and the hotkeys. The app runs one instance through `KDBusService`
on Linux, and through a local socket on Windows. Starting it again shows the
window, unless the new start says `--background`. A start with `--setup` brings
the setup guide up in the window, and with `--background` as well the guide waits
until the window opens.

The tray is a KStatusNotifierItem on both systems (`src/platform/kde/kdetray.cpp`,
which has a Windows branch). Notifications use KNotification on Linux, with the
events in `data/path-of-upgrading.notifyrc`. Windows has no KNotification
backend, so it shows tray messages instead (`src/platform/traynotifier.cpp`).

## Qt rules the code follows

- Strings use `u"..."_s`. The build turns off implicit conversions from plain C
  strings and byte arrays to `QString`, from `QString` to plain C strings, and
  from a string to `QUrl`, so every conversion is written out.
- The keywords `signals`, `slots` and `emit` are off. Write `Q_SIGNALS`,
  `Q_SLOTS` and `Q_EMIT`.
- QML value types are `Q_GADGET` with `QML_VALUE_TYPE`, and the enums QML
  uses go in a `Q_NAMESPACE` with `QML_ELEMENT`.
- Warnings are errors in CI, so a change must build with none.

## Where to look

The files are listed by layer above, and the headers say what each class is
for.
