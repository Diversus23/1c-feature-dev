---
name: edt-mcp-project-comparison
description: Compare a 1C configuration working tree with two Git revisions through EDT-MCP, inspect differences, and read or prepare merge rules. Does not perform a merge.
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# EDT-MCP configuration comparison

## Operating rule

Read and apply [the common operating rules](COMMON.md). Before starting a comparison or writing rules, read the relevant current `get_tool_guide` sections: comparison scope, lifecycle, rule validation, container selection, and overwrite effects are version-dependent.

## Task boundary

Use `compare_configurations` and `get_comparison_node` to inspect metadata, forms, module sections, support state, and potential conflicts. `merge_rules(mode="read")` inspects saved decisions; `mode="write"` creates or replaces a rules file only when that file and the decisions are authorized. These tools never perform a merge.

## Primary workflow

1. Resolve the exact project and revisions. The main side is the current working tree, including uncommitted edits; `otherRevision` and `ancestorRevision` are Git revisions, not project names. Confirm the intended ancestor rather than inventing one. Retain any existing comparison reported by EDT; do not release somebody else's comparison to obtain the single workspace slot.
2. Start `compare_configurations` with `projectName`, `otherRevision`, and `ancestorRevision`. Omitted `scope` compares the whole configuration. A scope limits the content compared, not merely the report rows: outside it, matched objects and additions/deletions can still appear while their own features were excluded. Use the report's requested/effective scope and explain this limit before claiming equality.
3. Keep `jobId` and poll `get_job_status`; retain `comparisonId` from the report. A second launch is refused while EDT's single comparison slot is held. A completed job whose report says the tree is still building remains a partial snapshot: polling that terminal job again does not refresh it. Read the live tree with `get_comparison_node` or deliberately start a new comparison after release. A `Not started` result requires reading the reported slot state; it does not prove the comparison was cancelled.
4. Expand a target with `comparisonId` and exactly one of `objectFqn` or `nodeId`; use `side` when the name belongs to the other/ancestor side. Node IDs belong to this comparison only. Preserve truncation, `Subtree not finished`, scoped-comparison notices, and `not compared yet` states. Potential problems are predictions from the comparison, not a verified merge result.
5. If rules are requested, inspect an existing file with `merge_rules(mode="read", filePath=<absolute path>)`. Before writing, read its current guide. `decisions` address a root, collection, or object by key chains; member positions are not stable targets. Prefer an explicitly retained `comparisonId` with a finished tree so every rule is checked. `NOT VALIDATED` is not a checked rules file; passing an unfinished comparison ID is refused rather than silently downgraded.
6. Select the rules container for the target EDT version: lower-case `.xml` is read by EDT 2026.1 only; lower-case `.zip` is read by supported versions but needs a live comparison to name its entry. That entry is the positional concatenation of the main/other/ancestor project names, so old decisions can be applied again to later revisions with the same entry name. Passing `comparisonId` controls validation, not container choice. To apply newly written rules, release the first comparison and launch another with `mergeRulesFile`; rules do not alter an already-open comparison.
7. Preserve existing decisions with `basedOn`. Replacing an existing target requires `basedOn` to name that same file; a same-path rewrite can require EDT's own consent and is not a read-only operation. Prefer a new authorized output file when preserving archive contents or file security metadata matters: the write replaces the file, and Windows ACL/owner preservation is not guaranteed. Follow the current guide for refusal or partially written output; do not disable consent to bypass it.
8. When finished reading your comparison, call `compare_configurations` with `releaseComparisonId` alone and verify release. A finished comparison still holds the slot; `cancel_job` only stops a running job and cannot release a terminal one. Early cancellation can strand EDT's slot until restart, so follow the current lifecycle guide rather than cancelling immediately after launch. If release says `Not released`, report the retained comparison instead of claiming cleanup.

## Completion signal

Report the project, revisions and working-tree status, scope, `jobId`/`comparisonId`, evidenced differences and unresolved partial states, any authorized rules file and its validation state, and confirmed comparison release. A comparison or rules file is not evidence of a successful merge.
