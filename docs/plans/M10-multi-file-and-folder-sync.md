# M10: Multi-file and folder sync

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M02](M02-rmcp-sdk-port.md) (MCP tool surface); [M09](M09-transfer-progress.md) for progress events (soft: steps 1 to 6 do not need it) |
| Unblocks | [M11](M11-receive-policy-and-approvals.md) (subset approval of bundles) |
| Size | L |
| Wire protocol change | Yes (protocol v6, not compatible with v5; recommended to share the v6 bump with M11) |
| Human touch points | Owner approves the protocol bump (AGENTS.md "Ask the owner first"); release is human-only |

## Goal

Let `sync_entangled_state` send several files or a whole folder in one sync, with per-file SHA-256
verification, strict path safety on the receiver (including Windows path rules), all-or-nothing delivery, and
one inbox item that lists every received entry.

## Current state

Verified at commit `a33763e`:

- Payload kinds are `StateKind::Json` and `StateKind::File` only (`crates/entangle-core/src/lib.rs:117-122`).
  The control protocol version is `PROTOCOL_VERSION = 5` (`crates/entangle-core/src/lib.rs:10`).
- The safe-name check is `entangle_core::sanitize_name` (`crates/entangle-core/src/lib.rs:156-168`): it
  rejects empty names, names over 255 bytes, `.`, `..`, `/`, `\`, NUL, control characters and anything
  `Path::file_name` does not return unchanged. It does not reject Windows reserved device names (`CON`,
  `NUL`, `COM1`...), `:` inside a component, or a trailing dot or space.
  [INFERENCE] On a Windows receiver an offered name such as `ab:c` passes and would create an alternate data
  stream `c` on file `ab`; a name such as `CON` may open the console device. Neither is tested today.
- Link frames are one JSON object per Noise message, at most `MAX_FRAME_BYTES = 60 * 1024`
  (`crates/entangle-link/src/lib.rs:19`, enforced in `write_frame`/`read_frame` at lines 878-894). Sync frames:
  `SyncOffer { from, sync_id, timeout_secs, kind, name, size, sha256, label }`, `SyncAccept { sync_id }`,
  `SyncReject { sync_id, reason }`, `SyncComplete { sync_id, sha256 }`, `SyncFailed { sync_id, reason }`
  (`crates/entangle-link/src/lib.rs:95-139`). The `SyncOffer` struct mirrors the frame (lines 143-160).
- Sender flow `offer_on` (`crates/entangle-link/src/lib.rs:623-661`): write `SyncOffer`, read
  `SyncAccept`/`SyncReject`, stream exactly `size` raw bytes with `send_payload` (lines 725-749, chunks of up to
  `MAX_PLAINTEXT` = 65519 bytes, `crates/entangle-transport/src/lib.rs:32`), read `SyncComplete`/`SyncFailed`.
  The whole exchange is wrapped in `timeout(duration)`; every individual frame or chunk read also has a 5 s
  idle limit (`FRAME_IDLE_TIMEOUT`, `crates/entangle-link/src/lib.rs:20`, used at lines 248 and 889).
- Receiver flow `serve_offer` (`crates/entangle-link/src/lib.rs:839-875`): `LinkHandler::on_offer` decides,
  then `on_accepted` consumes a `PayloadReader` that yields exactly `offer.size` bytes (lines 228-265) under
  `timeout(offer.timeout_secs.clamp(5, 3600))` (lines 858-859).
- A sync offer is the first frame on a fresh Noise connection; it is never preceded by `Hello`
  (`serve_connection`, `crates/entangle-link/src/lib.rs:751-836`; test
  `sync_offer_after_hello_is_rejected_to_preserve_wire_compatibility` at line 1469).
- Version negotiation today is all-or-nothing, there is no feature negotiation:
  - `Hello` carries a `Manifest` with `protocol`, `accepts` and `max_payload_bytes`
    (`crates/entangle-core/src/lib.rs:124-145`).
  - The responder rejects any `Hello` whose `protocol != PROTOCOL_VERSION`
    (`crates/entangle/src/node.rs:2571-2576`); the dialer only links when
    `manifest.protocol == PROTOCOL_VERSION` (`crates/entangle/src/node.rs:2103`, mismatch logged at line 2210).
  - mDNS TXT records carry `proto`, and parsing rejects any other version
    (`crates/entangle-resonance/src/lib.rs:345-349`).
  - No type in the workspace uses `#[serde(deny_unknown_fields)]` (`rg deny_unknown_fields crates` is empty),
    so unknown JSON fields are ignored, but an unknown enum variant (for example a new `StateKind` inside
    `accepts`) makes the whole frame fail to parse. Adding a kind to `accepts` therefore breaks older peers.
