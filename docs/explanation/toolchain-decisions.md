# Toolchain decisions

Why some dependencies are held back and one lint rule is enforced without
exceptions. Each entry says what was decided, the reason, and the condition
under which it should be looked at again, so that an upgrade that looks
overdue is not made by accident.

Python 3.14 and Node 26 are pinned together in `Dockerfile`,
`docker-compose.dev.yml`, `.github/workflows/test.yml` and `.nvmrc`; a bump
changes all four.

## Dependencies held back

### TypeScript stays on 6.x

Evaluated 2026-09-29. TypeScript 7.0 is the native Go compiler and ships no
compiler API yet, and typescript-eslint 8.71 declares support for `<6.1.0`
only, so typed linting would break.

Revisit when typescript-eslint supports 7.x. TypeScript 7.1 is slated to
bring the compiler API back.

### jest-dom needs a type shim for Vitest 5

Added 2026-09-29. jest-dom 7.0.1 augments Vitest's old single-parameter
`Assertion<T>`, which no longer merges with Vitest 5's `Assertion<R, T>`.
`frontend/src/test/jest-dom.d.ts` bridges the matcher types through Vitest's
`Matchers<R, T>` extension point.

Delete the shim when jest-dom ships Vitest 5 support
(https://github.com/testing-library/jest-dom/issues/738).

### Starlette's TestClient deprecation is left alone

Starlette 1.x, which FastAPI depends on, warns that using its
`TestClient` over `httpx` is deprecated in favour of `httpx2`. The warning
comes from `fastapi/testclient.py`, shows up in every test run and is
harmless today.

Migrate the test client when FastAPI's own `TestClient` moves.

### APScheduler stays on 3.x

Evaluated 2026-07-12. APScheduler 4.0 has never shipped a stable release, and
the event-loop conflicts that first motivated the upgrade no longer occur:
the scheduler end-to-end tests run without skips on 3.x. The
`apscheduler>=3.11.0,<4` pin in `backend/pyproject.toml` is deliberate.

Revisit if a stable 4.x appears.

## Lint rules

### `react-hooks/set-state-in-effect` stays on

`frontend/eslint.config.js` takes the recommended `react-hooks` rules and
turns none of them off, and the lint script runs with `--max-warnings 0`, so
the rule cannot be bypassed with a warning. Setting state inside an effect to
mirror other state costs an extra render pass; state is derived during render
or reset by remounting instead.

Two components show the two ways:

- `Settings.tsx` initialises its form from loaded data in an inner component
  that is remounted through `key={settings.updated_at}` when the saved
  settings change.
- `Dashboard.tsx` derives its countdown during render, driven by a tick
  interval.
