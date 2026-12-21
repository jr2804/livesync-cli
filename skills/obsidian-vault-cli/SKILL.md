---
name: obsidian-vault-cli
description: Use when reading, writing, listing, or managing files in an Obsidian vault synced by Self-hosted LiveSync via CouchDB. Uses the @jr2804/livesync-cli npm package.
version: 3.5.0
author: Jan Reimes
license: MIT
metadata:
  hermes:
    tags: [obsidian, livesync, vault, couchdb, cli]
    related_skills: [vaultwarden]
---

# obsidian-vault-cli

Interact with an Obsidian vault synced via [Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) and CouchDB using the `@jr2804/livesync-cli` CLI.

## When to Use

- List files in the vault
- Read a note's content
- Write or update a note
- Delete a note
- Push/pull files between local filesystem and the vault database
- Run a one-shot sync or continuous daemon
- Check file metadata (revisions, conflicts, chunks)

## Connect & Sync

### 1. Install

```bash
# Run directly (no install)
npx @jr2804/livesync-cli <database-path> <command>

# Or install globally
npm install -g @jr2804/livesync-cli
livesync-cli <database-path> <command>
```

### 2. Configure CouchDB connection

Create a settings file:

```bash
livesync-cli init-settings ./my-vault/.livesync/settings.json
```

Edit `<db-path>/.livesync/settings.json` with your CouchDB credentials:

```json
{
  "couchDB_URI": "http://your-couchdb:5984",
  "couchDB_USER": "your-username",
  "couchDB_PASSWORD": "your-password",
  "couchDB_DBNAME": "your-database-name",
  "isConfigured": true,
  "encrypt": false,
  "passphrase": ""
}
```

| Setting | Description |
|---------|-------------|
| `couchDB_URI` | CouchDB server URL |
| `couchDB_USER` | CouchDB username |
| `couchDB_PASSWORD` | CouchDB password |
| `couchDB_DBNAME` | CouchDB database name |
| `encrypt` | `true` if E2E encryption is enabled, `false` otherwise |
| `passphrase` | E2E passphrase. `""` if encryption is disabled |
| `isConfigured` | Must be `true` for the CLI to operate |
| `usePathObfuscation` | `true` if vault uses path obfuscation (requires passphrase) |

### 3. Sync

```bash
# One-shot sync
livesync-cli ./my-vault sync

# Continuous daemon (watches for changes)
livesync-cli ./my-vault daemon --vault /path/to/vault

# Daemon with polling interval
livesync-cli ./my-vault daemon --interval 30 --vault /path/to/vault

# Mirror database to local filesystem
livesync-cli ./my-vault mirror --vault /path/to/vault
```

## Command Reference

### File Operations

| Command | Description | Example |
|---------|-------------|---------|
| `ls [prefix]` | List files | `livesync-cli ./db ls "Daily Notes/"` |
| `cat <path>` | Read file to stdout | `livesync-cli ./db cat "notes/hello.md"` |
| `put <dst>` | Write stdin to database | `echo "content" \| livesync-cli ./db put "notes/hello.md"` |
| `push <src> <dst>` | Push local file into database | `livesync-cli ./db push ./file.md "vault/file.md"` |
| `pull <src> <dst>` | Pull database file to local | `livesync-cli ./db pull "vault/file.md" ./out.md` |
| `pull-rev <src> <dst> <rev>` | Pull specific revision | `livesync-cli ./db pull-rev "f.md" ./old.md 3-abcdef` |
| `cat-rev <src> <rev>` | Read file at specific revision | `livesync-cli ./db cat-rev "notes/hello.md" 3-abcdef` |
| `rm <path>` | Delete a file | `livesync-cli ./db rm "notes/old.md"` |
| `info <path>` | Show file metadata, plus `conflictCandidates` when the file has conflicts | `livesync-cli ./db info "notes/hello.md"` |
| `resolve <path> <rev>` | Resolve conflicts by keeping `<rev>`; add `--vault` when the DB dir differs from the Vault | `livesync-cli ./db resolve "f.md" 3-abcdef` |

### Sync & Daemon

