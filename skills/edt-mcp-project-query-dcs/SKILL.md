---
name: edt-mcp-project-query-dcs
description: Locate, inspect, validate, and safely change 1C queries or Data Composition Schemas through EDT-MCP. Separates supported schema writes from runtime data proof.
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# EDT-MCP query and DCS workflow

## Purpose and trigger

Use this skill to locate, inspect, validate, or change a 1C query or supported Data Composition Schema surface.

## Operating rule

Read and apply [the common operating rules](COMMON.md) before this workflow.

## Task boundary

Resolve the exact project, owning method or Report FQN, dataset, and business grain. Route form-only work elsewhere and never edit `.dcs` directly to bypass an unsupported structured operation.

## Primary workflow

1. Locate a BSL owner with `search_in_code`, `get_module_structure`, or `read_method_source`. For DCS discovery use `search_in_dcs`: it searches `*.dcs` under `src/` and returns the template FQN for recognised layouts. It decodes XML entities once per source line before matching, so search for `&Period` or `A > 0`; context retains the original XML. It does not search `*.dcss`, form dynamic lists or BSL, and an incomplete scan does not prove absence. Open the returned FQN with `dcs` (`get`, `type:'schema'`) or `get_metadata_details` on the template FQN.
2. Read the complete owning method or dataset and validate the complete query with `validate_query` in the exact project; follow the verdict and extraction rules below. Set `dcsMode:true` for a DCS dataset and `false` for a form dynamic list in both pre- and post-change validation. A `dcs` root get is a summary; drill into the returned dataset address for the full query, or into the advertised `#/queryText` address for a dynamic list, and page until the exact text is complete.
3. Preserve business grain and cardinality. Hand an embedded BSL query mutation to `edt-mcp-project-local-fix` and require its guarded lost-update workflow; use the dedicated `dcs` tool for a supported DCS, report variant, form conditional appearance, or form dynamic-list mutation: call its `get` action first, follow `get_tool_guide('dcs')` for body shapes, and `get` again to verify.
   - Copy canonical addresses and the root `hash` from `get`. Pass it as `expectedHash` for every index-addressed mutation and for every `replace`/`remove`; on a mismatch, re-read and rebuild the mutation from the new addresses. Use `action:'options'` for the target platform's writable enum/parameter vocabulary rather than inventing tokens. `body.insertPosition` (1-based) places a new item in an ordered settings collection. Area templates and their grouping bindings are written with `type:'schema'` at the addresses the read prints or as the root-body members `templates`/`groupTemplates`/`groupHeaderTemplates`; read `dcs` section `Area templates and grouping bindings` first, because `rows`/`parameters` replace the stored list, a `cells` patch needs `expectedHash`, and a structured root `replace` clears templates and bindings its body omits. A report without a schema gets one through `create_metadata` on `Report.<R>.Template.<T>` with `setAsDefault:true`.
   - For full designer content outside typed bodies, use the guide's lossless XML channel: bare schema root, `action:'get'`, `type:'schema'`, `format:'xml'`. Follow `nextOffset` while `hasMore` is true, concatenate `xml` in offset order, and require the same `hash` on every page; if it changes, discard the chunks and restart. Read the destination root's current hash, then send the whole XML once in `action:'replace'`, `type:'schema'`, `body:{xml}`, with that destination `expectedHash`. A document too large for one call goes as `body:{xmlChunk, offset, totalChars}` with the same `expectedHash` on every chunk and the server-issued `uploadId` from the second chunk on (offsets count UTF-16 code units; nothing is written until the last chunk, and any refusal discards the upload, so restart from offset 0). An individual page of the read is never an import body; XML cannot be mixed with structured schema members. This channel still writes through MCP, and replacement needs authority for the entire target schema.
4. Re-read the owner, validate the final query, and inspect targeted `get_project_errors` when markers matter. A `dcs` write already waits for EDT validation and returns `**Validation:**` with the schema's markers; `incomplete` is never "no problems", re-check with the `get_project_errors objectFqns` call it names.
5. Run an authorized report/runtime check only when rows, totals, RLS, parameters, performance, or presentation are part of acceptance.

## Validation verdict and stored literals

Before validating stored BSL through `modulePath`, read `validate_query` sections `Stored-module extraction` and `Gotchas`. It reads saved literals, skips dynamic text, and has no aggregate `valid`: inspect every `queries[]` verdict and `skipped[]` reason. Zero findings do not prove coverage; validate complete reconstructed queries separately through `queryText` when needed.

`validate_query` waits at most 30 s per call. A timeout is an error, not a verdict: if it carries a job ID, poll that job with `get_job_status` and do not start another validation of the same query while it is `running`; `cancel_job` with `confirm=true` only requests cooperative cancellation, and EDT may hold a read transaction until the native validator returns.

`success:true` means the tool ran. Require `validationState:VALID` and `validationComplete:true`; `INVALID` proves an error, `PARTIAL` leaves resolution unproved. Inspect `issues`, `unresolvedSources` and `validationScope`; unresolved-source warnings are not proof of validity.

For `VALID` queries, request `includeFields:true` when you need `sources[].availableFields`. Omission is normal for valid queries. Explicit `false` suppresses the field list for other verdicts too.

Before a DCS/dynamic-list query write, read `dcs` section `Query validation before writes`. The writer rejects `INVALID` but permits `PARTIAL`; a successful write is not successful validation. Recheck after missing metadata becomes available. Omitted queries are not revalidated.

## Authority rule

Do not broaden source/DCS changes, bypass access restrictions, execute against runtime data, or alter report settings beyond the authorized target.

## Stop rule

Stop on ambiguous ownership, unresolved model validation, unsupported DCS write capability, unsafe cardinality, or missing runtime target/read authority.

## Completion signal

Return the exact owner and dataset, confirmed source/schema diff, successful readback and static validation, business-grain reasoning, and explicit gaps. Static validation never proves returned rows, totals, RLS, performance, or UI.
