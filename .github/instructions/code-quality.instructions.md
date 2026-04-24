---
applyTo: "src/**/*.ts"
---

# Code quality instructions for Figma Console MCP

## General approach

- Prefer **surgical, behavior-preserving changes** over broad rewrites.
- Read the surrounding module before editing. Many files in this repo are orchestration-heavy and have coupled behavior.
- Reuse existing helpers, connectors, response builders, and registration patterns before introducing new abstractions.
- Match the style and structure already used in the file unless there is a strong reason to improve it.

## Architecture-aware quality rules

- Keep `src/local.ts` and `src/index.ts` as orchestration entrypoints, not dumping grounds for duplicated business logic.
- Follow the existing `registerXxxTools(...)` pattern for tool modules under `src/core/`.
- Keep Desktop Bridge behavior consistent:
  - WebSocket is the primary local transport
  - CDP/Puppeteer is a fallback
- Preserve response shapes and workflow assumptions used by MCP clients unless the change explicitly updates that contract everywhere.

## TypeScript and schema quality

- Keep the code ESM-compatible and preserve `.js` import extensions where the repo uses them.
- Prefer explicit interfaces and shaped objects for payloads, state, and tool responses.
- Avoid unnecessary casting. Do not use `as any` when a proper type, interface, or narrow guard would work.
- Do not use `z.any()` in Zod schemas. Tool schemas must remain strictly typed for JSON Schema compatibility.
- When adding tool inputs, make the schema explicit and descriptive, and keep it compatible with the existing test expectations.

## Error handling and reliability

- Use **guard clauses and early returns** to keep routing and tool handlers readable.
- Do not add broad silent fallbacks that hide real failures.
- If catching an error:
  - keep the scope narrow
  - log useful context when the module already logs
  - preserve or return structured errors consistent with nearby code
- Prefer explicit failure messages and stable error payloads over ambiguous generic strings.

## Logging conventions

- Follow the existing structured logging style with `createChildLogger({ component: '...' })`.
- Log meaningful context objects instead of interpolated strings where possible.
- Do not log secrets, raw access tokens, or sensitive local file contents.
- Avoid adding noisy logs for hot paths unless they are clearly useful for operations or debugging.

## Security-sensitive coding expectations

- Preserve localhost-first behavior in local mode by default.
- Do not widen host binding, WebSocket trust, origin handling, or local file access without a clear requirement and matching tests.
- Validate untrusted input at the boundary closest to where it enters the system.
- For local-mode bridge code, prefer safe defaults and explicit checks over permissive behavior.

## Readability and maintainability

- Prefer small, composable helpers when a block of logic is reused or conceptually distinct.
- Keep module-level comments and focused explanatory comments for non-obvious logic.
- Do not add comments for obvious assignments or simple control flow.
- Use names that reflect the domain already present in the codebase:
  - `registerXxxTools`
  - connector / bridge / relay / discovery terminology
  - `figma_*` tool naming where applicable

## Performance and pragmatism

- Favor simple control flow and cheap operations in hot paths such as WebSocket routing, request handling, and port discovery.
- Avoid unnecessary object churn, repeated parsing, or duplicate lookups when the module already has a cached or structured path.
- Prefer in-process behavior over heavier abstractions unless there is a proven benefit.

## File and formatting expectations

- Let Biome drive formatting and lint compatibility.
- The repo uses:
  - Biome formatting/linting
  - 4-space indentation
  - 100-character line width target
- Preserve the surrounding file’s formatting style where it differs slightly, then rely on repo tooling to normalize.

## Change validation mindset

- Any behavior change in these areas should also come with targeted test updates:
  - `src/core/websocket-server.ts`
  - `src/core/port-discovery.ts`
  - `src/core/write-tools.ts`
  - `src/core/figma-api.ts`
  - local-mode bridge behavior in `src/local.ts`
- Prefer refactors that keep tests meaningful and behavioral, not changes that force tests to assert new internals.

## Repo-specific reminders

- `src/index.ts` has a known pre-existing Cloudflare Env typing issue on main.
- `src/apps/*/ui/mcp-app.ts` has pre-existing DOM type-check noise under the general `tsc --noEmit` command.
- Release-related changes should respect `.notes/RELEASING.md` and `scripts/release.sh`.
