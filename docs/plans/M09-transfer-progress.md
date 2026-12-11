# M09: Transfer progress for sync_entangled_state

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M02](M02-rmcp-sdk-port.md) (rmcp server, `ToolCall`, `serve_session`) |
| Unblocks | [M10](M10-multi-file-and-folder-sync.md) (per-file progress reuses the tracker), [M05](M05-per-machine-daemon.md) daemon progress events (optional consumer) |
| Size | M |
| Wire protocol change | No (progress is computed from local counters; no frame is added or changed) |
| Human touch points | None |

## Goal

When an MCP client calls `sync_entangled_state` with a progress token, send MCP `notifications/progress`
while the payload is hashed and streamed to each target, and finish with `progress == total` before the tool
result. Without a token nothing changes and no work is done. The same progress data is exposed as a
serializable snapshot so the [M05](M05-per-machine-daemon.md) daemon can publish it to its own local
subscribers.

## Current state

Paths are relative to the repository root at commit `a33763e`; rmcp paths are relative to
`~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/rmcp-3.13.0/`.

- A sync is one tool call that returns only after every receiver verified size and SHA-256 (tool
  description in `schemas/mcp-tools.json`). There is no progress output of any kind; for a 512 MB file
  (default cap, `--max-payload-mb` `default_value_t = 512`, `crates/entangle/src/config.rs:46-51`) the agent
  sees nothing until the call returns or times
  out (`timeout_secs` up to 3600, `crates/entangle/src/node.rs:1639-1643`).
- Order of work in `Particle::sync_state` (`node.rs:1499-1714`):
  1. Resolve targets into `plans: Vec<TargetPlan>` (`node.rs:1574-1633`); `TargetPlan` is
     `{ peer, target, particle_id, name, group_id, group_name }` (`node.rs:191-198`). Duplicates are removed
     (`seen` set), so `particle_id` is unique per plan.
  2. For `state`, write the JSON to `<data_root>/<short id>/outbox/<uuid>.json` (`self.data_dir`,
     `node.rs:1644-1655`).
  3. Hash the whole payload once with `hash_file(path) -> Result<(u64, String)>` (`node.rs:1670`, body at
     `node.rs:2836-2855`: 64 KiB reads, SHA-256, byte count).
  4. Single target: `self.send_file(&plan, &payload)` (`node.rs:1696`). Fan-out (`particle_ids` or
     `group`): `fan_out_send` (`node.rs:1716-1813`) first fails targets that do not accept the kind or are
     over their size limit (`node.rs:1724-1747`), then runs `send_file` in a `JoinSet` with at most
     `MAX_CONCURRENT_SENDS = 4` at once (`node.rs:51`, `node.rs:1755-1766`).
- `send_file` (`node.rs:1815-1958`): checks accepts and size again (`node.rs:1836-1848`), creates the
  per-target `sync_id` (`node.rs:1849`), tries a direct Noise link and then the repeater
  (`node.rs:1858-1904`), picks the route string `"direct"` or `"repeater"` (`node.rs:1905`), opens the file
  (`node.rs:1918`), and calls `entangle_link::offer_on(stream, SyncOffer{..}, source, Duration::from_secs(timeout_secs))`
  (`node.rs:1921-1935`). It then checks `OfferOutcome::Complete { sha256 }` against the local hash
  (`node.rs:1938-1949`) and returns `SentState { sync_id, route, elapsed_ms }` (`node.rs:1953-1957`).
- The byte loop on the sending side is `send_payload` in `crates/entangle-link/src/lib.rs:724-749`: it reads
  up to `MAX_PLAINTEXT` bytes (`65535 - 16 = 65519`, `crates/entangle-transport/src/lib.rs:24-32`) into a
  fresh buffer, sends it with `stream.send(&chunk).await?` (`lib.rs:745`) and adds to `sent`
  (`lib.rs:746`). It is called from `offer_on` (`lib.rs:623-660`) after `SyncAccept` (`lib.rs:635-643`)
  and before waiting for `SyncComplete`/`SyncFailed` (`lib.rs:646-656`). `offer` (`lib.rs:607-620`) wraps
  `offer_on`. The only non-test caller of `offer_on` is `node.rs:1921`.
