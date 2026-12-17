---
name: maestro-use
description: Use when testing a mobile app on a simulator or emulator with Maestro (CLI or MCP). Picks the right tool, runs pre-flight checks so runs do not hang or hit the wrong device, and gives flow templates for fast, reliable test rounds. Read maestro_mcp_details.md alongside it for tool parameters and known failures.
---

# Using Maestro for fast, reliable test rounds

Facts referenced here (timings, error strings, driver ports) are in `maestro_mcp_details.md`. Read its sections 1 and 3 before the first run of a session.

## 1. Pick the tool

| Situation | Use | Why |
|---|---|---|
| Find out what's on screen, a selector, or why a step failed | MCP: `take_screenshot` first, then `run_flow` with one or two commands | No 14 s CLI startup per try. Only call `inspect_view_hierarchy` when a screenshot isn't enough: it is ~4k tokens on a simple screen. |
| Check a flow file you just wrote | MCP `check_flow_syntax`, or `maestro check-syntax f.yaml` | Instant and offline; catches typos before a device run. |
| Run a suite, anything with env vars, evidence, or a report | CLI `maestro test` with `-e`, `--debug-output`, `--format junit` | MCP `run_flow_files` has no env, output or report options. |
| Several devices at once | CLI `--device a,b --shard-split 2` | Separate drivers, one Maestro process. |
| `cheat_sheet`, `query_docs` | Skip | They need `MAESTRO_CLOUD_API_KEY`. Use the templates below. |

**Never use the CLI and MCP on the same device in one phase.** A CLI run ending kills the iOS driver the MCP was using, and every MCP call after that fails with `Failed to connect to /127.0.0.1:22087`. Explore with MCP, then switch to the CLI for the suite. If you need MCP again afterwards, reconnect the MCP server first.

## 2. Pre-flight (30 seconds, saves the hung-run hours)

```bash
# 1. Who else is driving devices? Every `maestro mcp`/`maestro test` counts.
ps -eo pid,ppid,lstart,args | grep -E "maestro.cli.AppKt|xcodebuild test-without-building|simctl diagnose" | grep -v grep
# 2. Driver ports in use (iOS 22087, Android 7001)
lsof -nP -iTCP:22087 -iTCP:7001 -sTCP:LISTEN
# 3. Pick the device explicitly; never let Maestro choose
xcrun simctl list devices booted; adb devices
# 4. Is the app under test the build you mean?
xcrun simctl get_app_container <udid> in.memed.app 2>/dev/null && echo installed
adb -s <serial> shell dumpsys package in.memed.app | grep versionName
# 5. Disk: Maestro writes logs per run; simctl diagnose writes more on failures
df -h /System/Volumes/Data | tail -1
```

Stop and ask the user when:
- another session's Maestro process is on the device you need (a parent that is a different `claude` or `opencode` process);
- `~/.maestro/sessions` keeps getting new heartbeats you didn't cause;
- free disk is under 5 GB.

Don't kill anything you didn't start.

## 3. Speed rules

1. **Log in once per round.** Use `clearState: true` only in the login flow. Every other flow starts with `launchApp` (no clearState) or `stopApp` + `launchApp` to reset navigation.
2. **Wait for the destination, not for time.** After every navigation, add `extendedWaitUntil: visible: <unique text on the target screen>` with an explicit `timeout`. Don't stack `waitForAnimationToEnd` calls to "be safe".
3. **Bound every wait.** Give each `extendedWaitUntil` a timeout, give each `scrollUntilVisible` a timeout (10–20 s), and give each `repeat` a `times:` cap. Wrap the whole CLI run in `timeout <seconds>`.
4. **Exact selectors.** Use anchored, escaped regex text (`"Add post link"`, `"Account suspended( until .*)?"`). Avoid fuzzy partials, which hit "Re-submit content" when you meant "Submit content". Use `index:` or `below:` when the text repeats.
5. **Pair negative asserts with a positive one.** `assertNotVisible: X` passes on a blank or wrong screen. Always assert you are on the right screen first.
6. **Short flows, one purpose each.** Write one flow per test case and put shared steps in `_helpers`. A failure then costs one case, not the round.
7. **Fail fast in the suite.** Use a `config.yaml` with `executionOrder.continueOnFailure: false` when later cases depend on earlier ones (login), and `true` for independent cases.
8. **Evidence inside the kit.** Pass `--debug-output <kit>/debug --flatten-debug-output`, name `takeScreenshot` after the case, and delete `~/.maestro/tests/*` folders you created.
9. **Explore once, then freeze.** Find selectors with MCP on the live screen, write them into the flow file, check the syntax, and only then run the CLI.

## 4. Templates

Every template below passes `maestro check-syntax`. Replace `in.memed.app` and the texts.

### T1. Login subflow with env (run once per round)