- Sender side (`crates/entangle/src/node.rs`): `sync_state` (line 1499) requires exactly one of `state` or
  `file_path` (line 1503); `file_path` must be a regular file, directories are refused (lines 1658-1662).
  The payload is hashed once (`hash_file`, line 2836) and offered to each target; `send_file` (line 1815)
  checks the target's `accepts` and `max_payload_bytes` (lines 1837-1848) and calls `offer_on` with
  `Duration::from_secs(timeout_secs)` (line 1934). Fan-out (`fan_out_send`, line 1716) runs at most
  `MAX_CONCURRENT_SENDS = 4` sends (line 51) for at most `MAX_SEND_TARGETS = 32` targets (line 50).
- Receiver side: `validate_offer` (`crates/entangle/src/node.rs:2761-2834`) checks sync ID, group
  membership, `accepts`, `max_payload_bytes`, `sanitize_name`, label length and sync ID reuse, then records
  the sync ID in `in_flight` (line 2831). `receive_payload` (line 2240) writes to
  `<data_dir>/inbox/<sync_id>/<name>` (line 2306), verifies size and SHA-256 with an exact lowercase string
  compare, inlines JSON or UTF-8 text up to 64 KiB (line 2358), persists metadata and only then disarms
  `PartialTransferGuard` (lines 111-135), which otherwise deletes the whole `<sync_id>` directory.
  `data_dir` is `<data_root>/<short particle id>` (line 243).
- Default payload cap is 512 MiB (`max_payload_mb: 512`, `crates/entangle/src/config.rs:112`), turned into
  bytes at `crates/entangle/src/node.rs:281`. At most 4 inbound transfers run at once (`Semaphore::new(4)`,
  line 322).
- Inbox item shape (`InboxItem`, `crates/entangle/src/inbox.rs:15-44`): `group`, `group_id`, `sync_id`,
  `from_particle_id`, `from_name`, `kind`, `label`, `received_at`, `bytes`, `sha256`, `state`, `path`,
  `text`; persisted as `<inbox>/<sync_id>.json` by `persist` (lines 47-62). `observe` renders the same fields plus
  `trust: "untrusted"` (`crates/entangle/src/node.rs:1359-1377`).
- MCP schemas (`schemas/mcp-tools.json`): `sync_entangled_state` input has `particle_id`, `particle_ids`,
  `group`, `state`, `file_path`, `label`, `timeout_secs` with `additionalProperties: false`
  (lines 108-123); `observe_entangled_states` item `kind` enum is `["json", "file"]` (line 187) and every item
  field is required (line 196); the manifest `accepts` enum is `["json", "file"]` (lines 29 and 84). The schema
  test helper `assert_matches_schema`
  (`crates/entangle/src/node.rs:2880`) enforces `required`, `enum` and closed objects.
- Reference implementation for path safety: `localsend-mcp-rust` `src/security.rs` (MIT, Copyright (c) 2026
  Leo Voon). Functions: `sanitize_relative_path` (line 54), `resolve_download_path` (line 118),
  `verify_sha256` (line 176), `constant_time_eq` (line 188), `pin_matches` (line 205). Twelve tests
  (lines 219-357).

## Scope

- New payload kind `bundle`: an ordered set of files and directories (a folder tree, or a flat list of
  files) sent in one sync over one link connection.
- MCP input `folder_path` and `file_paths` on `sync_entangled_state`; bundle fields on the result, on
  `observe_entangled_states` items and on the `state_sync_received` notification.
- A ported and extended path-safety module, used by the receiver for bundle paths and by `sanitize_name` for
  single files.
- Protocol bump to 6 (shared with M11 if both ship in one release).

## Non-goals

- Resume of interrupted transfers. Reasons: the receiver deliberately deletes partial data on any failure
  (`PartialTransferGuard`, and test `timed_out_partial_transfer_removes_payload_and_metadata` at
  `crates/entangle/src/node.rs:4824`); a `sync_id` can never be reused (`validate_offer` refuses an existing
  `inbox/<sync_id>` path); resuming would need persisted partial state, an offset negotiation frame, and a rule
  for source files that changed between attempts. None of that is cheap. A retry resends the bundle.
- Preserving timestamps, permissions, executable bits, ownership, ACLs, alternate data streams or extended
  attributes. Received files get default permissions. Not carrying the executable bit is a deliberate safety
  property.
