# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Event flow

| WDIO event                       | Handler                         | ReportPortal effect                                                                    |
| -------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------- |
| constructor                      | `Reporter`                      | resolve options (`RP_LAUNCH_ID`), create `RPClient` and `Storage`, `registerRPListeners` |
| `onRunnerStart`                  | `onRunnerStart`                 | `startLaunch` (joins when `launchId` is set); keep capabilities for the `browser` param |
| `onSuiteStart`                   | `onSuiteStart`                  | `startTestItem` (SUITE top level, TEST nested; cucumber tags / description); suite logs |
| `onTestStart`                    | `onTestStart`                   | `startTestItem(STEP)` with the `browser` parameter                                     |
| `onBeforeCommand` / `onAfterCommand` | same                        | command logs (`reportSeleniumCommands`); screenshot log (`attachPicturesToLogs`)       |
| `onTestPass` / `onTestSkip`      | `finishTest`                    | `finishTestItem` with WDIO state or the custom status + stored API data                |
| `onTestFail`                     | `onTestFail` → `finishTest`     | ERROR log per error; last error appended to the description                            |
| `onSuiteEnd`                     | `onSuiteEnd`                    | `finishTestItem` with stored suite data (cucumber scenario status from its steps)      |
| `onRunnerEnd`                    | `onRunnerEnd`                   | `getPromiseFinishAllItems`; `finishLaunch` unless `launchId`; unregister; `isSynchronised = true` |
| `rp:*` process events            | `addAttributes`, `setStatus`, … | stored on the current test, or on a suite by name when `suite` is passed               |

### Item tree

```text
Launch  "launch name"                       per worker, or shared via ReportPortalService / RP_LAUNCH_ID
└─ Suite "top-level describe"               SUITE
   └─ Test "nested describe"                TEST
      └─ Step "does a thing"                STEP; parameter browser = sanitized capabilities
```

With `cucumberNestedSteps`: Feature → TEST, Scenario → STEP, Gherkin steps → nested items with `hasStats: false`.

### Launch sharing (`ReportPortalService`)

```text
launcher process                              worker 1..N (env inherited)
onPrepare → startLaunch, await real id        Reporter constructor → launchId = RP_LAUNCH_ID
  process.env.RP_LAUNCH_ID = id  ──────────▶  onRunnerStart → startLaunch({ id }) joins
                                              onRunnerEnd → finishLaunch skipped (launchId set)
onComplete → finishLaunch, delete RP_LAUNCH_ID
```

Without the service, every worker starts and finishes its own launch.

### Patterns in the code

- **Stack storage.** `Storage` keeps suites and tests as stacks, so the current parent is always the top; `getCodeRef(file, name, ancestors)` builds code refs from the suite stack.
- **Process-event side channel.** `ReportingApi` (`src/reportingApi.ts`) calls the client's `PublicReportingAPI`, which `process.emit`s `rp:*` events; the reporter runs in the same worker process and listens for them.
- **Store, apply at finish.** API data for the current test lives on its `Storage` entry; suite data in `additionalSuitesData` by suite name, applied in `onSuiteStart` (logs) and `onSuiteEnd`.
- **Files.** `src/reporter.ts`, `src/service.ts`, `src/storage.ts`, `src/reportingApi.ts`, `src/utils.ts` (client config, start-launch payload, code refs, tags, `limit`), `src/constants/` (item types, file types, parameters), `src/models/`, `src/index.ts`.

### Where to look

| Symptom                                 | Look here first                                                                 |
| --------------------------------------- | ------------------------------------------------------------------------------- |
| Suite order or nesting wrong            | `Storage` stacks, `onSuiteStart` parent resolution                              |
| Command logs or screenshots missing     | `onBeforeCommand` / `onAfterCommand`, `reportSeleniumCommands`, `attachPicturesToLogs` |
| Skipped tests missing                   | `onTestSkip` → `storage.hasTest`                                                |
| Several launches for one parallel run   | `ReportPortalService` configured? `RP_LAUNCH_ID` hand-off in `service.ts`       |
| Worker hangs or exits before reporting  | `isSynchronised` in `onRunnerEnd`                                               |
| Listeners leak across runs              | `unregisterRPListeners` in `onRunnerEnd`                                        |

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.