- The receive side: `serve_offer` (`crates/entangle-link/src/lib.rs:839-875`) accepts and hands a
  `PayloadReader` to `LinkHandler::on_accepted`; `PayloadReader::next_chunk` (`lib.rs:243-258`) applies the
  5 s per-chunk idle timeout (`FRAME_IDLE_TIMEOUT`, `lib.rs:20`). The node's loop is
  `while let Some(chunk) = payload.next_chunk()` in `receive_payload` (`node.rs:2324-2333`). Completion
  pushes `state_sync_received` (`node.rs:2402-2414`). There is no MCP request on the receiving side.
- The repeater route uses the same `send_file`/`offer_on` path with `Route::Tunnel` (`node.rs:1893-1896`).
- Sizes known before hashing: the serialized JSON length (`let bytes = serde_json::to_vec(..)`,
  `node.rs:1650`) and the file's `metadata` (`node.rs:1657-1662`, used today only for `is_file()`).
- Wire frames: `Frame` enum (`crates/entangle-link/src/lib.rs:70`), `SyncOffer` (`lib.rs:143-160`). Neither
  carries progress, and nothing in this milestone needs one to.
- After [M02](M02-rmcp-sdk-port.md): the sync tool method gets a `RequestContext<RoleServer>`, passes
  `ToolCall { cancel }` (non-exhaustive, built inside `entangle-mcp`) to `ToolBackend::sync_state`, and
  `ParticleTools` calls `Particle::sync_state(serde_json::to_value(params))`.

rmcp 3.13.0 facts (verified):

- Progress token: `RequestContext.meta: RequestMetaObject` (`src/service.rs:1499-1507`) and
  `RequestMetaObject::get_progress_token() -> Option<ProgressToken>` (`src/model/meta.rs:439-441`). rmcp
  moves the request's `_meta` into the context (`service.rs:1989-2003`).
- Sending: `Peer<RoleServer>::notify_progress(ProgressNotificationParam) -> Result<(), ServiceError>`
  (`src/service/server.rs:1005`); `ProgressNotificationParam::new(token, progress: f64)`,
  `.with_total(f64)`, `.with_message(impl Into<String>)` (`src/model.rs:1855-1896`). Not deprecated.
- Gating: rmcp tracks each request's progress token and drops progress for a cancelled request; progress
  sent from a spawned task is matched to the newest live request that named the token
  (`service.rs:661-678`, `service.rs:1890-1935`). After the response is sent the request is finished
  (`service.rs:1849`), so progress must be flushed before the tool returns.
- Client side for tests: `send_cancellable_request` returns a `RequestHandle` whose `progress_token` was
  added to the request (`service.rs:809-814`, `service.rs:1137`); `ProgressDispatcher` with
  `subscribe(token)` (`src/handler/client/progress.rs:20`, `progress.rs:65`); rmcp's own example test is
  `tests/test_progress_subscriber.rs`.
- MCP rule (spec 2025-06-18, "Progress"): progress is only for requests that carried a `progressToken`, and
  the progress value must increase with each notification. Receives have no request, so MCP progress does
  not apply to them.

## Scope

- Sending progress for `sync_entangled_state`, JSON and file, single target and fan-out, direct and
  repeater routes, including the hashing phase.
- A byte callback in `entangle-link` (`offer_on_with_progress`) and in `hash_file`.
- A transport-neutral tracker in the `entangle` crate (`crates/entangle/src/progress.rs`) with a
  serializable snapshot.
- A throttled MCP reporter in `entangle-mcp` (`crates/entangle-mcp/src/progress.rs`) and its wiring in
  `EntangleServer::sync_entangled_state` and `ParticleTools`.
- Docs: `docs/AGENT_SETUP.md` (agents may pass a progress token), `docs/ARCHITECTURE.md` (sequence diagram
  note).

