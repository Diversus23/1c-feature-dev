---
name: edt-mcp-project-session
description: Establish the current EDT-MCP server surface, exact 1C project, and safe route before business-project work. Not for developing the EDT-MCP plugin.
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# EDT-MCP project session

## Purpose and trigger

Use this skill to establish the exact EDT-MCP route, project, and required capability before another business-project workflow begins.

## Operating rule

Read and apply [the common operating rules](COMMON.md) before this workflow.

## Task boundary

Discover only facts needed for the current 1C project task. Do not use this skill for EDT-MCP plugin development or repeat preflight whose evidence remains current.

## Primary workflow

1. Reuse valid session evidence. On an unfamiliar workspace, use the bounded onboarding route: `get_edt_version` -> `list_projects` -> `get_configuration_properties` -> `get_problem_summary`, then `list_subsystems` only when project navigation needs it. Resolve the exact project and kind before continuing.
   - Before relying on the model, check `list_projects(format="json")` for `state:"ready"`, including the destination of a cross-project clone. For `building` or `unknown`, inspect `reason` and `lifecycle.phase`. A restart can block writes immediately. For `starting` without a pending restart, recheck once or twice over a minute, then route a stalled context to maintenance. Recovery needs its own authority.
2. The project connects to EDT-MCP directly; the multi-EDT proxy is not used. Use `get_server_status` only when installed surface or EDT state affects the task.
3. If a required capability is hidden, inspect `list_toolsets` and use `enable_toolset` only as current help permits. Follow the client's supported catalog-refresh or reconnect route; do not assume either behavior. Read `progressiveDisclosure` first: when it is off, the enabled tool catalog is already exposed. Turning it on is an EDT preference change, not implied by read-only discovery. A visible toolset does not override a tool disabled individually in the server configuration.
4. Call `get_tool_guide` for the selected unfamiliar, destructive, or cascading operation rather than preloading unrelated guides. For a long guide, use `mode="summary"` to list sections, then `section=<heading|#anchor>` for the required section or `query=<text>` to locate it. Read the complete relevant contract before the operation; a search excerpt alone is not enough.
5. Prefer counts, filters, narrow fields, and paginated reads before full payloads. Preserve cursors and truncation evidence; fetch another page only when the task's conclusion requires it.
6. Address metadata by programmatic `Name`, never by localized synonym. To discover candidates from a caption, use `get_metadata_objects(textFilter=..., language=...)`; `nameFilter` searches Name only and cannot be combined with `textFilter`. The synonym filter uses the displayed language value, falling back to the first non-empty synonym when that language has none; it does not search every translation. Use the returned programmatic Name/FQN for subsequent operations. FQN type/member tokens may be bilingual as the current guide permits; Name segments remain programmatic Names.
7. Hand off the exact project and visible capability to one primary task skill.

When diagnosing transport or missing UI tools, inspect `get_server_status.hostKind` and `transports`: `running` means HTTP or IPC is active; `port` is an active HTTP endpoint only with `transports.http:true`. A `HEADLESS` host has no workbench and filters mandatory UI tools. Preference-enabled counts do not prove catalog visibility or runtime UI capability. Changing startup flags affects a new host, not the already running instance.

## Authority rule

Discovery does not authorize project mutation, destructive operations, runtime effects, optional Git/Workmate use, or substitution of a different project.

## Stop rule

Stop when project ownership or route is ambiguous, the required capability remains unavailable, or the next operation lacks a proven target or authority.

## Completion signal

Record the selected project, project kind when relevant, routed server surface, required visible capability, chosen task skill, and any unresolved ambiguity.
