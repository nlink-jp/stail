# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.2] - 2026-12-31

### Changed

- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.27.4). The
  published binaries were built with Go 1.27.4, whose standard library has
  GO-2026-7038, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [0.6.1] - 2026-11-14

### Security

- **Rebuilt with Go 1.27.4, which `go.mod` now requires** (it was `go 1.23.0`).
  No code of the tool changed. v0.6.0 was built with Go 1.27.1; `govulncheck
  -mode binary` finds 10 standard-library advisories in its darwin-arm64
  binary, in `crypto/tls`, `crypto/x509`, `net/http` and `net/textproto`:
  GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608, GO-2026-6610,
  GO-2026-6611, GO-2026-6613, GO-2026-6617, GO-2026-6809, GO-2026-6859. All are
  fixed by Go 1.27.4. Binary mode shows that an affected function is linked
  into the binary, not that the tool calls it; each advisory is described at
  `https://pkg.go.dev/vuln/<ID>`.
- `golang.org/x/sys` is updated from v0.35.0 to v0.49.0 for GO-2026-5024, an
  integer overflow in `golang.org/x/sys/windows` (fixed in v0.44.0). It can
  concern only the Windows build.

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one.

## [0.6.0] - 2026-09-23

Includes every change listed under 0.5.1, which was never published.

### Added

- **`--version` flag and `version` subcommand.** Both print
  `stail version <version>` and read no config file. stail answered neither:
  the build injected its version into a variable nothing read, so the Homebrew
  formula's `brew test` (`stail --version`) failed, and `make verify-release`
  refused the 0.5.1 build.

## [0.5.1] - 2026-09-23

Tagged but never published: `make verify-release` refused its build because
stail had no `--version`. Everything below ships in 0.6.0.

### Changed

- `stail export --help` describes its output as the shared Slack export schema,
  not scat's export log schema: scat v2 now follows scli's schema, and stail
  writes a subset of it.

### Docs

- State, per field, which tool writes what in the shared export schema. scat v2
  aligned its export with scli, so "compatible with scat" no longer says enough:
  scat and scli always write `local_path` and group replies under their parents,
  and stail writes neither. Drop the reference to `--output-files`, a scat v1
  flag that no longer exists, and to scat's removed `export log` command.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).
- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md` and `LICENSE`, compared
  in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [0.5.0] - 2026-07-12

### Removed

- **darwin/amd64 (Intel) pre-built binary.** macOS releases now ship
  **arm64 only**, per the org-wide policy (darwin is Apple-Silicon only; no
  universal binaries). Intel Mac users can build from source.

### Changed

- **Linux release archives are now `.tar.gz`** (darwin/windows remain `.zip`),
  per `nlink-jp/.github` CONVENTIONS.md §Release Archive Standard.
- **`LICENSE` is now bundled** in every release archive alongside `README.md`.
- **darwin code-signature identifier** is now the canonical `stail`
  (was `stail-darwin-arm64`), set via `codesign -i` so it stays stable after
  the archived binary is renamed to its canonical name.
- **Dropped the `-s -w` linker strip flags**, aligning `LDFLAGS` with the
  org-standard form; also avoids a false-positive antivirus quarantine of
  the stripped Windows binary during cross-build.

No change to the binary's behaviour — a packaging / build-config release.

## [0.4.1] - 2026-05-22

### Changed

- **Darwin releases are now Developer ID signed and Apple-notarized.**
  `stail-v0.4.1-darwin-{amd64,arm64}.zip` carry full Apple Developer
  ID Application signatures and notarization tickets from Apple. End
  users on macOS no longer need to bypass Gatekeeper with right-click
  → Open or `xattr -d com.apple.quarantine` on first launch; local
  users who place `stail` under Dropbox-synced (or any other
  FileProvider-managed) paths are no longer killed by macOS's
  ad-hoc + provenance distrust policy. Pipeline:
  `scripts/codesign-darwin.sh` + `scripts/notarize-darwin.sh`, driven
  by `make package`. Adopts the org-wide convention in
  `nlink-jp/.github` CONVENTIONS.md §Code Signing.
- **Release zips now include README.md** alongside the binary,
  aligning with the chatops-series CLAUDE.md release convention.

No behaviour change to the binary itself — feature-wise this is
identical to v0.4.0.

## [0.4.0] - 2026-04-06

### Added

- **Attachments in export** — Legacy rich attachments (URL unfurls, bot cards) are now included in the export JSON as `attachments` array with `fallback`, `color`, `title`, `text`, `fields`, `footer`, and `image_url`.
- **Blocks in export** — Block Kit payloads are preserved as raw JSON in the `blocks` field.
- **Attachment fallback in text output** — Text-format display shows `[添付: <fallback>]` for messages with legacy attachments.
- **`docs/EXPORT_FORMAT.md`** — Shared export schema specification covering scat, stail, and scli.

### Fixed

- **Bot `user_id` fallback** — Bot messages with an empty `user` field now fall back to `bot_id`, preventing blank `user_id` in exports.

## [0.3.0] - 2026-03-29

### Added

- **Channel list cache** — Channel name-to-ID resolution now caches `conversations.list` results on disk (TTL: 1 hour), avoiding repeated API calls on every invocation.
  - CLI mode: cache stored at `~/.config/stail/cache/<profile>/channels.json`.
  - Server mode: cache enabled when `STAIL_CACHE_DIR` is set (recommended for containers that run stail repeatedly).
- **`stail cache clear`** — Delete the cached channel data for the active profile.

## [0.2.0] - 2026-03-28

### Changed
- Migrated to nlink-jp organisation — module path updated to `github.com/nlink-jp/stail`
- Build output directory changed from `bin/` to `dist/`

## [0.1.4] - 2026-03-20

### Fixed

- **`tail -f` missed bot messages** — Socket Mode events with `subtype: "bot_message"` were incorrectly skipped. Bot posts are now delivered in real-time alongside user messages, consistent with historical fetch behaviour.

## [0.1.3] - 2026-03-20

### Added

- **`tail --since` / `-S`** — Show messages from an absolute timestamp onwards. Accepts Slack ts format (`1742378100.123456`) or RFC3339 (`2024-01-15T10:00:00Z`). Without `-n`, all messages since that time are fetched (paginated). Combined with `-n`, returns the newest N messages since that timestamp.
- **`export --start` / `--end` accept Slack ts** — Both flags now accept Slack ts format in addition to RFC3339, consistent with `tail --since`.

## [0.1.2] - 2026-03-19

### Added

- **`--quiet` / `-q` flag** — Suppress informational stderr messages (e.g. "Streaming ...", "saved: ..."). Warnings and errors are still shown. Useful for batch and pipeline usage.

## [0.1.1] - 2026-03-19

### Fixed

- **Goroutine leak in Socket Mode** — The WebSocket reader goroutine now selects on `ctx.Done()` when sending to channels, preventing it from blocking indefinitely after the session loop exits.
- **Path traversal defense in file download** — `f.ID` is now sanitized through the same `sanitizeFilename` function as `f.Name`, preventing unexpected path components from Slack API responses.
- **WebSocket URL validation** — `apps.connections.open` response is now validated to have a `wss://` scheme before dialing, guarding against unexpected URLs.
- **Filename length limit** — Downloaded filenames are now truncated at 200 bytes (rune-boundary safe) to avoid filesystem errors on long Slack file names.
- **Export memory footprint** — Channel history is now collected page-by-page and streamed to output without a full-slice reverse copy, reducing peak memory overhead for large exports.

## [0.1.0] - 2026-03-19

### Added

- **`stail tail`** — Show the last N messages from a channel (`-n`, default 10).
- **`stail tail -f`** — Follow mode: stream new messages in real time via Slack Socket Mode (requires `app_token`).
- **`stail export`** — Export full channel history as JSON, matching scat's export log schema (`export_timestamp`, `channel_name`, `messages`). Supports `--start` / `--end` (RFC3339) for time-range filtering and `--output` for file output.
- **`stail channel list`** — List all accessible channels with ID, name, privacy, and membership. Supports `--json`.
- **`stail config init`** — Create a default config file at `~/.config/stail/config.json` with `0600` permissions.
- **`stail profile add/use/list/set/remove`** — Full profile management. Tokens are entered via a secure prompt (no echo).
- **Server mode** — Set `STAIL_MODE=server` to read all configuration from environment variables (`STAIL_PROVIDER`, `STAIL_TOKEN`, `STAIL_APP_TOKEN`, `STAIL_CHANNEL`). Mirrors scat's server mode design.
- **Output formats** — `--format text` (human-readable) and `--format json` (JSONL for streaming, JSON array for export).
- **Attachment display** — Messages with attached files show filenames inline in text mode (e.g. `[添付: report.pdf]`).
- **`--save-dir`** — Download attached files to a local directory (`tail` and `export`). Directory is created automatically; files saved as `<fileID>_<filename>` to avoid collisions.
- **`--debug`** — Print received WebSocket envelopes and events to stderr for Socket Mode diagnostics.
- **Cross-platform binaries** — `make build-all` produces binaries for macOS (amd64/arm64), Linux (amd64/arm64), and Windows (amd64).
- **Unit tests** — Full test coverage for `config`, `slack`, and `format` packages using mock transports (no live Slack connection required).