## Non-goals

- Receive-side MCP progress (no request, no token). Receive progress for status output belongs to
  [M04](M04-status-doctor-and-structured-logs.md) or [M05](M05-per-machine-daemon.md) if wanted; see Risks.
- Resume, multi-file transfer ([M10](M10-multi-file-and-folder-sync.md)), flow control on the repeater
  ([M12](M12-repeater-multi-group-and-flow-control.md)).
- Changing the tool schema. Progress travels in `_meta.progressToken` and `notifications/progress`, which
  are protocol-level and not part of `inputSchema`.
- Emitting progress through `notifications/message` (that would reach every agent session in M05 and wake
  agents that cannot act on it).

## Design

### Units and total

Progress is counted in work units so that every state change increases the value (the MCP rule) and an
empty file still has a defined total. Let `size` be the payload size in bytes (from hashing) and `n` the
number of planned targets (`plans.len()` after the planning loop ends at `node.rs:1633`, after duplicate removal; identifiers that never
resolved are not targets).

- Hashing stage: `size` units for bytes hashed plus 1 unit when the hash is done.
- Each target: 1 unit when its Noise link is established (route known), `size` units for bytes handed to
  the link, 1 unit when it finishes (delivered or failed). A failed target is credited with all of its
  remaining units at once.
- `total = (size + 1) + n * (size + 2)`; finished work equals `total` exactly when every target has
  finished.

`size` is at most 512 MiB by default and `n` at most 32 (`MAX_SEND_TARGETS`, `node.rs:50`), so `total` fits
easily in `u64` and is exact in `f64` (below 2^53).

### entangle-link: byte callback

```rust
pub async fn offer_on_with_progress<R, P>(
    stream: SecureStream,
    offer: SyncOffer,
    source: R,
    duration: Duration,
    on_sent: P,
) -> Result<OfferOutcome, LinkError>
where
    R: AsyncRead + Unpin + Send,
    P: FnMut(u64) + Send;
```

`offer_on` becomes a one-line call of it with `|_| {}`. `send_payload` gains `on_sent: &mut P` and calls
`on_sent(sent)` with the cumulative count right after `sent += length as u64` (`lib.rs:746`). It is never
called for a rejected offer. "Sent" means accepted by the local Noise stream (the TCP send buffer, or the
repeater WebSocket); the receiver may lag by a few buffers, and on the repeater route by whatever the
repeater queues (see M12). The final "delivered" state comes only from `SyncComplete` with a matching hash,
so the last notification is still truthful.

### entangle: tracker (`crates/entangle/src/progress.rs`, new)

```rust
pub trait ProgressSink: Send + Sync {
    /// Called on every change. `urgent` is true for state changes; byte updates are not urgent.
    fn report(&self, progress: &SyncProgress, urgent: bool);
}

#[derive(Clone, Debug, PartialEq, serde::Serialize)]
pub struct SyncProgress {
    pub kind: &'static str,          // "json" | "file" (kind_name, node.rs:2857)
    pub name: String,                // payload leaf name
    pub bytes: u64,                  // payload size
    pub phase: Phase,                // "hashing" | "sending" | "finished"
    pub hashed: u64,
    pub progress: u64,               // done units
    pub total: u64,                  // total units
    pub targets: Vec<TargetProgress>,
}

#[derive(Clone, Debug, PartialEq, serde::Serialize)]
pub struct TargetProgress {
    pub particle_id: String,
    pub name: String,
    pub state: TargetState,          // "pending" | "sending" | "verifying" | "delivered" | "failed"
    pub sent: u64,
    pub route: Option<&'static str>, // "direct" | "repeater"
    pub sync_id: Option<String>,
}

pub struct ProgressTracker { sink: Arc<dyn ProgressSink>, state: std::sync::Mutex<SyncProgress> }

impl ProgressTracker {
    pub fn new(sink: Arc<dyn ProgressSink>, kind: &'static str, name: &str, size_hint: u64, targets: &[(String, String)]) -> Self;
    pub fn hashed(&self, bytes: u64);                                   // cumulative; not urgent
    pub fn hash_done(&self, size: u64);                                 // authoritative size; urgent
    pub fn connected(&self, particle_id: &str, route: &'static str, sync_id: &str); // urgent
    pub fn sent(&self, particle_id: &str, sent: u64);                   // cumulative; not urgent; "verifying" when sent == bytes (urgent then)
    pub fn finished(&self, particle_id: &str, ok: bool);                // urgent; idempotent
}
```

