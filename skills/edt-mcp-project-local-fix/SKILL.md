---
name: edt-mcp-project-local-fix
description: Apply one bounded BSL correction through EDT-MCP with lost-update protection, targeted validation, and minimal diff. Not for broad refactors or plugin code.
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# EDT-MCP local BSL fix

## Purpose and trigger

Use this skill when the defect and exact BSL method or small query-bearing fragment are known and the user requested a bounded correction.

## Operating rule

Read and apply [the common operating rules](COMMON.md) before this workflow. Before any write, read the project safe-write procedure (`1c-standards/references/edt-write.md`) in full; it defines the permitted replacement scope and lost-update checks.

## Task boundary

Change one logical BSL surface in the exact project/module/method. Do not expand into architecture, metadata/form/DCS structure, unrelated cleanup, or plugin code.

## Primary workflow

1. Resolve and read the exact method with `read_method_source`; retain the returned `contentHash` for lost-update protection. `contentHash` is a whole-module revision token, not a per-method one. Every successful write returns the new `contentHash` of the module it wrote; chain the next guarded edit on it only while nothing else has changed the module, otherwise re-read.
2. Validate a changed 1C query with `validate_query` before writing when applicable.
3. Follow the project's version-checked safe-write procedure. Consult `get_tool_guide` when the mode is unfamiliar, the server version changed, or the current contract is unclear; do not reload an unchanged guide. Apply the smallest guarded `write_module_source` edit: `searchReplace` for a fragment, `replaceMethod` for a whole method, `insertBefore` or `insertAfter` for a new method next to an anchor, `deleteMethods` with `methodNames` to remove methods. `replaceAll` (every whole-word occurrence inside this module, comments and string literals included) and `deleteModule` (an empty object/manager module only) follow the limits in the safe-write procedure. Moving methods to another module follows the copy-then-delete route in the safe-write procedure. Method-targeted modes require `methodName` and `expectedHash`; retain documentation and annotations in a replacement. Mode `replace` overwrites the whole module and remains restricted by the project, never use it for a method-sized edit.
4. Inspect the write result before retrying: `mutationCommitted:true` means the BSL was already written even though a later extension-state/export step failed, or a `rejectOnNewMarkers` rollback was refused or failed. Follow the safe-write recovery procedure instead of repeating the original edit. Fix every new `syntaxErrors` entry and every new ERROR-level marker the response reports for the module; `markersIncomplete:true` or a missing `newMarkerCount` leaves the module unproved, and `status: rejected` with `rollback: done` means nothing was kept. Re-read the method, inspect any owner MDO changed by an adopted-module write, revalidate any final query, and run targeted `revalidate_objects` plus `get_project_errors` after every code write.
5. Inspect the minimal repository diff and add only the focused test or runtime probe required by acceptance.

## Authority rule

The request authorizes only the bounded source correction. It does not authorize infobase updates, client launches, runtime data changes, broader refactors, or unrelated Git changes.

## Stop rule

Stop before writing on target ambiguity, non-unique replacement, stale lost-update evidence, failed query validation, unready project state, or an unresolved design decision.

## Completion signal

Return the exact changed method, minimal diff, successful readback and targeted validation, focused runtime/test evidence when required, and remaining static versus runtime gaps.
