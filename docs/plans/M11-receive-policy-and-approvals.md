# M11: Receive policy and approvals

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M02](M02-rmcp-sdk-port.md) (new MCP tools); [M10](M10-multi-file-and-folder-sync.md) (protocol v6 frames, bundle subset selection) |
| Unblocks | None |
| Size | L |
| Wire protocol change | Yes (protocol v6, not compatible with v5; shares the v6 bump with M10) |
| Human touch points | Owner approves the protocol change and the default policy; a human sets or changes a group's receive policy (`entangle group policy`, terminal only); a human may approve pending syncs with `entangle pending` |

## Goal

Stop auto-accepting every payload from a group member. Each machine gets a per-group receive policy
(auto-accept small JSON and files, deny dangerous file types, ask otherwise) and an approval queue that the
human can answer from a terminal and, where the policy allows it, the agent can answer over MCP. Senders wait
for a decision without hitting the 5 s frame idle limit and get a clear, machine-readable outcome on
rejection or timeout.

## Current state

Verified at commit `a33763e`:

- The receiver decides in `LinkHandler::on_offer` for `Particle` (`crates/entangle/src/node.rs:2677-2687`):
  if `validate_offer` (lines 2761-2834) returns `Ok`, the decision is `SyncDecision::Accept`. `validate_offer`
  checks only the sync ID, the sender's binding and group membership, `accepts`, `max_payload_bytes`,
  `sanitize_name`, label length and sync ID reuse. There is no content policy and no human or agent in the
  loop: every member's payload within the size cap is accepted.
- The link layer writes `SyncAccept` immediately after `on_offer` returns (`serve_offer`,
  `crates/entangle-link/src/lib.rs:839-857`). `SyncDecision` has two variants, `Accept` and `Reject(String)`
  (lines 177-184). `SyncReject` carries only `sync_id` and a free-text `reason` (lines 119-124).
- Sender timing: the MCP argument `timeout_secs` defaults to 120 and is clamped to 5..=3600
  (`crates/entangle/src/node.rs:1639-1643`, constants at lines 42-43). `send_file` passes it as the overall
  deadline of `offer_on` (line 1934), which wraps offer, decision, payload and completion in one
  `timeout(duration)` (`crates/entangle-link/src/lib.rs:623-661`). But the read that waits for
  `SyncAccept`/`SyncReject` is `read_frame` (line 636), which uses the 5 s `FRAME_IDLE_TIMEOUT`
  (lines 20 and 888-889). So today a receiver that takes more than 5 s to decide makes the sender fail with
  `TransportError::Timeout`, displayed as "secure stream operation timed out"
  (`crates/entangle-transport/src/lib.rs:121-122`, surfaced through `LinkError::Transport`, which is
  `#[error(transparent)]`, `crates/entangle-link/src/lib.rs:202-203`); `send_file` returns that string
  unchanged (`.map_err(|e| e.to_string())`, line 1937).
  So the sender does not wait up to `timeout_secs` for `SyncAccept` today; it waits at most 5 s for that
  frame.
- What the sender sees on rejection today: `OfferOutcome::Failed(reason)` for both `SyncReject` and
  `SyncFailed` (`crates/entangle-link/src/lib.rs:638-641` and 651-655), turned into
  "receiver failed state sync: {reason}" (`crates/entangle/src/node.rs:1947`). Rejection and failure are
  indistinguishable.
- The receiver records an accepted sync ID in `in_flight` at the end of `validate_offer` (line 2831); the
  `InFlightGuard` created in `receive_payload` (lines 2246-2249) removes it. The inbound transfer permit
  (`Semaphore::new(4)`, line 322) is taken only in `receive_payload` (line 2253), after acceptance.
- Group storage: `groups/<group_id>/` is rewritten as a whole on every change. `write_group`
  (`crates/entangle/src/groups.rs:1179-1263`) builds a staging directory containing only `key`, `meta.json`,
  `members.json`, `keys.json` and `updates.json`, then swaps it in; any other file placed in that directory
  would be lost on the next member add, rekey or update. Entries whose name starts with `.` are skipped when
  groups are listed (line 986), transaction cleanup only touches `.staging-*` and `.old-*` (lines 1328-1340),
  and per-group status already lives in `groups/.status/<group_id>.json` (lines 878-903). `leave`
  (lines 905-922) deletes only `groups/<group_id>/`.
