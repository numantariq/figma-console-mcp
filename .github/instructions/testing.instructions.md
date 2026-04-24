---
applyTo: "tests/**/*.test.ts"
---

# Testing instructions for Figma Console MCP

## Primary testing strategy

- Prioritize **behavioral tests** over implementation-detail tests.
- Prefer tests that exercise real module behavior, observable state changes, response payloads, transport flow, and error handling.
- Keep tests **pragmatic and performant**: use the cheapest test level that still proves the behavior.
- Prefer focused in-process integration tests for protocol-heavy code such as WebSocket and HTTP behavior when they are fast enough.
- Mock only true external boundaries such as Figma API calls, Cloudflare runtime APIs, or expensive browser/runtime integrations.

## What good tests look like in this repo

- Test the real exported module or registered tool behavior whenever practical.
- Assert outcomes a caller cares about:
  - returned payload shape
  - state transitions
  - emitted events
  - routing behavior
  - validation failures
  - security-sensitive acceptance/rejection behavior
- Use realistic inputs that resemble actual Figma, MCP, WebSocket, or REST payloads.
- Add regression tests for bugs before or alongside the fix.

## What to avoid

- Do not re-implement production logic inside the test just to assert the re-implementation.
- Do not write tests that mainly assert properties of hand-built objects or mocks that never exercise production code.
- Do not overuse snapshot tests.
- Do not couple tests tightly to private helpers, internal call order, or incidental logging.
- Do not introduce slow end-to-end tests when a fast module or in-process transport test can prove the same behavior.

## Test file placement and naming

- Put tests in `tests/` unless there is an existing strong reason to colocate them.
- Use the existing naming convention: `kebab-case-name.test.ts`.
- Name the test file after the primary module or behavior under test:
  - `websocket-bridge.test.ts`
  - `port-discovery.test.ts`
  - `figma-api.test.ts`
- Prefer one main concern per file. If a file becomes too broad, split it by feature area.

## Test file format

- Follow the existing structure used in the repository:
  1. short file header comment describing the covered behavior
  2. imports
  3. local helpers/builders/fakes
  4. grouped `describe(...)` blocks by module or feature area
  5. focused `it(...)`/`test(...)` cases with one behavior each
- Keep helper utilities inside the test file unless they are reused broadly across many tests.
- Use clear test names that describe observable behavior, for example:
  - `rejects when no client connected`
  - `stores selection from SELECTION_CHANGE message`
  - `caps timeout at 30000ms`

## Mocking guidance

- Prefer real instances for:
  - `FigmaWebSocketServer`
  - port discovery behavior
  - event emitters
  - message routing
- Prefer mocks/stubs for:
  - Figma REST API network requests
  - Cloudflare-specific APIs
  - expensive browser or desktop integration points
- Mock at the boundary, not every internal dependency.
- If a test can use a real in-memory or in-process dependency cheaply, do that instead of deep mocking.

## Performance and determinism

- Keep tests deterministic and local-only.
- Avoid real network access to external services.
- Prefer event-driven synchronization over arbitrary sleeps.
- Use high, test-specific ports to avoid collisions with real local instances.
- Clean up sockets, timers, temp files, and server instances in `afterEach`/`afterAll`.
- Be mindful that Jest is configured with `forceExit`; do not rely on that to hide leaked resources.

## Behavioral priorities by area

When changing these areas, add or update behavioral regression tests first:

- `src/core/websocket-server.ts`
  - connection acceptance/rejection
  - `FILE_INFO` registration flow
  - command routing
  - active file tracking
  - event buffering and disconnect cleanup
- `src/core/port-discovery.ts`
  - port range selection
  - port file lifecycle
  - stale instance cleanup
  - eviction behavior
- `src/core/write-tools.ts` and local tool handlers
  - schema validation
  - response shape
  - connector interaction at the module boundary
  - error propagation
- security-sensitive local mode behavior
  - origin checks
  - host binding assumptions
  - local file access restrictions

## Validation expectations

- Run the narrowest relevant test file first while iterating.
- Before finishing a test-related change, run the broadest relevant existing validation command.
- Use existing project commands only:
  - `npm test`
  - `npm run build:local`
  - `npm run build`
  - `npx tsc --noEmit`

## Repo-specific reminders

- Jest is configured via `jest.config.cjs` with `ts-jest` and `node` environment.
- Test discovery is based on `**/*.test.ts` and `**/__tests__/**/*.ts`.
- Keep tests aligned with the repo rule that Zod schemas must remain strictly typed; add schema tests when changing tool inputs.
