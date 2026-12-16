# AGENTS.md

## What this is

ScreengrabOCR is a small native macOS menu-bar app. A global hotkey (Command+Shift+2) or the menu-bar item starts an interactive region capture with `/usr/sbin/screencapture`, the captured image is recognized on-device with Apple Vision, and the text is copied to the clipboard with a notification. It is built by shell scripts into an ad-hoc signed `.app` bundle; there is no Xcode project and no Swift package.

## Commands

All of these are macOS-only. `install.sh` and `uninstall.sh` change the machine they run on (see "Do not run without the owner").

| Task | Command | What it does |
| --- | --- | --- |
| Build | `./build.sh` | Deletes `build/ScreengrabOCR.app`, compiles `screengrab-ocr.swift` with `swiftc -O -target arm64-apple-macos12.0` (Vision, AppKit, Carbon, UserNotifications), copies `Info.plist`, ad-hoc signs the bundle |
| Verify signature | `codesign --verify --deep --strict build/ScreengrabOCR.app` | From the README |
| Script syntax check | `bash -n build.sh install.sh uninstall.sh` | From the README |
| Plist check | `plutil -lint Info.plist` | From the README |
| Install | `./install.sh` | Builds, quits a running instance, replaces `~/Applications/ScreengrabOCR.app`, removes the retired Quick Action, recreates the Login Item, launches the app |
| Uninstall | `./uninstall.sh` | Quits the app, deletes the Login Item, the installed app, the retired Quick Action and both log files |

There is no automated test suite, no linter configuration and no CI. The only real check of behaviour is using the hotkey and the menu-bar item by hand on a Mac with Screen Recording permission granted.

## Layout

| Path | Purpose |
| --- | --- |
| `screengrab-ocr.swift` | The whole app in one file: `debugLog`, `AppDelegate` (status item, Carbon hotkey, capture, Vision OCR, clipboard, notifications), and the top-level `NSApplication` start-up |
| `Info.plist` | Bundle identifier, name, version 2.0, `LSUIElement`, `LSMinimumSystemVersion` 12.0, Screen Recording usage text |
| `build.sh` | Build and ad-hoc sign into `build/` |
| `install.sh` | Build and install for the current user |
| `uninstall.sh` | Remove what the installer and the app created |
| `README.md` | User documentation |
| `LICENSE` | MIT |
| `.gitignore` | `build/`, `.build/`, `*.o`, a bare `screengrab-ocr` binary, `.DS_Store`, and credential patterns (`*.pickle`, `.env`) |

## How the app works

- Start-up: sets the activation policy to `.accessory`, requests notification authorization, creates the status item (`text.viewfinder` symbol), registers the hotkey, then checks Screen Recording access with `CGPreflightScreenCaptureAccess()` and requests it if missing.
- Hotkey: Carbon `RegisterEventHotKey` with `kVK_ANSI_2` and `cmdKey | shiftKey`. If registration fails, a notification says so and the menu-bar item remains the way to trigger a capture. Both the hotkey reference and the event handler reference are released in `applicationWillTerminate`.
- `triggerOCR` runs on the main thread, refuses to start while `isCapturing` is true, then does the work on a global queue and resets the flag on the main queue.
- Capture: `screencapture -i -s -x <temp file>` writes `screengrab-<UUID>.png` under `NSTemporaryDirectory()`. Exit status 1 is treated as a user cancel with no notification; any other non-zero status, a missing file, or a file under 100 bytes produces an error notification. The temp file is removed after processing.
- OCR: `VNRecognizeTextRequest` with `.accurate` recognition level and language correction on. No recognition languages are set in code. The top candidate of each observation is joined with newlines. An empty result, an unreadable image or a Vision error all end in the "No text recognized in selection" notification.
- Clipboard: written with `DispatchQueue.main.sync` from the background queue.
- Logging: `debugLog` writes to the unified log (subsystem `com.ingmarsturm.screengrab-ocr`) and appends to `~/Library/Logs/screengrab-ocr.log` on a serial queue. Above 1,048,576 bytes the file is moved to `screengrab-ocr.log.1`, replacing any previous one.

## Conventions

- One Swift file, `// MARK: -` sections, private helpers on `AppDelegate`, a static `AppDelegate.instance` used by the C hotkey callback.
- User-facing failures go through `notify(title:body:)`; diagnostic detail goes through `debugLog`.
- Logs record file names and paths of the temp capture, sizes, image dimensions, timings and counts. They do not record the recognized text. Keep it that way.
- Shell scripts are `bash` with `set -euo pipefail`; `build.sh` and `install.sh` `cd` to their own directory first.

## Things that must stay in sync

- The bundle identifier `com.ingmarsturm.screengrab-ocr` appears in `Info.plist`, in the `codesign --identifier` argument of `build.sh`, and in the log subsystem and queue label in the Swift file.
- The app name `ScreengrabOCR` appears in `Info.plist` (name, display name, executable) and as `APP_NAME` in all three scripts. The Login Item is created and deleted by that name.
- The hotkey is defined once in `registerHotKey()`, but its description is repeated in the menu item title, the failure notification, the last line of `install.sh` and the README.
- The deployment target is `arm64-apple-macos12.0` in `build.sh` and `LSMinimumSystemVersion` 12.0 in `Info.plist`.
- The log file names in the Swift file are repeated in `uninstall.sh` and the README.

## Generated files

`build/` holds the built bundle and is git-ignored. Do not commit it. Nothing else is generated in the repo.

## Gotchas found by reading

- The build is Apple-Silicon-only because of the explicit `-target`; there is no universal or Intel build.
- In `install.sh` the Login Item `osascript` call hides its error output and is not followed by `|| true`. Under `set -e`, if that call fails the script stops there without a message, after the app has been copied but before it is launched.
- `install.sh` and `uninstall.sh` both delete `~/Library/Services/OCR Screenshot.workflow`, the earlier Automator Quick Action version of this tool.
- `uninstall.sh` does not remove the Screen Recording permission entry; it prints a note saying so.
- `.gitignore` still lists a bare `screengrab-ocr` binary, which the current scripts never produce (the executable is built inside the bundle as `ScreengrabOCR`).
- `os.log` messages are emitted with the `%{public}@` format, so everything passed to `debugLog` is readable in the unified log as well as in the file.

## Do not run without the owner

- `./install.sh` and `./uninstall.sh`: they quit the running app, delete and replace files under `~/Applications` and `~/Library/Services`, and add or remove a Login Item through System Events. `uninstall.sh` also deletes the log files.
- Anything that triggers a capture on the owner's machine, since it reads the screen and overwrites the clipboard.

`./build.sh` only writes inside `build/`. The app uses no network service, reads no environment variables, and the repo holds no secrets.
