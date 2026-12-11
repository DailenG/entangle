# M12: Repeater multi-group sessions and flow control

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | None for T0 work; [M06](M06-container-network-lab.md) for the optional T2 latency and slow-receiver checks |
| Unblocks | Closing issue #34 (phase 3 repeater part) and the "Known limits (v1)" note in `docs/ARCHITECTURE.md` |
| Size | L |
| Wire protocol change | Yes, repeater session protocol only: additive and negotiated, so old and new clients and repeaters interoperate. End-to-end link bytes and `PROTOCOL_VERSION` (5) are unchanged |
| Human touch points | Owner approves the repeater wire change and the default window size; the operator of each hosted repeater upgrades it (any order relative to clients) |

## Goal

(a) A device that belongs to several groups can reach members of every one of them through one repeater
session, instead of only members of its first group. (b) One slow stream no longer stalls the other streams
of the same repeater session: per-stream credit windows replace unbounded waiting in the repeater and client
readers. Both changes work with unmodified older clients and older repeaters.

## Current state

Verified at commit `a33763e`:

Node side (`crates/entangle/src/node.rs`):
- `first_repeater_group` (lines 417-428) returns the first group, in name order (groups are sorted by name
  then ID, `crates/entangle/src/groups.rs:1002-1007`), that is not outdated and has keys in the key ring.
- `repeater_loop` (line 784) gates on it (lines 815 and 829), carries the comment
  `// TODO(#34 phase 3): the repeater keys sessions by device, not group.` (line 844), and connects with
  `repeater_client::connect(&config.url, static_private, repeater_public, &group)` (lines 868-873).
- The session health check reconnects when the first group changes (lines 987-995).
- `refresh_relay_directory` (line 1065) dials every listed peer with `Route::Tunnel` and no discovery hint;
  `dial` (line 2057) then tries every local non-outdated, non-leaving group in turn (lines 2070-2095), because
  the end-to-end link is bound to one group's PSK.
- `self.repeater` in `find_particles` reports only `configured`, `connected`, `relay_only` (lines 1250-1254;
  schema `schemas/mcp-tools.json:45-53`).
- Effect: if device A is in groups `alpha` and `beta` and device B only in `beta`, A declares `alpha`, B
  declares `beta`, and neither can open a relayed stream to the other (`OPEN_FAIL` "target offline or not in
  your group", `crates/entangle-repeater/src/server.rs:1298-1309`). There is no test for this case; the
  nearest is `repeater_uses_active_group_when_outdated_group_sorts_first` (node.rs line 5356).

Repeater session protocol (`crates/entangle-repeater/src`):
- Session Hello is the JSON payload of Noise `IK` message 1 (`client.rs:166-210`). The client sends
  `{"v": 1, "mode": "session", "group": group}` (`client.rs:215-230`) and accepts message 2 when its JSON has
  `"ok": true` (`client.rs:199`); other reply fields are ignored.
- The server parses `struct Hello { v, mode, group, invite, label }` (`server.rs:187-193`) without
  `deny_unknown_fields` (no type in the workspace uses it), so unknown Hello fields are ignored today.
  It rejects `v != 1` and invalid groups (8 lowercase hex, `valid_group` at lines 1064-1071) by not sending
  message 2 and recording a failed handshake (lines 575-592). Ten failures from one IP within 60 s trigger a
  5-minute cooldown (`MAX_FAILED_HANDSHAKES`, `HANDSHAKE_FAILURE_WINDOW`, `HANDSHAKE_COOLDOWN`, lines 36-38).
- Live sessions are `HashMap<[u8; 32], Peer>` keyed by device key, `Peer { key, session_id, group: String,
  since, tx }` (lines 120-126, `type Peers` at line 149). A second session from the same key replaces the first and sends it
  `CLOSE` (lines 633-648). At most 256 sessions (line 599).
- `OPEN` routes only to a target whose `group` equals the caller's (line 1298); `LIST` returns peers with the
  same group as `[{"key": hex, "since_secs": n}]` (lines 1501-1523). The client parses only `key` and
  `since_secs` and ignores other entry fields (`client.rs:968-989`).
- Group IDs are routing metadata, not part of enrollment: the device store has no group field
  (`crates/entangle-repeater/src/store.rs`, `Device` at line 45) and `docs/ARCHITECTURE.md` says the session
  group "is ephemeral routing metadata, not an enrollment property".
- Frames: `kind:u8 | stream:u32 BE | body`, kinds `OPEN 0x01` to `PONG 0x09`, `MAX_DATA = 60 * 1024`
  (`wire.rs:5-31`, `encode`/`decode` lines 58-89). Unknown kinds are ignored by the server (`server.rs:1545`) but
  forwarded by the client reader to the control queue (`client.rs:740-744`), where `list_frame` treats any
  non-`LIST_REPLY` frame as `ClientError::Protocol` (`client.rs:894-918`). A repeater must therefore never
  send a new frame kind to an old client.

Head-of-line blocking:
- Server: each relayed stream gets two bounded per-link queues of 32 frames plus forwarder tasks into the
  target session's queue of 32 frames (lines 1346-1373, session queue at line 632). The reader forwards
  `DATA` with `enqueue(&link.outbound, ..)`, which awaits when that link's queue is full (lines 1424-1452).
  While it waits, the reader reads nothing else from that session: other streams, `LIST`, `PING`. The code
  says so: "a slow stream can apply backpressure to all streams on this session" (lines 1346-1347).
- Client: the reader forwards `DATA`/`CLOSE` to the stream's route channel of 32 frames with an awaited send
  (`client.rs:714-723`, channel at line 757); the stream pump writes into a 64 KiB `tokio::io::duplex`
  (line 756) and blocks when the application does not read. A slow consumer therefore blocks the whole
  client reader, including `LIST_REPLY` and `PONG`.
- `docs/ARCHITECTURE.md:162-165` lists this as the v1 known limit and names "per-stream credit windows" as
  the follow-up.

Issue #34 ("Groups + one-code onboarding"), Design: "Repeater sessions declare a list of groups (repeater
protocol v2)"; Plan step 3: "Group-bound links, multi-group mDNS and repeater protocol v2". mDNS already caps
advertised groups at 8 (`crates/entangle-resonance/src/lib.rs:472`). Issue #12 defines the repeater as blind
relay with per-device enrollment; nothing in it requires groups at enrollment.