| Command | Description | Example |
|---------|-------------|---------|
| `sync` | One replication cycle | `livesync-cli ./db sync` |
| `daemon` | Continuous sync (default) | `livesync-cli ./db daemon --vault /vault` |
| `daemon` / `mirror` `--ignore-offline-deletion-limit` | Allow the start-up scan to record every missing Vault file as deleted for this invocation only (default limit: at most 10, or a tenth of tracked files when more). Use only after checking the Vault folder and missing paths (`--verbose` logs each) | `livesync-cli ./db --vault /vault --ignore-offline-deletion-limit mirror` |
| `daemon --interval <N>` | Polling mode | `livesync-cli ./db daemon --interval 30` |
| `mirror` | Mirror DB ↔ filesystem | `livesync-cli ./db mirror --vault /vault` |
| `journal-skip <journal-key>` | Skip a stuck Object Storage Journal and resume replication | `livesync-cli ./db journal-skip 7-docs.jsonl.gz` |
| `journal-rescan <send\|receive>` | Check for missed Object Storage Journal changes while keeping local transfer history. `send` receives normally first, then sends revisions absent from both histories; `receive` lists all retained remote Journals and receives only unprocessed ones (respecting explicit skips, sending nothing). Can take time on a large database or bucket; does not scan or write Vault files | `livesync-cli ./db --vault /vault journal-rescan send` |
| `journal-reset <send\|receive\|both> --force` | Clear local Object Storage Journal transfer records for the next sync (no transfer happens; remote objects untouched; cannot restore Journals no longer available). `send` clears the local send position/sent revisions and names, `receive` clears received revisions/names and the previous listing time, `both` clears the entire checkpoint including the Journal epoch | `livesync-cli ./db --vault /vault journal-reset receive --force` |
| `rebuild --force` | Rebuild local + remote databases from the Vault | `livesync-cli ./db rebuild --force --vault /vault` |
| `fetch --force` | Replace the local database with remote state, then reflect it to the Vault | `livesync-cli ./db fetch --force --vault /vault` |
| `fetch-fast --force [--delete-remote-deleted]` | Replace the local database using Fast Fetch (CouchDB streams unless **Use Internal API** is enabled; other transports fall back to Standard Fetch), then reflect it to the Vault. By default a local file paired with a logical deletion is kept; `--delete-remote-deleted` (fetch-fast only) removes Vault files with a retained, conflict-free logical deletion — back up local edits first, it can remove files with newer unsynchronised changes. A missing database entry alone never authorises deletion | `livesync-cli ./db fetch-fast --force --vault /vault` |

### Remote Management

| Command | Description | Example |
|---------|-------------|---------|
| `remote-add <name> <connstr>` | Add remote CouchDB | `livesync-cli ./db remote-add my-remote "sls+https://..."` |
| `remote-ls` | List remotes | `livesync-cli ./db remote-ls` |
| `remote-activate <id>` | Activate remote | `livesync-cli ./db remote-activate remote-abc123` |
| `remote-status [id]` | Check remote status | `livesync-cli ./db remote-status remote-abc123` |
| `unlock-remote [id]` | Unlock remote DB | `livesync-cli ./db unlock-remote remote-abc123` |
| `lock-remote [id]` | Lock remote DB | `livesync-cli ./db lock-remote remote-abc123` |
| `remote-rm <id>` | Remove remote | `livesync-cli ./db remote-rm remote-abc123` |
| `remote-export <id>` | Export remote connection string | `livesync-cli ./db remote-export remote-abc123` |
| `remote-set <id> <connstr>` | Replace remote connection string | `livesync-cli ./db remote-set remote-abc123 "sls+https://..."` |
| `mark-resolved [id]` | Resolve sync status | `livesync-cli ./db mark-resolved remote-abc123` |

### P2P

| Command | Description | Example |
|---------|-------------|---------|
| `p2p-peers <timeout>` | Discover peers | `livesync-cli ./db p2p-peers 5` |
| `p2p-sync <peer> <timeout>` | Sync with peer | `livesync-cli ./db p2p-sync my-peer 15` |
| `p2p-host` | Host mode | `livesync-cli ./db p2p-host` |

### Setup

| Command | Description | Example |
|---------|-------------|---------|
| `init-settings [path]` | Create default settings | `livesync-cli init-settings ./settings.json` |
| `setup <setupURI>` | Apply setup URI | `livesync-cli ./db setup "obsidian://setuplivesync?..."` |

## Our Vault

Vault path, CouchDB URL, database name, and credentials are stored in Vaultwarden (openclaw vault, entry "CouchDB Jan"). The vault has no E2E encryption.

## Common Pitfalls

1. **Missing `isConfigured: true`** — the CLI refuses to operate without this setting.
2. **Wrong `encrypt`/`passphrase` combination** — if `encrypt: true` but passphrase is wrong, all reads fail with
   decryption errors. If `encrypt: false` but a passphrase is set, the CLI may still try encryption transforms.