- `size_hint` seeds `bytes` and `total` so hashing progress is visible: `bytes.len()` for JSON
  (`node.rs:1650`) and `metadata.len()` for files (`node.rs:1657`). The `(path, name, cleanup)` tuple at
  `node.rs:1644` gains this fourth value. `hash_done(size)` replaces `bytes` with the hashed size, which is
  the authority (a file that changed between `metadata` and hashing gets a corrected total; the MCP
  reporter never lets the reported value go backward).
- `progress` is recomputed from the target list on every call (at most 32 entries), under the mutex, then
  the sink is called with the lock released (clone the snapshot only when the sink is called; the MCP sink
  below does not clone at all on throttled calls because it gets a reference). Decision: the tracker calls
  the sink on every change; throttling belongs to the consumer, because M05 subscribers may want a
  different rate than MCP.
- `phase` is `hashing` before `hash_done`, `finished` once every target is `delivered` or `failed`,
  `sending` otherwise.
- `SyncProgress::message(&self) -> String` (exact formats, used by MCP and by tests):
  - hashing: `hashing {name}: {hashed}/{bytes} bytes`.
  - one target: `sending {name} to {target}: {sent}/{bytes} bytes via {route}`; `verifying`:
    `waiting for {target} to verify {name}`; `delivered`: `delivered {name} to {target}`; `failed`:
    `failed to deliver {name} to {target}`; `pending` (before the link is up): `connecting to {target}`.
  - several targets: `sending {name} to {n} recipients: {delivered} delivered, {failed} failed, {active} in progress, {sum_sent}/{n*bytes} bytes`,
    and when finished `sent {name} to {n} recipients: {delivered} delivered, {failed} failed`.
  Byte counts are plain integers so tests can compare exactly.

### entangle: node wiring

- `Particle::sync_state(self: &Arc<Self>, args: Value)` keeps its signature (26 call sites in `node.rs` tests)
  and becomes `self.sync_state_with_progress(args, None).await`.
- New `pub async fn sync_state_with_progress(self: &Arc<Self>, args: Value, sink: Option<Arc<dyn ProgressSink>>) -> Result<Value, String>`
  holds today's body. After the payload is staged (`node.rs:1669`) and before hashing, when `sink` is
  `Some`, build `Arc<ProgressTracker>` with the size hint and
  `plans.iter().map(|p| (p.particle_id.clone(), p.name.clone()))`. With `None`
  no tracker exists and the only added cost is an `Option` check per chunk.
- `hash_file(path: &Path, mut on_hashed: impl FnMut(u64) + Send) -> Result<(u64, String)>` calls
  `on_hashed(size)` after each `size += read` (`node.rs:2852`). `sync_state_with_progress` passes
  `|n| tracker.hashed(n)` or `|_| {}`, then calls `tracker.hash_done(size)`.
- `send_file(&self, plan, payload, progress: Option<&ProgressTracker>)`: after a route is chosen
  (`node.rs:1905`) call `progress.connected(&plan.particle_id, link_path, &sync_id)`; replace
  `entangle_link::offer_on(..)` at `node.rs:1921` with `offer_on_with_progress(.., |sent| if let Some(p) = progress { p.sent(&plan.particle_id, sent) })`.