Test helpers to reuse:
- `crates/entangle-repeater/src/integration_tests.rs`: `start_server` (line 45),
  `start_server_with_options` (line 53), `enroll` (line 102), `rejected_without_msg2` (line 112),
  `open_sessions` (line 143), `exchange_payload` (line 318); tests
  `sessions_route_large_streams_and_isolate_groups` (line 215) and
  `simultaneous_bidirectional_transfers_on_two_streams_finish_without_deadlock` (line 338).
- `crates/entangle/src/node.rs` tests: `start_test_repeater` (line 3136), `write_repeater_config`
  (line 3154), `enroll_with_test_repeater` (line 3168), `prepare_test_repeater_pair` (line 3192),
  `wait_for_repeater` (line 3208), `insert_test_group` (line 3035),
  `relay_only_particles_exchange_json_and_files_through_repeater` (line 5270).

`ServerConfig { listen, path, root, requests }` (`server.rs:94-99`) is built at
`crates/entangle/src/repeater.rs:302`, `crates/entangle/src/node.rs:3142` and
`crates/entangle-repeater/src/integration_tests.rs:62`.

## Scope

- Session Hello and reply capability negotiation (`groups`, `caps`, `window`).
- Multi-group sessions in the repeater (routing, `LIST`), client and node.
- `WINDOW_UPDATE` frame and per-stream credit in repeater and client, used only when both ends of a relayed
  stream negotiated it.
- `entangle repeater serve --stream-window-kib`.
- Status reporting (`self.repeater.groups`, `self.repeater.flow_control`) and docs.

## Non-goals

- Changing enrollment, invites, requests, the device store or the repeater's Noise pattern.
- Updating a session's groups in place. A change of local groups reconnects the session, as today.
- More than 8 groups per session.
- Credit for control frames, fairness or priorities between streams beyond FIFO, bandwidth caps.
- Flow control on mixed links (one end old): those keep today's behavior, including head-of-line blocking.
- Any change to the end-to-end Noise link, `PROTOCOL_VERSION` or mDNS.

## Design

### (a) Multi-group sessions

Option 1, one session per group: needs sessions keyed by `(key, group)` instead of key (the store replaces a
second session from the same key, `server.rs:633-648`), N WebSockets, N Noise handshakes and N heartbeats per
device, N slots of the 256-session cap, an ambiguous choice of which session receives an `INCOMING` for a
device, and N dialers in the node. Rejected.

