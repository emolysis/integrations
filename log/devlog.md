# Devlog — integrations

Newest entry first. Format: `standards/devlog.md` in emolysis/rules (private).

## 2026-12-02 · docs: ROADMAP says what is true on 2026-12-02 (green)

- Landed: `ROADMAP.md` assessment, current focus, gaps and done list brought up to date from what was read and run on 2026-12-02: five skills, 20 command ids, the Windows-only skip, the plugin icon warning, the explain skill without an Errors section, merged pull requests #1 to #4 as dated Done entries.
- Numbers: 112 tests pass, 1 Windows-only skipped (repository 79, shim 33); 28 config files parse; `task gate` green, `claude plugin validate --strict` passes (one warning: no plugin icon).
- Still open: the end-to-end check against a real `emo mcp`; the params of the commands without a spec; `emo` on the `PATH`, `@emolysis/mcp` and the GitHub Action are not yet available.

## 2026-11-10 · docs: the status says public beta; `emo` on the PATH is the open part (green)

- Landed: `README.md`, `AGENTS.md` and `docs/development.md` say Emolysis is in public beta for macOS (D31, 2026-11-08) in place of "nothing is released" and "the CLI is not released". The app carries `emo` and `emo mcp`; the "not yet available" markers stay on `emo` on the PATH, `uv tool install emolysis`, `@emolysis/mcp` and the GitHub Action, so the test that checks every unreleased install command still holds. The README no longer says the server works without an account: an Emolysis account is required for every use, as the positioning says.
- Numbers: three files; the gate runs unchanged.
- Still open: the end-to-end check against a real `emo mcp` (ROADMAP current focus 1) and how `emo` reaches the PATH.

## 2026-10-24 · skills: the dashboard skill publishes and revokes by the engine's params (green)

- Landed: `docs/specs/client-integrations.md` lists the params of `dashboard.publish` and the new `dashboard.revoke`, and says how a skill reads their answers: a link keeps its audience (`visibility_fixed`), a replaced link (`link_replaced`), revoke by name (`revoked: false`, `not_published`). The dashboard skill's publish step does a dry run and passes the confirmed review's digest, leaves `visibility` out unless the user names an audience, and revokes only on an explicit yes. `dashboard.revoke` joins the command list and `KNOWN_COMMANDS`.
- Numbers: 112 tests pass, 1 Windows-only skipped (repository 79, shim 33); `claude plugin validate --strict` passes.
- Still open: the other planned ids' params.

## 2026-10-23 · ci: a draft pull request runs its checks when it is marked ready (green)

- Landed: `ci.yml` lists `ready_for_review` in its `pull_request` types; its jobs skip drafts, and the default types never fire when a draft is marked ready, so a draft ran nothing until its next push.
- Numbers: one workflow line.
- Still open: none.

## 2026-10-20 · ci: minute saving in the workflows

- Landed: `ci.yml` ignores `log/**`, `ROADMAP.md`, `docs/product/**`, `AGENTS.md` and
  `CLAUDE.md` on push and pull request (the tests read the README and the specs, which
  stay in), cancels the run a newer push supersedes on every ref, and skips draft pull
  requests; `claude-review.yml` reviews once per pull request (`opened`,
  `ready_for_review`, the `review` label), never on every push; the `review` label.
  Workflow files only; validated with actionlint, the gate was not run.
- Numbers: three workflow files, one label.
- Still open: lands with the next pull request; no pull request while the freeze holds.

## 2026-10-18 · docs: present tense for public copy (green)