- Finishing is done by the callers so every early `return Err` inside `send_file` is covered:
  - single target (`node.rs:1696`): `let sent = self.send_file(&plan, &payload, tracker.as_deref()).await;`
    then `tracker.finished(&plan.particle_id, sent.is_ok())`.
  - fan-out task (`node.rs:1763`): same, inside the spawned task (the tracker is an `Arc` clone).
  - targets rejected up front in `fan_out_send` (`node.rs:1724-1747`): `tracker.finished(&plan.particle_id, false)`.
  `fan_out_send` and `send_file` gain a `tracker: Option<Arc<ProgressTracker>>` /
  `Option<&ProgressTracker>` parameter.
- No change to receive code, frames, `SyncOffer`, or the 5 s chunk timeout.

### entangle-mcp: reporter (`crates/entangle-mcp/src/progress.rs`, new)

```rust
pub const PROGRESS_INTERVAL: Duration = Duration::from_millis(250);

#[derive(Clone)]
pub struct ProgressReporter { inner: Arc<ReporterInner> }   // ReporterInner { tx: mpsc::Sender<Update>, throttle: std::sync::Mutex<Throttle> }

impl ProgressReporter {
    /// `message` is only evaluated when a notification is actually queued.
    pub fn report(&self, progress: u64, total: u64, urgent: bool, message: impl FnOnce() -> String);
}

pub(crate) struct ProgressPump { reporter: ProgressReporter, done: CancellationToken, task: JoinHandle<()> }
impl ProgressPump {
    pub(crate) fn spawn(peer: Peer<RoleServer>, token: ProgressToken) -> Self;
    pub(crate) fn reporter(&self) -> ProgressReporter;
    pub(crate) async fn finish(self);   // drain queued updates, then stop
}
```

Throttle rules in `report` (state: last emitted progress, last emit time, both `None` at start; time from
`tokio::time::Instant` so tests can pause the clock):

1. Skip if `total == 0`.
2. Skip if `progress <= last_progress` (MCP requires strictly increasing values; this also drops the
   duplicate "finished" call).
3. If not `urgent`, skip if `now - last_emit < PROGRESS_INTERVAL`.
4. Otherwise record `progress` and `now`, build the message, and `try_send` it on a channel of capacity 64.
   On `Full`, `tracing::debug!("progress update dropped")` and move on; the next update carries newer
   numbers, and the final one is urgent.

Urgent updates (link up, verifying, finished, hash done) are at most 4 per target plus 1, so with 32
targets at most 129, plus at most 4 timed updates per second. A "every 5 percent" trigger was considered and
dropped: on a LAN it would fire 20 times within a few milliseconds and give the agent nothing to act on.

The pump task loops on `tokio::select! { biased; update = rx.recv() => ..., () = done.cancelled() => ... }`.
For each update it calls
`peer.notify_progress(ProgressNotificationParam::new(token.clone(), progress as f64).with_total(total as f64).with_message(message)).await`;
on error it stops sending (the transport is gone). On `done` it sends whatever `rx.try_recv()` still holds,
then exits. `finish` cancels `done` and awaits the task, so every update reported before `finish` reaches
the transport before the tool result is returned.

### entangle-mcp: tool method and `ToolCall`

- `ToolCall` gains `pub progress: Option<ProgressReporter>`.
- `EntangleServer::sync_entangled_state` (from M02): before calling the backend,
  `let pump = ctx.meta.get_progress_token().map(|token| ProgressPump::spawn(ctx.peer.clone(), token));`
  and `ToolCall::new(ctx.ct.clone(), pump.as_ref().map(ProgressPump::reporter))`. After the `select!` with
  `ctx.ct.cancelled()` resolves (either branch), `if let Some(pump) = pump { pump.finish().await }`, then
  return the result. On cancellation rmcp's gate drops anything left (`service.rs:1890-1900`).
- `find_entangled_particles` and `observe_entangled_states` ignore progress tokens (they are fast).

### entangle: adapter (`crates/entangle/src/tools.rs`)

```rust
struct McpProgress(entangle_mcp::ProgressReporter);
impl crate::progress::ProgressSink for McpProgress {
    fn report(&self, p: &SyncProgress, urgent: bool) {
        self.0.report(p.progress, p.total, urgent, || p.message());
    }
}
```