Option 2, one session declaring a list (recommended, matches issue #34): additive Hello fields.

Client Hello (new clients):

```json
{"v": 1, "mode": "session", "group": "<first>", "groups": ["<first>", "<second>"], "caps": ["groups", "window"]}
```

- `group` stays and equals `groups[0]`, so an old repeater (which ignores unknown fields) behaves exactly as
  today.
- New repeater validation, before message 2 (same no-oracle rule as today): if `groups` is present it has 1
  to `MAX_SESSION_GROUPS = 8` entries, each `valid_group`, no duplicates, and contains `group`; otherwise
  `groups = [group]`. `caps` is optional; unknown cap strings are ignored. Invalid input is a failed handshake
  without message 2.
- Why `v` stays 1: an old repeater rejects `v: 2` without message 2 and counts it as a failed handshake, so a
  client that probes `v: 2` and falls back to `v: 1` could trigger the 5-minute per-IP cooldown for every
  device behind the same NAT. Additive fields need no probe.

Repeater reply (message 2 payload):

```json
{"ok": true, "caps": ["groups", "window"], "window": 524288}
```

`caps` is the intersection of the client's caps and the repeater's enabled features; `window` is present
when `window` is in `caps`. Old clients only check `ok` (`client.rs:199`). A new client talking to an old
repeater sees no `caps` and runs in legacy mode: effective groups are `[groups[0]]`, no flow control.

Routing: `Peer.group: String` becomes `Peer.groups: Vec<String>` (sorted) plus `Peer.caps: SessionCaps
{ groups: bool, window: bool }`. `OPEN` succeeds when the caller's and target's group sets intersect;
otherwise `OPEN_FAIL` "target offline or not in your group" as today. `LIST` returns every other session
whose groups intersect the caller's, each entry `{"key", "since_secs", "groups": [shared group IDs]}`; old
clients ignore `groups`.

Privacy: the repeater now sees all of a device's declared group IDs at once, so it can link them. Today it
sees one per session. Group IDs remain public routing identifiers (ARCHITECTURE.md); the group PSK and the
membership-bound static key remain the security boundary. Document this in ARCHITECTURE.md.

Node:
- `first_repeater_group` is replaced by `repeater_groups(&self) -> Vec<String>`: every group that is not
  outdated, not leaving, and has keys in the key ring, in the same name order as today, truncated to 8. Today's
  `first_repeater_group` does not check `meta.leaving`, so `groups[0]` equals today's choice except when the
  first group is being left, where skipping it is the intended fix. If truncation happens, warn once per
  process: "repeater sessions carry at most 8 groups; {names} are not reachable through the repeater".
- `repeater_loop` connects with the list; the `TODO(#34 phase 3)` comment is removed. The health check
  reconnects when `repeater_groups()` differs from the list the session was opened with.
- `refresh_relay_directory` passes each entry's `groups` to a new `dial_with_group_hint(route, hint)` that
  restricts `dial`'s candidate groups to the hint when it is non-empty (no change for legacy repeaters, whose
  entries have no `groups`). This avoids handshakes with the wrong group's PSK.
- `find_particles` adds `self.repeater.groups` (effective declared group names, empty when disconnected) and
  `self.repeater.flow_control` (bool).

### (b) Per-stream credit windows

New frame kind `WINDOW_UPDATE = 0x0A`, body exactly 4 bytes, a big-endian `u32` increment. The value
`WINDOW_UNLIMITED = u32::MAX` means "this stream is not flow controlled" (its other end is a legacy client).

Constants (`wire.rs`): `DEFAULT_STREAM_WINDOW = 512 * 1024`, `MIN_STREAM_WINDOW = 64 * 1024`,
`MAX_STREAM_WINDOW = 4 * 1024 * 1024`, `DATA_CREDIT_FLOOR = 1024`. A `DATA` frame costs
`max(body.len(), DATA_CREDIT_FLOOR)` credit; the floor bounds the number of queued frames per window to
`window / 1024` even if a sender writes tiny frames. The window must be at least `MAX_DATA` (60 KiB) so one
full frame always fits; `MIN_STREAM_WINDOW` guarantees it.

A stream is flow controlled when both its sessions negotiated `window`. The repeater, which knows both
sessions' caps, starts every stream:
- On a successful `OPEN` from a window session, it sends that session `WINDOW_UPDATE(stream, window)` if the
  target negotiated `window`, else `WINDOW_UPDATE(stream, WINDOW_UNLIMITED)`. This is also the first positive
  `OPEN` acknowledgement the protocol has had (`client.rs:955-962` documents its absence).