```yaml
# flows/_login.yaml
appId: in.memed.app
name: Log in (env PHONE, OTP)
---
- launchApp:
    clearState: true
- extendedWaitUntil:
    visible: "Sign up or Log in.*"
    timeout: 30000
- tapOn: "Sign up or Log in.*"
- inputText: ${PHONE}
- tapOn: "start earning.*"
- extendedWaitUntil:
    visible: "Enter the OTP.*"
    timeout: 20000
- inputText: ${OTP}
- extendedWaitUntil:
    visible: "Home"
    timeout: 30000
```

Run it: `timeout 120 maestro --device <id> test -e PHONE=… -e OTP=… flows/_login.yaml`

### T2. Navigate and prove you arrived (guard against the wrong destination)

```yaml
appId: in.memed.app
name: Open a campaign by name (env CAMPAIGN)
---
- tapOn: "Participations"
- extendedWaitUntil:
    visible: "Participations"
    timeout: 10000
- scrollUntilVisible:
    element: ".*${CAMPAIGN}.*"
    direction: DOWN
    timeout: 15000
    centerElement: true
- tapOn: ".*${CAMPAIGN}.*"
- extendedWaitUntil:
    visible: "${CAMPAIGN}"
    timeout: 15000
```

### T3. Case flow: positive plus negative asserts, evidence

```yaml
appId: in.memed.app
name: "J9 #6: suspended account sees the panel, not Submit"
tags:
  - j9
  - suspension
---
- runFlow:
    file: _open_campaign.yaml
    env:
      CAMPAIGN: ${CAMPAIGN_NEW}
- scrollUntilVisible:
    element: "Account suspended.*"
    direction: DOWN
    timeout: 10000
- assertVisible: "Account suspended.*"
- assertNotVisible: "Submit content"
- assertNotVisible: "Select social account"
- takeScreenshot: j9_6_new_campaign
```

### T4. Optional dialogs and sheets (handle them if present, never fail on them)

```yaml
appId: in.memed.app
---
- runFlow:
    when:
      visible: "Allow (Full Access|Access to All Photos)"
    commands:
      - tapOn: "Allow (Full Access|Access to All Photos)"
- runFlow:
    when:
      visible: "(Allow|While using the app)"
    commands:
      - tapOn: "(Allow|While using the app)"
- runFlow:
    when:
      visible: "Not now"
    commands:
      - tapOn: "Not now"
```

### T5. Bounded retry loop (tap until the target appears, max 3)

```yaml
appId: in.memed.app
---
- repeat:
    times: 3
    while:
      notVisible: "Attach proof"
    commands:
      - tapOn:
          text: "Appeal strike"
          optional: true
      - waitForAnimationToEnd:
          timeout: 3000
- assertVisible: "Attach proof"
```

### T6. Gallery pick plus long upload, with no endless spinner

```yaml
appId: in.memed.app
name: Attach the newest gallery item (env PICK_X, PICK_Y)
---
- tapOn: "Attach proof"
- extendedWaitUntil:
    visible: "(Photos|Recents|Collections|Albums)"
    timeout: 8000
- tapOn:
    point: ${PICK_X},${PICK_Y}
- runFlow:
    when:
      visible: "(Add|Done|Choose)"
    commands:
      - tapOn: "(Add|Done|Choose)"
- extendedWaitUntil:
    notVisible: "(Processing Video.*|Uploading Video.*|Uploading…)"
    timeout: 300000
- assertNotVisible: "Failed to upload.*"
- assertNotVisible: "Attach proof"
- takeScreenshot: proof_attached
```

Before each case, add the file with `xcrun simctl addmedia <udid> f.mp4`, or on Android `adb push` it to `/sdcard/DCIM/Camera/` and send a `MEDIA_SCANNER_SCAN_FILE` broadcast. The newest item is then the one under test, which keeps the `point` tap stable. Calibrate the point once with MCP `take_screenshot` while the picker is open.

### T7. Data from an API inside the flow (pick the test target at run time)

```yaml
appId: in.memed.app
env:
  API: https://example-preview-host/v1
---
- runScript:
    file: scripts/pick_campaign.js
    env:
      TOKEN: ${TOKEN}
- runFlow:
    file: _open_campaign.yaml
    env:
      CAMPAIGN: ${output.campaign}
```

```js
// scripts/pick_campaign.js: read-only lookup, sets output.campaign
const res = http.get(`${API}/creator/campaigns/submissions`, {
  headers: { Authorization: `Bearer ${TOKEN}` },
});
const list = json(res.body).data.campaigns;
const hit = list.find((c) => c.post && c.post.postStatus.status === 'draftApproved');
output.campaign = hit ? hit.name : '';
```

Only use API hosts the user named, and only read: test data changes go through the user or the dashboard.

### T8. Inline JS for computed text and conditions

Quote `evalScript` values that contain `{ }` or `: `, or YAML parsing fails.

