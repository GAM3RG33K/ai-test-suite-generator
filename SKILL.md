---
name: ai-test-suite-generator
description: Independently design from scratch, compare and optionally adopt a project-specific automated test suite from source, docs and CI. Use for one-shot QA, test planning, executable TDD, DDD or BDD workflows, regression reports, bug reproduction and screenshot or video evidence across web, services, mobile and other software.
license: MIT
metadata:
  version: "1.2.0"
  repository: https://github.com/GAM3RG33K/ai-test-suite-generator
---

# AI Test Suite Generator

Work from the target repository. This skill is self-contained; the `references/` files ship with it. No harness, plugin, hosted AI service or previous chat is required. Deliver working tests and a repeatable command. Documentation alone is incomplete.

## 1. Select the operation

- Direct setup or a harness opt-in authorizes setup, execution and reporting. Reuse an explicit strategy or saved decision. For direct setup without a preference, recommend and apply the best fit from §3 and explain why. Respect any explicit request to ask first.
- For run-only QA, create independent checks in a disposable copy and keep exploratory scripts and findings in private run storage. For plan-only requests, produce the plan without executing or installing anything.
- Resolve the project root from the supplied path or current project. Ask for a target if ambiguous. Read applicable project instructions first. Preserve local changes, custom tests and owner decisions. Operate only against designated test environments with disposable data. Never send real messages, take payments or use production data for setup.
- Record every AI task, including planning, documentation, partial work, failures and blocked attempts. Use harness/progress.md where present, otherwise a private ignored test-suite/work-log.md for setup. For read-only work return the log in the report. Record date, scope, changed paths, rationale, checks, evidence location and remaining work. Keep run details private.

## 2. Isolate the project before designing tests

Treat the existing suite as opaque. Never read its cases, assertions, fixtures, snapshots, coverage, reports or thresholds to plan, generate, prioritize or tune the candidate. This applies to regeneration too. Inspect paths and build metadata only to isolate discovery. Derive expectations from production source, public contracts and product documentation. If prior results are already visible, disclose this and use an independent source map.

- Save revision, branch, index, working-tree state and relevant untracked or ignored file inventory outside the repository. Use separate private snapshots for candidate and comparison, including current product edits. Do not use shared writable caches, databases, symlinks back into the source or live services. Do not change the original during evaluation.
- Exclude old suites and setup from candidate discovery with explicit roots, clean runner configs and separate output paths. Check the discovered list against the new manifest. Fail closed on mixed discovery. For inline tests, isolate via target selectors. Do not change product behavior to exclude tests.
- If relocation is necessary, use a unique owner-only backup outside the repository, preserving every relative path including hidden configuration, fixtures, ignored files, permissions, symlinks and empty directories. Include original shared manifests, lockfiles, CI and ignore files before edits. Record SHA-256, mode and link target in a private manifest. Copy first, verify completeness and a trial restoration before removing anything from the disposable copy. Never follow external links or overwrite existing backups. Stop on mismatch. Leave originals in place until a final choice.
- Before writing cases freeze the production source set, exclusions, runner versions, coverage metrics and critical journey list using source only. Keep the same instrumentation and runtime on each side. Preserve this scope even for unexecuted files.

### Source discovery

1. Inspect manifests, lockfiles, workspace graphs, entry points, routes, domain models, migrations, schemas, app IDs, build targets, production build jobs and deployment boundaries. Read relevant README, specs, ADRs, acceptance criteria, tickets supplied, and local rules. Follow links only when accessible. Cite paths and symbols or sections.
2. Map each package to runtime, supported platforms, user journeys, service dependencies, startup, readiness, test command, required variables by name, available devices and gaps. Distinguish observed behavior from intended behavior. Apply explicit owner decisions and project precedence. Record conflicting evidence and defer only ambiguous expectations. For code-only projects start with observable contracts. For specs alone plan pending cases and run only checks with real subjects.
3. Check prerequisites in the exact runner environment, including browser launch, video encoder availability and device access. Initialize required results as BLOCKED so a setup error cannot omit a target from the report. Identify existing output paths before execution. Apply §5 first. Defer legacy execution to §9. Record versions, revision and dirty state, commands, discovered counts and setup errors. If prerequisites are missing, continue independent work and mark affected targets blocked. An empty project cannot earn an end-to-end pass.
4. Prioritize data integrity, core journeys, known regressions and high-impact boundaries. Map each requirement to a stable case ID, source, priority, layer, environment, preconditions, synthetic data, numbered actions, observable expected results, cleanup and test file/name. Include failure and recovery paths, boundary values and relevant roles. Keep future behavior in the backlog until its slice begins.

