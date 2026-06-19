# Blacksmith macOS GUI-session probe

Minimal repro for one blocker to running our macOS test suite on Blacksmith: the
managed macOS runners don't appear to execute inside a logged-in Aqua /
WindowServer GUI session, so a GUI app launched there stays in the background
and can't become the active/key app.

## What works on Blacksmith (good)

`testmanagerd` brokers the XCTest control session fine. A real XCUITest ran for
~61s on `blacksmith-6vcpu-macos-15` with **no** `Timed out 120s initiating
control session with daemon`. That already beats most hosted macOS.

## What doesn't (the blocker)

The app under test launches but stays `Running Background`, and
`XCUIApplication.activate()` fails with:

```
error: -[…] : Failed to activate application '…' (current state: Running Background)
```

In our full unit suite on `blacksmith-6vcpu-macos-15`, ~100 tests that need an
active app (key-window / first-responder, pasteboard, IME marked-text, focus)
fail, while the identical tests pass on Warp and GitHub-hosted runners, which
run inside a logged-in GUI session.

`NSApp.activate(ignoringOtherApps:)` / `makeKeyAndOrderFront(_:)` cannot fix this
from app code: with no window-server session there is nothing to bring to the
foreground. The standard fixes are all runner-provisioning, i.e. the runner host
must boot into automatic GUI login and run the Actions agent as a **LaunchAgent
in the `gui/<uid>` domain** (not a system LaunchDaemon).

## The probe

`Sources/probe/main.swift` is a ~60-line AppKit program (no Xcode project, no
test host, no deps). It opens a window, calls `activate(ignoringOtherApps:)`,
then checks `NSApp.isActive` + `window.isKeyWindow`.

- Logged-in GUI session present → **PASS** (exit 0)
- Headless / no console login session → **FAIL** (exit 1)

## Run it

CI: `.github/workflows/gui-session-probe.yml` runs the probe on a matrix of
`blacksmith-6vcpu-macos-15` and GitHub-hosted `macos-15`. Expected:

| runner | result |
| --- | --- |
| `macos-15` (GitHub-hosted) | PASS |
| `blacksmith-6vcpu-macos-15` | FAIL |

Locally on a Mac:

```sh
swiftc -O Sources/probe/main.swift -o /tmp/gui-probe && /tmp/gui-probe
```

The CI step also prints `stat -f %Su /dev/console` and whether `WindowServer` is
running, so the contrast (console_user=root + no WindowServer on the failing
runner) is visible without reading Swift.

## The ask

Do Blacksmith's managed macOS runners run inside a logged-in Aqua/WindowServer
session, or is there a runner tier / flag to get one? With foreground app
activation we'd move our entire macOS test suite (the slow part of our CI) onto
Blacksmith.