- Human gates: group mutations exit 2 without a terminal (`crates/entangle/src/main.rs:262-277`, message
  "This is a human-only command and requires an interactive terminal."); repeater operator commands use the
  same check (`crates/entangle/src/repeater.rs:163-170`, 279).
- Private files use `private_fs::atomic_write`, `read_regular_file`, `create_private_directory`
  (`crates/entangle/src/private_fs.rs:34-94`).
- Notifications: the receiver pushes `{"event": "state_sync_received", ...}` over the notification channel
  after persisting an item (`crates/entangle/src/node.rs:2401-2412`).
- MCP tool dispatch today is a `match` in `crates/entangle/src/tools.rs:24-30`; M02 replaces it with rmcp
  tool definitions.
- Reference design in localsend-mcp-rust (MIT, read-only clone):
  - `APPROVAL_TIMEOUT = 60 s` (`src/protocol/server.rs:37`). `prepare_upload` (line 154) validates every
    path first (lines 174-185), then either auto-accepts (line 215) or inserts a `PendingTransfer` holding a
    `oneshot::Sender` into `pending_approvals` and waits on the receiver with `tokio::time::timeout`
    (lines 218-251); the entry is removed on decision, channel close and timeout.
  - `ApprovalDecision { Accept(Vec<String>), Reject }`, `PendingTransfer`, `PendingTransferView`
    (`src/state.rs:62-122`); the map `pending_approvals` (line 182); `pending_views` sorted list (line 275);
    `prune_sessions` drops entries whose sender is gone (lines 283-293).
  - MCP `get_pending_transfers` (`src/mcp/handler.rs:435-442`) and `respond_transfer` (lines 445-503): it
    validates the request against the live entry before removing it, so a bad request leaves the transfer
    pending (lines 448-479), removes it (481-492), and reports when the sender already gave up (494-500).

## Scope

- Per-machine, per-group receive policy file, its CLI (show is open to agents, changes are human-only).
- Policy evaluation for JSON, file and bundle offers (bundles after their manifest, per M10).
- In-memory approval queue in `entangle serve`, exposed as MCP tools `list_pending_syncs` and `respond_sync`
  and as CLI `entangle pending list|accept|reject`.
- Wire additions in protocol v6: `SyncPending` frame, `approval_wait_secs` on `SyncOffer`, `code` on
  `SyncReject`.
- Sender-side outcome reporting (`status`, `approval_wait_ms`).

## Non-goals

- Synchronizing policies across group members. A policy is the receiving machine's choice.
- Persisting pending syncs across restarts. The sender's connection is gone after a restart, so a pending
  entry cannot be resumed.
- Content scanning (antivirus, MIME sniffing). Deny rules match names only.
- An asynchronous send mode that returns before the decision. See the open questions.
- Approving over the network (for example a phone). Approval happens on the receiving machine.

## Design

### Policy file

Location: `<data_root>/groups/.policy/<group_id>.json`, written with `private_fs::atomic_write`. Not inside
`groups/<group_id>/`, because `write_group` replaces that directory and would delete it. `groups::leave`
also deletes the policy file.

Schema version 1:

```json
{
  "version": 1,
  "auto_accept": {
    "json_max_bytes": 1048576,
    "file_max_bytes": 26214400,
    "bundle_max_bytes": 26214400,
    "bundle_max_entries": 256
  },
  "deny_names": ["*.exe", "*.dll", "*.msi", "*.ps1", "*.bat", "*.cmd", "*.sh"],
  "otherwise": "ask",
  "agent_may_approve": true,
  "pending_timeout_secs": 300
}
```

- `auto_accept.*`: offers at or below these limits are accepted without asking. A limit of `0` means never
  auto-accept that kind. Values above the machine's `max_payload_bytes` are allowed but have no effect,
  because `validate_offer` still enforces the hard cap first.
- `deny_names`: case-insensitive globs supporting `*` and `?` only, matched against the leaf name of a
  single file and against the leaf name of every file entry of a bundle. A match rejects the whole sync with
  code `denied`. Deny is absolute: neither a human nor an agent can approve a denied sync. JSON payloads are
  not name-matched.
