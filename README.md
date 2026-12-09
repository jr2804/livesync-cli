# livesync-cli

<!-- BANNER: 21:9 hero image, centered, width=100% -->

![Release workflow](https://img.shields.io/github/actions/workflow/status/jr2804/livesync-cli/release.yml)
[![npm](https://img.shields.io/npm/v/@jr2804/livesync-cli)](https://www.npmjs.com/package/@jr2804/livesync-cli)
[![License: MIT](https://img.shields.io/github/license/jr2804/livesync-cli)](LICENSE)
[![Node](https://img.shields.io/node/v/@jr2804/livesync-cli)](package.json)

`livesync-cli` is the npm-published packaging of the official Self-hosted LiveSync CLI
from [vrtmrz/obsidian-livesync](https://github.com/vrtmrz/obsidian-livesync/tree/main/src/apps/cli),
for people who sync Obsidian vaults through CouchDB from a terminal, a script, or a
headless host without running Obsidian. Instead of cloning the upstream repository and
assembling its Vite build, SEA bundle, and native-module stubs yourself, you install
one published package with `npx` and run the identical command surface upstream ships.

- **No Obsidian, no Docker** — headless operation via `npx @jr2804/livesync-cli` or a
  global install; the Docker image upstream provides is not required.
- **Pinned to an upstream release** — the wrapper version `<upstream-tag>.N` (currently
  `1.0.54-cli.1`) tracks the upstream `*-cli` tag it was built from, so the binary you
  run matches a known upstream release.
- **One runtime requirement** — Node.js `>=22.22` (`engines` in `package.json`);
  consumers of the published package need nothing else installed.
- **Complete command surface** — 31 commands (`VALID_COMMANDS` in
  `upstream/src/apps/cli/commands/types.ts`): daemon/sync/mirror, file operations,
  remote management, P2P, and recovery commands such as `journal-skip`, `rebuild`,
  and `fetch`.
- **Pure packaging layer** — no upstream code is modified (`AGENTS.md` rule 8); fixes
  land upstream and arrive here as a submodule bump.

```bash
$ echo "Hello LiveSync" | npx @jr2804/livesync-cli ./my-db put notes/hello.md
[Command] put stdin -> notes/hello.md
$ npx @jr2804/livesync-cli ./my-db cat notes/hello.md
Hello LiveSync
```

## Contents

- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Commands](#commands)
- [Resolving conflicts](#resolving-conflicts)
- [Troubleshooting](#troubleshooting)
- [How it works](#how-it-works)
- [License, contributing, and support](#license-contributing-and-support)

## Quick start

1. Run it without installing, or install globally:

   ```bash
   npx @jr2804/livesync-cli --help
   # or
   npm install -g @jr2804/livesync-cli
   ```

2. Create a database directory and a default settings file in it:

   ```bash
   mkdir -p ./my-db/.livesync
   livesync-cli init-settings ./my-db/.livesync/settings.json
   ```

3. Edit `./my-db/.livesync/settings.json`: set `couchDB_URI`, `couchDB_USER`,
   `couchDB_PASSWORD`, and `couchDB_DBNAME` for your CouchDB server, and set
   `isConfigured` to `true` (see [Configuration](#configuration)). Local file commands
   such as `put`/`cat` work against the local database even before a server is
   reachable; `sync`, `daemon`, `mirror`, `rebuild`, and `fetch` require the
   configured connection.

4. Write a note into the local database and read it back:

   ```bash
   echo "Hello LiveSync" | livesync-cli ./my-db put notes/hello.md
   livesync-cli ./my-db cat notes/hello.md   # prints: Hello LiveSync
   ```

5. Sync with CouchDB — one cycle, or continuously in the background:

   ```bash
   livesync-cli ./my-db sync
   livesync-cli ./my-db daemon --vault /path/to/vault
   ```

## Prerequisites

- **Node.js `>=22.22`** — declared in `engines` in `package.json`. Nothing else is
  required to run the published package.
- **A CouchDB server** — only for anything that talks to a remote: `sync`, `daemon`,
  `fetch`, `rebuild`, and remote-management commands. You need its URL, username,
  password, and database name for the settings file.
- **A database directory** — the first argument is the local database directory
  holding PouchDB data and `.livesync/settings.json`; it is distinct from the vault
  directory (see `--vault` below). Create the directory before the first `sync` or
  `daemon` run if it does not exist.

## Configuration

Configuration lives in a JSON settings file, by default
`<database-path>/.livesync/settings.json`. Create it with `init-settings` (defaults
have empty CouchDB fields and `isConfigured: false`), or apply a setup URI from
Obsidian with `setup <setupURI>`. Relative-path arguments are resolved from the
working directory, so pass absolute paths for databases and vaults in scripts.

| Setting | Meaning |
| ------- | ------- |
| `couchDB_URI` | CouchDB server URL, e.g. `http://your-couchdb:5984` |
| `couchDB_USER` / `couchDB_PASSWORD` | CouchDB credentials |
| `couchDB_DBNAME` | CouchDB database name |
| `isConfigured` | Must be `true`; `mirror`, `daemon`, `rebuild`, and `fetch` refuse to run otherwise |
| `encrypt` | Whether end-to-end encryption is enabled for the vault |
| `passphrase` | Encryption passphrase; `""` if encryption is disabled |
| `usePathObfuscation` | `true` if the vault uses path obfuscation (requires a passphrase) |

### Options

Options can appear before or after the database path (`parseArgs` in `upstream/src/apps/cli/main.ts`):

| Option | Meaning |
| ------ | ------- |
| `--vault <path>`, `-V` | Vault dir for `daemon`/`mirror`/`rebuild`/`fetch`/`resolve`; defaults to database path. `mirror` positional arg wins. |
| `--settings <path>`, `-s` | Use a custom settings file instead of `<database-path>/.livesync/settings.json` |
| `--interval <N>`, `-i` | Daemon only: poll CouchDB every `N` seconds instead of using the `_changes` feed |
| `--verbose`, `-v` | Show detailed LiveSync log output |
| `--debug`, `-d` | Debug output; also enables verbose logging |
| `--force`, `-f` | Required for `rebuild` and `fetch`, because they replace databases |
| `--write-settings` | Write setting changes made by the command back to the settings file |
| `--include-db-like-dirs` | Include user directories whose names resemble database directories |
| `--compat-remote-admin-exit-zero` | Preserve the former zero exit code when remote-administration verification fails |

### Environment variables

Configuration is the settings file plus the flags above. The only runtime environment
variable read by the CLI sources is `LIVESYNC_P2P_STATS_JSONL`: when set, `p2p-sync`
appends one JSON line of peer-connection metrics per connection to that path
(`upstream/src/apps/cli/commands/p2p.ts`).

## Commands

Every command takes the database path first:
`livesync-cli <database-path> [options] <command> [command-args]`. Descriptions below
match `--help` output. With no command, the CLI defaults to `daemon`.

### Sync and recovery

| Command | Description |
| ------- | ----------- |
| `daemon` | (default) Run mirror scan then continuously sync CouchDB ↔ local filesystem |
| `sync` | Run one replication cycle and exit |
| `mirror [vault-path]` | Mirror database contents to the local file system |
| `journal-skip <journal-key>` | Retry replication, skip only the matching stopped Journal, and resume |
| `rebuild` | Rebuild local and remote databases from the selected Vault (requires `--force`) |
| `fetch` | Replace the local database with remote state and reflect it to the Vault (requires `--force`) |

### File operations

| Command | Description |
| ------- | ----------- |
| `ls [prefix]` | List DB files as path, size, mtime, revision |
| `cat <src>` | Read file from local database and write to stdout |
| `cat-rev <src> <rev>` | Read file at a specific revision and write to stdout |
| `put <dst>` | Read UTF-8 content from stdin and write to local database path |
| `push <src> <dst>` | Push local file `<src>` into local database path `<dst>` |
| `pull <src> <dst>` | Pull file `<src>` from local database into local file `<dst>` |
| `pull-rev <src> <dst> <rev>` | Pull file `<src>` at a specific revision into local file `<dst>` |
| `rm <path>` | Mark a file as deleted in the local database |
| `info <path>` | Show detailed metadata for a file (ID, revision, conflicts, chunks) |
| `resolve <path> <rev>` | Resolve conflicts by keeping `<rev>` and deleting others |

### Remote management

| Command | Description |
| ------- | ----------- |
| `remote-add <name> <connstr>` | Add a remote configuration from a connection string |
| `remote-rm <remote-id>` | Remove a remote configuration by ID |
| `remote-ls` | List stored remote configurations |
| `remote-export <remote-id>` | Export a remote connection string by ID |
| `remote-set <remote-id> <connstr>` | Replace a stored remote connection string by ID |
| `remote-activate <remote-id>` | Activate a stored remote configuration by ID |
| `mark-resolved [remote-id]` | Resolve remote synchronisation status |
| `unlock-remote [remote-id]` | Unlock the remote database |
| `lock-remote [remote-id]` | Lock the remote database |
| `remote-status [remote-id]` | Show remote database status |

### P2P

| Command | Description |
| ------- | ----------- |
| `p2p-peers <timeout>` | Show discovered peers as peer-id and peer-name |
| `p2p-sync <peer> <timeout>` | Sync with the specified peer-id or peer-name |
| `p2p-host` | Start P2P host mode and wait until interrupted |

### Setup

| Command | Description |
| ------- | ----------- |
| `init-settings [path]` | Create a default settings file (no database path required) |
| `setup <setupURI>` | Apply a setup URI to the settings file |

## Resolving conflicts

When the same file diverges, keep exactly one revision — the CLI never guesses for you:

1. Inspect the file: `livesync-cli <db> info <path>` prints metadata and, when
   conflicts exist, `conflictCandidates` — full revision IDs, with `deleted: true`
   for a logical deletion.
2. Read each candidate before choosing: `cat-rev <path> <rev>` writes a revision to
   stdout; `pull-rev <path> <dst> <rev>` writes it to a local file.
3. Keep one revision: `resolve <path> <rev>` deletes the others. Add `--vault <path>`
   when the database directory differs from the vault.
4. Verify the outcome: `resolve` exits `0` only when the kept revision is the sole
   remaining one. If the vault write fails it still exits `0` — re-run `mirror` to
   retry updating the file, then re-check with `info`.

A case-only rename (`Plan.md` → `plan.md`) with case-insensitive document IDs produces
a conflict rather than a rename: both spellings are kept, and the steps above decide
which survives.

## Troubleshooting

- **`LiveSync is not configured`** — `mirror`, `daemon`, `rebuild`, and `fetch` need
  `isConfigured: true` plus the `couchDB_*` settings in [Configuration](#configuration).
- **Decryption errors on every read** — the `encrypt`/`passphrase` combination does
  not match the vault: with `encrypt: true` a wrong passphrase fails all reads, and a
  passphrase set while `encrypt: false` can still trigger encryption transforms.
- **0-byte files after daemon/mirror** — path obfuscation mismatch: check
  `usePathObfuscation` and the passphrase against the vault's actual settings.
- **Interrupted `fetch`/`rebuild`** — the CLI leaves a record at
  `<database-path>/.livesync/reconstruction.json` and ordinary sync/mutating commands
  stop while it is pending. Retry the *same* command with `--force` and the same
  paths; do not delete the record.
- **`sync` stops at a Journal** — retry with `--debug` to see the Journal key, then
  `journal-skip <journal-key>` to skip that exact stuck Journal and resume
  replication. For `rebuild`, confirm the vault is the authoritative copy before
  retrying, since it replaces remote state too.
- **Database directory not initialized** — create the directory first; the first
  `sync` or `daemon` run creates the PouchDB database inside it.

## How it works

This repository is a packaging layer over the upstream CLI in
[vrtmrz/obsidian-livesync](https://github.com/vrtmrz/obsidian-livesync), pinned as the
`upstream/` submodule at a `*-cli` tag. The build (`scripts/build.mjs`) installs and
Vite-builds `upstream/src/apps/cli`, copies the bundled `dist/*.cjs` output in,
re-bundles it into a single SEA file with esbuild (aliasing the native `leveldown` to
pure-JS `memdown`), and injects it into a Node binary. `chokidar` and `werift` stay
external runtime dependencies; everything else is bundled into `dist/*.cjs`, and
`bin/livesync-cli.cjs` is the published entry point.

Versions track upstream: the wrapper version is `<upstream-tag>.N`, where `N` counts
wrapper-only releases of that tag (for example upstream `1.0.54-cli` → wrapper
`1.0.54-cli.1`, git tag `v1.0.54-cli`). Pushing a `v*-cli` tag runs
`.github/workflows/release.yml`, which builds and publishes to npm via Trusted
Publishing (OIDC) — no npm token is stored in this repository. For upstream behaviour
beyond packaging, see the [upstream CLI README](https://github.com/vrtmrz/obsidian-livesync/blob/main/src/apps/cli/README.md).

## License, contributing, and support

MIT — see [LICENSE](LICENSE). The upstream CLI is licensed under MIT by
[vrtmrz](https://github.com/vrtmrz).

Issues and pull requests are welcome on [GitHub](https://github.com/jr2804/livesync-cli):
report bugs in the issues tracker, and open a pull request against `main` for changes.
Upstream LiveSync bugs belong in the
[upstream repository](https://github.com/vrtmrz/obsidian-livesync/issues); fixes there
land here as a submodule bump.