### Production target inventory and completion gate

Before choosing a runner, enumerate every shipped target from the build graph and packaging scripts. Distinguish companion sites from the product. List target, production files, entry points, state transitions, dependencies, user journeys, failure modes and packaging checks in plan.md. Assign each source file to a behavior or justify why it is generated or non-executable. Link each required behavior to a case, runner and expected evidence. Snapshot the inventory before execution. Never use the list of files returned by a coverage tool as the inventory.

Generate a machine-readable target matrix and enforce it in the full command. For each required target record expected and discovered case IDs, executed cases, assertion results, covered lines, eligible lines, omitted files and missing journeys. Reject empty targets, unexecuted cases, untested critical behavior, missing evidence and silently excluded files. A build, a single smoke test or an unrelated client cannot satisfy that gate. Report missing instrumentation separately from zero hits. For targets without line instrumentation, require direct behavioral evidence and mark the coverage limitation explicitly.

Iterate on the candidate's own uncovered production behavior before freezing it. Add meaningful assertions for uncovered modules, errors and recovery. Continue until every in-scope module is exercised or has a documented blocker. Re-run all candidates after changes. Do not chase line hits with assertion-free calls. If a critical journey cannot run, deliver a partial evaluation and block replacement. Never read the legacy results during this phase.

## 3. Choose complementary practices

Use the owner's selections together. Record selected practices and reasons in the plan. Choose tools from the production stack and requirements.

| Practice | When useful | Required implementation |
| --- | --- | --- |
| TDD | Behavior changes and bug fixes | Follow §7 for each small increment, including regressions. |
| DDD | Business rules, state transitions or multiple bounded contexts | Extract project vocabulary, ownership and invariants. Map each to executable domain examples and boundary integration tests. Avoid imposing new application architecture. |
| BDD | User journeys or written acceptance scenarios | Express concrete Given/When/Then cases and bind each to executable assertions. Use independent executable scenarios. |


For a transactional product, for example, combine a domain invariant with a user scenario and implement it test-first. For a small CLI, focused input/output tests may suffice. Never invent requirements to use a framework.

## 4. Generate the durable suite

Create a root test-suite/ directory. Build fresh even on regeneration. Keep earlier files only in the separate original snapshot. Use native test locations where required and link them here. Keep all definitions, configuration, synthetic fixtures, lockfile changes and scripts available to a clean checkout.

    test-suite/
      README.md          # prerequisites, exact setup, all, focused, replay and cleanup commands
      plan.md            # source map, strategy, scope, platform matrix, limitations and pending features
      cases.md           # durable case catalog from §2, links to executable tests
      run.*              # real project-native entry point, documented as one command
      fixtures/          # only when needed
      runs/              # private outputs only, created at runtime

Implement the entry point in an available runtime. Resolve paths from the script, respect workspace tooling and propagate exit codes. Provide setup, focused case selection and a default full run. Install compatible dependencies through the existing package manager and lock versions. Use local open-source runners. Do not require paid services. Discover flags from installed versions. Replace every placeholder with actual commands, ports, paths and IDs.

- Orchestrate isolated storage, migrations, deterministic seeds, service startup, bounded readiness polling and teardown even on interruption. Stop only resources started by this run. Use unique ports or namespaces for concurrent runs. Keep secrets in environment variables. Do not print values.
- Run only the complete independent candidate across every applicable package. Avoid double discovery and recursive invocation. Collect independent failures and record dependency blocks. Ensure a failing subprocess cannot be hidden by logging, retries or cleanup. Return nonzero for any incomplete gate in §7.
- Implement representative executable coverage for each applicable layer and at least one real critical journey per runnable client through its actual dependencies. Assert persisted outcomes where relevant. Use doubles for isolated checks and label simulated boundaries. Never claim live integration from a mock.
- Connect the same full command to existing CI using compatible jobs, including platform-specific jobs where needed. Aggregate all required outcomes. If CI is absent, document the command and required environment. Do not publish evidence externally without authorization.

