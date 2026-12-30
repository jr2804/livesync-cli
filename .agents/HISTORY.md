# AGENTS.md — HISTORY

State file. The one file that may reference the past — sparingly. Read when
relevant to the current task; long-term memory for decisions, not a log.
Routine history lives in git; only record what is costly to rediscover.

## Format

| Date | Decision | Rationale | Git ref |
| ---- | -------- | --------- | ------- |
| YYYY-MM-DD | [description] | [why] | [commit hash/tag] |

## Record

- High-level architectural decisions and breaking changes.
- Dependency, tooling, and platform choices — including the alternative that lost.
- False turns and rejected approaches, with the reason.
- Completion of an implementation plan (link to its archive below).

| Date | Decision | Rationale | Git ref |
| ---- | -------- | --------- | ------- |
| 2026-11-20 | Upstream bumped to `1.0.51-cli`; wrapper version `1.0.51-cli.1` | 19 upstream CLI versions behind; new commands `journal-skip`, `rebuild`, `fetch` | 96060c1, tag `v1.0.51-cli` |
| 2026-11-20 | Runtime deps pinned to upstream 1.0.51 (`chokidar` 6, `minimatch` 11, `octagonal-wheels` 0.1.56, `werift` 0.24.4) | `chokidar` and `werift` resolve at runtime, `minimatch` and `octagonal-wheels` are bundled — a stale pin silently ships older code | 96060c1 |
| 2026-11-20 | `npm test` repointed from `bin/livesync-cli.js` to `bin/livesync-cli.cjs` | The generated launcher is CJS but the package is `"type": "module"`, so the test script always crashed | 96060c1 |
| 2026-11-20 | npm publish of `1.0.51-cli.1` initially blocked — `NPM_TOKEN` revoked/expired | The registry rejected the token (HTTP 404 on the package `PUT`, 401 on `GET /-/whoami`). Publishing moved to Trusted Publishing rather than rotating the token, since minting one needs the npm license key | tag `v1.0.51-cli` |
| 2026-11-20 | Release workflow switched to npm Trusted Publishing (OIDC); `NPM_TOKEN` secret and `node-version: "22"` removed | Token expiry is a recurring blocker and minting a replacement needs the npm license key. OIDC needs npm CLI ≥ 11.5.1 — Node 22 ships npm 10.9.9, Node 26 ships 11.20.0 | 866f6be |
| 2026-11-29 | Publish passes `--tag latest` explicitly | Every `-cli` version is a semver prerelease; npm 11+ throws "You must specify a tag using --tag when publishing a prerelease version" before any registry request. npm 10.9.9 had no such check, so the bump to Node 26 surfaced it | 76d289d |
| 2026-11-29 | Actions bumped to `checkout@v7`, `setup-node@v7`, `action-gh-release@v3` | v4/v2 run on node20 and emit a deprecation warning; the v5+ majors run on node24. setup-node v7 also drops the dummy `NODE_AUTH_TOKEN` it used to inject into the environment | 76d289d |
| 2026-11-29 | `1.0.51-cli.1` published to npm via Trusted Publishing | Provenance statement signed from GitHub Actions; `latest` now points at it. A dispatched run executes the workflow file at the dispatched ref, so the tag had to be moved onto the commit carrying the workflow fix | tag `v1.0.51-cli` |
| 2026-11-29 | Upstream bumped to `1.0.52-cli`; wrapper version `1.0.52-cli.1` | Upstream added a dedicated `fetch` error for remote data in an unsupported E2EE format; CLI command surface unchanged, so no doc updates were needed | tag `v1.0.52-cli` |
| 2026-11-29 | `octagonal-wheels` pinned to 0.1.57, matching upstream 1.0.52 | Bundled into `dist/` at build time from this repo's `node_modules` — a stale pin silently ships older code. Upstream also moved to `@vrtmrz/livesync-commonlib` 0.7.0, which is bundled from the upstream checkout and needs no pin here | tag `v1.0.52-cli` |
| 2026-11-29 | Release workflow now also triggers on `v*-cli.*` | The `v*-cli` glob requires the tag to end in `-cli`, so a wrapper-only release tag such as `v1.0.32-cli.1` never started the workflow and had to be published by hand-dispatch. `v1.0.32-cli.1` was in fact published that way | 92d1a19 |
| 2026-11-29 | Upstream bumps are automated by a scheduled task (every 3 days) in T3 Code | The `upstream/` submodule is a shallow clone with an incomplete tag list and upstream tags each commit twice (`X` and `X-cli`), so the detection compares **commit SHAs** against `git ls-remote` rather than `git describe` or the local tag list. A new upstream tag therefore bumps, rebuilds, and publishes with no human in the loop | task `scheduled-task:99c20cc5-03a9-4626-ba6f-7ad2b596b1e4` |
| 2026-12-02 | Upstream bumped to `1.0.53-cli`; wrapper version `1.0.53-cli.1` | Upstream extracted `info` and `resolve` into their own modules and added conflict-candidate reporting. The CLI command surface is unchanged, so `skills/obsidian-vault-cli/SKILL.md` needed only the new `info`/`resolve` behaviour notes | tag `v1.0.53-cli` |
| 2026-12-02 | No dependency-pin change — upstream's CLI dependency set is identical at 1.0.53 | Only `@vrtmrz/livesync-commonlib` moved (0.7.0 → 0.8.1), and that is bundled from the upstream checkout, so no pin belongs here | tag `v1.0.53-cli` |
| 2026-12-09 | Upstream bumped to `1.0.54-cli`; wrapper version `1.0.54-cli.1` | CLI source and command surface unchanged — only Obsidian-side fixes/improvements and localisation landed upstream. `@vrtmrz/livesync-commonlib` moved (0.8.1 → 0.9.1), bundled from the upstream checkout, so no pin belongs here | tag `v1.0.54-cli` |
| 2026-12-09 | `minimatch` pin updated to `^11.0.10`, matching upstream 1.0.54 | Bundled into `dist/` at build time from this repo's `node_modules` — a stale pin silently ships older code | tag `v1.0.54-cli` |
| 2026-12-10 | Release workflow gained a `[skip release]` guard | Tag pushes do not reliably carry `head_commit`, so a preliminary job reads the tagged commit's message (`git log -1 --format=%B HEAD`) after checkout; `workflow_dispatch` always runs (canonical bypass) | 258c3ab |
| 2026-12-14 | Upstream bumped to `1.0.56-cli`; wrapper version `1.0.56-cli.1` | Upstream added `fetch-fast` (with fetch-fast-only `--delete-remote-deleted`), `journal-rescan <send\|receive>`, and `journal-reset <send\|receive\|both> --force` (Object Storage Journal maintenance); 1.0.55 was internal-only. `skills/obsidian-vault-cli/SKILL.md` updated (v3.3.0 → v3.4.0) with the new commands, flags, and pitfalls | tag `v1.0.56-cli` |
| 2026-12-14 | No dependency-pin change — upstream's CLI dependency set is identical at 1.0.56 | Only `@vrtmrz/livesync-commonlib` moved (0.9.1 → 0.10.1), bundled from the upstream checkout, so no pin belongs here | tag `v1.0.56-cli` |
| 2026-12-21 | Upstream bumped to `1.0.57-cli`; wrapper version `1.0.57-cli.1` | Upstream added `--ignore-offline-deletion-limit` for `daemon`/`mirror` and a start-up missing-file deletion limit; no CLI commands added/removed/renamed. `skills/obsidian-vault-cli/SKILL.md` updated (v3.4.0 → v3.5.0) | tag `v1.0.57-cli` |
| 2026-12-21 | No dependency-pin change — upstream's CLI dependency set is identical at 1.0.57 | Only `@vrtmrz/livesync-commonlib` moved (0.10.1 → 0.11.0) and `@vrtmrz/value-store` (0.1.0 → 0.2.0), bundled from the upstream checkout, so no pin belongs here | tag `v1.0.57-cli` |
| 2026-12-21 | Local build workaround for rolldown ≥1.1.6 on the task host (no AVX) | Upstream 1.0.57 locks vite 8.1.7 → rolldown 1.1.7, whose native binding dies with SIGILL here; a local-only upstream `node_modules` override to vite 8.1.6 / rolldown 1.1.5 builds and verifies fine, and GitHub's release runner builds with the locked 1.1.7 | tag `v1.0.57-cli` |
| 2026-12-24 | Upstream bumped to `1.0.58-cli`; wrapper version `1.0.58-cli.1` | Upstream CLI saves only changed key-value pairs and queue entries (importing `keyvalue-db.json` into `keyvalue-db.sqlite` and renaming the original on first vault open) and defers replication snapshot restoration after an interrupted fetch/rebuild; no CLI commands added/removed/renamed, so `skills/obsidian-vault-cli/SKILL.md` was left untouched | tag `v1.0.58-cli` |
| 2026-12-24 | No dependency-pin change — upstream's CLI dependency set is identical at 1.0.58 | Only `@vrtmrz/livesync-commonlib` (0.11.0 → 0.12.0) and `@vrtmrz/value-store` (0.2.0 → 0.2.1) moved, both bundled from the upstream checkout, so no pin belongs here | tag `v1.0.58-cli` |
| 2026-12-30 | Upstream bumped to `1.0.59-cli`; wrapper version `1.0.59-cli.1` | Upstream changes are Obsidian-side (status bar/replication status rendering, conflict resolution, `ModuleLog`, compromised chunks); CLI source and command surface unchanged, so `skills/obsidian-vault-cli/SKILL.md` was left untouched | tag `v1.0.59-cli` |
| 2026-12-30 | No dependency-pin change — upstream's CLI dependency set is identical at 1.0.59 | Only `@vrtmrz/livesync-commonlib` moved (0.12.0 → 0.13.0), bundled from the upstream checkout, so no pin belongs here | tag `v1.0.59-cli` |

## Do not record

- Routine commits, refactor logs, session activity, release notes.
- Anything obvious from git, the code, or current AGENTS.md/state files.

## Guidance

- Keep entries brief — enough to reconstruct the reasoning.
- Link to the relevant commits or tags.
- If this file grows large, move older entries to `.agents/history/` and keep
  a pointer here.
- Completed implementation plans are archived as single files at
  `.agents/history/<YYYY-MM-DD-plan-name>.md` and linked from the decision
  entry they belong to. The trigger to archive is **plan completion**, not
  file growth — see **Archive a plan** below.

## Archive a plan

When a plan's work is complete — the point to do this is when the
implementation lands, not at the planning stage:

1. Consolidate `.agents/plans/<YYYY-MM-DD>-<feature-name>/` into a single
   file `.agents/history/<YYYY-MM-DD-plan-name>.md` (use the plan directory's
   date prefix, e.g. `2026-07-14-api-migration.md`).
2. Delete the plan directory.
3. Add an entry to `.agents/HISTORY.md` referencing the archive and its
   commit.

If the date prefix on the plan directory is missing or wrong, use the date
work started — record it in the archive filename exactly as-is.
