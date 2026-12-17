# Maestro MCP and CLI: reference and observed behaviour

Measured on this Mac on 17 Dec 2026 with Maestro CLI 1.41.0 (`maestro mcp`, STDIO), an iPhone 17 Pro simulator (iOS 26.0, `F39098E7-797C-4967-9956-57E10A12FFF1`) and a Pixel 9 Pro XL API 36 emulator (`emulator-5554`). The timings come from real calls. "Observed" means it happened during these tests and was not taken from the documentation.

---

## 1. MCP tools (14)

| Tool | Parameters | What it does | Observed / notes |
|---|---|---|---|
| `list_devices` | none | Lists running and available devices: simulators, emulators, AVDs that are not running, and a Chromium web target | Fast (~1 s). `connected: true` means the device is running. It does **not** tell you whether another process is driving the device. |
| `start_device` | `device_id` or `platform` (`ios`/`android`) | Boots a device, or reports `already_running: true` | It does **not** restart or repair a broken Maestro driver on a device that is already running. |
| `launch_app` | `device_id`, `appId` | Launches the app | Ad-hoc. Same as `- launchApp` without `clearState`. |
| `stop_app` | `device_id`, `appId` | Stops the app | Ad-hoc. |
| `back` | `device_id` | Presses the system back button | On iOS there is no hardware back. Prefer tapping the app's own back control. |
| `tap_on` | `device_id`, plus one or more of `text`, `id`, `index`, `enabled`, `checked`, `focused`, `selected`, `use_fuzzy_matching` (default **true**) | Taps one element | Fuzzy matching is on by default, so "Submit" can match "Re-submit content". Pass `use_fuzzy_matching: false` with a regex for exact targets. |
| `input_text` | `device_id`, `text` | Types into the focused field | Tap the field first. |
| `inspect_view_hierarchy` | `device_id` | Returns the full UI tree in a compact YAML schema (`b` bounds, `txt`, `a11y`, `rid`, `c` children …) | **Expensive.** The iOS home screen alone came back at roughly 4k tokens. iOS bounds are in **points** (402×874 on iPhone 17 Pro), while screenshots are in **pixels** (1206×2622, ×3). It kept working while the iOS driver for `run_flow` was broken. |
| `take_screenshot` | `device_id` | Returns the screen as an image inline | ~5 s. The image goes into the conversation, which costs tokens, and it is not saved as an evidence file. For report evidence, use CLI `takeScreenshot`, `xcrun simctl io <udid> screenshot`, or on Android `adb emu screenrecord screenshot`. |
| `run_flow` | `device_id`, `flow_yaml` | Runs inline Maestro commands | **Needs the `appId:` + `---` header in 1.41**, even though the tool description says a bare command works. Without it you get "Config Section Required". There is no `-e` env injection: inline the values, or put an `env:` block in the header. A successful one-command call returns `{"success":true,"commands_executed":2}` (the header counts). |
| `run_flow_files` | `device_id`, `flow_files` (comma-separated paths) | Runs whole flow files | No env vars, no output dir, no report format, no tags. Use the CLI for parameterised suites. |
| `check_flow_syntax` | `flow_yaml` | Validates YAML and command names offline | Instant. Typos come back with a suggestion ("`tapOnn` … Did you mean `tapOn`?"). Same as `maestro check-syntax <file>`. |
| `cheat_sheet` | none | Maestro syntax summary | **Not usable here:** `MAESTRO_CLOUD_API_KEY environment variable is required`. |
| `query_docs` | `question` | Searches the Maestro docs | **Not usable here:** needs `MAESTRO_CLOUD_API_KEY`. |

---

## 2. CLI reference (the parts that matter)

```
maestro [--device <id[,id2]>] [-p ios|android] [--verbose] <command>

test <flow|folder>...       run flows
  -e KEY=VALUE              env var (repeatable): the only way to parameterise
  --format JUNIT|HTML       report format (default NOOP)
  --output <file>           report file path
  --debug-output <dir>      logs, screenshots and commands JSON go here instead of ~/.maestro/tests
  --flatten-debug-output    no timestamped subfolders (pair with --debug-output)
  --include-tags / --exclude-tags a,b
  --config <config.yaml>    workspace config (flow list, executionOrder, platform options)
  -c                        continuous: re-run on file save (never in scripts, it never exits)
  --shard-split N / --shard-all N   spread over several connected devices
check-syntax <file>         offline syntax check
hierarchy [--compact]       print the view hierarchy (--compact = CSV, much smaller than the MCP tree)
start-device --platform ios|android [--os-version] [--device-locale] [--force-create]
record <flow>               render a video of a flow
```

