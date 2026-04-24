---
applyTo: "**"
---

# Ways of working for Figma Console MCP

## Core workflow

- Work in **small, reversible increments**.
- Prefer one logical change at a time: one bug fix, one behavior adjustment, one refactor slice, or one test addition.
- Do not mix unrelated cleanup into a functional change unless it is required to make the change safe.
- Make each step easy to review, easy to verify, and easy to revert.

## Atomic and revertable commits

- Structure work so each commit can be reverted independently without breaking the branch.
- Before making a commit, check that it does not depend on unstated follow-up edits to remain correct.
- Keep commits narrow:
  - code change
  - matching tests
  - directly related docs only
- Avoid “drive-by” formatting, renaming, or refactors in the same commit as a behavior change unless they are essential.
- If a larger task spans multiple commits, split it into ordered slices such as:
  1. add regression test
  2. add minimal implementation change
  3. tighten follow-up refactor

## Commit message conventions

- Use **Conventional Commits**.
- Preferred format:

  `type(scope): short summary`

- Use concise, imperative summaries.
- Common types for this repo:
  - `fix`
  - `feat`
  - `refactor`
  - `test`
  - `docs`
  - `chore`
- Example commit messages:
  - `fix(websocket): reject unauthorized bridge clients`
  - `test(port-discovery): cover stale heartbeat cleanup`
  - `refactor(write-tools): extract shared response builder`
  - `docs(setup): clarify local plugin bootloader flow`

## Repeatable implementation loop

- Follow the same sequence across sessions:
  1. understand the affected module and nearby behavior
  2. identify the smallest safe change
  3. add or update focused tests for the intended behavior
  4. implement the change
  5. update docs if the change affects setup, behavior, user-facing workflows, or release notes
  6. run narrow validation first
  7. run broader relevant verification before finishing
  8. commit as a self-contained slice

## Documentation steps

- Update documentation whenever a change affects:
  - setup or installation
  - user-visible behavior
  - tool availability or workflow expectations
  - security assumptions or operational guidance
  - release or upgrade steps
- Keep documentation changes scoped to the behavior they describe.
- Prefer updating the closest existing doc instead of creating a new one.
- Common doc locations in this repo include:
  - `README.md`
  - `docs/`
  - `.github/instructions/`
  - `.notes/RELEASING.md` for release workflow changes
- If behavior changed intentionally, do not finish the work with stale examples, stale setup steps, or outdated caveats.

## Testing steps

- Start with the **smallest relevant test step** while iterating.
- For targeted work, prefer running the nearest relevant test file or module-level validation first.
- Before considering a change complete, run the broadest relevant existing checks for the touched area.
- Use existing repo commands only:
  - `npm test`
  - `npm run build:local`
  - `npm run build`
  - `npx tsc --noEmit`

## Verification steps

- Verify behavior, not just compilation.
- Confirm all of the following that apply:
  - the changed behavior works for the expected path
  - existing adjacent behavior is still intact
  - error handling still returns the expected shape
  - tests cover the regression or new behavior
  - no security-sensitive defaults were widened unintentionally
- For security- or transport-related changes, explicitly verify acceptance and rejection paths.
- For refactors, verify that public behavior and response contracts did not drift.

## Change sizing rules

- Prefer multiple small commits over one large commit when:
  - tests can land first
  - behavior change and refactor can be separated
  - documentation can be isolated
- Prefer a single commit when the change is already minimal and splitting it would make review or revert harder.

## Reviewability rules

- Keep diffs easy to scan.
- Preserve existing naming and file organization when possible.
- Add brief comments only where logic is non-obvious.
- Keep test updates adjacent to the behavior they protect.

## Repo-specific execution notes

- Favor local behavioral verification for:
  - `src/core/websocket-server.ts`
  - `src/core/port-discovery.ts`
  - `src/core/write-tools.ts`
  - `src/local.ts`
- Respect existing known caveats:
  - `src/index.ts` has a pre-existing Cloudflare Env typing issue on main
  - `src/apps/*/ui/mcp-app.ts` has pre-existing DOM type-check noise under `npx tsc --noEmit`

## Definition of done

A change is done when it is:

- small enough to revert cleanly
- committed with a conventional, reviewable message
- covered by focused tests when behavior changed
- documented where user-facing behavior, setup, workflow, or release guidance changed
- verified with the relevant existing commands
- consistent with the repo’s local-mode, schema, and security expectations