3. **Path obfuscation mismatch** — if the vault uses path obfuscation but `usePathObfuscation` is not set, the daemon reports success but writes 0-byte files.
4. **Database directory not initialized** — the first `sync` or `daemon` run creates the PouchDB database. If the directory doesn't exist, create it first.
5. **CouchDB URL not reachable** — the default `.env` URL may only resolve inside the Docker network. Use the external URL when connecting from outside.
6. **Interrupted `fetch` / `fetch-fast` / `rebuild`** — leaves a record in `<db-path>/.livesync/reconstruction.json`, and ordinary
   sync/mutating commands stop while it is pending. Retry the *same* command with `--force` and the same paths; do
   not delete the record. For an interrupted `fetch-fast`, repeat `fetch-fast --force`; only repeat
   `--delete-remote-deleted` if the remaining deletions should still be applied — files already removed stay removed.
7. **`sync` stops at a Journal** — retry with `--debug` to see the Journal key, then `journal-skip <journal-key>` to skip that exact stuck Journal and resume.
8. **Missed Object Storage Journal changes** — `journal-rescan send|receive` checks for missed changes while keeping
   transfer history (use the same `--vault` path as `sync` so the CLI opens the same local history; run one CLI
   process at a time per database). `journal-reset <send|receive|both> --force` clears local Journal history for the
   next sync instead — it transfers nothing and leaves remote objects untouched.
9. **`fetch-fast` deletions** — by default, local files paired with a logical deletion are kept. Only
   `--delete-remote-deleted` applies them, and it can remove files with newer unsynchronised changes — back up first.
   Each `fetch-fast` invocation downloads from the beginning; retries within one streaming transfer can resume from
   its last saved checkpoint.
10. **Many Vault files missing at start-up** — `daemon` and `mirror` scan the Vault against the local database on
    start. If more files are missing than the limit (at most 10, or a tenth of tracked files when more), the scan
    stops and exits `1` without recording anything; the notice names the first ten paths, and `--verbose` logs every
    path (`Offline deletion not recorded: <path>`). Bring back files missing by mistake, or run the command once with
    `--ignore-offline-deletion-limit` if the deletions were intentional. The option applies to that invocation only,
    is never saved to settings, and must not be put in service units or unattended scripts.

## Tips

- The `--vault` / `-V` flag separates the PouchDB database directory from the actual `.md` vault directory.
- The `--verbose` flag shows detailed LiveSync log output for debugging.
- The `--settings` / `-s` flag lets you specify a custom settings file path.
- Place a `.livesync/ignore` file in the vault root to exclude files from sync (supports `.gitignore`-style patterns).
- The daemon responds to `SIGTERM` / `SIGINT` for graceful shutdown.
- `--vault` / `-V` also selects the Vault path for Journal commands (`journal-rescan` / `journal-reset`) so the CLI
  opens the same local history as `sync`. `--force` confirms database replacement for `rebuild`, `fetch`, and
  `fetch-fast`, clears local history for `journal-reset` (rejected on `journal-rescan`), or overwrites an existing
  file for `init-settings`. `--delete-remote-deleted` is valid only with `fetch-fast`;
  `--ignore-offline-deletion-limit` is valid only with `daemon` and `mirror`.
- Conflict workflow: `info <path>` lists the conflict candidates (full revision IDs, `deleted: true` for a
  logical deletion), `cat-rev` / `pull-rev` inspects a candidate, `resolve <path> <rev>` keeps one. `resolve`
  exits 0 only when the kept revision is the sole remaining one; if the Vault write fails it still exits 0 —
  rerun `mirror` to retry the file update.
- Case-only renames (`Plan.md` → `plan.md`) with case-insensitive document IDs produce a conflict rather than a
  rename: both spellings are kept, and `info` / `resolve` decide which one survives.

## Verification Checklist

- [ ] `npx @jr2804/livesync-cli --help` shows the full command list
- [ ] Settings file exists at `<db-path>/.livesync/settings.json`
- [ ] `couchDB_URI`, `couchDB_USER`, `couchDB_PASSWORD`, `couchDB_DBNAME` are set
- [ ] `isConfigured` is `true`
- [ ] `encrypt` and `passphrase` match the vault's actual encryption state
- [ ] `ls` returns expected files
- [ ] `cat <path>` returns expected content
