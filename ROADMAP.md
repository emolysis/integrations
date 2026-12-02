# Roadmap

## Honest assessment (2026-12-02)

Checked on 2026-12-02 in this repository.

- What exists: the Claude Code marketplace and plugin (version 0.1.0: one MCP server
  entry, `emo mcp`, and five skills: `connect`, `dashboard`, `explain`, `migrate`,
  `pipeline`), the Cursor MCP config and rule, the Codex config, the `@emolysis/mcp` shim
  (version 0.1.0) and the preview GitHub Action. The skills and the Cursor rule name 20
  command ids; `tests/integrations.test.ts` rejects any id outside that list.
- What was run: `task setup` and `task gate` passed. 112 tests pass and 1 is skipped (the
  Windows-only shim test): repository 79, shim 33. 28 config files parse.
  `claude plugin validate --strict` passes for the marketplace and the plugin; the plugin
  check reports one warning, a missing plugin icon. The latest runs on `main` that were
  listed (CI on 2026-11-10 and a scheduled run on 2026-11-11) succeeded; later runs are
  not verified.
- Status: Emolysis is in public beta. The desktop app carries the CLI (`emo`) and its
  MCP server (`emo mcp`). `emo` on the `PATH` and the standalone CLI package are not yet
  available, and neither is `@emolysis/mcp` or the GitHub Action. This repository holds no
  publish workflow and no release step, so it publishes nothing to npm, PyPI or the GitHub
  Marketplace; whether the npm name is taken is not verified.
- What has not run: none of this has run end to end against a real `emo mcp`. The tests
  check files, manifests, the skills' command ids and error handling, and the shim's
  resolution, exit-code and signal handling. The skills check `engine.commands` first and
  stop when a command is missing or returns `not_implemented`. The params of the
  `engine.*`, `query.run`, `dialect.*`, `template.*` and `dashboard.*` commands follow the
  engine's spec; the other commands' params (`platform.*`, `catalog.*`, `sample.run`,
  `bi.bind`, `pipeline.deploy`, `chart.emit`) are not specified yet. The action's first
  step is a preview guard that fails until the CLI is released. The shim's Windows path
  runs only in the CI Windows job, not locally (not verified today).
- Activity: four pull requests merged since 2026-10-12 (#1 to #4); no open issues were
  listed.

## Current focus

1. End-to-end check of the plugin, Cursor and Codex against a real `emo mcp`: install,
   `engine.doctor`, `template.list`, one pipeline skill run. It needs `emo` reachable from
   the client, which is the open part of the public beta status.
2. Check the skill steps for the commands whose params are not specified (`platform.*`,
   `catalog.*`, `sample.run`, `bi.bind`, `pipeline.deploy`, `chart.emit`) against the
   engine's spec once it covers them.
3. Give the explain skill an Errors section and the plugin an icon, so the shared error
   codes and the plugin validation come out clean.

## Gaps

- No end-to-end test against a real `emo mcp`; tests check files and the shim only.
- Skill steps for the commands without a specified spec describe their params in words;
  they need checking against the engine's spec.
- The explain skill has no Errors section (it is read-only), so it does not state the
  shared error-code handling the other skills do.
- The plugin has no icon; `claude plugin validate --strict` reports it as a warning.
- No command runs the user's filled pipeline on their data before deploying:
  `template.test` runs only a template's own golden cases, so the skills check user slot
  values with `template.render` and `dialect.lint` only, and say so in their report.
- Platform (non-DuckDB) templates cannot be tested locally yet (`template.test` returns
  `not_implemented`), so the pipeline skill stops before deploying on Databricks,
  Snowflake and Fabric.
- `emo` on the `PATH`, `@emolysis/mcp` and the standalone CLI package are not yet
  available; the shim has no publish workflow here.
- The GitHub Action is a preview: its guard step fails until the CLI is released; no `v0`
  tag yet.
- The shim's Windows path (`PATHEXT`, `.cmd` through `cmd.exe`) runs only in the CI
  Windows job, not locally.
- No one-click install links for Cursor yet.
- No skill evals (`claude plugin eval`) yet.

## Done

- 2026-11-10: README, `AGENTS.md` and `docs/development.md` say Emolysis is in public
  beta; `emo` on the `PATH` stays marked not yet available; the README no longer says the
  server works without an account (#4).
- 2026-10-24: the dashboard skill publishes and revokes by the engine's params:
  `dashboard.publish` does a dry run first, `dashboard.revoke` joins the command list (#3).
- 2026-10-23: a draft pull request runs its checks when it is marked ready (#2).
- 2026-10-20: CI minute saving: cancels superseded runs, skips drafts, ignores docs-only
  paths; one review per pull request (#2).
- 2026-10-18: present-tense positioning in the README and `AGENTS.md`; every data command
  needs an account (#1).
- 2026-10-13: `rate_limited` joins the shared error codes in the skills, the Cursor rule,
  the spec and the architecture doc.

- 2026-10-12: review fixes: preview guard and emolysis-checks inputs for the action;
  skill params for `dialect.lint` and `template.test` match the engine; unreleased
  install commands marked not yet available; plugin validation enforced in CI.
- 2026-10-12: scaffold: marketplace, plugin with five skills, Cursor rule and MCP config,
  Codex config, `@emolysis/mcp` shim with tests, preview action, CI and docs.