- To a window target it sends `INCOMING` followed by `WINDOW_UPDATE(incoming_id, window or UNLIMITED)`.
- To a legacy session it never sends `WINDOW_UPDATE`.

Credit rules for a flow-controlled stream, per direction:
- The sender starts with 0 credit and may send `DATA` only when `credit >= cost`; it reads at most
  `min(MAX_DATA, credit)` bytes from the application and waits while `credit < DATA_CREDIT_FLOOR`.
- The receiver, after writing a `DATA` body into the stream's duplex (that is, after the application made
  room), adds the frame's cost to `pending_grant`; when `pending_grant >= window / 4` it sends
  `WINDOW_UPDATE(pending_grant)` and resets it. A receiver only returns credit it consumed, so outstanding
  bytes never exceed `window`. Because the threshold is below `window - DATA_CREDIT_FLOOR`, a sender is never
  left waiting on ungranted credit.
- The repeater enforces both directions in the shared `LinkState` (today `{source_closed, target_closed}`,
  `server.rs:144-148`), adding `window_mode: bool`, `credit_to_target: u32`, `credit_to_source: u32`, each
  initialized to `window`. `DATA` with cost above the credit, or a `WINDOW_UPDATE` that would raise credit
  above `window` or has an increment below 1, is a violation: the repeater sends `CLOSE` to both ends of that
  stream, removes the link and logs at debug "stream exceeded its flow-control window". The session stays up.
  The repeater forwards each valid `WINDOW_UPDATE` to the other end with the peer stream ID, like `DATA`.
- Queues: for flow-controlled links the per-link queues get capacity `2 * window / DATA_CREDIT_FLOOR + 4`
  and are filled with `try_send` (credit makes overflow impossible for a compliant peer; overflow is treated
  as a violation). The reader therefore never awaits a slow stream. Legacy links keep capacity 32 and the
  awaited `enqueue`. The per-link forwarder tasks still await the target session's queue, which only reflects
  that session's WebSocket speed and is shared FIFO among its streams.
- Client: the route map value becomes `Route { tx, flow: Arc<StreamFlow> }` with
  `StreamFlow { mode: Pending | Window | Unlimited, credit, notify: tokio::sync::Notify, window }`. The reader
  handles `WINDOW_UPDATE` (credit add, mode switch, violation closes the stream with `CLOSE`) and delivers
  `DATA` with `try_send` for window streams (capacity as above), awaited send for unlimited ones. A window
  session's newly opened stream is in `Pending` (no sending) until its first `WINDOW_UPDATE`.

Memory: per flow-controlled link direction, at most `window` bytes of `DATA` bodies (512 KiB by default)
plus at most `window / 1024` frame headers. Today a link direction can hold 32 frames of up to 60 KiB in its
link queue (about 1.9 MiB) plus a share of the session queue.

Throughput: a single relayed stream is limited to about `window / RTT`, where RTT is client to repeater to
client. 512 KiB gives about 10 MiB/s at 50 ms and 2.5 MiB/s at 200 ms. The repeater operator can change it
with `entangle repeater serve --stream-window-kib <64..=4096>` (default 512); the repeater announces it in the
reply so clients size their queues from it.

### Compatibility matrix

| Client | Repeater | Groups | Flow control |
|---|---|---|---|
| old | old | one (today) | none (today) |
| new | old | `groups` ignored by the repeater; client uses `[groups[0]]`, same as today | none: no `caps` in reply |
| old | new | `[group]` | none for that session; streams between it and a new client get `WINDOW_UNLIMITED` on the new side; no new frame kind reaches the old client |
| new | new | up to 8 | on streams where both ends are new |

## Implementation steps

1. `feat(repeater): window frame and constants`. `wire.rs`: `WINDOW_UPDATE`, `WINDOW_UNLIMITED`,
   `DEFAULT_STREAM_WINDOW`, `MIN_STREAM_WINDOW`, `MAX_STREAM_WINDOW`, `DATA_CREDIT_FLOOR`,
   `MAX_SESSION_GROUPS = 8`, `pub fn data_cost(len: usize) -> u32`, `pub fn window_update(stream, inc) ->
   Frame`, `pub fn parse_window_update(&Frame) -> Result<u32, WireError>` (body must be 4 bytes). Unit tests.
