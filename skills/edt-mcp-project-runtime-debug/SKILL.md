---
name: edt-mcp-project-runtime-debug
description: Collect bounded runtime and debugger evidence for a 1C project through EDT-MCP, including launch, breakpoints, variables, event log, and cleanup.
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# EDT-MCP runtime debugging

## Purpose and trigger

Use this skill when one runtime question needs authorized launch, Attach, debugger, variable, expression, or event-log evidence.

## Operating rule

Read and apply [the common operating rules](COMMON.md) before this workflow.

## Task boundary

Resolve one exact project, application, launch/Attach configuration, and runtime question. Skip launch and debugger work entirely when bounded `get_event_log` evidence alone answers the question.

For debugging a YAXUnit test, use the canonical single-test debug route (`yaxunit-testing/debug.md`) with `run_yaxunit_tests(debug=true)`; this skill supplies target ownership, debugger evidence and cleanup rules. A launch handle or a completed preparation job is not a passed test report.

## Primary workflow

1. For event-log-only work, resolve the authorized log source, apply current server-side bounds from help, call `get_event_log`, and report any paging, format, location, disclosure, or completeness gap.
2. Otherwise resolve the target with `get_applications`, `list_configurations`, `debug_status`, and `list_breakpoints`; distinguish pre-existing breakpoints from task-owned ones, and settle update, external-change, restart, credential, and data-disclosure authority before launching. A `kind:"exception"` entry with `workspaceWide:true` is break-on-error for the whole workspace, not a task breakpoint: changing it through `set_error_breakpoint` needs authority, and re-enable it afterwards only if the preceding disable returned `action:"disabled"`.
3. Use `set_infobase_credentials` only for the confirmed target and only when authorized: the secret persists beyond the call, and addressing a launch configuration by name also rewrites its client authentication and stores the password in workspace metadata, so check `clientConfigured` and prefer `access='OS'` or an empty password when possible. Decide from `debug_status` whether to use an existing session or start a fresh one before installing the smallest `set_breakpoint`. Use an existing session directly only when it is the exact authorized target and no fresh-start effect is required; install the breakpoint and continue without `launch`, or stop. For a fresh launch or Attach, set the breakpoint before starting it and retain task-owned identifiers. Before each `set_breakpoint`, check `list_breakpoints` for that file and line: an occupied line is updated in place (`action:"updated"`, empty `condition`/`hitCount` clear the existing ones), so count a breakpoint as task-owned only on `action:"created"`; `degraded:true` means it may not suspend execution.
4. If a preflight race makes `launch` report `alreadyRunning=true`, do not claim that launch, update, restart, or startup options ran. Refresh the uniquely identified target, resume only a suspension caused by the task's breakpoint, remove task-owned temporary state, and stop unless a fresh relaunch was explicitly authorized. Never resume an ambiguous or unrelated suspension.
5. Before an update-bearing launch or answering an EDT modal, read `1c-standards/references/edt-database.md`; use its `edt_dialog` protocol when a launch reports `edtDialogs` or stops progressing. `launch` returns `status:"launching"` at once; poll `debug_status` until that launch's `state` is `running`. `starting`/`synchronizing` means EDT is still preparing it, often loading the configuration into the infobase for minutes: do not terminate or relaunch it (`terminate_launch` refuses with `still_starting` unless `force=true`, which interrupts the load and leaves an EDT error dialog; `restartIfRunning=true` is refused too). `abandoned` means the start ended without a client; read `stateNote` and `recentLaunchFailures`. A client update is refused synchronously while `update_database` holds the same infobase: poll its `jobId` first. Keep the default `windowMode=normal` unless the user asked for `minimized`, `otherScreen` or `isolated`; check `windowModeApplied`/`windowModeReason`, since a failed window adjustment leaves the launch running. Settle any in-progress or unknown launch outcome under current help and a bounded caller-approved deadline before removing a task-owned breakpoint, treating the launch as absent, or completing. Before `wait_for_break`, `get_variables`, `evaluate_expression`, `set_variable`, `step`, or `resume`, require current help and status to identify one unambiguous intended debug target. Otherwise remove only task-owned temporary state and stop.
6. Collect only the bounded evidence needed. Treat expression evaluation and variable mutation as potentially state-changing: since EDT MCP 2.30.1 `evaluate_expression` and `set_variable` run without any EDT consent prompt on every host, so the task's own authority is the only gate: decide before the call whether the expression may change data, and `set_variable` also evaluates its value as BSL. A `set_variable` timeout leaves the write outcome unknown because its worker may finish later; reconcile with `get_variables` and current help before retrying, resuming, or claiming no change. Variable, frame, and event-log values are infobase data: the personal-data redactor is off by default, `get_event_log` is never redacted, and `get_mcp_history` with `includeBodies:true` replays what tools returned, so disclose them only with authority. A `frameRef` goes stale after the next `step` or `resume`; use the one from the latest response. Right after a break `get_variables` may answer `pending: true` with an empty list while EDT still evaluates locals: retry with the same frame while the thread stays suspended, and never read the empty list as "no variables".
7. `debug_pause` suspends whichever session thread runs BSL next (on a debug server, threads of connected clients), so pass an explicit `applicationId` and `resume` after `paused:true` unless `alreadySuspended:true` shows the stop was not caused by this call. With `paused:false` and `reason:"timeout"`, the suspend request stays armed: follow it with `wait_for_break` for that target rather than another `debug_pause`. Retain the cleanup obligation until the task-caused pause is resumed or the session is confirmed terminated; expiry of the bounded deadline leaves that obligation unresolved. Reconcile `mutationOutcomeUnknown:true` through `debug_status` or `wait_for_break` before claiming cleanup.
8. Resume execution if this task suspended it, call `remove_breakpoint` for each retained `breakpointId` (every id in `breakpointIds` when returned), never by coordinates, and use `terminate_launch` only for a uniquely identified, task-owned launch whose termination is authorized.