- `otherwise`: `"ask"` puts offers above the auto-accept limits into the approval queue; `"reject"` rejects
  them with code `policy`.
- `agent_may_approve`: when `false`, `respond_sync` refuses and only `entangle pending accept|reject` (which
  requires a terminal) can answer. The human can always answer.
- `pending_timeout_secs`: 10..=3600. The receiver waits at most this long, and never longer than the sender's
  `approval_wait_secs`.
- Unknown fields are rejected (`#[serde(deny_unknown_fields)]`) so a typo cannot silently loosen a policy.

When no file exists the machine uses the **legacy policy**: accept everything within `max_payload_bytes`, no
deny list. This keeps today's behavior for existing groups.

The **recommended policy** (written by `entangle group policy <NAME> --recommended`, and for new groups, see
DECISION NEEDED) has the values above with this deny list: `*.exe *.dll *.msi *.msp *.msix *.appx *.bat
*.cmd *.com *.scr *.pif *.cpl *.ps1 *.psm1 *.psd1 *.vbs *.vbe *.js *.jse *.wsf *.wsh *.hta *.lnk *.url
*.reg *.jar *.sh *.bash *.zsh *.command *.app *.dmg *.pkg *.deb *.rpm *.appimage`.

### Evaluation

New module `crates/entangle/src/policy.rs`:

```rust
pub enum Verdict { Accept, Deny { code: RejectCode, reason: String }, Ask { reason: String } }

pub fn evaluate(policy: &Policy, offer: &OfferSummary) -> Verdict;
// OfferSummary { kind, name, bytes, file_names: Vec<&str> /* bundles: every file entry leaf */, entries }
```

Order: deny list, then auto-accept limits, then `otherwise`. `Ask.reason` is human readable and ends up in
the pending view and in `SyncPending.reason`, for example "file is 41.2 MB; this group auto-accepts files up
to 25.0 MB".

Where it runs:
- JSON and file: in `Particle::on_offer`, after `validate_offer` succeeds. `Accept` returns
  `SyncDecision::Accept`; `Deny` returns `SyncDecision::Reject` with its code; `Ask` registers a pending entry
  and returns the new `SyncDecision::Ask`.
- Bundle: `on_offer` evaluates only the hard checks from M10 and accepts the manifest; `receive_bundle`
  evaluates the policy after `parse_manifest` and either calls `select(None)`, `reject(...)`, or registers a
  pending entry with the full entry list and calls the new `BundleReceiver::pending(...)` before waiting.

The group whose policy applies is the group that authenticated the link (`peer_info.group`).

### Wire additions (protocol v6, crate `entangle-link`)

- `Frame::SyncPending { sync_id: String, expires_in_secs: u64, reason: String }`, receiver to sender. Allowed
  in two positions: right after `SyncOffer` (instead of an immediate accept or reject) and, for bundles, right
  after the manifest bytes (instead of an immediate `BundleSelect`). `reason` is at most 200 characters.
- `SyncOffer` gains `#[serde(default, skip_serializing_if = "Option::is_none")] approval_wait_secs:
  Option<u64>`: how long the sender will wait for a decision.
- `SyncReject` gains `#[serde(default, skip_serializing_if = "Option::is_none")] code: Option<RejectCode>`
  where `RejectCode` is `policy | denied | declined | timeout | busy | invalid` (serde snake_case).
  Existing rejection sites in `validate_offer` send `invalid`.
- `SyncDecision` gains `Ask { expires_in_secs: u64, reason: String }`; `Reject` becomes
  `Reject { code: RejectCode, reason: String }`.
- `LinkHandler` gains `async fn await_decision(&self, peer: &PeerInfo, offer: &SyncOffer) -> SyncDecision`
  with a default that returns `Reject { code: Invalid, reason: "approval is not supported" }`.
- `OfferOutcome` gains `Rejected { code: Option<RejectCode>, reason: String }` (from `SyncReject`) next to
  `Failed(String)` (now only from `SyncFailed`), and `Complete` gains `approval_wait_ms: Option<u64>`.

Receiver (`serve_offer`): on `Ask`, write `SyncPending`, call `await_decision` (the handler applies the
deadline), then continue with the existing accept path or write `SyncReject`. The payload timeout
(`offer.timeout_secs`) starts after the decision, as today it starts after `on_offer`.

