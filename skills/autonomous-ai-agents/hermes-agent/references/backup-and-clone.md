# Backup, Clone, and Migrate a Hermes Install

Three tiers; start at the cheapest and only hand-build a tarball when a lower tier cannot deliver what the user asked for.

## 0. Check existing backups, then use the built-in

1. Resolve the active home from `${HERMES_HOME:-$HOME/.hermes}` and inspect known backup locations without opening credentials. Record candidate paths, modification times, and sizes. Report an existing archive as existing, not as proof it contains current state.
2. Run `hermes backup --help` and check free disk space. Use the installed command's actual options and exclusion policy; do not infer coverage from the word “full.” The built-in excludes the root core checkout and regenerable trees. Check whether profiles and secrets fall within the requested scope without printing their contents.
3. Create a timestamped output directory **outside** the source home with mode `0700`, then run the backup under `umask 077`. When supported by the installed help, use `hermes backup -o "$OUT/hermes-backup.zip" --keep 0` so a new backup does not prune older archives. Keep a checkpoint with source home, exact output path, start time, exit code, and pending verification. Do not restart services or change configuration merely to make a backup.
4. Record the core commit and check staged, unstaged, and untracked changes separately. The clean checkout can be re-cloned at that commit; otherwise preserve its modifications alongside the data backup. Host services and files outside the selected home require a separately authorized scope.
5. Verify the **new** archive itself: require successful command completion, a nonempty file, owner-only permissions, a recorded SHA-256, and a complete ZIP CRC/decompression test (`zipfile.ZipFile(path).testzip()` returning `None`). Check expected critical member names without printing file contents. If needed, extract only the snapshotted database into a private scratch directory for `PRAGMA integrity_check`; never import into the live Hermes home as a test.
6. Distinguish checks precisely: a matching stored SHA-256 proves byte identity to that checksum; listing TAR members proves headers/listability, not every payload; ZIP CRC checks prove archive integrity, not application recovery. Mark restore **NOT RUN** until an isolated restore has actually been exercised.
7. Report the exact path, size, coverage/exclusions, checks performed, and whether the copy is local-only or off-host. A same-disk backup does not protect against loss of that disk. If a worker is still creating the archive, keep status pending and resume verification on its completion; an older archive passing QC does not close the current backup request.

| Ask | Preferred approach | Coverage to verify |
|---|---|---|
| Back up the active Hermes state | Built-in `hermes backup` after checking installed help | Config, skills, memory, sessions, credentials, profiles; inspect actual exclusions |
| Transfer one profile | Check `hermes profile export --help` and import help before using their syntax | Requested profile only; not automatically other profiles, core modifications, or host services |
| Clone the whole installation | Built-in state backup plus core commit/local-change bundle and explicit host-service inventory | Supplement only missing requested scope; use a custom tarball only for a justified exclusion or transport requirement |

Use a long enough foreground timeout for compression, or a tracked background command with completion notification. Do not launch a duplicate backup because the first is merely slow; resume from its recorded handle and output path.

## 1. Measure before promising a size

```bash
du -h -d 1 ~/.hermes | sort -hr | head -n 25
du -sh ~/.hermes/hermes-agent/{.git,venv,node_modules} ~/.hermes/{cache,releases,installs,tools,profiles,skills}
```

Typical bulk in a long-lived install: `venv` (~1 GB), `node_modules` (~400 MB), `.git` (~500 MB), `cache`/`releases`/`installs` (~2 GB), `profiles/*/skills` (each profile re-copies the skill tree), `skills/.curator_backups`. None of it is needed to reproduce the system — it is rebuilt or re-cloned.

State the real number to the user instead of picking a transport first. A grown install is multi-GB; no chat platform accepts that as one file.

## 2. Capture the custom core changes as a patch, not as source

A git-installed Hermes is a checkout: local edits are usually a handful of files, so shipping `.git` (or the whole tree) is waste.

```bash
cd ~/.hermes/hermes-agent
git status --porcelain        # ' M' = tracked edit, '??' = new file
git rev-parse HEAD            # record the base commit
git diff --binary HEAD > ~/backup/core.patch  # staged + unstaged changes relative to the recorded commit
```

Local work is edits **plus** new files; a patch alone loses the new ones. Capture both:

```bash
git ls-files --others --exclude-standard > /tmp/untracked.txt
tar -czf ~/backup/core-untracked.tar.gz -T /tmp/untracked.txt    # run from the repo root
```