2. `feat(repeater): negotiate groups and caps in the session hello`. `server.rs`: `Hello` gains
   `groups: Option<Vec<String>>`, `caps: Option<Vec<String>>`; validation; `Peer.groups`, `Peer.caps`;
   reply with `caps` and `window`; intersection routing in `OPEN` and `LIST`; `LIST` entries gain `groups`.
   `ServerConfig` gains `stream_window: u32` and `features: ServerFeatures { groups: bool, window: bool }`
   (`ServerFeatures::all()` in production; `ServerFeatures::legacy()` lets tests emulate a v1 repeater).
   Update the three `ServerConfig` construction sites. `RepeaterCommand::Serve` gains
   `#[arg(long, default_value_t = 512, value_parser = clap::value_parser!(u32).range(64..=4096))]
   stream_window_kib: u32`.
3. `feat(repeater): multi-group client sessions`. `client.rs`: `connect(url, private, repeater_public,
   groups: &[String])` (replaces the `group: &str` parameter; update every caller), Hello with `groups` and
   `caps`, reply parsing into `SessionInfo { groups: Vec<String>, flow_control: bool, window: u32 }`
   exposed by `RepeaterClient::session_info()` and `RepeaterDialer::session_info()`;
   `DirectoryEntry.groups: Vec<String>` (empty when absent). Add `#[cfg(test)] pub(crate) async fn
   connect_legacy(url, private, repeater_public, group: &str)` that sends exactly today's v1 Hello.
4. `feat(repeater): per-stream credit in the repeater`. `LinkState` credit fields, initial `WINDOW_UPDATE`s
   on `OPEN`, enforcement and forwarding, `try_send` queues for window links, violation handling. Replace the
   comment at `server.rs:1346-1347` with one describing the window rule.
5. `feat(repeater): per-stream credit in the client`. `Routes` value with `StreamFlow`, reader handling,
   pump credit wait and grant logic in `make_stream`, `Pending` start state for window sessions.
6. `feat: declare all groups to the repeater`. `node.rs`: `repeater_groups`, `repeater_loop`,
   `run_repeater_session(groups: &[String])`, health check, `dial_with_group_hint`, `find_particles` fields;
   remove `first_repeater_group` and the TODO. Add `self.repeater` properties `groups` (array of strings) and
   `flow_control` (boolean), both required: in `crates/entangle-mcp/output-schemas.json` followed by
   `cargo run -p entangle -- mcp-schema` if M02 has landed, otherwise directly in `schemas/mcp-tools.json`
   (lines 45-53).
7. `docs: repeater sessions carry several groups and flow control`. `docs/ARCHITECTURE.md` Quantum Repeater
   section (Hello fields, reply caps, `WINDOW_UPDATE`, compatibility matrix, privacy note) and replace "Known
   limits (v1)" with the remaining limit (mixed old/new links); `docs/SETUP.md` repeater serve flag;
   `deploy/systemd/entangle-repeater.service` unchanged unless the operator wants a non-default window.

## Tests