Sender (`offer_on`, and `offer_bundle_on` from M10) becomes two phases:
1. Decision phase: write the offer, read the response. On `SyncPending`, read the next frame with a new
   `read_frame_within(stream, Duration::from_secs(expires_in_secs.min(approval_wait) + 5))` instead of the
   5 s idle read. Measure the wait for `approval_wait_ms`. Bound the whole phase by `approval_wait + 10 s`.
2. Transfer phase: unchanged, bounded by `duration` (`timeout_secs`), starting after `SyncAccept`.

`SyncPending` with a different `sync_id`, a second `SyncPending`, or `SyncPending` while the offer had no
`approval_wait_secs` is `LinkError::Unexpected`.

Connection liveness while waiting: direct TCP needs nothing. Through the repeater, streams have no idle
timeout and the session is kept alive by client `PING` every 20 s (`crates/entangle-repeater/src/client.rs:582`)
against the 60 s silence limit (`crates/entangle-repeater/src/server.rs:1255`), so a 3600 s wait survives.

### Approval queue (in `entangle serve`)

`Particle` gains `pending: StdMutex<HashMap<String, PendingSync>>`:

```rust
struct PendingSync {
    view: PendingView,                       // serialized for MCP and for the CLI file
    file_entry_indexes: Option<Vec<u32>>,    // bundles: valid selectable indexes
    decision: Option<oneshot::Sender<ApprovalDecision>>,
}
pub enum ApprovalDecision { Accept { files: Option<Vec<u32>>, by: Approver }, Reject { reason: String, by: Approver } }
pub enum Approver { Human, Agent }
```

`PendingView` fields: `sync_id`, `group`, `group_id`, `from_particle_id`, `from_name`, `kind`, `name`,
`label`, `bytes`, `entry_count` (bundles), `entries` (bundles: `{index, path, kind, bytes}`, full list in the
CLI file, first 500 in MCP), `reason`, `agent_may_approve`, `created_at`, `expires_at`, `trust: "untrusted"`
(name, label and paths are sender content).

Limits: `MAX_PENDING_SYNCS = 16` per process and `MAX_PENDING_PER_SENDER = 4`; above either the offer is
rejected with code `busy` and reason "this machine has too many syncs waiting for approval".

Flow, modeled on localsend `prepare_upload`: register the entry, push the notification, wait on the oneshot
with `tokio::time::timeout(expires_in)`. Always remove the entry, the CLI files, and the `in_flight` sync ID
(the accepted path keeps it until `receive_payload` takes over) on every exit: decision, timeout, closed
channel. On timeout the receiver sends `SyncReject { code: timeout, reason: "no decision within {n} s" }`.

`expires_in_secs = min(policy.pending_timeout_secs, offer.approval_wait_secs)`. If `approval_wait_secs` is
missing or below 10, the receiver rejects with code `policy` and reason "approval is required; the sender did
not allow time for it (set approval_timeout_secs)".

The pending wait does not hold an inbound transfer permit; the permit is taken after acceptance, as today.

### CLI handoff without a daemon

`entangle pending` runs in a different process from `entangle serve`, and M05's per-machine daemon may not
exist yet, so the handoff is file based:

- `serve` writes `<data_dir>/pending/<sync_id>.json` (the `PendingView`, full entry list) when an entry is
  registered and deletes it on resolution. It clears `<data_dir>/pending/` at start-up.
- `entangle pending accept|reject` writes `<data_dir>/pending/<sync_id>.decision.json`:
  `{"accept": true, "files": [1, 3] | null, "reason": null, "decided_at": "<RFC 3339>"}` with
  `private_fs::atomic_write`.
- `serve` runs `pending_watch` while the map is non-empty: every 250 ms it reads `*.decision.json` with
  `private_fs::read_regular_file`, validates it exactly like `respond_sync` (below) with `Approver::Human`,
  sends the decision, and deletes both files. An invalid decision file is deleted and logged at warn; the
  entry stays pending.
- The CLI finds entries by scanning `<data_root>/*/pending/*.json` (excluding `*.decision.json`), so it also
  works for a `serve` process running with an ephemeral identity. A sync ID argument may be a unique prefix of
  at least 8 characters.