On the new host: `git clone` + `git checkout <base-commit>` + `git apply core.patch` + `tar -xzf core-untracked.tar.gz -C <repo>`.

## 3. Build the essentials tarball

```bash
mkdir -p ~/hermes-backup && cd ~/.hermes
tar --ignore-failed-read -czf ~/hermes-backup/hermes-clone-essentials.tar.gz \
  --exclude='.hermes/skills/.curator_backups' \
  --exclude='*/node_modules' --exclude='*/.venv' --exclude='*/venv' \
  --exclude='*/__pycache__' --exclude='*.pyc' \
  --exclude='.hermes/profiles/*/sessions' \
  --exclude='.hermes/profiles/*/skills' \
  --exclude='.hermes/profiles/*/hermes-agent' \
  -C /home/ubuntu \
  .hermes/config.yaml .hermes/profile.yaml .hermes/context_length_cache.yaml .hermes/.env \
  .hermes/memories .hermes/hooks .hermes/plugins .hermes/cron .hermes/scripts .hermes/skills \
  .hermes/profiles
```

Why these exclusions: sessions/profile-skill copies/curator backups/junk add gigabytes and are not needed to stand the system back up. `--ignore-failed-read` keeps a single unreadable file from aborting a long tar. Skip `.hermes/cache`, `releases`, `installs`, `hermes-agent/venv` and `hermes-agent/node_modules` outright — they regenerate.

Also write a plain `CARA-PASANG.txt` next to the archive with the rejoin/extract/venv/symlink steps; the recipient may be future-you on a fresh box.

## 4. Restore recipe (hand this to the user verbatim)

```bash
cat hermes-clone-essentials.tar.gz.part-* > hermes-clone-essentials.tar.gz
tar -xzf hermes-clone-essentials.tar.gz -C ~
cd ~/.hermes/hermes-agent && python3 -m venv venv && ./venv/bin/pip install -e .
mkdir -p ~/.local/bin && ln -sf ~/.hermes/hermes-agent/venv/bin/hermes ~/.local/bin/hermes
hermes --version && hermes profile list
```

The venv must be rebuilt on the target — it hardcodes the source interpreter path. `.env` travels with the archive (keys + bot token), so the restore is one step.

Tar members are relative (`.hermes/...`), but config **values** are absolute. A grown `config.yaml` pins `/home/<olduser>/...` for every MCP server `command` and script path (15 such lines is typical). Same home path on the target = extract and go; a different home needs one rewrite right after extraction:

```bash
sed -i 's|/home/<olduser>|/home/<newuser>|g' ~/.hermes/config.yaml
grep -c '/home/<newuser>' ~/.hermes/config.yaml     # expect the same count you started with
```

Check `.env` separately — it normally carries no absolute paths.

## 5. Shipping a file to a Telegram chat

**Hard cap: the Bot API rejects documents over 50 MB.** Photos 10 MB, video 50 MB. Do not offer to push a multi-GB archive through a bot; say the limit out loud and give the split or a file-host link.

Resolve the destination from the active conversation's authorized routing first, then the active profile's non-secret routing metadata. Read the bot token programmatically from `${HERMES_HOME:-$HOME/.hermes}/.env` without printing it or placing a token-bearing URL in command arguments or exception output. Use an HTTP client inside the process and sanitize network errors.

Call `getChat` for the explicit candidate and require `ok=true`; inspect its actual `type` and identifier. For sensitive application data, prefer an authorized private destination. An entry in `TELEGRAM_ALLOWED_USERS` establishes allowlist membership, not that the person is the requester. Never label it the user's personal account without independent evidence. `TELEGRAM_HOME_CHANNEL` and `TELEGRAM_ALERT_CHAT_ID` may point to a group: do not silently fall back there if private-target validation fails. Ask only when available evidence cannot resolve authorization; permission to choose a destination removes the preference question, not the destination validation.

Split locally if needed, then send each part using the validated destination and an in-process HTTP client (caption carries the rejoin command):

```bash
cd "$OUT"
split -b 45M -d hermes-clone-essentials.tar.gz hermes-clone-essentials.tar.gz.part-
sha256sum hermes-clone-essentials.tar.gz > SHA256.txt
```

For Python `requests`, load the token privately, then call `session.post(base + '/sendDocument', data={'chat_id': verified_chat_id, 'caption': caption}, files={'document': opened_file}, timeout=(15, 240))`. Do not print `base`, the request URL, or unsanitized exceptions. Validate and persist the response fields below before moving to the next part.

