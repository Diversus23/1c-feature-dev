---
name: edt-mcp-project-profiling
description: Run a bounded 1C performance profiling or technological-log experiment through EDT-MCP and collect attributable evidence without leaving profiling or capture active.
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# EDT-MCP profiling

## Purpose and trigger

Use this skill when one reproducible performance question requires runtime measurement against an exact 1C application.

## Operating rule

Read and apply [the common operating rules](COMMON.md) before this workflow.

## Task boundary

Measure one authorized scenario and data volume. Do not mix the measurement with refactoring, broad load generation, or unrelated runtime activity.

## Primary workflow

1. Define the question and resolve an active, unambiguous debug target with `debug_status`; route launch or Attach preparation to `edt-mcp-project-runtime-debug` when needed. Wait until the launch `state` is `running`: `starting`/`synchronizing` can last minutes while EDT loads the configuration, and the launch must not be terminated or relaunched meanwhile. Use the `applicationId` that `launch`/`debug_status` report (`launch:<configuration name>` for a configuration without an application binding).
2. Record existing measurements with `get_profiling_results` in `mode=list`. Resolve measurement UUIDs independently of `applicationId`, which selects only the active-profiling flag, never stored results. Keep the profiling window quiescent for attribution.
3. Call `start_profiling` right before the action (so client startup is not measured) and claim ownership only when its result confirms this task started the profiling window. If profiling was already active, do not stop or replace it; stop and report that an attributable window could not be established without disrupting another owner. Otherwise execute only the bounded scenario and call `stop_profiling` for that task-owned window on success, failure, timeout, or interruption. Optionally supply a unique `name` (a valid directory name, up to 120 characters). Retain the returned `measurementId`; no UUID, several UUIDs or a late arrival means no measurement was named and collection stays unconfirmed, so check `mode=list` before proceeding instead of assuming the latest older result belongs to this run.
4. Read the exact `measurementId` with the default `mode=summary` Markdown. Times are in ms; own (pure) time is additive, while inclusive line sums may double-count recursion. Follow `showing N of M` notices: narrow with `moduleFilter`/`methodFilter`/`minFrequency` or use `mode=lines` with `limit` (1..100) / `offset`; `responseFormat="detailed"` adds method/source columns in `mode=lines` only. `mode=callers` with `methodFilter` lists calling lines by inclusive time (textual match). An empty or zero result usually means profiling never started or its data was not finalized. Correlate candidates with exact source.
5. Compare only controlled runs using `mode=compare`, `baseId` and `comparedId`. Rank absolute own-time changes, account for unmatched elements, and avoid completeness claims from bounded tops. Methods match by name; lines by number and trimmed text, so edits can break line matching.
6. `get_profiling_results` only reads. Export full CSV or native EDT results, or import native measurement folders, only through `manage_profiling_results` with explicit authority: it requires its own tool permission, the shared consent gate and a writable Tools preset, takes absolute host paths, and never overwrites (CSV files and native measurement subfolders must be new). Import skips loaded UUIDs.

## Technological-log investigation

After profiling identifies a candidate, or when the question is about server errors, locks, slow DB calls or memory, use `get_tech_log` in `mode=describe` to choose a profile (`errors`, `slow-calls`, `db`, `locks`, `memory`, `scenario`). Capture needs authority: `manage_tech_log` changes the platform's `logcfg.xml`. Run `mode=preview` first, keep the previewed dedicated empty `location`, obtain the shared write consent for `start`, reproduce once briefly, then `stop` even on a failed reproduction and confirm the configuration was restored. A written configuration and observed log-file pickup are separate facts; service-account clusters need their own configuration and all-node logs.

Read with `get_tech_log` `mode=summary`, follow a `groupId` into `details` and an `occurrenceId` into `chain`; use `events` for raw filters and `describe(problem=...)` for evidence and remediation references. Respect `readBudgetMb`/`readBudgetSeconds` notices. Rejected lines are identified by file, offset and reason. Count them and unfinished tails as gaps in coverage. Missing events, filtered parents, unknown identities and uncollected nodes remain explicit gaps: absent events do not prove absence of a problem, and candidates do not establish causality. Never sum nested CALL/SDBL/DB durations as independent time. Tech-log content is infobase data; disclose it only with authority.

## Authority rule

The target application, scenario, data effects, launch/Attach work, and any repeat measurement must be authorized. Profiling does not authorize a code fix.

## Stop rule

Stop and clean up when the target changes, another session prevents reliable attribution, the scenario would mutate prohibited data, or results cannot be linked to the intended run.

## Completion signal

Report the exact target and scenario, conditions, `measurementId` values, observed duration and candidate hotspots, partial-result and attribution limits, cleanup status (profiling stopped, tech-log capture stopped and its configuration restored), and the next validation experiment for any proposed optimization. A code fix needs separate authority; after it, repeat the same scenario and data volume and compare the measurements.