### Select tools from evidence

Before committing to a runner or automation tool, confirm its current official guidance instead of relying on memory, the same way for every project type. When network access is allowed, prefer agent-friendly sources: a docs index (`llms.txt` or `llms-full.txt`), the `.md` form of a page, a docs MCP server or an `ask` endpoint, plus the project's source, changelog and release notes. Download into private run storage and confirm each page actually loaded. Reconcile with what is installed: local `--help`, man pages, lockfile versions and bundled docs win on disagreement, and a version mismatch goes into plan.md. If offline or a fetch fails, continue from installed-version help and disclose the gap. Never paste secrets, project source or user data into a docs query.

| Surface | Candidate tools | Evidence |
| --- | --- | --- |
| Browser | Playwright Test, stable roles or test IDs, isolated contexts, supported browser matrix | Screenshots at milestones, video of critical demos and failures, trace and console diagnostics |
| Node.js | Native test runner or compatible Vitest/Jest, HTTP integration with the actual app | Assertions, sanitized exchanges and runner report |
| Python | pytest with project fixtures and framework client | Assertions, sanitized logs and runner report |
| Java | Project Maven or Gradle wrapper with compatible JUnit and integration lifecycle | Unit and integration XML plus relevant logs |
| HTTP API | Schemathesis for available OpenAPI contracts on an isolated service, explicit business assertions alongside it. Otherwise use native clients | Reproducible input, seed, minimized example, expected and actual status and body |
| Native or hybrid Android and iOS | Maestro YAML per journey with shared flows and platform-specific app IDs, selectors and permissions (see `references/maestro-use.md`) | Maestro screenshots, command logs and flow recording or platform video |
| Native macOS, SwiftPM, AppKit or SwiftUI | Swift Testing or XCTest for logic, process fixtures for helpers and CLI, XCUITest for native UI when available | Per-target Swift coverage, process results, native screenshots and test result bundles |
| CLI, libraries, workers, desktop, embedded or infrastructure | Native runner and real public interface, disposable sandbox or supported simulator | Output, exit status, state changes or device logs |

For mobile, build and install the correct test variant on each supported platform. Select the emulator or simulator explicitly, verify backend reachability from it and reset only disposable app state. Use a compatible Mac and Xcode for iOS. Assert native and WebView transitions where applicable. Capture from before the action through the outcome, finalizing video even on failure. Track Android and iOS separately. A responsive browser check cannot stand in for an app run.

For Maestro-driven mobile work, read `references/maestro-use.md` before the first run of a session and consult `references/maestro-mcp-details.md` for MCP tool parameters, measured timings and observed failure modes. Essential rules from them:

- Refresh Maestro material by the same docs-first rule: index `https://docs.maestro.dev/llms.txt`, any page with `.md` appended (e.g. `https://docs.maestro.dev/get-started/maestro-mcp.md`), dynamic answers from `https://docs.maestro.dev/index.md?ask=<question>&goal=<goal>`, source and release notes at `https://github.com/mobile-dev-inc/maestro`. Re-check after any CLI upgrade, since the MCP tools ship inside the CLI.
- Pre-flight first: list other Maestro processes, driver ports (iOS 22087, Android 7001), booted devices and free disk. Pick the device explicitly with `--device`; never let Maestro choose. Stop and ask when another session drives the needed device or disk is under 5 GB.
- One Maestro process per platform at a time; other sessions' idle `maestro mcp` servers count. Never mix CLI and MCP on the same device in one phase: a finished CLI run tears down the iOS driver and later MCP calls fail with `Failed to connect to /127.0.0.1:22087`. Do not retry blindly (each retry spawns another xcodebuild); clean up only processes you started.
- Use MCP for exploration (screenshot first, inline flows with an `appId:` + `---` header, `check_flow_syntax`) and the CLI for suites (`maestro test` with `-e`, tags, `--format junit`, `--debug-output`). `cheat_sheet` and `query_docs` need a Cloud API key; skip them and use the templates in the reference.
- Bound every wait and run: explicit `timeout` on `extendedWaitUntil` and `scrollUntilVisible`, capped `repeat`, and `timeout <seconds>` around each CLI invocation. Pair negative asserts with a positive destination assert, and use exact anchored regex selectors.
- Keep evidence in the kit: pass `--debug-output <kit>/debug --flatten-debug-output`, name screenshots after cases, and delete the `~/.maestro/tests/*` folders your runs created.