```yaml
appId: in.memed.app
---
- evalScript: "${output.today = new Date().toLocaleDateString('en-GB', {day: 'numeric', month: 'short'})}"
- runFlow:
    when:
      true: ${EXPECT_REASON == 'true'}
    commands:
      - assertVisible: "Why this account is suspended"
- assertVisible: ".*${output.today}.*"
```

### T9. Deep link straight to a screen (skips navigation; use only if the app routes the link)

```yaml
appId: in.memed.app
---
- openLink: memed://strikes
- extendedWaitUntil:
    visible: "Strikes"
    timeout: 10000
```

Check once with MCP `run_flow` that the link opens the screen. If it doesn't, use T2.

### T10. Suite config: order, fail-fast, tags

```yaml
# flows/config.yaml
flows:
  - "*.yaml"
executionOrder:
  continueOnFailure: true
  flowsOrder:
    - _login
    - 10_j9_new_campaign
    - 11_j9_rejected_draft
    - 12_j9_approved_draft
```

Run it:

```bash
timeout 900 maestro --device <id> test flows/ --config flows/config.yaml \
  -e PHONE=… -e OTP=… -e CAMPAIGN_NEW="…" \
  --include-tags j9 \
  --format junit --output out/report.xml \
  --debug-output out/debug --flatten-debug-output
```

Files starting with `_` should be referenced only through `runFlow`. Keep them out of `flowsOrder`, or move them to a `helpers/` folder outside the suite glob.

### T11. MCP exploration loop (finding selectors without files)

1. `list_devices`: confirm the device id is `connected`.
2. `take_screenshot`: see where you are (~5 s).
3. `run_flow` with a header plus 1–2 commands, for example:
   ```yaml
   appId: in.memed.app
   ---
   - tapOn: "Participations"
   - assertVisible: "Participations"
   ```
4. On a selector miss, `inspect_view_hierarchy` once, and read `txt`/`a11y` for the exact string.
5. Copy the working commands into the flow file, then `check_flow_syntax`.
6. Stop using MCP on that device before starting the CLI suite.

### T12. Shell wrapper: one process, bounded, evidence collected, cleanup

```bash
#!/usr/bin/env bash
set -uo pipefail
DEV="$1"; KIT="$(cd "$(dirname "$0")" && pwd)"; OUT="$KIT/out/$(date +%H%M%S)"; mkdir -p "$OUT"
if ps -eo args | grep -q "[m]aestro.cli.AppKt test"; then echo "another maestro test is running"; exit 2; fi
timeout 900 maestro --device "$DEV" test "$KIT/flows" --config "$KIT/flows/config.yaml" \
  -e PHONE="$PHONE" -e OTP="$OTP" \
  --format junit --output "$OUT/report.xml" \
  --debug-output "$OUT/debug" --flatten-debug-output
rc=$?
[ $rc = 124 ] && echo "TIMED OUT: check $OUT/debug/maestro.log for the last command"
pgrep -f "xcodebuild test-without-building.*$DEV" >/dev/null && echo "WARN: driver xcodebuild still running for $DEV (pid $(pgrep -f "xcodebuild test-without-building.*$DEV"))"
exit $rc
```

## 5. When something goes wrong

| Symptom | Cause | Do |
|---|---|---|
| `Failed to connect to /127.0.0.1:22087` (iOS) | The driver was torn down by another Maestro run, often a CLI run that ended | Stop retrying: each retry spawns another `xcodebuild` and a 10-minute `simctl diagnose`. Clean up your own stuck processes by pid, then reconnect MCP or use the CLI alone. |
| `UNAVAILABLE: io exception … :7001` (Android) | The driver isn't running, and another session is registered | Check `adb shell pm list packages \| grep maestro`. If no other Maestro process is on the emulator, uninstall both driver packages and run the CLI once. |
| `Config Section Required` from MCP `run_flow` | The header is missing | Add `appId: …` and `---`. |
| The run sits on one step | An unbounded wait, or a system dialog covering the screen | Take an MCP screenshot. Add a T4 handler and timeouts. |
| An assert passes on the wrong screen | A negative-only assert | Add a positive destination assert (T2/T3). |
| Taps land on the wrong item | Fuzzy or partial text | Use exact regex, `index`, or `below:`. |
| Android screenshots are black | Emulator running with `-gpu host` | Use `adb -s <serial> emu screenrecord screenshot <dir>`. |
| Disk fills | `~/.maestro/tests`, `/var/folders` diagnose output, debug outputs | Use `--debug-output` in the kit, and delete your own run folders afterwards. |

## 6. End of a round

1. Collect the report, screenshots and logs into the kit folder.
2. List the processes, devices and folders you started (pids, serials, paths). Ask before stopping them, then stop only those.
3. Leave other sessions' Maestro servers and devices alone.