- Symlinks, hard links, devices, FIFOs and sockets. They are skipped on the sender and reported.
- Compression. Deltas or deduplication against earlier syncs.
- Parallel streams for one bundle. Entries are sent one after another on one connection.

## Design

### Option comparison

| Concern | A: archive (tar) as one payload | B: manifest + per-file streams (recommended) |
|---|---|---|
| Wire change | New kind only | New kind, one new frame, one optional offer field |
| Per-file hash | Needs a manifest anyway; tar has no hashes | Native: every manifest entry carries SHA-256 |
| Partial failure | Whole archive fails, error names no file | Fails on the first bad file and names it |
| Path safety | Must parse attacker-controlled tar headers; tar entries can be symlinks, hard links, devices, long-name extensions; history of extraction CVEs | Receiver validates a small JSON manifest before any byte of content is written |
| Windows rules | Same validation needed after parsing headers | Same validation, applied once to the manifest |
| Sender disk use | Temp archive (doubles disk use) or exact tar size precomputation | Streams files directly |
| Subset approval (M11) | Impossible before transfer without a separate listing | Receiver sees the manifest first and selects indexes |
| Progress (M09) | Bytes only | Bytes plus entry index and path |
| Dependency | `tar` crate | None (std recursion, no `walkdir`) |

Recommendation: option B. The rest of this design describes B.

### Protocol v6 and negotiation

`PROTOCOL_VERSION` becomes 6. Because Hello, mDNS and the dialer all refuse other versions (see Current
state), v5 and v6 devices do not link; this matches how earlier bumps were handled
(`docs/ARCHITECTURE.md`, "Protocol version 5 is not wire-compatible with earlier versions"). With every peer
on v6, the existing capability field gates bundles: a v6 particle advertises
`accepts: ["json", "file", "bundle"]`, and the sender's existing `accepts` check in `send_file` and
`fan_out_send` refuses targets that do not list `bundle` (for example a future build that disables it).

If the owner prefers not to bump, see the first DECISION NEEDED below for the additive alternative.

### Wire additions (crate `entangle-link`)

1. `StateKind::Bundle` (serde `"bundle"`) in `entangle-core`.
2. `Frame::SyncOffer` and `SyncOffer` gain
   `#[serde(default, skip_serializing_if = "Option::is_none")] bundle: Option<BundleOffer>`, where
   `BundleOffer { entries: u32, manifest_bytes: u64 }`. For `kind: bundle`: `name` is the bundle display name
   (folder leaf name, or `files` for a file list) and must pass `sanitize_name`; `size` is the sum of all file
   entry sizes; `sha256` is the SHA-256 of the manifest document bytes. `bundle` must be `Some` exactly when
   `kind` is `bundle`.
3. New frame `BundleSelect { sync_id: String, indexes: Option<Vec<u32>> }`, receiver to sender. `None` means
   every file entry. `Some` lists file-entry indexes in strictly ascending order. At the 4096-entry cap the
   JSON array is under 25 KB, well inside the 60 KiB frame limit.

Exchange for a bundle (one Noise connection, as today):

```
Sender                                   Receiver
SyncOffer{kind:bundle, bundle:{..}}  ->
                                     <-  SyncAccept | SyncReject
manifest bytes (exactly manifest_bytes, raw chunks)  ->
                                         verify SHA-256 == offer.sha256, parse, validate
                                     <-  BundleSelect{indexes} | SyncReject{reason}
file bytes for each selected index, ascending, exactly entry.size each  ->
                                         verify each file's SHA-256 as it completes
                                     <-  SyncComplete{sha256: manifest hash} | SyncFailed{reason}
```

Directory entries carry no bytes. A file entry of size 0 carries no bytes. M11 may insert `SyncPending`
before `SyncAccept` and before `BundleSelect`; this spec reserves both positions and requires the sender's
reader to accept `SyncReject` in both.

### Manifest document

UTF-8 JSON, produced by `serde_json::to_vec` of a struct with fixed field order (the hash is over these exact
bytes; the receiver never re-serializes):

```json
{
  "version": 1,
  "root": "reports",
  "entries": [
    { "path": "reports", "type": "dir" },
    { "path": "reports/2026", "type": "dir" },
    { "path": "reports/2026/q4.pdf", "type": "file", "size": 182044, "sha256": "<64 lowercase hex>" },
    { "path": "reports/empty", "type": "dir" },
    { "path": "reports/readme.txt", "type": "file", "size": 12, "sha256": "<64 lowercase hex>" }
  ]
}
```