### Native macOS projects

- Inspect Package.swift and run `swift package describe --type json` in the isolated copy. Enumerate non-test targets, paths, sources and dependencies. For Xcode projects inspect available schemes, build settings and test plans. Derive the app bundle ID, helpers, supported OS, signing requirements and build steps from actual project metadata. Map SwiftPM-only app bundles even without an Xcode project.
- Use Swift Testing or XCTest for library and state-model behavior. Exercise persistence across restarts, corrupted input, defaults, migrations and failure recovery using temporary storage and controlled clocks. For privileged helpers, inject simulated OS adapters. Test IPC via temporary sockets, lifecycle, simultaneous clients, timeouts, disconnects, cleanup and restoration. Never manipulate real host power settings, login items, installed apps or system services in a test run.
- Build and exercise CLI entry points as subprocesses with captured stdout, stderr and status. Check valid and invalid commands, cancellation and unavailable-service behavior. Exercise packaging in isolation, verify bundle layout and smoke-test bundled helpers where supported.
- For menu-bar apps exercise the native status item, menus, state changes, preferences and error recovery in an isolated test session. Use XCUITest with the actual bundle and a discovered or disposable UI test host when feasible. Capture screenshots and available video. If the host or permissions are absent, report BLOCKED. A browser or mobile flow cannot substitute.
- For SwiftPM run `swift test --enable-code-coverage` and locate the actual coverage JSON using the build directory or supported toolchain flags. For Xcode enable code coverage on the chosen macOS scheme and inspect the result bundle with xccov. Normalize root-relative file paths, exclude test sources and reconcile the union of measured files with the production inventory per target. Record instrumented, zero-hit and absent files separately. Never assume a SwiftPM test binary links executable targets. Use separately instrumented executable runs where feasible. Keep unmatched targets outside numerical totals and display them beside those totals.

## 5. Keep run data out of Git

Before the first run, merge these anchored entries into the root .gitignore after any source allowlist exceptions. Preserve existing unrelated rules.

    /test-suite/runs/
    /test-suite/work-log.md

Allow the durable suite through existing allowlists without exposing private files. Route every runner, retry and CI job to test-suite/runs/<unique-run-id>/<target>/<case-or-suite>/<attempt>/ or external temporary storage. Include reports, screenshots, recordings, traces, coverage, logs, snapshots generated during runs, caches, temporary databases and session state. Add precise ignore entries for unavoidable native outputs in every package. Preserve intentional versioned reference fixtures. Never auto-accept snapshots.

Use git check-ignore -v --no-index on representative output paths and inspect git ls-files, git diff --cached --name-only and git status --short --untracked-files=all before and after execution. Confirm new source files are trackable. Ignore rules do not untrack files. If tracked or staged outputs exist, redirect new runs elsewhere, flag exact paths and obtain authorization before changing the user's index or history. Keep the hygiene gate blocked until resolved. Never force-add artifacts. Outside Git write the same ignore rules and disclose that Git checks were unavailable.

## 6. Report and reproduce

Write report.md and results.json in each private run directory. Include environment, versions, commands, duration, totals and one row per case/platform with status, expected, observed, attempt count and relative evidence links. Reconcile totals with runner output. Distinguish PASS, FAIL, BLOCKED, SKIPPED, FLAKY and NOT_RUN. Separate product defects, test defects and environment failures.