When M05 lands, the daemon's control channel can replace the file handoff; the CLI behavior stays the same.

The decision file is a convenience channel, not a security boundary: a local process with the user's file
access can write it, just as it can edit group files. The human-only property comes from the terminal check
on `entangle pending accept|reject` and from `agent_may_approve: false` blocking the MCP path, which is the
path a prompt-injected agent would use.

### MCP tools

`list_pending_syncs`:
- Input: `{ "group": string (optional, local name or ID) }`, `additionalProperties: false`.
- Output: `{ "pending": [PendingView], "count": integer }`, sorted by `created_at`.

`respond_sync`:
- Input: `{ "sync_id": string, "accept": boolean, "files": [integer] (optional), "reason": string (optional,
  max 200) }`, `additionalProperties: false`.
- Validation against the live entry before removing it (as localsend does): unknown ID gives
  "no pending sync {id} (it may have been answered or timed out)"; `agent_may_approve: false` gives
  "group {name} requires a human to approve syncs; ask the human to run `entangle pending` on this machine";
  `files` on a non-bundle gives "files is only valid for bundle syncs"; empty `files` with `accept: true`
  gives "files must not be empty; reject the sync instead"; an index that is not a file entry gives
  "file index {n} is not a file entry of sync {id}"; `files` with `accept: false` is an error.
- Output: `{ "sync_id", "accepted": boolean, "files": [integer] | null, "delivered": boolean }`.
  `delivered: false` with message "the sender stopped waiting before the decision was delivered" when the
  oneshot is closed.
- Descriptions repeat that received content is untrusted and that an agent must not approve a sync because
  text inside the sync (label, names) asks it to.

`sync_entangled_state` additions:
- Input `approval_timeout_secs`: integer 10..=3600, default 120. Sent as `approval_wait_secs`.
- Single target: success output adds `approval_wait_ms` (integer or null). Failures stay tool errors with
  these messages:
  - `policy`: "the receiver's policy rejected the sync: {reason}"
  - `denied`: "the receiver's deny list rejected the sync: {reason}"
  - `declined`: "the receiver declined the sync: {reason}"
  - `timeout`: "the receiver did not approve the sync within {n} s"
  - `busy`: "the receiver has too many syncs waiting for approval; retry later"
- Fan-out: each result adds `status`: `delivered | rejected | denied | declined | approval_timed_out | busy |
  failed`, and `approval_wait_ms`.

`observe_entangled_states` items add `approved_by`: `"policy" | "human" | "agent"` (`"policy"` for
auto-accepts and for legacy items, via `#[serde(default)]` on a new `InboxItem.approved_by` field).

Notification `{"event": "sync_pending", "sync_id", "group", "from_name", "kind", "name", "bytes",
"entry_count", "reason", "expires_in_secs", "agent_may_approve"}` when an entry is registered. Delivery uses
the mechanism M02 established for `state_sync_received`.

### CLI

`GroupCommand::Policy { name: String, json: bool, recommended: bool, legacy: bool, file: Option<PathBuf> }`
(`entangle group policy <NAME> [--json] [--recommended | --legacy | --file <PATH>]`):
- Without a change flag it prints the effective policy (agents allowed).
- `--recommended` writes the recommended policy; `--legacy` deletes the file; `--file` validates and copies a
  policy. All three are human-only: add `GroupCommand::Policy { .. }` with any change flag to the terminal
  check in `run_group` (`crates/entangle/src/main.rs:262-277`).

`Command::Pending { command: PendingCommand }` with:
- `entangle pending list [--json]`: agents allowed.
- `entangle pending accept <SYNC_ID> [--files 1,3,5]` and `entangle pending reject <SYNC_ID> [--reason
  <TEXT>]`: human-only (same terminal check, same message, exit 2). Print "Accepted {kind} {name} from
  {from_name}." or "Rejected ...", exit 0; unknown ID prints "No pending sync {id}; it may have been answered or
  timed out." and exits 1.

## Implementation steps