`ParticleTools::sync_state` calls
`self.particle.sync_state_with_progress(args, call.progress.map(|r| Arc::new(McpProgress(r)) as Arc<dyn ProgressSink>))`.

### Example on the wire

Request: `{"jsonrpc":"2.0","id":7,"method":"tools/call","params":{"_meta":{"progressToken":"t7"},"name":"sync_entangled_state","arguments":{"particle_id":"ab12","file_path":"/tmp/a.bin"}}}`.
Notifications (1 MiB file, one target, `size = 1048576`, `total = 1048577 + 1048578 = 2097155`):

```
{"jsonrpc":"2.0","method":"notifications/progress","params":{"progressToken":"t7","progress":1048577,"total":2097155,"message":"connecting to particle-b"}}
{"jsonrpc":"2.0","method":"notifications/progress","params":{"progressToken":"t7","progress":1048578,"total":2097155,"message":"sending a.bin to particle-b: 0/1048576 bytes via direct"}}
{"jsonrpc":"2.0","method":"notifications/progress","params":{"progressToken":"t7","progress":2097154,"total":2097155,"message":"waiting for particle-b to verify a.bin"}}
{"jsonrpc":"2.0","method":"notifications/progress","params":{"progressToken":"t7","progress":2097155,"total":2097155,"message":"delivered a.bin to particle-b"}}
```

then the unchanged tool result. Timed updates appear before the first line while hashing (the first
`hashed` call is always sent because nothing was sent yet, then at most every 250 ms) and between the
second and third lines while bytes stream.

### Fan-out and the M05 daemon

- One MCP request, one token, one aggregate progress value across all targets; per-target detail is in the
  message and in `SyncProgress.targets`. Concurrency stays `MAX_CONCURRENT_SENDS = 4`; queued targets stay
  `pending` and contribute 0 until their link is up.
- In [M05](M05-per-machine-daemon.md) each MCP session has its own `Peer`, and progress is bound to the
  request's token through that session's `RequestContext`, so only the session that started the sync sees
  its progress. Nothing is broadcast to other sessions.
- `SyncProgress` is `serde::Serialize`. If M05 wants local progress events (for example for a status
  watcher), it wraps the MCP sink and its own sink in one `ProgressSink` and publishes
  `{"event":"state_sync_progress", ...SyncProgress fields}` at its own rate. The name
  `state_sync_progress` is reserved for that use; M09 does not emit it.

### Wire compatibility

Confirmed no wire change: progress is derived from `send_payload`'s local counter and the hashing loop;
`Frame` and `SyncOffer` are untouched; peers on 0.7.x interoperate. The MCP surface gains only
`notifications/progress`, sent only to clients that asked with a token.

## Implementation steps

1. Link callback. In `crates/entangle-link/src/lib.rs` add `offer_on_with_progress`, make `offer_on` call it
   with `|_| {}`, add the `on_sent` parameter to `send_payload`. Add the two link tests below. Commit:
   "link: report bytes sent during an offer".
2. Tracker. Add `crates/entangle/src/progress.rs` (`ProgressSink`, `SyncProgress`, `Phase`,
   `TargetProgress`, `TargetState`, `ProgressTracker`, `SyncProgress::message`) with `mod progress;` in
   `crates/entangle/src/main.rs` next to the other modules. `Phase` and `TargetState` use
   `#[serde(rename_all = "lowercase")]`. Unit tests below. Commit: "entangle: sync progress tracker".
3. Node wiring. In `node.rs` add `sync_state_with_progress`, make `sync_state` delegate, add the callback
   parameter to `hash_file`, the tracker parameter to `fan_out_send` and `send_file`, the `finished` calls at
   both call sites and for up-front rejections, and switch `node.rs:1921` to `offer_on_with_progress`. Node
   tests below. Commit: "node: track progress of state syncs".
