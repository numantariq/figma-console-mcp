# Copilot Instructions for Figma Console MCP

## Project overview

Figma Console MCP is a TypeScript/ESM MCP server for Figma with two main runtimes:

- `src/local.ts` - local/NPX mode using stdio plus the Desktop Bridge plugin
- `src/index.ts` - Cloudflare Workers mode

Core capabilities include Figma REST API access, Desktop Bridge write operations, design system tooling, accessibility analysis, FigJam tools, Slides tools, and MCP apps.

## Instruction layering

- Treat this file as the **baseline repository guidance**.
- Treat files in `.github/instructions/` as **specialized overlays** for their matching scope.
- When multiple instruction files apply, follow the **more specific scoped file** together with this baseline file.
- The scoped files in this repo are intended to refine behavior for code quality, testing, code review, and ways of working — not to contradict the baseline guidance.

## Specialized instruction map

| File | Scope | Use for |
| --- | --- | --- |
| `.github/instructions/code-quality.instructions.md` | `src/**/*.ts` | Source-code quality rules: architecture fit, type safety, schema discipline, logging, security-sensitive coding, and maintainable implementation patterns. |
| `.github/instructions/testing.instructions.md` | `tests/**/*.test.ts` | Test-specific guidance: behavioral testing strategy, file naming, test structure, pragmatic mocking, determinism, and validation habits. |
| `.github/instructions/ways-of-working.instructions.md` | `**` | Repeatable workflow guidance: atomic revertible changes, conventional commits, documentation updates, testing order, verification steps, and definition of done. |
| `.github/instructions/code-review.instructions.md` | `**` | Review guidance: what reviewers should prioritize, how to evaluate risk and regressions, and how to keep review feedback high-signal. |

## Architecture and change boundaries

### Project architecture

- **Entry points**
  - `src/local.ts` - local/NPX and contributor mode using stdio transport
  - `src/index.ts` - Cloudflare Workers entrypoint for cloud mode
- **Runtime modes**
  - local mode: full capability set with Desktop Bridge integration
  - cloud mode: cloud-hosted MCP with reduced real-time local monitoring
  - remote SSE: read-only exploration path documented in `README.md`
- **Transport and bridge**
  - local mode primarily uses the Desktop Bridge over WebSocket
  - `src/core/websocket-server.ts` handles bridge connections, file registration, routing, and health endpoints
  - `src/core/websocket-connector.ts` is the main local transport connector
  - CDP/Puppeteer is a legacy fallback path
- **Tool architecture**
  - tool registration is centered around `registerXxxTools(...)` modules in `src/core/`
  - write operations, design tooling, annotation tooling, accessibility tooling, FigJam tools, and Slides tools follow this modular registration pattern
- **Apps**
  - MCP apps live under `src/apps/`
  - app server code is separate from app UI code
  - app UIs are built with Vite
- **Testing**
  - Jest-based tests live in `tests/`
  - important regression coverage exists for WebSocket bridge behavior, port discovery, write tools, and Figma API helpers
- **Schema and type discipline**
  - the repo relies on strict Zod schemas for MCP tool inputs
  - `z.any()` is disallowed because downstream consumers require strict JSON Schema typing

- Treat `src/local.ts` as the main orchestration layer for local mode. It wires MCP tools, Desktop Bridge access, port discovery, and local startup behavior.
- Treat `src/core/websocket-server.ts` and `src/core/websocket-connector.ts` as security- and behavior-critical. They define the Desktop Bridge trust boundary and command transport.
- The local Desktop Bridge uses WebSocket first and CDP/Puppeteer as a legacy fallback. Preserve that behavior unless the change explicitly intends to alter transport selection.
- Tool registration follows the `registerXxxTools(...)` pattern in `src/core/`. Reuse existing registration and helper patterns instead of inventing parallel ones.
- MCP apps live under `src/apps/` and are built separately with Vite.

## Coding rules specific to this repo

- Keep the codebase ESM-compatible. Follow existing import style, including `.js` extensions in source imports where used.
- Do not use `z.any()` in Zod schemas. Gemini compatibility requires strictly typed schemas.
- Prefer extending existing helpers and connectors over duplicating logic across local/cloud/tool modules.
- Avoid broad `try/catch` wrappers that hide failures. Surface explicit errors consistent with current behavior.
- Preserve localhost-first behavior for local mode. Do not widen host binding, origin trust, or file access without a clear security reason and matching tests.
- Be careful with Desktop Bridge changes: registration, `FILE_INFO` flow, pending client handling, active file tracking, and command routing are all coupled.

## Security-sensitive areas

When changing any of these, make the smallest possible change and add focused tests:

- `src/core/websocket-server.ts`
- `src/core/websocket-connector.ts`
- `src/core/port-discovery.ts`
- `src/local.ts` bridge- and file-handling tools
- any code that touches `FIGMA_ACCESS_TOKEN`, WebSocket origin checks, host binding, or local file reads

For local mode, prefer:

- loopback-only listeners
- explicit validation of untrusted input
- behavior that is safe by default

## Testing guidance

Tests live in `tests/` and are Jest-based.

Use the smallest relevant validation first, then broader validation if the change is cross-cutting:

- `npm test`
- `npm run build:local`
- `npm run build`
- `npx tsc --noEmit`

Known validation caveats:

- `src/index.ts` has a pre-existing Cloudflare Env type issue on main
- `src/apps/*/ui/mcp-app.ts` has pre-existing DOM type-check noise under the general `tsc --noEmit` command

For refactors or security work, prefer targeted regression coverage in:

- `tests/websocket-bridge.test.ts`
- `tests/port-discovery.test.ts`
- `tests/write-tools.test.ts`
- `tests/figma-api.test.ts`

## Documentation and release workflow

- Update docs when behavior or setup changes materially affect users.
- Before release-related changes, read `.notes/RELEASING.md`.
- Use `scripts/release.sh` for automated version/count updates before manual release-note edits.

## Good Copilot behavior for this repo

- Read the surrounding module before editing; many files in this project are orchestration-heavy.
- Prefer surgical changes over wide rewrites.
- Add or update regression tests for any behavior change, especially around transport, startup, security, and schema validation.
- Keep responses and generated code aligned with the current architecture rather than proposing large structural rewrites by default.
