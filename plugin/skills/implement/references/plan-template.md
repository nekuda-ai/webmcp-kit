# Plan template

This is the Kit-owned runtime map for the approved Google design. Do not copy tool descriptions,
schemas, role-play, or cases into a second source of truth. Before approval, write the plan only as
`.webmcp/` review state. Present this compact form in chat with the tool definitions and cases, then collect approval using `references/decisions.md`.

```md
# WebMCP implementation plan — <site>

Design for the requested site, flow or tool:
- Use cases: .webmcp/use-cases/<goal>.md
- Tool contract: .webmcp/schema.json
- Tool-selection cases: .webmcp/evals.json
- Reused prior design: <paths, or none> · Filled gaps: <what changed, or none>

## Runtime mapping
### <approved tool name> — cases <names from evals.json>
- stableKey: <existing durable key, or new domain.action key>
- Runtime: SDK defineTool/registerTools
- Source module: <exact workspace-relative path>
- Registration: <exact SDK entry module> · <page/auth/state scope>
- App logic: <existing client function/route/form handler and exact path>
- Authorization: <server check for a privileged write, or not privileged>
- UI/persisted effect: <what the browser case proves>
- Safe write fixture: <seeded account/data, skipped, or not a write>
- Tracking: SDK builtWith

## Needs developer wiring
- <goal or tool>: <missing safe client/server-authorized path>

## Needs your input
- <business/product decision> (default: <safe stated default>)

## Changes after approval
- dependency: @nekuda/webmcp-sdk
- new/modified files: <exact paths>
- static checks: <repo commands>
- browser setup: <documented local/dev/seeded environment>
```

The plan approval covers the selected tools, their design cases and this runtime mapping. An edit
revises and re-presents them together. In a non-interactive run, the recorded plan takes each stated
default and names every assumption.