4. MCP reporter. Add `crates/entangle-mcp/src/progress.rs` (`PROGRESS_INTERVAL`, `ProgressReporter`,
   `ProgressPump`), export `ProgressReporter` and `PROGRESS_INTERVAL` from `lib.rs`, add
   `progress: Option<ProgressReporter>` to `ToolCall` and to `ToolCall::new`, and wire the pump into
   `EntangleServer::sync_entangled_state`. Unit and client tests below. Commit: "mcp: progress notifications
   for sync_entangled_state".
5. Adapter. `McpProgress` in `crates/entangle/src/tools.rs`; `ParticleTools::sync_state` calls
   `sync_state_with_progress`. Commit: "entangle: forward sync progress to MCP".
6. Docs. `docs/AGENT_SETUP.md` near line 525: one paragraph saying that clients which send
   `_meta.progressToken` with `sync_entangled_state` receive `notifications/progress` (units, message text,
   final value equals total before the result), and that agents should not poll or retry while progress is
   advancing. `docs/ARCHITECTURE.md` sequence diagram (`ARCHITECTURE.md:89-103`): add
   `A-->>A: MCP notifications/progress (if a token was sent)` between the payload stream and `SyncComplete`.
   Commit: "docs: sync progress".

## Tests

T0 unless noted.

`crates/entangle-link/src/lib.rs` tests module:

- `offer_reports_cumulative_sent_bytes`: same setup as `handshake_and_multichunk_offer_roundtrip`
  (`lib.rs:1179`), 210 KiB payload, `offer_on_with_progress` with a closure pushing into a `Vec<u64>`;
  assert strictly increasing, last equals `210 * 1024`, length equals
  `(210 * 1024).div_ceil(MAX_PLAINTEXT)`.
- `rejected_offer_reports_no_progress`: `RejectingHandler` (`lib.rs:1121`); outcome is `Failed`, the
  vector is empty.

`crates/entangle/src/progress.rs` tests (a `RecordingSink` stores `(SyncProgress, bool)` per call):

- `single_target_reaches_total`: size hint 1000, one target: `hashed(1000)`, `hash_done(1000)`, `connected`,
  `sent(500)`, `sent(1000)`, `finished(ok)`; recorded `progress` values are non-decreasing, the last equals
  `total == 1001 + 1002`, last phase `finished`, last target state `delivered`, `urgent` flags are
  `[false, true, true, false, true, true]`.
- `failed_target_is_credited_in_full`: two targets, one finishes failed after `sent(10)`; `progress` jumps
  by `size + 2 - (1 + 10)` for it; totals still match at the end.
- `empty_payload_has_a_defined_total`: size 0, three targets: `total == 1 + 3 * 2`; finishing all reaches it.
- `hash_done_corrects_the_size_hint`: hint 100, `hash_done(120)`: `bytes == 120` and `total` uses 120.
- `finished_is_idempotent`: calling `finished` twice does not change `progress` and the second call is not
  urgent.
- `messages_have_exact_text`: one assertion per format string listed in Design.

`crates/entangle/src/node.rs` tests (reuse the two-particle setup of
`mutual_group_members_link_sync_and_label_inbox_items`, `node.rs:3326`, and the three-particle setup of
`group_and_subset_sends_filter_by_authenticated_group`, `node.rs:3796`):

- `sync_with_progress_reports_to_total`: 300 KiB temp file to one peer via `sync_state_with_progress` with a
  `RecordingSink`; result is delivered; recorded progress is non-decreasing and ends at `total`; the target's
  route is `direct`; its `sync_id` equals the result's `sync_id`.
- `fan_out_progress_tracks_each_target`: `group` send to two peers; final snapshot has two targets, both
  `delivered`, `progress == total`, phase `finished`.
- `sync_without_sink_is_unchanged`: existing tests already cover `sync_state`; add one assertion that
  `sync_state` and `sync_state_with_progress(args, None)` return the same keys for a JSON send.
- Repeater route: extend `relay_only_particles_exchange_json_and_files_through_repeater` (`node.rs:5270`)
  with a `RecordingSink` on the file send and assert the target route is `repeater`.