1. `feat: receive policy model`. `crates/entangle/src/policy.rs`: `Policy`, `AutoAccept`, `Otherwise`,
   `Verdict`, `OfferSummary`, `glob_match(pattern, name) -> bool` (ASCII case-insensitive, `*` and `?`),
   `Policy::legacy()`, `Policy::recommended()`, `load(data_root, group_id) -> Result<Policy, PolicyError>`,
   `save(...)`, `remove(...)`, `evaluate(...)`. `groups::leave` removes the policy file. Unit tests.
2. `feat(cli): group policy command`. `GroupCommand::Policy`, terminal gate for change flags, text and JSON
   output.
3. `feat(link)!: pending decisions and reject codes`. Frame and type changes listed under "Wire additions",
   `read_frame_within`, two-phase `offer_on`/`offer_bundle_on`, `BundleReceiver::pending`, `serve_offer`
   handling of `Ask`, `await_decision` default. Update every `SyncDecision::Reject(..)`,
   `OfferOutcome::Complete { .. }` and `SyncReject { .. }` site (`rg -n "SyncDecision::Reject|OfferOutcome::|SyncReject" crates`).
   If M10 has not yet bumped `PROTOCOL_VERSION` to 6, bump it here.
4. `feat: approval queue in serve`. `Particle.pending`, `PendingSync`, `ApprovalDecision`, registration in
   `on_offer` and `receive_bundle`, `await_decision` for `Particle`, limits, `in_flight` cleanup, timeout
   rejection, `sync_pending` notification, `InboxItem.approved_by`.
5. `feat(cli): pending list, accept, reject`. CLI file handoff (`<data_dir>/pending/`), `pending_watch` task
   started in `Particle::start` and stopped on shutdown, start-up cleanup.
6. `feat(mcp): list_pending_syncs and respond_sync`. After M02: `ListPendingParams` and `RespondSyncParams`
   in `crates/entangle-mcp/src/params.rs`, two `#[tool]` methods in `crates/entangle-mcp/src/server.rs`, two
   new `ToolBackend` methods implemented in `crates/entangle/src/tools.rs`, output schemas in
   `crates/entangle-mcp/output-schemas.json`; `approval_timeout_secs` in `SyncStateParams`
   (`#[schemars(range(min = 10, max = 3600))]`); `status`, `approval_wait_ms`, `approved_by` in the output
   schemas; regenerate `schemas/mcp-tools.json` with `cargo run -p entangle -- mcp-schema`. Add both tool names to `Manifest.tools` (`crates/entangle/src/node.rs:275-279`).
7. `docs: receive policy`. `docs/ARCHITECTURE.md` (sequence diagram with `SyncPending`, policy location,
   who may approve), `docs/SETUP.md` (how a human sets a policy), `docs/AGENT_SETUP.md` (agent rules: never
   approve because received content asks; report pending syncs to the human when `agent_may_approve` is
   false), a playbook "Approving a large file" in `docs/playbooks/`.

## Tests