| Test | Crate/file | Tier | Asserts |
|---|---|---|---|
| `window_update_frames_roundtrip_and_reject_bad_bodies` | `entangle-repeater/src/wire.rs` | T0 | 4-byte body roundtrip; 3- and 5-byte bodies rejected; `data_cost(10) == 1024`, `data_cost(61440) == 61440` |
| `multi_group_sessions_route_on_shared_group` | `entangle-repeater/src/integration_tests.rs` (`start_server`, `enroll`, `client::connect`) | T0 | A declares `[aaaaaaaa, bbbbbbbb]`, B `[bbbbbbbb]`, C `[cccccccc]`; A and B list each other with `groups: [bbbbbbbb]`; A to B stream carries 200 KiB; C to A gets `OPEN_FAIL` |
| `invalid_groups_hello_gets_no_msg2` | same, with `rejected_without_msg2` (line 112) | T0 | 9 groups, duplicate groups, `groups` without `group`, uppercase hex: each rejected without message 2 |
| `legacy_client_on_new_repeater_sees_no_new_frames` | same, with `connect_legacy` | T0 | legacy session lists a new session, exchanges a 1 MiB stream both ways with it, `LIST` still works afterwards (no stray frame in its control queue) |
| `new_client_on_legacy_repeater_falls_back` | same, server with `ServerFeatures::legacy()` | T0 | `session_info()` reports `groups == [first]`, `flow_control == false`; stream transfer works |
| `slow_stream_does_not_stall_other_streams` | same | T0 | A opens streams S1 and S2 to B; B accepts both but never reads S1; A writes 4 MiB on S1 and 1 MiB on S2; B reads all of S2 within 5 s and `LIST` answers within 2 s. Fails on `a33763e` (head-of-line blocking) |
| `window_violation_closes_only_that_stream` | same, raw frames via `RepeaterClient::send_frame`/`recv_frame` | T0 | a client that sends `DATA` beyond its credit receives `CLOSE` for that stream; another stream on the same session still transfers; session stays open |
| `mixed_link_uses_unlimited_window` | same | T0 | new client opening to a legacy client receives `WINDOW_UPDATE(UNLIMITED)` and transfers 1 MiB |
| existing `sessions_route_large_streams_and_isolate_groups`, `simultaneous_bidirectional_transfers_on_two_streams_finish_without_deadlock`, `stream_half_close_allows_a_reply_after_request_eof` | same | T0 | still pass unchanged in assertions (helpers updated for the `groups` parameter) |
| `member_of_second_group_syncs_through_repeater` | `entangle/src/node.rs` tests (`prepare_test_repeater_pair` line 3192, `insert_test_group` line 3035, `wait_for_repeater` line 3208) | T0 | relay-only A in groups `alpha` (sorts first, B not a member) and `beta`; relay-only B only in `beta`; A sends JSON and a file to B through the repeater; fails on `a33763e` |
| `repeater_status_reports_declared_groups` | same | T0 | `find_particles` `self.repeater.groups` lists both group names; output matches schema (`assert_matches_schema`, line 2880) |
| `group_change_redeclares_repeater_groups` | same | T0 | adding a group to A reconnects its session and the new group appears in `self.repeater.groups` within 5 s |
| T2 `relayed_throughput_under_latency` | M06 container lab | T2 | with `tc netem delay 50ms` on both client links, one 64 MiB relayed sync completes; record MiB/s for the 512 KiB and 2048 KiB windows in the pull request |
| T2 `slow_receiver_does_not_block_second_sync` | M06 container lab | T2 | receiver container throttled to 1 Mbit/s on one sync; a second sync from the same sender through the same repeater session finishes in normal time |
| T2 `netlab_head_of_line_is_documented` (defined in M06) | M06 container lab | T2 | keep it recording; add a variant where the 64 MiB sync and the JSON sync share one sender and one repeater session, and assert the JSON sync completes within 2 s while the 64 MiB sync runs |

## Acceptance

- `cargo test -p entangle-repeater` passes, including the new tests; `slow_stream_does_not_stall_other_streams`
  and `member_of_second_group_syncs_through_repeater` fail when run against the code at `a33763e` (state this
  in the pull request, run once with the new test cherry-picked onto `a33763e`).
- `cargo test -p entangle repeater` passes.
- `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`
  pass on Windows and Linux CI.
- `rg -n "TODO\(#34" crates` prints nothing; `rg -n "first_repeater_group" crates` prints nothing.
- `docs/ARCHITECTURE.md` no longer lists head-of-line blocking as a general limit; it states that it remains
  only for streams with an old client on one end.
- If M06 exists: both T2 checks pass and the throughput numbers are in the pull request.

## Risks and open questions

- DECISION NEEDED: does an additive, negotiated repeater wire change need the owner's sign-off under the
  AGENTS.md rule for wire changes, and should it be called "repeater protocol v2" in docs even though `v`
  stays 1 on the wire? Recommended: yes to sign-off; call it "repeater session capabilities: groups,
  window" and keep `v: 1`, because a `v: 2` probe risks the handshake cooldown.
- DECISION NEEDED: default stream window. Recommended: 512 KiB (lower memory per stream than today, about 10
  MiB/s per stream at 50 ms RTT). Alternative: 1 MiB for better long-distance throughput at twice the memory.
- DECISION NEEDED: maximum groups per session. Recommended: 8, the same cap as mDNS advertisements.
- The repeater learns the full set of a device's group IDs. Acceptable under the current model (group IDs are
  public routing identifiers), but it is new correlation data; owners who care can run a separate repeater
  per group (separate `repeater.json` is not supported per group today; note as a limitation, not planned).
- Mixed links still block head-of-line on the old side. Upgrading all clients removes it; release notes should
  say so.
- The first byte of a flow-controlled stream waits for the repeater's initial `WINDOW_UPDATE` (one extra hop
  of latency). End-to-end Noise already waits a round trip for its handshake, so the added delay is small.
- A hosted repeater upgrade is an operator action (Docker image or systemd unit). Clients and repeaters can
  upgrade in any order; nothing breaks in either order per the matrix above.
