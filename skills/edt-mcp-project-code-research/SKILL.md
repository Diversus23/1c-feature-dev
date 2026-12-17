---
name: edt-mcp-project-code-research
description: Investigate 1C BSL behavior, dependencies, impact, and implementation differences through EDT-MCP. Read-only by default; not for plugin development.
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# EDT-MCP code research

## Purpose and trigger

Use this skill to produce a bounded, evidence-backed explanation of 1C project code, dependencies, impact, or implementation differences.

## Operating rule

Read and apply [the common operating rules](COMMON.md) before this workflow.

## Task boundary

Keep the task read-only and tied to exact project, metadata FQN, module, method, or symbol targets. Route a known bounded correction to `edt-mcp-project-local-fix`; do not turn research into implementation without authorization.

## Primary workflow

1. Resolve candidates with `get_metadata_objects`, `list_modules`, and `search_in_code`. For metadata known only by its caption, use the `textFilter` discovery route in project session (`edt-mcp-project-session`), then retain the returned programmatic Name/FQN. `search_in_code` supports literal or regex matching without dialect resolution. For background results and saved text templates, see the search procedure (`1c-standards/references/edt-research.md#стратегия-чтения-кода`). For discovery by intent use [semantic search](#semantic-search). The `fileMask` is a path substring, or a glob when it contains `*`/`?`, and a mask matching no module is reported as such: for identifiers, use AST-backed definition/reference/hierarchy tools and do not infer absence from one Russian or English spelling.
2. Narrow with `get_module_structure`, then prefer `read_method_source` over `read_module_source` unless module-level context is required.
3. Follow only the relationships needed using `go_to_definition`, `find_references`, `get_method_call_hierarchy`, `get_outgoing_structures`, or `get_symbol_info`.
4. `get_method_call_hierarchy` scans only one project's `<project>/src`. Inspect each relevant base/extension project separately and name any project left unsearched. For impact, use `direction=callers` with `depth` (max 5, callers only; with `depth>1` `limit` becomes a walk budget): "Complete through depth N: yes" covers static invocations only, and `budget`/`time-limit` flags mean the true total is unknown. With `depth=1` the walk stops at `limit` rows: a header `**Total references found:** at least N` means the total is unknown and the rows shown are real; pass `exactTotal=true` (callers, `depth=1` only; slow on a large configuration) when the count itself is the conclusion. Treat `get_outgoing_structures` as a heuristic lower bound, even when its response is not marked partial.
5. `find_references` stops at `limit` (default 100, max 500) or its 45 s budget: `**References shown:**` with `**Search stopped early:**` means the total is unknown. Treat every single-hop/depth-1 result and structured-output analysis as a lower bound. Inspect bounded source and relevant projects before claiming a complete contract.
6. Start with counts, file lists, filters, or method/range reads; request full payloads or more pages only when needed. Preserve truncation and cursor evidence in the result.
7. Use `get_platform_documentation` when the conclusion depends on platform behavior rather than project code.

## Semantic search

Check `semantic_index(action="status")` for provider, readiness, scope, language, pending and skipped sources. The component is optional. With remote embeddings, queries and indexed text can leave the machine. Verify disclosure authority first. Index changes (`start`, `reindex`, `clearIndex`) affect the workspace and are outside read-only discovery. If coverage is missing or stale, use direct search.

Use `semantic_search` with `projects:["it"]` for the base configuration, `sources:["methods"]` and a Russian description or identifier. It ranks names, signatures and comments. Default scope covers exported methods and excludes forms. Check coverage even with `visibility:"all"`. Exact names can appear in addition to `top` candidates (default 20, max 100). Page with `limit` (max 50) and `offset`. Hybrid results show keyword and meaning ranks. Scores only order one query's candidates.

Verify candidates with `read_method_source` or the reported range in `read_module_source` for duplicate names. A hit's `hash` cannot serve as `write_module_source.expectedHash`. Check exact occurrences with `search_in_code` before concluding absence. For `documentation`, verify the indexed paths against the technical index (`.docs/INDEX.md`). For `tests`, only Gherkin scenario descriptions, tags, titles and comments are searchable. Check coverage against `tests/features/` and inspect steps in the scenario files. Search YAXUnit modules through EDT in project `yaxunit`.

## Authority rule

Do not write code, metadata, runtime data, or Git state. Request a new task boundary before any implementation or runtime experiment.

## Stop rule

Stop when the exact target cannot be resolved, required project evidence is unavailable, or the conclusion needs unauthorized runtime proof.

## Completion signal

Return exact targets, the evidenced call/data flow, relevant dependencies and exceptions, impact classification, partial-result caveats, unknowns, and the smallest useful next validation step.