For each failure preserve the initial evidence. Reproduce from a clean fixture when safe. Record bug ID, impact, affected build/platform, case ID, prerequisites, exact numbered steps, expected versus actual, frequency, replay command, sanitized logs and linked media. Mark unconfirmed findings explicitly. Link screenshots and a short video for UI bugs and a successful critical demo per client where supported. For nonvisual defects include minimal reproducible input and output. Check files exist, are readable and show the claimed action. Disclose missing evidence. Exclude secrets and personal data from captures. Never fabricate a result or expose private reports in tracked docs.

## 7. Enforce the project rules

In the candidate only, merge these obligations into the applicable AGENTS.md and existing contributor rules. Create a concise AGENTS.md if absent. Include the actual full command, strategy, case catalog and log location. With a harness, update its rules, decisions and progress. Keep the project usable without this skill installed.

1. Document all AI work per §1 on every handoff. Update affected behavior docs, case mappings and decisions in the same task. A documentation-only change also needs a log entry.
2. When TDD is selected, write the smallest meaningful test BEFORE feature or fix code. Run it and record the expected failing assertion privately. Setup errors do not count. If already green, investigate the premise. Implement only enough to pass, rerun, refactor and rerun. Repeat per slice. Red is temporary within the cycle.
3. Every checkpoint, commit and handoff requires the complete suite green even when a feature is incomplete. Finish a small tested increment and leave future slices documented as pending. Never disable tests, relax assertions, filter out failures, bless broken snapshots or treat retries as a pass. A focused run cannot certify the full suite.
4. Any failure, missing required target, skipped case, zero expected tests discovered, flaky result or unavailable prerequisite blocks a green verdict. Preserve evidence and report the blocker, including missing prerequisites. Correct in-scope issues and rerun all. Never discard user work or silently fix product behavior during a QA-only run. Keep feature completeness separate from suite health.

## 8. Verify and hand off

Run the documented setup and full entry point from the project root. Confirm intended tests were discovered, reports and media resolve, teardown works and no artifacts enter Git. Verify failure propagation with an isolated temporary failing check outside tracked sources, remove it and rerun the full suite cleanly. Reconcile the catalog, CI and actual results. Record setup as verified only on real success. Report commands, counts by target, defects, private report paths and outstanding prerequisites. On regeneration revisit changed source, docs and CI, preserve IDs and decisions, retire obsolete mappings with reasons and repeat verification.


## 9. Compare after final verification and ask before adoption

Require the §2 production target gate for adoption. If it fails, label the comparison partial and keep the original setup. Freeze and hash candidate definitions before opening any baseline report. Run the original setup separately on identical product inputs only for comparison. Never feed legacy findings back into candidate design. Keep both reports and any candidate export outside the project. Record discovery lists, command exit codes and failures independently. If no original suite exists, report baseline unavailable.

Show a graphical before/after report with paired bars on a common 0–100% scale, counts covered/eligible, percentage-point deltas, source scope, critical journey matrix and missed or lost coverage. Include line and branch coverage where supported. Count files omitted by instrumentation as uncovered only when their denominator is known. Never average package percentages or substitute passing-test counts. Mark failed runs, unequal denominators or incompatible metrics inconclusive. Label local gains and regressions separately. Claim overall improvement only with comparable complete measurements, a green candidate, greater coverage and no lost critical checks.

Present the graph and evidence BEFORE asking: “Restore the original tests and setup, or keep the new suite and setup?” Recommend retaining the original when results regress or are incomplete. Never infer consent from a gain. While awaiting a choice, leave originals intact and retain a private candidate export. For an explicit cleanup request, restore automatically after verification and offer later adoption separately.

- Restore means discard only generated changes, restore any relocated paths and metadata from the verified backup and compare hashes, index and Git status with the starting state. Never reset unrelated edits. Stop on concurrent edits and report conflicting paths.
- Keep means apply only the reviewed test and setup diff after explicit selection. Preserve the external rollback backup, recheck discovery, run the full adopted suite and verify Git hygiene. On failure undo only this operation and report the blocker. Never commit or push the target without authorization.
- Clean up temporary copies and processes in all paths including cancellation. Retain reports outside the repo, disclose backup locations and never publish project material.
