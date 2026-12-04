# AGENTS.md

`@reportportal/agent-js-webdriverio`: a **WebdriverIO reporter** (extends `@wdio/reporter` 7.x) plus an optional **service** that owns one launch for all workers, reporting to ReportPortal via `@reportportal/client-javascript`. TypeScript → CommonJS; Node >= 16; Jest for its own tests.

See `DEV_GUIDE.md` for event flow, item tree, launch sharing, and code patterns.

## Commands

| Task       | Command                                                                                             |
| ---------- | --------------------------------------------------------------------------------------------------- |
| Install    | `npm install`                                                                                       |
| Build      | `npm run build` (cleans `build/`, runs `tsc`)                                                       |
| Lint       | `npm run lint` (ESLint + Prettier over `src/**/*.ts`); fix with `npm run format`                    |
| Test       | `npm test` (ts-jest); one file `npx jest src/__tests__/onSuiteStart.spec.ts`; one test `-t "<name>"` |
| Coverage   | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements)              |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                                  |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → `npm audit --audit-level=high --omit=dev` → build → lint → test:coverage.

## Rules & gotchas

**Event handlers**

- Declare WDIO hooks as `on*` methods on `Reporter` (`onRunnerStart`, `onSuiteStart`, `onTestStart`, `onTestPass/Fail/Skip`, `onSuiteEnd`, `onRunnerEnd`, `onBeforeCommand`, `onAfterCommand`).
- Never `await` a client call in a handler; attach `promiseErrorHandler(promise)` and let the client order requests by `tempId`. Only `onRunnerEnd` awaits (`getPromiseFinishAllItems`, then `finishLaunch`).
- Never throw from a handler; log the error instead.
- Pair every `startTestItem` with a `finishTestItem` under the right parent `tempId`.

**State & lifecycle**

- WDIO waits for the reporter through `isSynchronised`; it must become `true` at the end of `onRunnerEnd` (in `finally`), or the worker hangs or exits early.
- `Storage` (`src/storage.ts`) is a stack: `addSuite` / `getCurrentSuite` / `removeSuite` and `addTest` / `getCurrentTest` / `removeTest`. Suite-level API data is keyed by suite **name** (`addAdditionalSuiteData`).
- Top-level suite → SUITE, nested suites → TEST, tests → STEP. With `cucumberNestedSteps`, features become TEST, scenarios STEP and steps are nested without stats.
- `RP_LAUNCH_ID` (set by `ReportPortalService` or the user) or `launchId` joins an existing launch; the reporter then never finishes it.
- `registerRPListeners` / `unregisterRPListeners` attach `rp:*` process listeners; always unregister in `onRunnerEnd` or they leak across runs.

**Known traps**

- `ReportPortalService` runs in the launcher process: `onPrepare` starts the launch and **awaits** its real id, then puts it in `process.env.RP_LAUNCH_ID` for the workers; `onComplete` finishes it. A user-supplied `launchId` is passed through and never finished.
- Skipped tests may never have started: `onTestSkip` starts them first (`storage.hasTest`).
- Screenshots are attached from `onAfterCommand` when the endpoint ends in `screenshot` and `attachPicturesToLogs` is on; command logs need `reportSeleniumCommands`.
- HTTP, retries, auth, proxy and config validation belong to `@reportportal/client-javascript`, not here.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` in the same change.

- `src/index.ts` named exports: `Reporter`, `ReportingApi`, `ReportPortalService`, `Config`.
- Options come from the reporter / service config, including `attachPicturesToLogs`, `cucumberNestedSteps`, `reportSeleniumCommands`, `seleniumCommandsLogLevel` (default `info`), `launchId`; only `RP_LAUNCH_ID` is read from the environment.
- Public API: `ReportingApi` (`addAttributes`, `setDescription`, `setTestCaseId`, `setStatus*`, `setLaunchStatus*`, `log` + level methods), each with an optional `suite` argument.
- `package.json`: `main: build/index.js`, `types: build/index.d.ts`, `files: ["/build"]`, `engines.node >=16.x`, scripts.

## Tests

- Jest (ts-jest); specs live in `src/__tests__/`, one file per handler (`onSuiteStart.spec.ts`, …). Every `src/` change comes with a test.
- Reuse `src/__tests__/mocks/` (`RPClientMock`, `optionsMock`, `data`) instead of new mocks.
- Never hit a real ReportPortal.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint`, `npm run build`, and `npm test` before calling a change done.
- Update `README.md` when a user-facing option, env var, or default changes.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency, including `@wdio/reporter` (runtime deps must pass `npm audit`).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `build/`, `coverage/`, `*.tgz`, `.codegraph/` data, or log files.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