- `root` is the folder leaf name for `folder_path`, `null` for `file_paths` (then every entry is a top-level
  file).
- `path` uses `/` separators on every platform, is relative to the receiver's `inbox/<sync_id>/` directory,
  and entries are sorted by path bytes. Indexes in `BundleSelect` are positions in `entries`.
- `type` is `"dir"` or `"file"`; `size` and `sha256` are present only for files.
- Limits (constants in `entangle-core`, module `bundle`): `MAX_BUNDLE_ENTRIES = 4096` (files plus dirs),
  `MAX_BUNDLE_PATH_BYTES = 1024`, component at most 255 bytes, `MAX_BUNDLE_DEPTH = 32`,
  `MAX_BUNDLE_MANIFEST_BYTES = 8 * 1024 * 1024`. Total file bytes must not exceed the receiver's
  `max_payload_bytes` (default 512 MiB) exactly like a single file.

### Receiver validation (`entangle_core::bundle::parse_manifest`)

Rejects (with a reason naming the first offending path) unless all hold:

- The bytes are at most `MAX_BUNDLE_MANIFEST_BYTES`, hash to `offer.sha256`, and parse into the struct above
  with `#[serde(deny_unknown_fields)]`; `version == 1`.
- `entries.len() == offer.bundle.entries` and is between 1 and `MAX_BUNDLE_ENTRIES`; there is at least one
  file entry.
- Every `path` passes `path_safety::sanitize_relative_path`, depth at most `MAX_BUNDLE_DEPTH`, length at most
  `MAX_BUNDLE_PATH_BYTES`. If `root` is set it passes `sanitize_name`, the entry `root` exists with type dir,
  and every other path starts with `root/`.
- Paths are strictly ascending (so no duplicates) and unique after `to_lowercase()` (case-insensitive
  receivers such as Windows and default macOS volumes would otherwise merge two entries).
- Every parent directory of every entry is itself a dir entry; no file path is a parent of another entry.
- Sum of file sizes equals `offer.size`; every `sha256` is 64 lowercase hex characters.

### Path safety port

New file `crates/entangle-core/src/path_safety.rs` (pure functions, no tokio) and the filesystem part in new
file `crates/entangle/src/bundle.rs`. Both start with this notice, and the repository gains
`THIRD_PARTY_NOTICES.md` with the full MIT license text of localsend-mcp-rust (create it if M13 has not
already):

```rust
// Portions of this file are derived from localsend-mcp-rust (src/security.rs),
// Copyright (c) 2026 Leo Voon, licensed under the MIT License.
// See THIRD_PARTY_NOTICES.md at the repository root for the full license text.
```

| Source item (`src/security.rs`) | Action | Target |
|---|---|---|
| `SecurityError` (lines 13-35) | Port, renamed `PathError`; drop the `Io(String)` variant from the core copy (core has no I/O) | `path_safety.rs` |
| `MAX_NAME_LEN`, `MAX_COMPONENT_LEN`, `RESERVED_NAMES` (lines 43-48) | Port; `MAX_NAME_LEN` becomes `MAX_BUNDLE_PATH_BYTES = 1024`; extend `RESERVED_NAMES` with `CONIN$`, `CONOUT$`, `COM0`, `LPT0` and the superscript digit forms `COM¹`, `COM²`, `COM³`, `LPT¹`, `LPT²`, `LPT³` | `path_safety.rs` |
| `sanitize_relative_path` (lines 54-113) | Port unchanged in behavior, plus: reject depth above `MAX_BUNDLE_DEPTH`; return `Result<PathBuf, PathError>` | `path_safety::sanitize_relative_path` |
| (new) | `sanitize_component(&str) -> Result<(), PathError>`: the per-segment checks of `sanitize_relative_path`, factored out | `path_safety.rs` |
| `resolve_download_path` (lines 118-173) | Port the canonical-root and canonical-parent escape checks; drop the " (1)" collision renaming (a bundle always writes into a fresh `inbox/<sync_id>/`, so an existing target means a duplicate entry, which is an error) | `bundle::resolve_inside(root, relative) -> Result<PathBuf, PathError>` |
| `verify_sha256` (lines 176-185) | Do not port: Entangle compares exact lowercase hex (`crates/entangle/src/node.rs:2342`); accepting case variants or a `sha256:` prefix would loosen it | none |
| `constant_time_eq`, `pin_matches` (lines 188-214) | Do not port: Entangle authenticates with Noise and group PSKs, there are no PINs | none |

