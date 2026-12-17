<!-- Generated from UIT export. Edit upstream, not here. -->
# Common operating rules

Apply these rules before every business-project skill:

- Use the current MCP schema/help and repository tool documentation as the authority for parameters, limits, side effects, identifiers, errors, and recovery. Do not invent undocumented behavior. If the schema, description and `get_tool_guide` disagree, record the server version and discrepancy; `get_server_status` identifies the environment but does not resolve contradictory behavior claims. Keep calls within the exposed schema and defer a mutation whose effects remain unclear.
- Use only declared top-level arguments. A writer rejects unknown keys before execution. On a read, check `ignoredArguments` or the first warning line before relying on a filter, scope or limit. For guides with a topic table (including `modify_metadata`), fetch the relevant `section` explicitly. Even `mode="full"` can be truncated.
- `waitSeconds` limits are in the schema (`minimum`/`maximum`): 25 for `search_in_code`, `compare_configurations` and `get_comparison_node`, 45 for the other tools; an out-of-range value is refused.
- A file or folder path passed to a tool must be absolute and inside the server's allowed roots: by default only the EDT workspace; other folders are added by the user in MCP Server preferences ("Allowed roots", `mcpAllowedRoots`). On a path refusal ask the user; do not change the setting or reroute through another folder yourself.
- On ambiguity, an unexpected state, unclear target or ownership, or a user-affecting/destructive action, stop and consult the authoritative help. Ask the user when safe continuation still needs permission or a decision.
- Keep the exact authorized project, object, application, repository, and file targets in scope. Discovery and read-only evidence never authorize mutation.
- Preserve returned job, launch, breakpoint, frame, hash, cursor, and preview identifiers; address only that retained operation and never rerun it merely to discover status. A debug `frameRef` is valid only until the next `step`/`resume`; use the one from the latest response.
- For `Pending` or `status:"running"`, poll the same `jobId` with `get_job_status`. Check the owner, target and terminal Result before dependent work. Even `success:true` can mean only acceptance and `done` can carry an operation error. A refusal naming an existing job or `blockingJobId` starts nothing. Never attribute a conflicting job to this request. Cancellation needs preview and authority. After `alreadyCommitted`, keep tracking the job and verify actual effects.
- Report only tool-confirmed results, partial/truncated evidence, side effects, cleanup state, and anything that remains unproved.

If installed project `rules/` and a task skill appear to conflict, stop and resolve the conflict instead of silently choosing the more permissive route.