- Landed: the present-tense lines follow the founder's Notion page word for word
  ("Emolysis puts a team of agents at your direction from your laptop"; "Direct a team of
  agents from your laptop").
- Landed: the README intro and the "What we are building" block in `AGENTS.md` describe
  Emolysis in the present tense (founder decision of 2026-10-18); availability stays a
  status line ("not yet available").
- Numbers: docs only.
- Still open: none.

## 2026-10-18 · docs: an account for everything (green)

- Landed: `docs/architecture.md` no longer says the server works on local files without
  an account. Every data command needs `emo login` (founder decision D20, 2026-10-18);
  only `engine.version`, `engine.doctor` and `engine.commands` work without one. The
  skills already stop cleanly on `auth_required`, so nothing else changes.
- Numbers: docs only.
- Still open: none.

## 2026-10-18 · docs: architecture review in AGENTS.md (green)

- Landed: one ground rule in `AGENTS.md`: a contract change is checked with the architect
  session before code; milestones and deviations are reported to it (emolysis/rules
  `standards/architecture-review.md`).
- Numbers: docs only.
- Still open: none.

## 2026-10-18 · docs: the new positioning (green)

- Landed: `README.md` and `AGENTS.md` open with the positioning: "An entire data team. One
  download.", the agentic lakehouse for data engineering and analytics, a team of agents
  you direct from your laptop. Unreleased things stay in the future tense; status unchanged.
- Numbers: docs only.
- Still open: plugin, marketplace and shim descriptions take the new words when they are next published.

## 2026-10-13 · skills: `rate_limited` joins the shared error codes (green)

- Landed: `rate_limited`, the ninth shared error code, wherever the codes are listed or handled: the dashboard, pipeline, connect and migrate skills and the Cursor rule (wait the seconds the error gives in `retry_after_seconds`, retry once; with no wait given or a second refusal, tell the user and stop), rule 7 in `docs/specs/client-integrations.md`, the code list in `docs/architecture.md`. New `tests/error-codes.test.ts`: the architecture list is the shared set, the spec rule handles every code, each Errors section handles only shared codes and always `insufficient_credits`, `rate_limited` and `internal`, and the `rate_limited` guidance retries once after the wait, then stops.
- Numbers: 112 tests pass, 1 Windows-only skipped (repository 79, +12; shim 33); 28 config files parse; `task gate` 13 s; `claude plugin validate --strict` passes.
- Still open: the explain skill has no Errors section (read-only); the CLI is not released, so the guidance is untested against a real `emo mcp`; see `ROADMAP.md` Gaps.

## 2026-10-12 · action: preview guard, skill params matched to the engine (green)

- Landed: `github-action/action.yml` fails at its first step, "Preview guard" (`EMOLYSIS_CHECKS_AVAILABLE: "false"`), before validating inputs or installing anything; inputs `path`, `platform` (`databricks`, `snowflake`, `fabric` or empty; `duckdb` dropped) and `emolysis-version` (exact version) and their validation follow `docs/specs/emolysis-checks.md` in emolysis/.github; `tests/action.test.ts` runs the step scripts with bash.
- Landed: skills and the Cursor rule pass `sql`, `dialect` and (for the three platforms only) `platform` to `dialect.lint`; `template.test` is described as certifying the template, not the user's slot values, so the red-test slot loop is gone; params table in `docs/specs/client-integrations.md`; `insufficient_credits` added wherever error codes are listed.
- Landed: install commands for unpublished packages (`emolysis` CLI, `@emolysis/mcp`, the action) sit in sections marked "not yet available", checked by a test; README no longer says the integrations work unchanged once `emo` is installed; CI installs a pinned `claude` CLI (2.1.287) and `task plugin:validate` fails in CI without it (`tests/ci.test.ts`); branches `<area>/<topic>` in `AGENTS.md`; this devlog in the shared format.
- Numbers: 100 tests pass, 1 Windows-only skipped (repository 67, +32; shim 33); 28 config files parse; `task gate` 11 s; `claude plugin validate --strict` passes with 2.1.287 and 2.1.296.
- Decisions: the action's interface is owned by `docs/specs/emolysis-checks.md` in emolysis/.github; the shared `claude.yml` trigger is unchanged (an outsider's `@claude` comment produces a failed run, which is harmless).
- Still open: publishing the CLI and `@emolysis/mcp` under their names is an owner task outside this repository; no command runs a user's filled pipeline on data before deploy; platform templates return `not_implemented` from `template.test`; see `ROADMAP.md` Gaps.
- Next: end-to-end check against a pre-release `emo mcp` (`ROADMAP.md` Current focus 1).

## 2026-10-12 · scaffold: marketplace, plugin, client configs, npm shim, preview action (green)

- Landed: Claude Code marketplace `emolysis` and plugin `emolysis` 0.1.0 (`.mcp.json` runs `emo mcp`; skills dashboard, pipeline, connect, migrate, explain); Cursor `mcp.json` and `rules/emolysis.mdc`; Codex `config.toml`; `@emolysis/mcp` shim (TypeScript, bin `emolysis-mcp`); preview composite action; CI (`task setup && task gate`, plus shim tests on Windows and macOS); docs and specs.
- Numbers: 68 tests pass, 1 Windows-only skipped (shim 33, repository 35); 28 config files parse; `claude plugin validate --strict` passes for marketplace and plugin; a local install from the marketplace loads 5 skills and 1 MCP server.
- Decisions: one server definition (`emolysis`, `emo mcp` over stdio) in every client; the shim exits 127 when `emo` is missing and 126 when it cannot run it; see `docs/specs/client-integrations.md` and `docs/specs/mcp-shim.md`.
- Still open: no real `emo mcp` to test against (CLI not released); shim not on npm; action unusable until the CLI is released; Windows shim path only tested in CI.
- Next: end-to-end check against a pre-release `emo mcp` (`ROADMAP.md` Current focus 1).