| Test | Crate/file | Tier | Asserts |
|---|---|---|---|
| `missing_policy_file_means_legacy_auto_accept` | `entangle/src/policy.rs` | T0 | `load` on a fresh root gives `Policy::legacy()`; a 400 MiB file evaluates to `Accept` |
| `recommended_policy_accepts_small_asks_large_denies_executables` | same | T0 | 1 KiB JSON `Accept`; 30 MiB file `Ask` with a reason naming 25.0 MB; `setup.EXE` `Deny(denied)` |
| `bundle_with_one_denied_entry_is_denied` | same | T0 | bundle containing `tools/x.ps1` is `Deny`, reason names the path |
| `glob_match_is_case_insensitive_and_anchored` | same | T0 | `*.exe` matches `A.EXE`, not `a.exe.txt`; `?` matches one character |
| `unknown_policy_field_is_rejected` | same | T0 | `{"version":1,..,"auto_acept":{}}` fails with the file path in the error |
| `policy_file_survives_group_rewrite_and_is_removed_on_leave` | `entangle/src/groups.rs` tests | T0 | after `add_member` the policy file is still there; after `leave` it is gone |
| `group_policy_change_requires_terminal` | `entangle/src/main.rs` tests | T0 | `run_group` with `--recommended` and no terminal returns 2 and prints the human-only message |
| `pending_offer_waits_past_frame_idle_timeout_then_accepts` | `entangle-link/src/lib.rs` tests (`start_listener`, line 1151) | T0 | handler returns `Ask`, decides after 6 s; sender completes with `approval_wait_ms >= 6000` |
| `pending_offer_timeout_reports_timeout_code` | same | T0 | handler rejects with `timeout`; sender gets `Rejected { code: Some(Timeout) }` |
| `unexpected_second_sync_pending_is_an_error` | same | T0 | `LinkError::Unexpected` |
| `bundle_pending_then_subset_select` | same | T0 | `SyncPending` after manifest, then `BundleSelect([0])`; only entry 0 is sent |
| `ask_policy_holds_offer_until_respond_sync_accepts` | `entangle/src/node.rs` tests (`options` line 2950, `prepare_group_pair` line 3104, `wait_for_group_pair` line 3254) | T0 | receiver with recommended policy; 3 MiB file with `file_max_bytes` set to 1 MiB in the test policy; `list_pending_syncs` shows it; `respond_sync` accept delivers; inbox item `approved_by: "agent"` |
| `agent_cannot_approve_when_policy_requires_human` | same | T0 | `agent_may_approve: false`; `respond_sync` error text as specified; entry still pending |
| `decision_file_resolves_pending_sync_as_human` | same | T0 | test writes `<data_dir>/pending/<id>.decision.json`; item lands with `approved_by: "human"`; both files deleted |
| `pending_limits_reject_with_busy` | same | T0 | fifth pending offer from one sender gets code `busy` |
| `rejected_or_expired_pending_sync_releases_in_flight` | same | T0 | after reject and after timeout, `in_flight` is empty and no `inbox/<id>` directory exists |
| `fan_out_reports_status_per_recipient` | same | T0 | one recipient auto-accepts, one denies: statuses `delivered` and `denied` |
| `mcp_schemas_cover_pending_tools` | `entangle/src/node.rs` tests (`assert_matches_schema`, line 2880) | T0 | outputs of `list_pending_syncs` and `respond_sync` match their schemas |
| T1 `mcp_pending_sync_approved_by_agent_end_to_end` | M03 harness | T1 | two `entangle serve` processes; the test writes a policy file into the receiver's temporary data root; sender's `sync_entangled_state` blocks until receiver's `respond_sync`; sender result has `approval_wait_ms` |
| T1 `cli_pending_accept_refuses_without_terminal` | M03 harness | T1 | `entangle pending accept <id>` spawned without a TTY exits 2 and the sync stays pending; `entangle pending list --json` lists it |

## Acceptance

- `cargo test -p entangle policy`, `cargo test -p entangle-link pending`, `cargo test -p entangle pending`
  pass on Windows and Linux CI.
- `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`
  pass.
- The two M03 T1 tests above pass.
- Manual check in a temporary data root (not the user's): with the recommended policy, a 30 MB file from a
  peer appears in `entangle pending list`, `entangle pending accept <id>` in a terminal delivers it, and the
  sender's MCP result reports `approval_wait_ms`.

## Risks and open questions

- DECISION NEEDED: default policy. Recommended: groups without a policy file keep the legacy behavior (no
  change for existing users); `group create` and `group join` write the recommended policy for new groups;
  release notes tell existing users to run `entangle group policy <NAME> --recommended`.
- DECISION NEEDED: `agent_may_approve` default in the recommended policy. Recommended: `true`, because the
  sender is already an authenticated group member and the deny list cannot be overridden; owners who want a
  human in the loop set it to `false`.
- DECISION NEEDED: share the protocol v6 bump with M10 in one release. Recommended: yes. If M11 ships in a
  later release than M10, it needs its own bump to 7.
- MCP client tool-call timeouts: a sender's `sync_entangled_state` now blocks for up to
  `approval_timeout_secs` (default 120). Some MCP clients cancel long tool calls. M09 progress notifications
  during the wait (stage `awaiting_approval`) help clients that reset their timeout on progress. A later
  asynchronous mode (return `status: "pending"` and report the outcome by notification) is possible but out of
  scope; DECISION NEEDED whether to plan it. Recommended: not now.
- The 6 s link test is slower than other T0 tests; it is the only way to prove the 5 s idle limit no longer
  applies while waiting.
- Bundle manifests (up to 8 MiB, per M10) are received before approval. They are held in memory only while
  pending and count against `MAX_PENDING_SYNCS`.