`crates/entangle-mcp/src/progress.rs` tests (`#[tokio::test(start_paused = true)]`; the pump is replaced by
reading the channel directly through a `pub(crate)` constructor `ProgressReporter::for_test(capacity)`
returning `(ProgressReporter, mpsc::Receiver<Update>)`):

- `timed_updates_are_at_most_every_250_ms`: 100 non-urgent reports with increasing progress, advancing the
  clock 10 ms between them (t = 0 to 990 ms); exactly 4 updates are queued (t = 0, 250, 500, 750).
- `urgent_updates_bypass_the_interval`: two urgent reports 1 ms apart with increasing progress; both queued.
- `progress_never_repeats_or_decreases`: reports 5, 5 (urgent), 3 (urgent), 6; queued values are `[5, 6]`.
- `message_is_built_only_when_queued`: a counter in the closure equals the number of queued updates.
- `zero_total_is_skipped`.

`crates/entangle-mcp/tests/tools.rs` (rmcp client over duplex, as in M02):

- `sync_progress_arrives_before_the_result`: Mock `sync_state` reports three urgent updates (1/3, 2/3,
  3/3) through `call.progress` and returns `{"delivered": true, "group": null}`; the client uses
  `send_cancellable_request` and a `ProgressDispatcher` subscription for `handle.progress_token`; the
  client handler appends `"progress:<n>"` to a shared `Vec<String>` in `on_progress`, and the test appends
  `"result"` after `await_response`; the vector equals
  `["progress:1", "progress:2", "progress:3", "result"]` and the last notification has `total == 3`.
- `no_token_means_no_reporter`: plain `call_tool` (no token); the Mock records `call.progress.is_none()`.
- `cancelled_sync_stops_progress`: Mock reports one update, then waits on `call.cancel`; the client cancels;
  no further notification arrives within 500 ms.

T1 (needs [M03](M03-lab-fixtures-and-process-e2e.md)): `progress_over_stdio` in the M03 process harness:
two `entangle serve` processes, 8 MiB file with `_meta.progressToken`; at least two `notifications/progress`
lines appear on stdout before the response line, values strictly increase, and the last equals `total`.

## Acceptance

1. `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`, and
   `cargo test --workspace` succeed; the new test names above appear in the output.
2. `cargo run --quiet -p entangle -- mcp-schema > target/mcp-tools.json` and
   `git diff --no-index --exit-code schemas/mcp-tools.json target/mcp-tools.json` print nothing (no schema
   change).
3. `git diff a33763e -- crates/entangle-link/src/lib.rs` shows no change to `enum Frame` or
   `struct SyncOffer` (wire unchanged).
4. After M03 exists: the T1 test `progress_over_stdio` passes.

## Risks and open questions

- DECISION NEEDED: receive-side progress. Default: none over MCP (no request to attach it to); keep the
  existing `state_sync_received` push only. If the owner wants agents told that a large transfer has
  started, add a `state_sync_incoming` push in a later milestone; it would wake every connected agent once
  per transfer.
- DECISION NEEDED: progress units. Default: the unit scheme above (bytes plus state steps), with the human
  meaning in `message`. Alternative: report bytes only and accept that state changes without new bytes are
  invisible (MCP forbids repeating a value).
- "Sent" can run ahead of the receiver, most on the repeater route, where the repeater queues frames
  (head-of-line limit in `docs/ARCHITECTURE.md` "Known limits", addressed by
  [M12](M12-repeater-multi-group-and-flow-control.md)). The bar can sit at "waiting for X to verify" for a
  while; the message says so.
- Clients that never send a progress token (the common case today [INFERENCE]) see no change. Whether omp and
  Claude Code attach tokens to `tools/call` is not verified here.
- [M10](M10-multi-file-and-folder-sync.md) will send several files per call; it should reuse
  `ProgressTracker` with `bytes` as the sum of all files rather than add a second mechanism.