`entangle_core::sanitize_name` is changed to also call `path_safety::sanitize_component`, so single-file
offers gain the Windows rules (reserved names, `:`, trailing dot or space). This intentionally rejects a few
names v5 accepted (for example `notes.`); the sender reports "file name `notes.` is not portable; rename the
file" before connecting.

### Sender (`crates/entangle/src/bundle.rs`)

- `collect_folder(root: &Path) -> Result<BundlePlan, String>` runs in `spawn_blocking`. It canonicalizes the
  root once (a root that is itself a symlink is followed once), then walks with `std::fs::read_dir` and
  `symlink_metadata`, never following links. Entries that are symlinks (including Windows junctions, which
  `symlink_metadata` reports as links [INFERENCE: verify with the Windows test below]), or are neither a
  regular file nor a directory, go into `skipped` with reason `symlink` or `special file`. Non-UTF-8 names
  fail with "path `<lossy>` is not valid UTF-8". Each relative path is checked with
  `sanitize_relative_path`; failure aborts before any network activity with the path and reason. Limits are
  enforced while walking (stop at `MAX_BUNDLE_ENTRIES + 1`).
- `collect_files(paths: &[PathBuf]) -> Result<BundlePlan, String>`: every path must be a regular file
  (`symlink_metadata`, symlinks rejected with a clear message); leaf names must be unique case-insensitively;
  `root` is `None`.
- Every file is hashed with the existing `hash_file`. `BundlePlan { manifest_bytes: Vec<u8>, sha256,
  total_bytes, entries: Vec<PlannedEntry { path, abs: PathBuf, size }>, skipped: Vec<Skipped> }`.
- The send uses a new `entangle_link::BundleSource` implementation (`FsBundleSource`) that opens
  `entries[index].abs` with `tokio::fs::File` and checks that the opened file's length still equals the
  manifest size; a changed file aborts with "file `<path>` changed after it was hashed".

### Link API (crate `entangle-link`)

```rust
#[async_trait]
pub trait BundleSource: Send + Sync {
    /// Opens the bytes of file entry `index`; the reader must yield exactly the manifest size.
    async fn open_entry(&self, index: u32) -> io::Result<Box<dyn AsyncRead + Unpin + Send>>;
}

pub struct BundleOutcome { pub outcome: OfferOutcome, pub selected: Option<Vec<u32>> }

pub async fn offer_bundle_on(
    stream: SecureStream, offer: SyncOffer, manifest: &[u8],
    file_sizes: &[(u32, u64)], source: &dyn BundleSource, duration: Duration,
) -> Result<BundleOutcome, LinkError>;

pub struct BundleReceiver<'a> { /* stream, sync_id, manifest_bytes, answered: bool */ }
impl BundleReceiver<'_> {
    pub async fn manifest(&mut self) -> Result<Vec<u8>, LinkError>;          // reads exactly manifest_bytes
    pub async fn select(&mut self, indexes: Option<Vec<u32>>) -> Result<(), LinkError>;
    pub async fn reject(&mut self, reason: String) -> Result<(), LinkError>; // writes SyncReject, sets answered
    pub fn entry(&mut self, size: u64) -> PayloadReader<'_>;
}

// New LinkHandler method with a default that refuses bundles:
async fn on_accepted_bundle(&self, peer: &PeerInfo, offer: SyncOffer,
    bundle: &mut BundleReceiver<'_>) -> Result<String, String> {
    Err("bundles are not supported".into())
}
```

`offer_bundle_on` validates the receiver's `BundleSelect` (ascending, unique, in range, file entries only)
and fails with `LinkError::Unexpected` otherwise. `serve_offer` dispatches on `offer.kind == Bundle` to
`on_accepted_bundle` under the same `timeout(offer.timeout_secs)`; when `answered` is set it sends no
`SyncComplete`/`SyncFailed`.

### Receiver (`crates/entangle/src/node.rs`)

- `validate_offer` additionally requires, for `kind: bundle`: `offer.bundle` present, `entries` in
  `1..=MAX_BUNDLE_ENTRIES`, `manifest_bytes` in `2..=MAX_BUNDLE_MANIFEST_BYTES`; and for other kinds
  `offer.bundle` is `None`.
