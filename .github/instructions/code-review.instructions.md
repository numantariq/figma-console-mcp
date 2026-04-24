---
applyTo: "**"
---

# Code review instructions for Figma Console MCP

## Review goals

- Optimize for **correctness, regressions, security, and maintainability**.
- Prefer **high-signal review feedback** over style noise.
- Focus on whether the change preserves or improves real behavior in local mode, cloud mode, tool contracts, and tests.

## What to prioritize in review

- Behavior changes in public MCP tools
- Response shape drift
- Local-mode bridge and transport safety
- Schema compatibility and type safety
- Regressions in tests around critical modules
- Security-sensitive defaults or widened trust boundaries
- Documentation drift for setup, behavior, workflow, security, and release guidance

## What a good review should catch

- broken or incomplete logic
- missing edge-case handling
- contract mismatches between modules
- unsafe defaults
- changes that weaken existing tests
- refactors that silently alter public behavior
- changes that are harder to revert than they need to be
- stale, missing, or misleading documentation after intentional behavior changes

## What not to focus on

- do not spend review attention on trivial formatting if Biome or existing style already governs it
- do not request broad rewrites unless the current change is unsafe or unmaintainable
- do not prefer abstraction for its own sake
- do not flag stylistic differences that are already common in the surrounding file

## Review checklist for this repo

### 1. Architecture fit

- Does the change respect the repo’s existing architecture?
- Does it preserve the role of:
  - `src/local.ts` as local orchestration
  - `src/index.ts` as Cloudflare entrypoint
  - `registerXxxTools(...)` modules as tool wiring units
  - WebSocket-first Desktop Bridge behavior with CDP fallback
- Did the change add duplication where an existing helper or connector should have been reused?

### 2. Behavior and contracts

- If a tool changed, does it still return the expected response shape?
- Are error payloads still structured consistently with nearby code?
- Did the change alter a contract used by tests, MCP clients, or plugin-side message flow?
- If behavior changed intentionally, is the change reflected in tests and docs where needed?

### 3. Security and trust boundaries

Pay extra attention to:

- `src/core/websocket-server.ts`
- `src/core/websocket-connector.ts`
- `src/core/port-discovery.ts`
- `src/local.ts`
- any logic that touches:
  - WebSocket origin or client acceptance
  - host binding
  - local file reads
  - `FIGMA_ACCESS_TOKEN`
  - bridge registration or command routing

Review questions:

- Did the change widen trust without clear need?
- Did it relax validation of untrusted input?
- Did it weaken localhost-first or safe-by-default behavior?
- Could it leak secrets or sensitive local data through logs or errors?

### 4. Type and schema quality

- Are new or changed types explicit and coherent?
- Did the change introduce unnecessary casts or `as any`?
- If a Zod schema changed, is it still strictly typed?
- Did the change avoid `z.any()`?
- Are type guards, unions, and payload shapes clear enough to prevent ambiguous behavior?

### 5. Error handling and observability

- Are errors handled at the right boundary?
- Does the code avoid broad silent failure paths?
- Is structured logging preserved where the module already logs?
- Are new logs useful and non-sensitive?

### 6. Test quality

- Are tests behavioral rather than implementation-detail driven?
- Do tests exercise real module behavior when practical?
- Are the new tests narrow, fast, and deterministic?
- Did the change add or update regression tests for the affected behavior?
- Did the change accidentally replace meaningful tests with shallow mock assertions?

### 7. Reviewability and revertibility

- Is the change small enough to understand and revert cleanly?
- Would the diff be easier to review if split into test-first, implementation, and follow-up refactor commits?
- Are unrelated edits mixed into the same change?

### 8. Documentation impact

- If setup, workflow, behavior, security assumptions, or release steps changed, were the relevant docs updated?
- Do README examples, caveats, and setup steps still match the code?
- Were existing docs updated in place instead of leaving multiple conflicting sources?
- Are instruction files under `.github/instructions/` still aligned with the new behavior where relevant?

## Repo-specific review expectations

- Preserve ESM import conventions, including `.js` import suffixes where used.
- Preserve structured logging via `createChildLogger({ component: '...' })`.
- Preserve stable tool and error payload shapes unless intentionally updated everywhere.
- Preserve schema compatibility expectations for Gemini and other strict consumers.
- Favor behavior-preserving, surgical changes over large restructures.
- Expect docs to stay in sync when user-facing behavior or contributor workflow changes.

## Validation expectations during review

When relevant, expect changes to be validated with existing repo commands:

- `npm test`
- `npm run build:local`
- `npm run build`
- `npx tsc --noEmit`

Known caveats:

- `src/index.ts` has a pre-existing Cloudflare Env typing issue on main
- `src/apps/*/ui/mcp-app.ts` has pre-existing DOM type-check noise under `npx tsc --noEmit`

Relevant documentation locations to consider during review:

- `README.md`
- `docs/`
- `.github/instructions/`
- `.notes/RELEASING.md`

## Good review comment style

- Be specific about:
  - what is wrong
  - why it matters
  - what behavior or invariant it risks
- Prefer concise comments tied to an observable failure mode.
- Suggest the smallest safe correction when possible.
- Only raise issues that materially improve correctness, safety, or maintainability.