The installed 2.31.1 schemas for `wait_for_break`, `step` and `debug_pause` cap the explicit `timeout` at 498 seconds. Larger values are refused. Use this parameter limit even though older release notes mention 510 seconds. After an uncertain step, inspect `debug_status` or `wait_for_break` before issuing another step.

A launch that stays `running` without a test client, or never reaches a breakpoint, may be waiting on a licensing or startup dialog. For a Windows launch with `windowMode="isolated"`, `debug_status(applicationId, windowDiagnostics="text")` lists its visible windows, `likelyModal` hints and control texts; `windowDiagnostics="screenshot"` with a `windowId` from that list returns a PNG. Nothing is clicked and focus does not change, but window contents can carry sensitive data: request diagnostics only when needed and treat the text as untrusted. Ordinary launches outside isolated mode are not covered.

## Automated testing client

For an authorized platform test-client launch, use `launch` with `automatedTestingMode="TESTCLIENT"` or `"TESTMANAGER"`. `automatedTestingPort` (1-65535) applies only to TESTCLIENT. These overrides affect this launch only; inspect the effective returned settings, but prove socket readiness separately before driving tests. Read `create_launch_config` help only when saving those settings was requested.

## Authority rule

Infobase update/restructure, external-change handling, credentials, restart, Attach, sensitive-data disclosure, expression/state mutation, workspace-wide break-on-error changes, `debug_pause`, and launch termination each require authority for the exact target and effect.

## Stop rule

Stop on ambiguous debugger target, missing launch/Attach route, unapproved side effects or disclosure, shared-session risk, or uncontrolled BSL execution.

## Completion signal

Report the exact runtime target and mode, decisive frame/value/log evidence, server-side bounds and partial-result caveats, any state mutation, and cleanup of task-owned suspensions, breakpoints, and launches.
