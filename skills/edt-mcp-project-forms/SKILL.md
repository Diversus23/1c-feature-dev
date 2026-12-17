---
name: edt-mcp-project-forms
description: Research and safely change managed 1C forms through EDT-MCP, including parameters, bindings, handlers, dynamic lists, and visual verification. Structured operations by default.
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# EDT-MCP managed forms

## Purpose and trigger

Use this skill to inspect or change a managed form's structure, data, commands, handlers, dynamic lists, or visible layout.

## Operating rule

Read and apply [the common operating rules](COMMON.md) before this workflow.

## Task boundary

Work on the exact project and form FQN through structured EDT-MCP operations. Route code-only fixes to `edt-mcp-project-local-fix` and DCS changes to `edt-mcp-project-query-dcs`. Direct `Form.form` editing is a last resort only when the installed project rules describe the procedure, structured operations cannot represent the change, and the user explicitly authorizes the risk.

## Primary workflow

1. Read the form with `get_metadata_details` and inspect only relevant handlers with `get_module_structure` and `read_method_source`.
2. Consult the current guide, then use the narrowest supported `create_metadata`, `modify_metadata`, `delete_metadata`, or `rename_metadata_object` operation. Form-specific routes:
   - Bind an event handler or a command action with `create_metadata` on `...Handler.<Event>` or `...Command.<Name>.Handler.Action`; `action`/`procedure`/`handler` on `...Command.<Name>` are rejected. Re-point an existing handler with `modify_metadata` and `procedure` on the handler FQN, a button's command with `command`, an item's place with `parent`/`position`. Colors, fonts, `useAlways` and per-role flags are ordinary properties.
   - A button accepts `Form.Command.<Name>` or the full FQN of a command on this same form. Use `Form.StandardCommand.<Name>` or `Form.Item.<Item>.StandardCommand.<Name>` to avoid a collision with a custom command.
   - For managed forms of external data source Table, Cube and DimensionTable, read `modify_metadata` section `Forms of external data source objects`. Use the full owner chain for creation and content edits. Layout snapshots, screenshots and `dcs` or `template_content` on these form attributes are unsupported. Do not apply the generic rename or resync route to these addresses.
   - A move, a `command` change and `queryText`/`customQuery`/`mainTable` each need a call of their own with no other properties; a `type` change cannot share a call with properties that live on the item's ext-info, and `useAlways` cannot share a call with a `type` change.
   - Rebind a Field or Table with `modify_metadata` and `dataPath`; EDT's data tree resolves nested platform paths, and an unresolved path is refused before any property in the batch is written. A table's row source can change only after its existing columns/items are removed; binding-specific `extInfo` requires deleting and recreating the table with the new path. Keep those removals within the authorized scope and verify the rebuilt bindings.
   - For `view`/`edit`/`userVisible`/`use` a plain boolean sets `common` and keeps the per-role values; pass `{common?, roles}` for roles and `'default'` to drop one role's value. Read the current value with `get_metadata_details` `assignable:true` (`{common, roles}`).
   - Binding to a procedure that already exists changes only the form, and EDT does not re-check the form module: `module-unused-method` and `module-structure-form-event-regions` stay until `revalidate_objects` on the owner object; binding before writing the procedure avoids them.
   - Deleting a form attribute or its column cascades: the preview lists the removal scope and detached settings files (for example `ListSettings.dcss`). Retain its `contentHash` and pass it as `expectedHash` on confirm; this guards the removal scope, not unrelated form edits. The server accepts an omitted or blank hash and then recomputes the current scope, so preview alone does not protect against scope changes. On a hash refusal, preview again and review the new scope before confirming. An open form editor is saved in full by the delete and loses its undo history; surviving data paths or choice-parameter links may be cleared, so re-read the form afterwards.
   - Rename a form element with `rename_metadata_object` (preview, then confirm): it rewrites the form and its module (`Items.<Name>`) but not string literals. A handler cannot be renamed; re-point it with `procedure`. The confirm lists `## Handlers named after the old name` (for example `PriceOnChange` after renaming `Price`) and changes none of them: rename the procedure in the form module, then rebind the event with `modify_metadata`.
   - The content of a spreadsheet document held in a form attribute is read and written with `template_content` on `...Form.<F>.Attribute.<A>`, following the metadata skill's template-content rules.
