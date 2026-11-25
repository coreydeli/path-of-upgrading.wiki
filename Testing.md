# Testing

Every piece of logic has a QTest test, and every test file is named
`tst_<piece>.cpp` in `tests/`. The tests run with CTest.

## Running them

Build with the tests on, which is the default, then run CTest from the build
folder:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
cd build && ctest -j8
```

To run one test, name it with `-R`, or run its program directly:

```bash
ctest -R tst_parser --output-on-failure
build/tests/tst_parser
```

## The private session bus

Window tests must not reach your real desktop. They must not touch the
clipboard, open a page in the browser, map your windows, run XTest, register
real global shortcuts or set off desktop prompts. So run them on a session bus with no services:

```bash
cd build && dbus-run-session --config-file=../tests/bus.conf -- ctest -j8
```

`tests/bus.conf` allows the test's own bus names and nothing else. When you
run a test that loads Kirigami by hand, set `QT_NO_XDG_DESKTOP_PORTAL=1`, so it
doesn't start the desktop portal.

## Window tests

Window tests use the offscreen platform. `initMain` in the test helpers sets
`QT_QPA_PLATFORM=offscreen`. Each window test also calls
`QTest::failOnWarning()`, so a Qt warning fails the test. Keep it that way: a
warning is a bug to fix, not noise to skip.

The main window's tests are in seven programs, one for each part of the
window: `tst_mainwindow_pages`, `tst_mainwindow_gear`,
`tst_mainwindow_settings`, `tst_mainwindow_looks`,
`tst_mainwindow_popuplooks`, `tst_mainwindow_sidebar` and
`tst_mainwindow_guide`. CTest runs them side by side, so the slowest one sets
how long the whole run takes. They share their helpers in
`tests/mainwindowtest.h`, in the `pou::windowtest` namespace.

To add a window test, put it in the program for its part of the window. For a
new part, add `tests/tst_mainwindow_<part>.cpp` and list it in
`tests/CMakeLists.txt` with `pou_add_window_test`. Then give it a cost and a
timeout with `set_tests_properties`, as the others have, so CTest starts the
slow ones first.

Some QML details matter in the window tests:

- A ListView only makes its rows once it's laid out, so call `w.shown()` to
  show the window on the offscreen screen, and `w.settled()` to wait for the
  polish.
- `activate(box, index)` sets `currentIndex` itself, which breaks a binding.
  To test a binding, change the value from C++.
- Kirigami's ColumnView keeps a page disabled until it's laid out, so a test
  that reads `enabled` calls `w.shown()` first.
- `Window`'s destructor deletes the window and flushes `DeferredDelete` before
  the engine goes, so the next test's engine is clean.

## Fakes

Tests use fakes rather than the real thing. They're in `tests/`:

- `fakegameinput.h` for the game's copy keys and clipboard
- `fakenetwork.h` for the network. `FakeAnswer::never` is a reply that never
  comes, for holding a request open.
- `fakesecretstore.h` for the keyring
- `fakeopener.h` for opening pages in the browser and copying text. It keeps
  what it's asked to open and copy, and does neither.
- `fakeglobalshortcuts.h`, `faketray.h` and `fakenotifier.h` for the desktop
- `fakepob.cpp` and `fakepob.h`, a stand-in for Path of Building. It answers
  `eval`, `weigh` and `summary`, and tests read what it was asked with
  `asked()`, `weighed()`, `runs()` and `stops()`. Its flags are
  `--hang-on-eval`, `--hang-on-load`, `--hang-on-equip` and `--slow-load`, for
  timeout tests.

The fixtures, `itemtexts.h`, `tradefixtures.h`, `pobfixtures.h` and
`resultsite.h`, hold made-up items and trade data for the tests.

## Test data

Use made-up names and items in tests and fixtures. Never copy a real Path of
Building build into a fixture or a commit, even one from your own
machine. Real builds are for smoke tests on your own computer only, which
is covered below. Use obviously fake session IDs too.

Raw strings with an apostrophe or `//` in them make moc skip the file, so use
normal strings in test files.

## The X tests

`tst_xconnection`, `tst_xgameinput`, `tst_xgamewatcher`, `tst_xkeysender`,
`tst_xmonitors`, `tst_xselectionwatcher` and `tst_xwindows` read the X server in
`DISPLAY`. They skip when there's none, and they're built on Linux only.
`tst_xmonitors` and `tst_xwindows` also fail while the screens are off, as
`xrandr --listmonitors` shows zero monitors.
That's not a regression.

To run the whole suite the way CI does, with an X server of its own, use
`.github/scripts/run-tests.sh`. It runs under `xvfb-run` and the private bus.

## Path of Building tests

`tst_installedpob` and `tst_pobbridge` use the Path of Building on the
computer, and the LuaJIT there, when they're present. They skip otherwise.
The Flatpak can't start inside a private bus, because its D-Bus proxy fails.
So smoke tests that need it run offscreen on the session bus, with
`FLATPAK_USER_DIR` set and the fakes for input, shortcuts and secrets. See
[Testing with the real app](#testing-with-the-real-app).

## Checking a new test

Each new test must fail when the code is wrong. After you write one, break the
code on purpose and check the test fails, then put the code back. Do this for
each piece of logic a test covers.

## Testing with the real app

To see the app working on your own computer, without touching the real
desktop:

- Use `dbus-run-session` with `QT_QPA_PLATFORM=offscreen`.
- Point the XDG folders at a scratch folder, so settings and characters don't
  reach your real ones.
- Use the fakes for input, shortcuts and secrets.

A smoke test that needs Path of Building runs on the session bus instead, with
`FLATPAK_USER_DIR` set, as above.

## Windows

CI builds and tests on Windows in MSYS2, and runs CTest with
`QT_QPA_PLATFORM=offscreen`. A few things differ there:

- `tst_autostart`, `tst_notifyrc`, `tst_packagekitinstaller` and the X tests
  aren't built, so the Run key isn't tested.
- The window tests use the app's own style, from the build folder
  (`tests/stylefortests.h`), as Windows' own style can't draw offscreen.
- The fake Path of Building reads and writes unbuffered and in binary, as a
  buffered read waits for a whole buffer on Windows.
- `tst_localinstance` hands over from another thread, as Qt's Windows pipes
  have no buffer.

When a Windows test fails, CI reruns it with `-o name.txt,txt`, as CTest shows
nothing of the failure there, and prints the log in the job.

## Before a merge

Run every test, not only the ones your change touches. The checks are in
[Releases and Branches](Releases-and-Branches).