- New `receive_bundle` mirrors `receive_payload` (same membership checks, `InFlightGuard`, inbound permit,
  `PartialTransferGuard` on `inbox/<sync_id>/`): read and validate the manifest, call `select(None)` (M11
  replaces this with the policy decision), create dir entries, then for each selected file entry open
  `resolve_inside(dir, path)` with `OpenOptions::new().write(true).create_new(true)`, stream the entry's
  `PayloadReader` while hashing, and compare size and SHA-256. The first mismatch fails the whole sync with
  "file `<path>`: received SHA-256 did not match the manifest". On success persist one `InboxItem` and
  disarm the guard, exactly as today.
- No inline `state` or `text` for bundles.

### Inbox and MCP shapes

`InboxItem` (`crates/entangle/src/inbox.rs`) gains:

```rust
/// Entries of a bundle, in manifest order; absent for json and file items.
#[serde(default, skip_serializing_if = "Option::is_none")]
pub entries: Option<Vec<InboxEntry>>,

pub struct InboxEntry { pub path: String, pub kind: EntryKind /* "file" | "dir" */,
                        pub bytes: u64, pub sha256: Option<String> }
```

For a bundle item: `kind: "bundle"`, `path` is the absolute `inbox/<sync_id>` directory, `bytes` is the total
of received files, `sha256` is the manifest hash, `state` and `text` are null. Only selected files are listed
(M11 subset), plus all dir entries. Existing metadata files without `entries` still load.

`sync_entangled_state` input adds (schema and handler):

- `folder_path`: string, a directory on this machine.
- `file_paths`: array of 1 to 4096 strings, each a regular file.
- Exactly one of `state`, `file_path`, `file_paths`, `folder_path`; otherwise the error is
  "provide exactly one of state, file_path, file_paths or folder_path".

`sync_entangled_state` output adds, for bundles: `kind: "bundle"`, `entries` (integer, number of manifest
entries sent), `skipped` (array of `{ "path": string, "reason": "symlink" | "special file" }`, at most 100
items, plus `skipped_count` integer). For fan-out, `entries`, `skipped` and `skipped_count` are top-level.

`observe_entangled_states` items add `entries` (array of `{path, kind, bytes, sha256}`, at most 200 items,
null for non-bundles) and `entry_count` (integer, null for non-bundles); `kind` enum becomes
`["json", "file", "bundle"]`. Both new fields are added to `required` (always emitted). The
`find_entangled_particles` manifest `accepts` enum also gains `"bundle"`.

The `state_sync_received` notification (`crates/entangle/src/node.rs:2405`) adds `entry_count` for bundles.

### Progress (M09)

Use the progress hook M09 defines. For bundles report `bytes_done`/`bytes_total` over all selected files plus
`entry_index`, `entry_count` and the current `path`. If M09 has not landed, skip this step; nothing else
depends on it.

## Implementation steps

1. `feat(core): port path safety from localsend-mcp-rust`. Add `THIRD_PARTY_NOTICES.md` (if absent) with the
   MIT text from `localsend-mcp-rust/LICENSE`. Add `crates/entangle-core/src/path_safety.rs` with the notice
   header, `PathError`, `sanitize_component`, `sanitize_relative_path`, constants. Export
   `pub mod path_safety;` from `crates/entangle-core/src/lib.rs`. Make `sanitize_name` call
   `sanitize_component`. Port the tests listed under Tests.
2. `feat(core)!: protocol 6 with bundle kind and manifest`. `PROTOCOL_VERSION = 6`; `StateKind::Bundle`;
   new module `crates/entangle-core/src/bundle.rs` with `BundleManifest`, `ManifestEntry`, `EntryType`, the
   limit constants and `parse_manifest(bytes, expected_sha256, expected_entries, expected_total)
   -> Result<BundleManifest, String>`. Update `docs/ARCHITECTURE.md` ("Protocol version 6 ...").
   Add `StateKind::Bundle` to the manifest `accepts` in `Particle::start`
   (`crates/entangle/src/node.rs:280`). Update `kind_name` (`crates/entangle/src/node.rs:2857`).
3. `feat(link): bundle offer, select and receive`. `BundleOffer`, `SyncOffer.bundle`, `Frame::BundleSelect`,
   `offer_from_frame` and `From<SyncOffer>` updated, `BundleSource`, `offer_bundle_on`, `BundleReceiver`,
   `LinkHandler::on_accepted_bundle`, dispatch in `serve_offer`. Every existing `SyncOffer { .. }` literal gains
   `bundle: None` (`crates/entangle/src/node.rs:1923`, `4897`, `4986`, `5032`; `crates/entangle-link/src/lib.rs:1166`).