3. Re-read the form and verify the requested ownership, binding, data-path, command, and handler relationships; run `validate_form_model` (current model of one form; it does not check data-path segments after the first) and fix every `error` finding. It also re-reads `Form.form` with EDT's parser: `invalid-source-value`, `unreadable-source-content`, `source-load-warning` and `source-not-checked` (path `<file>:<line>:<column>`) name values EDT silently dropped while loading the file, which `get_metadata_details` shows as the default. Fix those in the file before any MCP form edit or `resync_to_disk` re-save, because writing the model back loses them for good; validate changed query text with `validate_query` when applicable.
4. For a dynamic list, verify its owning form attribute, main table or custom query, selected fields, visible item data paths, settings/filter handlers, and refresh/requery behavior. Validate changed query text before writing and ensure every visible `List.Field` path resolves afterward. Read and change the query and fields with `dcs`; `queryText` through `modify_metadata` goes in its own call, and on a plain attribute it converts it to a dynamic list and turns `autoFillAvailableFields` on by itself. Output a column with `create_metadata` Field and `dataPath` `List.<field>`.
5. Take the element tree and nesting from `get_metadata_details` on the form FQN. Read `get_server_status.formRenderFlags` before requesting visual evidence:
   - Before `get_form_screenshot`, read its `Buffered rendering (read this first)` section. On Windows it requires a startup flag and restart, and makes the human designer gray for that session; changing the environment needs authority. The plugin cannot enable buffering at runtime, and even `atStartup:on` does not prove a usable buffer. Use `refresh=true` after edits; diagnose blank images through that guide and EDT logs.
   - `get_form_layout_snapshot` needs no buffered-render flag for its tree or form size. Per-element bounds require `-DnativeFormLayoutRender=false`; with native render on (the EDT default), zero bounds are structural, so do not retry to populate them. Report unavailable visual evidence explicitly; change launch flags or restart EDT only with the authority for that effect.
   - `showElement` takes an element's programmatic name. In `get_form_screenshot` it switches the enclosing pages and requires native render; a known name is refused with native render off. In `get_form_layout_snapshot` it switches nothing and only verifies/returns existing bounds as `shownElement`; native render refuses it because those bounds are unavailable.
6. Run targeted validation and an authorized runtime UI scenario only when interaction behavior must be proven.

## Additional columns and batch deletion

For additional tabular-section columns, read `create_metadata` section `Additional columns` before choosing the address or writing; object attributes, ValueTable/ValueTree and dynamic-list fields use different routes. Keep the returned `tablePath`.

For related deletions within one form, read `delete_metadata` section `Atomic single-form batch` before building the batch. Preview the whole scope, then confirm it. For waiting and retry decisions follow the deletion procedure (`1c-standards/references/edt-write.md#рефакторинг-метаданных`). Model atomicity does not guarantee disk export: inspect commit/persistence evidence and read back before retrying. Surviving references are not repaired automatically; run `validate_form_model` and targeted diagnostics.

## Authority rule

Do not broaden a form mutation, leave dangling bindings, activate UI, launch a client, or change runtime data without the authority required for that effect.

## Stop rule

Stop when the form target is ambiguous, the structured writer cannot represent the requested change, required references cannot be preserved, or necessary visual/runtime evidence is unavailable.

## Completion signal

Return the exact form target, confirmed structural/source diff, targeted validation, requested layout or runtime evidence, and explicit gaps. A model read or screenshot proves only the state it actually reports, not user interaction.