45 MB leaves headroom under the hosted Bot API upload ceiling; check the current API/server limits before relying on a fixed value. Implement the send loop with an in-process HTTP client rather than token-bearing curl arguments. For every part require HTTP success, `ok=true`, the exact expected `result.chat.id` and chat type, `message_id`, and document metadata; persist a private receipt immediately after upload so a later verification failure does not trigger duplicate sending. When `getFile` supports downloading the artifact at its size, download it and compare SHA-256 with the local file; this verifies remote file bytes, not arbitrary chat history or human receipt. If download verification is unavailable, report API-confirmed delivery and mark remote-byte verification NOT RUN. Include the checksum and reassembly instructions in the delivered caption or manifest.

## Application database and upload backups

1. Identify the running application, its effective database connection, and Docker mounts with `docker inspect`; inspect configuration without printing passwords or student/customer records. Compare runtime volumes with repository paths before selecting sources, because bind mounts and named volumes can make local seed files irrelevant.
2. For MariaDB, check table engines using `information_schema`. For InnoDB, run `mariadb-dump --single-transaction --quick --routines --triggers --events --hex-blob --databases "$MARIADB_DATABASE"` inside the database container, supplying the configured database account through its internal environment without exposing credentials. Verify required privileges; use the configured application/backup account rather than assuming root credentials exist. Require exit 0, nonempty output, and a completion footer. Do not copy the live database datadir as a logical backup.
3. Copy uploads from the active application's mounted `storage/app` or equivalent, not the repository's placeholder directory. A transactional DB dump plus a separate live file copy is not an atomic cross-source snapshot: disclose that limitation; obtain approval for coordinated write quiescence only when strict consistency requires it. Do not stop services merely to simplify a routine backup.
4. Under `umask 077`, package the dump, uploads, and a manifest in a private output directory outside the source. Record coverage/exclusions and exclude `.env`, tokens, logs, sessions, and source code from a data-only export unless explicitly requested. Check member names and coverage, read every TAR payload, and consume the gzip stream through EOF to validate its trailer; header listing alone is insufficient. Record SHA-256 and restore NOT RUN unless an isolated restore was actually exercised.
5. Deliver the exact verified artifact using the Telegram procedure above and persist the receipt/checkpoint. Reuse that receipt when late discovery or QC results arrive; compare new evidence against the completed artifact rather than rebuilding or resending automatically. State any new material limitation plainly without inventing independent QC of an archive the worker never examined.

## GitHub as the backup destination

1. Resolve the exact repository and branch from the user's request and available repository evidence. Distinguish an existing GitHub backup, a newly created local archive, and a newly uploaded backup; none proves the others.
2. Classify the artifact before staging or uploading. Never publish a raw credential-bearing archive to GitHub, including private repositories: repository privacy does not remove collaborator, automation, history, or retention exposure. Check both member names and whether sensitive values were embedded in configuration, logs, or custom source patches without printing those values.
3. Choose a sanitized export with documented omissions, or an explicitly authorized encrypted artifact with its decryption secret kept out of the repository and delivered separately. Do not describe a sanitized export as a credential-complete clone. Preserve the full local backup privately when it is in scope.
4. Verify the local artifact's integrity before upload. After publishing, read back the exact target branch/path or release asset; record the commit/asset handle and verify bytes or a supported digest when available. An API success or local Git commit alone does not establish an off-host backup.
5. Report the repository location, backup coverage/exclusions, integrity evidence, and restore status separately. Do not restart Hermes or change live profile settings merely to prepare a backup.

## 6. Say the security part once, plainly

The archive carries `.env`: model API keys and the Telegram bot token. Anyone who can read that chat can lift them. Warn in one line, tell the user to delete the uploads after downloading when the group has other members, and note key rotation as the remedy if it has already been shared. Do not silently strip `.env` — a clone without credentials is not a clone.

## Pitfalls

- **Don't offer "I'll send the whole 13 GB system"** — the bot ceiling is 50 MB/file; either split (and say how many parts) or upload to a host and send a link.
- **Match completion to the requested deliverable** — a local backup requires integrity checks on the exact new archive; a requested upload additionally requires delivery evidence for every part. Do not require an upload when only a local backup was requested, and do not call an unfinished backup complete because QC verified an older file.
- **Don't ship `.git`/`venv`/`node_modules` to save the user a rebuild step** — they are bigger than everything that matters and the rebuild is two commands.
- **Discover routing before asking for identifiers** — inspect the active profile's configured candidates without exposing its token; if authorization or recipient identity remains unresolved, ask one specific question rather than guessing or sending to a default group.