4. `feat: bundle sender walk and receiver write`. New `crates/entangle/src/bundle.rs` (notice header) with
   `collect_folder`, `collect_files`, `FsBundleSource`, `resolve_inside`; `mod bundle;` in
   `crates/entangle/src/main.rs` (or `lib.rs` if M02 introduced one). `validate_offer` bundle checks;
   `receive_bundle`; `LinkHandler::on_accepted_bundle` for `Particle`.
5. `feat(mcp): folder_path and file_paths`. `sync_state` argument parsing, `SharedPayload` gains
   `bundle: Option<Arc<BundlePlan>>`, `send_file` calls `offer_bundle_on` for bundles, result fields.
   After M02 the input fields go into `SyncStateParams` (`crates/entangle-mcp/src/params.rs`, with
   `#[schemars(length(min = 1, max = 4096))]` on `file_paths`), the output fields into
   `crates/entangle-mcp/output-schemas.json`, and `schemas/mcp-tools.json` is regenerated with
   `cargo run -p entangle -- mcp-schema` (M02's CI check compares it). Tool description: "Send a JSON value,
   one file, several files, or a folder ...".
6. `feat(inbox): bundle entries in inbox and observe`. `InboxItem.entries`, `observe` output, notification
   field; output schema in `crates/entangle-mcp/output-schemas.json` (the `accepts` enum of
   `find_entangled_particles` too), then regenerate `schemas/mcp-tools.json`.
7. `feat: bundle progress` using M09's hook (skip if M09 is not merged; note it in the pull request).
8. `docs: folder sync`. `docs/ARCHITECTURE.md` sequence diagram for bundles and the path rules;
   `docs/AGENT_SETUP.md` and README tool descriptions; a playbook paragraph showing `folder_path`.

## Tests

T0 unless noted. Ported tests keep their names and assertions, adapted to `PathError`:

| Test | Crate/file | Asserts |
|---|---|---|
| `rejects_parent_traversal` (ported) | `entangle-core/src/path_safety.rs` | `../etc/passwd`, `foo/../../bar` give `ParentTraversal` |
| `rejects_absolute_paths` (ported) | same | `/absolute/path` gives `AbsolutePath` |
| `rejects_windows_paths` (ported) | same | `C:\Windows\evil.exe` gives `Backslash`; `C:/Windows/evil.exe` and `CON.txt` give `WindowsPath` |
| `rejects_null_bytes_and_controls` (ported) | same | NUL and newline give `ControlCharacter` |
| `rejects_empty_and_dot_components` (ported) | same | empty, `foo/./bar`, `foo//bar` |
| `accepts_nested_folder_paths` (ported) | same | `docs/report.pdf`, `photos/2026/img 1.jpg` accepted |
| `resolves_paths_inside_root` (ported) | `entangle/src/bundle.rs` | `resolve_inside` result is under the canonical root |
| `rejects_traversal_at_resolution` (ported) | same | `../escape.txt` gives `ParentTraversal` |
| `rejects_symlink_escape` (ported, `#[cfg(unix)]`) | same | a symlinked subdirectory pointing outside gives `Escape` |
| `avoids_collisions` | not ported | replaced by `resolve_refuses_existing_target` below |
| `checksum_comparison_is_case_insensitive`, `pin_policy` | not ported | functions not ported |
| `rejects_reserved_and_stream_names` | `path_safety.rs` | `nul`, `Com1.log`, `CONIN$`, `a:b`, `name.`, `name ` rejected; `console.txt`, `com10` accepted |
| `rejects_excessive_depth_and_length` | `path_safety.rs` | depth 33 and a 1025-byte path rejected; depth 32 accepted |
| `sanitize_name_applies_windows_rules` | `entangle-core/src/lib.rs` | `CON`, `ab:c`, `x.` now `None`; existing cases unchanged |
| `manifest_rejects_case_collisions_missing_parents_and_bad_totals` | `entangle-core/src/bundle.rs` | each invalid manifest fails with the named path |
| `manifest_hash_must_match_offer` | `entangle-core/src/bundle.rs` | one flipped byte fails |
| `resolve_refuses_existing_target` | `entangle/src/bundle.rs` | `create_new` refusal surfaces as an error, nothing overwritten |
| `junction_inside_folder_is_skipped` (`#[cfg(windows)]`) | `entangle/src/bundle.rs` | create a junction with `cmd /c mklink /J`; `collect_folder` lists it under `skipped` as `symlink`; skip the test with a log line if `mklink` fails |
| `collect_folder_records_empty_dirs_and_skips_symlinks` | `entangle/src/bundle.rs` | empty dir appears as a dir entry; symlink (unix) skipped |
| `bundle_roundtrip_with_empty_dir_and_zero_byte_file` | `entangle-link/src/lib.rs` tests, using `start_listener` (line 1151) and a handler like `AcceptingHandler` (line 940) | all bytes and hashes arrive in index order |
| `bundle_select_subset_sends_only_selected_entries` | same | receiver selects `[1, 3]`; sender sends only those; outcome `selected == Some([1, 3])` |
| `bundle_reject_after_manifest_reports_reason` | same | sender gets `OfferOutcome::Failed(reason)` and sends no file bytes |
| `bundle_select_out_of_range_is_rejected_by_sender` | same | `LinkError::Unexpected` |
| `folder_sync_between_group_members_lands_in_one_inbox_item` | `entangle/src/node.rs` tests, using `options` (line 2950), `prepare_group_pair` (line 3104), `wait_for_group_pair` (line 3254) | tree reproduced under `inbox/<sync_id>/`, `observe` item has `kind: bundle`, `entries`, `entry_count`, and matches the output schema |
| `bundle_with_mismatched_file_removes_partial_directory` | `entangle/src/node.rs` tests | after a forced hash mismatch, `inbox/<sync_id>` and its metadata do not exist |
| `bundle_over_peer_limit_fails_before_connecting` | `entangle/src/node.rs` tests | `max_payload_mb: 2` (test default) and a 3 MiB folder gives the peer-limit error |
| `file_paths_with_duplicate_leaf_names_are_refused` | `entangle/src/node.rs` tests | `a/x.txt` and `b/X.txt` refused before connecting |
| T1 `mcp_folder_sync_end_to_end` | M03 harness | two `entangle serve` processes, `sync_entangled_state` with `folder_path`, then `observe_entangled_states` on the receiver lists the tree |

## Acceptance

- `cargo test -p entangle-core path_safety` and `cargo test -p entangle-core bundle` pass.
- `cargo test -p entangle-link bundle` passes.
- `cargo test -p entangle bundle` and `cargo test -p entangle folder_sync` pass, on the Windows and Linux CI
  runners.
- `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`
  pass (the CI jobs in `.github/workflows/ci.yml`).
- `rg -n "Leo Voon" crates THIRD_PARTY_NOTICES.md` shows the notice in `path_safety.rs`, `bundle.rs` and the
  license text.
- The M03 T1 test sends a folder of 3 files, 1 empty directory and 1 zero-byte file between two processes;
  the receiver's inbox directory matches the source tree byte for byte (`sha256` of each file equal).

## Risks and open questions

- DECISION NEEDED: protocol v6 bump versus additive negotiation. Recommended default: bump to v6 once, shared
  with M11 (`SyncPending`), and ship M10 and M11 in the same release so the fleet upgrades once. Alternative:
  keep v5 and add the `features: Vec<String>` field to `Manifest` that M14 proposes
  (`#[serde(default, skip_serializing_if = "Vec::is_empty")]`; older peers ignore
  unknown fields) with `"bundle.v1"`; send bundles only to peers that list it, and never put `bundle` into
  `accepts`. This avoids a coordinated upgrade but contradicts the AGENTS.md rule that wire changes bump the
  version, and adds a second capability mechanism.
- DECISION NEEDED: limits. Recommended defaults: 4096 entries, 1024-byte paths, depth 32, total bound by the
  existing `--max-payload-mb` (512 MiB). A separate `--max-bundle-entries` flag is not planned.
- DECISION NEEDED: should `sanitize_name` hardening (Windows rules for single files) ship even if M10 slips?
  Recommended: yes, step 1 is independent and fixes a latent receiver issue on Windows; it does not change
  the wire format.
- Long paths on Windows: received paths are `<data_root>\<short id>\inbox\<32 hex>\<path up to 1024 bytes>`.
  [INFERENCE] Rust's standard library adds the `\\?\` prefix for long absolute paths, so writes succeed, but
  Explorer and some tools may not open files past 260 characters. Document this in SETUP.md; do not lower the
  limit without owner input.
- A sender's file can change between hashing and sending. The receiver then fails the whole bundle with the
  file's path; the sender should retry. This is the same behavior as single files today.
- Four concurrent fan-out sends each walk and read the same tree once per target; the walk and hashing happen
  once per `sync_state` call, only the reads repeat.
- M11 needs the manifest before approval. This spec puts approval for bundles after the manifest and before
  `BundleSelect`; keep that ordering when implementing M11.
