# AI Test Suite Generator

An MIT-licensed agent skill that reads your project, builds a test plan, writes executable tests and runs them. It gives the project a single command for future runs and keeps reports, screenshots and videos out of Git.

Use it on its own or opt in through [AI Harness Generator](https://github.com/GAM3RG33K/ai-harness-generator) v3.1 or later.

## Install

Run from your project with Node.js and npm available.

```sh
npx skills add GAM3RG33K/ai-test-suite-generator
```

For a global install, append `-g`. For manual installation, put [SKILL.md](SKILL.md) in your agent's skills directory under `ai-test-suite-generator/`. Reload the agent if necessary.

The agent needs access to the source, relevant context documents and a shell. Use a disposable test database and test accounts. The tools required depend on the application. No hosted test service is required.

## Try it

Open the target repository in your coding agent. Choose a prompt based on what you want to change.

**Set up and run**

> $ai-test-suite-generator Inspect this project and its docs. Set up the best-fit suite, run it and show me the full command, results and evidence.

**Plan only**

> $ai-test-suite-generator Plan checkout coverage using Given/When/Then examples. Include declined payments and retries. Do not install anything or run tests.

**Run independent checks in isolation**

> $ai-test-suite-generator Run-only QA for this repository. Reproduce failures and link each issue to evidence. Leave application code unchanged.

## Compare before adopting

Version 1.1 builds new tests in isolation. Legacy cases, fixtures and coverage do not guide generation. If files must move, the agent first verifies a backup outside the repository with the original relative paths. The original project stays intact throughout evaluation.

After freezing the new suite, the agent measures the original separately. The graphical report shows matched coverage, gaps and verification failures. Incomplete runs cannot establish an overall gain. Choose to restore the original setup or keep the candidate. No choice leaves your original in place.

## What gets generated

| Path | Purpose |
| --- | --- |
| `test-suite/README.md` | Exact prerequisites, setup, full run, focused replay and cleanup |
| `test-suite/plan.md` | Source references, strategy, environments and pending coverage |
| `test-suite/cases.md` | Stable IDs, data, steps, expectations and links to tests |
| `test-suite/run.*` | Entry point in a runtime the project already uses |
| `test-suite/runs/<id>/` | Ignored reports, JSON results, logs and media |

Tests can live in their framework's native folders. Setup also updates agent instructions, ignore rules, and existing CI where applicable. Review the diff before committing. Git ignore rules cannot remove previously tracked output.

## How tools are selected

The skill reads manifests, source, CI, project decisions and requirements. The candidate is derived from production code and requirements.

| Target | Typical tools |
| --- | --- |
| Web | Playwright |
| Android and iOS, native or hybrid | Maestro with a test build and device or simulator per platform |
| Node.js, Python, Java | Node test runner, Jest or Vitest, pytest, JUnit |
| OpenAPI services | Schemathesis and explicit business assertions |
| Native macOS | Swift Testing, XCTest, subprocess fixtures and XCUITest for app behavior |
| Other software | Project-native tests or a supported simulator |

iOS simulator runs require macOS and Xcode. Missing builds, credentials, services or devices are reported as blocked. Browser emulation does not establish mobile app coverage.

## Coverage by production target

Version 1.2 inventories the shipped targets before generating cases. The generated runner must flag missing modules and critical journeys, even when the selected tests pass. The agent expands the suite using its own coverage gaps before comparing with the original.

For a macOS project, separate library, daemon, CLI, menu-bar app and packaging checks where applicable. Files missing from SwiftPM coverage are shown explicitly. Browser checks cover a companion website only. A missing native test host or an untested critical target blocks replacement.

## Development practices

Combine TDD for test-first increments, DDD for domain invariants and BDD for observable scenarios. With TDD, the initial failure must demonstrate the missing behavior. Bring each increment back to green before handoff, even while the larger feature is in progress. A partial run, skipped test or flaky retry cannot certify the suite.

Each defect report includes setup, steps, expected and observed behavior, impact, replay instructions and evidence where available. Keep run data private. Document every AI task in the harness progress log or the ignored standalone work log.

## Validation and contributions

Version 1.0 received a manual smoke test on a disposable Node.js HTTP service and Playwright browser client. An incorrect response failed both checks and returned a nonzero exit code. Restoring it passed both. Git excluded the run directory. Mobile and other backend stacks still need platform-specific validation.

To contribute, include the project type, a minimal reproduction, expected behavior and the checks you ran. Keep credentials, customer data and raw run artifacts out of pull requests.

[MIT License](LICENSE)
