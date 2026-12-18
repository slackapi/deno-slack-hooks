# AGENTS.md

Guidance for agents working in this repository. This is the set of hook scripts
the Slack CLI runs for Deno Run on Slack apps (`build`, `get-manifest`,
`get-trigger`, `doctor`, and the rest), published as `deno_slack_hooks` on
deno.land/x.

`README.md` and `.github/` already cover the supported hooks, script usage,
contributing, releases, and the PR and issue templates. Link to them instead of
duplicating them here.

## Writing style

- Do not use em dashes anywhere: prose, code, comments, commit messages, or PR
  text. Use a regular hyphen, "i.e."/"e.g.", or parentheses instead. Neither
  `deno fmt` nor `deno lint` checks for them, so hold the line manually.
- Write self-explanatory code. Do not add comments that restate what the code
  does. Comment only to explain a non-obvious edge case or the reason behind a
  decision.

## Code conventions

- Each hook this repo ships is a `src/<hook_name>.ts` file, with underscores for
  hyphens (`get-manifest` is `src/get_manifest.ts`), and an
  `if (import.meta.main)` block that runs it. `src/mod.ts` is the `get-hooks`
  hook: `projectScripts()` maps each hook name to its deno.land/x URL, pinned to
  the tags in `src/libraries.ts`. The `start` hook points at `local-run.ts` in
  `deno_slack_runtime`, not at this repo.
- Every hook except `get-hooks` talks to the CLI through
  `getProtocolInterface(Deno.args)` from `jsr:@slack/protocols`. Hooks that
  return a payload send it with `protocol.respond()`. `build` writes its output
  to disk instead. Send any other output with `protocol.warn()` or
  `protocol.error()`.
- Dependencies are imported with versioned `jsr:`, `npm:`, or `https:`
  specifiers in the file that uses them. There is no import map and no
  `deps.ts`. Test-only helpers are re-exported from `src/dev_deps.ts`.
- Use `import type` for type-only imports and keep explicit `.ts` extensions on
  relative imports.

## Verifying changes

- Run `deno task test` before finishing. This is the test step CI runs. It
  chains `deno fmt --check`, `deno lint`, and `deno test` with the permissions
  the hooks need. CI runs it on Deno `v1.x` and `v2.x`, so avoid APIs that only
  one of them has. CI then reruns the tests with coverage
  (`deno task generate-lcov`) and reports a health score.
- Run a single test file with
  `deno test --allow-read --allow-net --allow-write --allow-run --allow-env <file> [--filter "<name>"]`.
  Collect coverage with `deno task test:coverage`.
- Print the `get-hooks` output for this branch with `deno run -q src/mod.ts`.

## Test mechanics

- Most tests live in `src/tests/<name>_test.ts`. The bundler tests sit next to
  their files in `src/bundler/`. Fixture apps, manifests, functions, and
  triggers live in `src/tests/fixtures/`, which `deno fmt`, `deno lint`, and
  `deno test` all exclude.
- Tests use `Deno.test` and group related cases with `t.step`.
- Import assertions and mocks from `src/dev_deps.ts`, not from a raw std URL.
  Restore stubs and spies in a `finally` block, or declare them with `using` so
  they restore at the end of the block.

## Repo-specific traps

- `README.md` is a symlink to `src/README.md`. Edit `src/README.md`, and never
  replace the symlink with a regular file.
- The CLI reads each hook's response from its stdout. Send output through
  `protocol`, not `console.log`. Only `src/mod.ts` and `src/version.ts` print
  directly.
- `build` tries `DenoBundler` (Deno 1.x `deno bundle`), then `Deno2Bundler`,
  then `EsbuildBundler` (`src/bundler/`). A bundler throws `BundleError` to fall
  through to the next one. Any other error stops the build.
- A merge to `main` that changes `src/version.ts` creates a git tag and a GitHub
  prerelease (`.github/workflows/deno-cd.yml`). Only bump it in a release PR
  (see `.github/maintainers_guide.md`).

## Commits and PRs

- Maintainers' recent commits and PR titles follow Conventional Commits
  (`feat:`, `fix:`, `chore:`, `ci:`, `docs:`). Release PRs are titled
  `release: version x.y.z`.
- Maintainers label each PR `semver:patch` or `semver:minor`.
- Open PRs using `.github/PULL_REQUEST_TEMPLATE.md`. For the full contribution
  and release process, see `.github/CONTRIBUTING.md` and
  `.github/maintainers_guide.md`.