There is no per-command timeout flag. `/usr/local/bin/gtimeout` and `/usr/local/bin/timeout` exist here, so wrap runs in them: `timeout 300 maestro test …`.

**Measured CLI timings**

| Case | Time |
|---|---|
| iOS sim, one `assertVisible` that passes | 14.4 s total (startup is most of it) |
| iOS sim, one `assertVisible` that fails | 14.9 s (includes Maestro's default wait for the element) |
| Android, driver unreachable | fails in 3.6 s with `UNAVAILABLE: io exception` |

Every run writes `~/.maestro/tests/<timestamp>/` containing `maestro.log`, `ai-*.json` and `ai-report-*.html`. There were **266 folders (31 MB)** after these sessions, and the disk is nearly full. Use `--debug-output` to keep them in the kit folder and delete them yourself.

---

## 3. How the driver and sessions work (cause of hangs and "can't connect")

- **iOS:** Maestro starts an XCTest runner (`maestro-driver-iosUITests-Runner`, visible on the simulator home screen) through `xcodebuild test-without-building` and talks to it on **127.0.0.1:22087**.
- **Android:** Maestro installs `dev.mobile.maestro` + `dev.mobile.maestro.test` and talks gRPC on **localhost:7001**.
- **Session registry:** `~/.maestro/sessions` holds one heartbeat line per running Maestro process, for example `IOS_<uuid>=<epoch-ms>`. When a new run sees other live sessions on the platform, it assumes their driver is in use. It then skips starting or stopping a driver, and fails with connection refused when that driver isn't actually up.

**What happened in testing**

1. MCP `run_flow` on iOS worked. Then a CLI `maestro test` on the same simulator finished, and its exit **tore down the iOS driver**. From then on, every MCP `run_flow` failed with `Failed to connect to /127.0.0.1:22087`. `start_device` did not fix it.
2. Each failed MCP retry started **another `xcodebuild test-without-building`**, plus `simctl diagnose … --timeout=600`, which collects logs for up to 10 minutes and writes to `/var/folders`. Three retries left 3 stuck `xcodebuild` and 2 `simctl diagnose` processes, and 9 iOS heartbeats in `~/.maestro/sessions`.
3. On Android, both the MCP and the CLI failed with `UNAVAILABLE: io exception … Connection refused: localhost:7001`. The driver packages were not installed on the emulator, and the CLI did not install them. At the time, 4 `maestro mcp` servers were running: this Claude session, another Claude session, and two opencode services. All of them were registered in `~/.maestro/sessions`.

**Rule that follows:** only **one Maestro process per platform** at a time, and never mix the CLI and MCP on the same device. Other sessions' `maestro mcp` servers count too, even when idle.

**Recovery, after checking the processes are yours:**
- iOS: end your own stuck `xcodebuild … -xctestrun …F39098E7…` and `simctl diagnose` processes by pid. Then reconnect the MCP server (`/mcp` → reconnect `maestro`), or use the CLI alone.
- Android: `adb -s <serial> uninstall dev.mobile.maestro; adb -s <serial> uninstall dev.mobile.maestro.test`, then one CLI run, which reinstalls the driver. Only do this when no other Maestro process is using that emulator.
- Lines in `~/.maestro/sessions` expire on their own once their process is gone. Never edit the file while other sessions are running.

---

## 4. Platform facts that affect selectors

- Flutter text shows up as `txt` or `a11y`. Maestro text selectors match either, and they are **regular expressions over the whole string**: `"Submit"` does not match `"Submit content"`, but `"Submit.*"` does. Escape `( ) . ? + * [ ]` when you mean them literally.
- Flutter widgets have no Android resource ids unless the app sets `Semantics(identifier: …)`. Prefer exact text, `index`, or `below:` / `above:` / `childOf:` relations.
- Dialogs the system owns (iOS photo picker, permission sheets) sit outside the app. Maestro can usually tap permission buttons by text. Inside the photo picker grid, use `point` taps and verify them with a screenshot.
- iOS: `hideKeyboard` is unreliable on some screens; tap a neutral area instead. There is no back button, so use the app's back arrow.
