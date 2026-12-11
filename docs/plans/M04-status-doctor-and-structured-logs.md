# M04: Status, doctor and structured logs

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | None (independent of M02; can land before or after it) |
| Unblocks | [M06](M06-container-network-lab.md), [M07](M07-windows-sandbox-lab.md); reused by [M05](M05-per-machine-daemon.md) |
| Size | M |
| Wire protocol change | No |
| Human touch points | None. All checks are read-only and never elevate, never call `sudo`, `pkexec` or UAC. |

## Goal

Give humans and agents one read-only command that says what the local Entangle node is doing
(`entangle status`) and one that says why it might not work (`entangle doctor`), both with a stable JSON
form and stable exit codes. Add machine-readable logs (`--log-format json`, `--log-file PATH`) so lab
drivers ([M06](M06-container-network-lab.md), [M07](M07-windows-sandbox-lab.md)) and the daemon
([M05](M05-per-machine-daemon.md)) can collect evidence without scraping text.

## Current state

Verified at commit `a33763e` unless marked otherwise.

CLI and logging

- Commands are `serve` (default), `node`, `scan`, `group`, `peer`, `repeater`
  (`crates/entangle/src/main.rs:48-81`). There is no `status` or `doctor` command. Issue #11 proposes an
  `entangle status`; [M05](M05-per-machine-daemon.md) owns the daemon, this milestone owns the command.
- Logging is initialized once in `run()` with `tracing_subscriber::fmt()`, an `EnvFilter` built from
  `--log-level` (falls back to `info` on a bad filter) and `.with_writer(std::io::stderr)`
  (`crates/entangle/src/main.rs:156-163`). Output format is always human text. Stdout belongs to MCP
  (`serve` passes `tokio::io::stdout()` to the MCP server at `crates/entangle/src/main.rs:236-238`).
- `--log-level` / `ENTANGLE_LOG_LEVEL`, default `info`, doc string "all logs go to stderr"
  (`crates/entangle/src/config.rs:58-65`).
- Workspace `tracing-subscriber = { version = "0.3", features = ["env-filter"] }` (`Cargo.toml:38`);
  `Cargo.lock` resolves 0.3.23. In that version the `json` feature enables `tracing-serde`, `serde` and
  `serde_json` (`tracing-subscriber-0.3.23/Cargo.toml`, `[features] json`), `SubscriberBuilder::json()`,
  `flatten_event`, `with_current_span` and `with_span_list` are gated on it
  (`tracing-subscriber-0.3.23/src/fmt/mod.rs:783-835`), and `std::fs::File` already implements
  `MakeWriter` (`tracing-subscriber-0.3.23/src/fmt/writer.rs:704`), so no `tracing-appender` crate is
  needed. Default features include `tracing-log`; `init()` installs the `log` bridge
  (`tracing-subscriber-0.3.23/src/fmt/mod.rs:497-520`), so `log` records from `mdns-sd` already reach the
  tracing output.
- `scan` browses once and prints a table or `--json` (`crates/entangle/src/main.rs:171-200`) using
  `entangle_resonance::scan` (`crates/entangle-resonance/src/lib.rs:359-380`). Note `scan` passes a random
  `ParticleId` as "own id", so the local node's own advertisement is included in the result.

Runtime state that exists today (all in memory, only reachable through the MCP tool
`find_entangled_particles`)

- `Particle` fields (`crates/entangle/src/node.rs:156-196`): `_identity` (with `persistent`),
  `repeater: RwLock<Option<RepeaterDialer>>`, `repeater_configured: AtomicBool`, `relay_directory`,
  `link_port_fallback: bool`, `resonator`, `inbox`, `in_flight`, `options`.
- Port fallback: bind `0.0.0.0:<link_port>`; on `AddrInUse` warn and bind port 0, setting
  `link_port_fallback = true` (`crates/entangle/src/node.rs:248-267`). Relay-only binds nothing.
- `identity_warning()` builds the "Another Entangle process on this machine holds the saved identity
  and/or port" warning (`crates/entangle/src/node.rs:391-408`).
- `find_particles` already reports `self.identity`, `self.link_port_fallback`,
  `self.repeater.{configured,connected,relay_only}` and `self.warning`
  (`crates/entangle/src/node.rs:1221-1285`).
- The repeater loop discards connect errors: `Ok(Err(error)) => { let _ = error; info!(host, fingerprint,
  "unable to connect to repeater"); ...` (`crates/entangle/src/node.rs:878-880`). The reason for a failed
  repeater connection is therefore not available anywhere.
- Repeater sessions use the first non-outdated group the key ring holds (`first_repeater_group`,
  `crates/entangle/src/node.rs:417-428`).
- mDNS start failures are logged at most once per minute ("unable to start mDNS discovery; it will be
  retried", `crates/entangle/src/node.rs:572-582`).

Identity

- `identity::claim` takes an exclusive `try_lock` on `<data_root>/identity.lock`; on `WouldBlock` the
  process logs "another Entangle process holds the identity" and runs with an ephemeral identity
  (`crates/entangle/src/identity.rs:36-121`). `identity::is_running(root)` reports whether the lock is
  held (`crates/entangle/src/identity.rs:123-135`). `identity::read_saved(root)` reads the identity and
  `noise_static.key` without locking (`crates/entangle/src/identity.rs:138-175`). The lock file contains no
  holder information (no PID).
- `Options::data_root()` is `--data-dir` or `dirs::data_dir()/entangle` (`crates/entangle/src/config.rs:68-77`).
- Private files are written via `private_fs::atomic_write` (mode 0600 on Unix) and directories via
  `private_fs::create_private_directory` (0700) (`crates/entangle/src/private_fs.rs:34-50,94-124`).

Repeater

- `repeater status` prints only `configured: yes|no`, `url host`, `repeater fingerprint` from
  `<data_root>/repeater.json` (`crates/entangle/src/repeater.rs:423-441`); it does not contact the repeater.
- `entangle_repeater::client::ClientError` variants: `WebSocket`, `Io`, `Noise`, `Protocol`,
  `HandshakeTimeout`, `SessionClosed`, `RequestTimeout`, `Busy`, `Json`
  (`crates/entangle-repeater/src/client.rs:37-66`). A repeater that does not accept the device (wrong
  pinned key, unenrolled, revoked) closes the socket without Noise message 2, which the client reports as
  `Protocol` (stream end or a Close frame; a reset surfaces as `WebSocket` through `message?`)
  (`crates/entangle-repeater/src/client.rs:185-193`; the server-side behavior is exercised by
  `rejected_without_msg2` in `crates/entangle-repeater/src/integration_tests.rs:112-137`). These cases
  cannot be told apart on the client.
- A new session for a device key replaces the existing one and closes it
  (`crates/entangle-repeater/src/server.rs:633-650`). Consequence for this milestone: a diagnostic tool must
  never open a repeater session with the node's key while that node is running.

mDNS (mdns-sd 0.21.4 as locked in `Cargo.lock`; paths below are inside its crate source, found under
`~/.cargo/registry/src/index.crates.io-*/mdns-sd-0.21.4` after any build)

- `Resonator::start` creates a `ServiceDaemon`, registers with `enable_addr_auto()` and browses
  `_entangle._tcp.local.` (`crates/entangle-resonance/src/lib.rs:190-237`). No interface selection, no
  monitor, no metrics are used.
- mdns-sd exposes `ServiceDaemon::monitor() -> Receiver<DaemonEvent>` (`src/service_daemon.rs:571-575`),
  `get_metrics()` returning counters only (`src/service_daemon.rs:621-625`, `Metrics = HashMap<String,i64>`
  at line 278), `enable_interface` / `disable_interface` (lines 717-735). `DaemonEvent` is
  `#[non_exhaustive]` with `Announce`, `Error`, `IpAdd(IpAddr)`, `IpDel(IpAddr)`, `NameChange`, `Respond`
  (`src/service_daemon.rs:4492-4515`).
- Per-interface multicast join failures are only logged at `debug` and the interface is skipped
  (`add_interface`, `src/service_daemon.rs:2108-2160`); `IpAdd` is emitted only after a successful join
  (line 2226). Send failures on an interface are `debug` logs (`send_dns_outgoing_impl`, lines 4874-4910).
  mdns-sd never exposes the raw OS error of a failed join or send to the caller. Its sockets set
  `SO_REUSEADDR` and, on Unix, `SO_REUSEPORT` (`new_socket`, lines 924-948).
- Conclusion: the per-interface diagnosis with raw errno must be done by our own probe sockets; mdns-sd can
  only tell us which interfaces it joined (via `IpAdd`/`IpDel`).

Reference pattern (localsend-mcp-rust, MIT, `Copyright (c) 2026 Leo Voon`, commit `a348876`
"fix(discovery): isolate multicast sends and surface OS errno")

- `src/protocol/discovery.rs:35-49` enumerates non-loopback IPv4 interfaces with `if_addrs`.
- `create_announce_socket` / `send_multicast_datagram` (lines 113-143) build a fresh `socket2` socket per
  attempt, `set_multicast_if_v4(iface)`, `send_to`, returning `std::io::Error` so `raw_os_error()` survives.
- `dispatch_multicast` (lines 148-214) tries every interface, collects per-interface errors with
  `raw_os_error`, then falls back once to the default route. Four unit tests use injected closures
  (lines 498-590).

Docs

- Troubleshooting is advice only: check UDP 5353, use `--peer`, `repeater status`, `--log-level debug`
  (`docs/playbooks/11-troubleshooting.md:17-55`, `docs/SETUP.md:371-385`).
- Firewall guidance: TCP 7337 and UDP 5353; Linux `ufw`; Windows `New-NetFirewallRule -DisplayName
  "Entangle" -Direction Inbound -Program "<abs-path>" -Action Allow -Profile Private` and an optional
  "Entangle mDNS" UDP 5353 rule (`docs/SETUP.md:60-102`). The agent verification step reads
  `Get-NetFirewallRule -DisplayName 'Entangle'` and expects Enabled, Inbound, Allow, Private
  (`docs/AGENT_SETUP.md:283-288`).

Dependencies already in the tree: `socket2 0.6.5` and `if-addrs 0.15.0` (both via mdns-sd, `Cargo.lock`).
The `windows` crate is not a dependency; `windows-0.62.2` in the local registry contains `INetFwPolicy2`,
`INetFwRule`, `NetFwPolicy2` and `NET_FW_PROFILE2_*` behind features `Win32_NetworkManagement_WindowsFirewall`
and `Win32_System_Com` (with `Win32_System_Ole` and `Win32_System_Variant` for rule enumeration)
(`windows-0.62.2/src/Windows/Win32/NetworkManagement/WindowsFirewall/mod.rs:3007-3080,7254-7256,7299`).

## Scope

- `entangle status [--json]`: running-node facts plus offline facts.
- `entangle doctor [--json] [--timeout-secs N] [--skip ID,...] [--no-network]`: read-only checks.
- A status snapshot file written by the identity-holding node so status works without a daemon.
- Recording of the last repeater connection error and of mDNS interface joins in the running node.
- A per-interface multicast probe in `entangle-resonance`, ported from localsend-mcp-rust.
- `--log-format text|json` and `--log-file PATH`.
- JSON Schemas `schemas/status.json` and `schemas/doctor.json`, and docs updates.

## Non-goals

- Changing any firewall or network setting. Doctor prints the existing documented commands as hints.
- A daemon or IPC channel ([M05](M05-per-machine-daemon.md) adds the daemon source to `status`).
- New MCP tools. `find_entangled_particles` output is unchanged.
- Log rotation (M05 rotates its own daemon log at startup).
- Windows ACL inspection of the data directory (reported as `not_checked` in v1).

## Design

### Where the code lives

| File | Content |
|---|---|
| `crates/entangle/src/logging.rs` (new) | `LogFormat`, `init(&Options) -> anyhow::Result<()>` |
| `crates/entangle/src/status.rs` (new) | `StatusReport` serde types, `collect_offline`, snapshot read/write, text renderer |
| `crates/entangle/src/doctor/mod.rs` (new) | `Check`, `CheckStatus`, `DoctorReport`, runner, text renderer |
| `crates/entangle/src/doctor/firewall.rs` (new) | OS dispatch; `#[cfg(windows)] mod windows; #[cfg(target_os = "linux")] mod linux; #[cfg(target_os = "macos")] mod macos;` |
| `crates/entangle-resonance/src/probe.rs` (new) | multicast send/receive probe with raw errno, MIT notice |
| `crates/entangle/src/node.rs` | `started_at`, `repeater_last_error`, `status_report()`, snapshot loop |
| `crates/entangle-resonance/src/lib.rs` | `Resonator` monitor thread and `MdnsHealth` |
| `schemas/status.json`, `schemas/doctor.json` (new) | JSON Schemas |

### Status sources and resolution order

`entangle status` builds one `StatusReport`. The `node` part comes from the first source that answers:

1. Daemon control channel: added by [M05](M05-per-machine-daemon.md) (method `status` on the control
   connection; see M05-per-machine-daemon.md, section "Design", IPC endpoint). M04 structures the code so
   M05 inserts this source before step 2 without changing the schema.
2. Snapshot file `<data_root>/run/status.json`, accepted only when `identity::is_running(root)` is true
   and the snapshot's `updated_at` is less than 15 seconds old.
3. Neither: `node` is `null`, `running` is `false`, and `source` is `offline`.

The offline part (`identity`, `groups`, `repeater_config`) is always computed by the CLI itself from the
data root, without taking the identity lock.

Snapshot writer: only the process that holds the identity lock (`_identity.persistent == true`) writes the
snapshot, so an ephemeral second process never overwrites it. It writes at startup, every 5 seconds, and
on repeater connect/disconnect, using `private_fs::create_private_directory(<data_root>/run)` and
`private_fs::atomic_write(<data_root>/run/status.json)`. `Particle::shutdown` removes the file. A crash
leaves a stale file, which step 2 rejects because the lock is released when the process dies. M05 reuses
the same file and fills `mode = "daemon"` and the `daemon` object.

### `status --json` schema (schema_version 1)

All timestamps are RFC 3339 UTC with seconds precision. Unknown values are JSON `null`, never omitted.

```json
{
  "schema_version": 1,
  "cli_version": "0.8.0",
  "protocol": 5,
  "data_root": "/home/u/.local/share/entangle",
  "source": "snapshot",
  "running": true,
  "node": {
    "pid": 4242,
    "mode": "serve",
    "version": "0.8.0",
    "protocol": 5,
    "started_at": "2026-12-11T17:00:00Z",
    "updated_at": "2026-12-11T17:05:00Z",
    "uptime_secs": 300,
    "particle_id": "0123456789abcdef0123456789abcdef",
    "name": "host-0123",
    "context": null,
    "identity": "persistent",
    "listener": { "enabled": true, "configured_port": 7337, "port": 7337, "fallback": false },
    "mdns": { "enabled": true, "running": true, "interfaces": ["192.168.1.20"], "last_error": null },
    "repeater": {
      "configured": true, "connected": false, "relay_only": false,
      "host": "relay.example.net", "fingerprint": "a1b2c3d4",
      "last_error": { "kind": "rejected", "message": "repeater protocol error", "at": "2026-12-11T17:04:58Z" },
      "directory_size": 0
    },
    "peers": { "seen": 3, "linked": 2, "direct": 1, "via_repeater": 1 },
    "inbox": { "items": 0 },
    "in_flight": 0,
    "warnings": [],
    "log_file": null,
    "daemon": null
  },
  "identity": { "saved": true, "particle_id": "0123456789abcdef0123456789abcdef", "lock_held": true },
  "groups": [
    { "name": "home", "group": "07d1da89", "epoch": 3, "members": 2, "role": "member", "outdated": false, "leaving": false }
  ],
  "repeater_config": { "configured": true, "host": "relay.example.net", "fingerprint": "a1b2c3d4" }
}
```

Field rules:

| Field | Type | Values / source |
|---|---|---|
| `source` | string enum | `daemon` (M05), `snapshot`, `offline` |
| `node.mode` | string enum | `daemon` (M05), `node` (`entangle node`), `serve` (`entangle serve` running the node in-process). An M05 bridge never writes the snapshot. |
| `node.identity` | string enum | `persistent`, `ephemeral` (from `Identity::persistent`) |
| `node.listener.port` | integer or null | actual bound port (`manifest.link_port`), null in relay-only |
| `node.listener.fallback` | bool | `link_port_fallback` |
| `node.mdns.enabled` | bool | `!no_mdns && !relay_only` |
| `node.mdns.running` | bool | a `Resonator` exists |
| `node.mdns.interfaces` | array of string | addresses currently joined by mdns-sd (`IpAdd` minus `IpDel`), sorted |
| `node.mdns.last_error` | string or null | last `DaemonEvent::Error` text or last `Resonator::start` error |
| `node.repeater.last_error.kind` | string enum | `unreachable` (TCP/WebSocket connect failed), `http` (WebSocket upgrade rejected, for example a wrong path), `rejected` (`ClientError::Protocol`: wrong pinned key, not enrolled or revoked), `noise`, `timeout` (`HandshakeTimeout` or the 10 s outer timeout at `node.rs:866-874`), `closed` (`SessionClosed`), `other` |
| `node.repeater.directory_size` | integer | `relay_directory.len()` |
| `node.peers.*` | integer | from `Field::all()`: `seen` = state Seen, `linked` = state Entangled, `direct` / `via_repeater` = linked peers by `LinkPath` |
| `node.warnings` | array of string | `identity_warning()` plus the relay-only and "not in a group" conditions already logged in `Particle::start` (`node.rs:355-386`) |
| `node.log_file` | string or null | absolute `--log-file` path |
| `node.daemon` | object or null | null in M04. M05 fills `{ "ipc_path": string, "clients": integer, "idle_timeout_secs": integer or null, "started_by": "auto" or "service" or "foreground" }` |
| `groups[].role` | string enum | `admin`, `member` (same logic as `group list --json`, `main.rs:332-345`) |

Text form (`entangle status` without `--json`) prints `key: value` lines in the same order, for example
`running: yes (pid 4242, serve, 0.8.0)`, `identity: persistent 01234567`, `listener: 7337 (fallback: no)`,
`repeater: configured, not connected (rejected: wrong pinned key, not enrolled, or revoked)`.

Exit codes for `status`:

| Code | Meaning |
|---|---|
| 0 | A node holds the identity and its report was read (`running: true`) |
| 3 | No running node found; offline report printed (`running: false`) |
| 1 | Unexpected error (unreadable data root, malformed files); message on stderr |

Code 2 is not used because clap uses 2 for usage errors and the human-only gates use 2
(`main.rs:262-277`, `repeater.rs:279-283`).

### `doctor --json` schema (schema_version 1)

```json
{
  "schema_version": 1,
  "cli_version": "0.8.0",
  "protocol": 5,
  "os": "windows",
  "arch": "x86_64",
  "data_root": "C:\\Users\\u\\AppData\\Roaming\\entangle",
  "generated_at": "2026-12-11T17:05:00Z",
  "overall": "warn",
  "summary": { "ok": 6, "warn": 1, "fail": 0, "skip": 2 },
  "checks": [
    { "id": "firewall", "status": "warn", "code": "profile_not_covered",
      "summary": "An Entangle allow rule exists for the Private profile, but the active network is Public.",
      "details": { }, "hint": "Ask the human to set this network to Private, or ..." }
  ]
}
```

| Field | Type | Values |
|---|---|---|
| `os` | string | `std::env::consts::OS` |
| `arch` | string | `std::env::consts::ARCH` |
| `overall` | string enum | `ok`, `warn`, `fail` (worst check status; `skip` counts as ok) |
| `checks[].id` | string enum | `version`, `data_dir`, `identity`, `listener`, `groups`, `firewall`, `mdns_interfaces`, `mdns_browse`, `repeater` (M05 adds `daemon`) |
| `checks[].status` | string enum | `ok`, `warn`, `fail`, `skip` |
| `checks[].code` | string | stable machine code per check, listed below; `ok` when status is ok |
| `checks[].summary` | string | one English sentence |
| `checks[].details` | object | per-check object, listed below |
| `checks[].hint` | string or null | next step for a human, reusing the existing documented commands |

Checks always appear in the order of the `id` enum above. `--skip firewall,repeater` sets those to `skip`
with code `skipped_by_flag`. `--no-network` skips `mdns_interfaces` send/receive, `mdns_browse` and the
repeater probe (code `skipped_no_network`). `--timeout-secs` (default 3, range 1..=30) bounds each network
probe.

Exit codes for `doctor`:

| Code | Meaning |
|---|---|
| 0 | `overall` is `ok` |
| 4 | `overall` is `warn` |
| 5 | `overall` is `fail` |
| 1 | Doctor itself could not run |

### Checks

Each check is a function `fn(&DoctorContext) -> Check` (async where noted). `DoctorContext` holds `Options`,
`data_root`, the parsed snapshot (if fresh) and `identity::is_running`.

1. `version` (always ok unless skew). Details: `{ "cli_version", "protocol", "exe": current_exe path,
   "node_version": string or null, "node_protocol": integer or null }`. Code `version_skew` (warn) when a
   running node's `version` differs from the CLI's, hint "Reload or restart the MCP client so it runs this
   version." (the installer's own sentence, `install.ps1:148`).
2. `data_dir`. Checks: exists, is a directory, `symlink_metadata` is not a symlink, writable (atomic-write
   and remove `<data_root>/run/.doctor-<pid>`). On Unix reports `mode` (octal string) of the root and of
   `identity`, `noise_static.key`, `repeater.json`; warn `permissions_too_open` if any has group or other
   bits (root expected 0700, files 0600, matching `private_fs.rs`). On Windows `acl` is `"not_checked"`.
   Details: `{ "path", "exists", "writable", "unix_modes": object or null, "acl": "not_checked" or null }`.
   Codes: `missing` (warn, "start Entangle once"), `not_writable` (fail), `permissions_too_open` (warn).
3. `identity`. Uses `identity::read_saved` and `identity::is_running`. Details:
   `{ "saved": bool, "particle_id": string or null, "lock_held": bool, "holder": { "pid", "mode",
   "started_at" } or null }`. `holder` comes from the fresh snapshot. Codes: `no_saved_identity` (warn,
   hint is the existing message "this machine has no saved Entangle identity in <data-directory> yet; start
   Entangle once ...", `docs/AGENT_SETUP.md:346`), `holder_unknown` (warn: lock held but no fresh
   snapshot, meaning a pre-M04 binary or a hung process), `ephemeral_running` (warn: the snapshot says
   `identity: ephemeral`).
4. `listener`. If a fresh snapshot exists, report its `listener` object; warn `fallback_port` when
   `fallback` is true, with the existing hint that static `--peer` entries and firewall port rules must use
   the new port (`docs/SETUP.md:379-381`). If no node is running and not relay-only, try
   `std::net::TcpListener::bind(("0.0.0.0", link_port))` (same address as `node.rs:251`) and drop it at
   once; `AddrInUse` gives warn `port_in_use` with `raw_os_error`. If M03's `--bind-ip` has landed, the
   probe binds `(options.bind_ip, link_port)` instead, matching the node. Relay-only gives skip `relay_only`.
   Details: `{ "configured_port", "port", "fallback", "probe": "bound" or "in_use" or null,
   "os_error": integer or null }`.
5. `groups`. From `groups::list`. Warn `no_groups` ("particle is not in a group; encrypted links are
   disabled", `node.rs:371`), warn `outdated_group` with the existing hint text from `main.rs:352-355`.
   Details: `{ "count", "outdated": [names], "leaving": [names] }`.
6. `firewall`. See "Firewall per OS" below.
7. `mdns_interfaces`. Uses `entangle_resonance::probe::probe_interfaces(timeout)` (below). Details:
   `{ "interfaces": [ { "name", "address", "join": "ok" or "error", "join_os_error": integer or null,
   "send": "ok" or "error" or "skipped", "send_os_error": integer or null, "error": string or null } ],
   "default_route_send": "ok" or "error" or "not_needed", "receive_bind": "ok" or "error",
   "receive_bind_os_error": integer or null, "responders": [address strings], "node_joined": [addresses] }`.
   `node_joined` is `node.mdns.interfaces` from the snapshot. Codes: `no_interfaces` (fail),
   `all_sends_failed` (fail), `some_interfaces_failed` (warn), `receive_unavailable` (warn: port 5353 could
   not be bound for listening, common when another responder holds it without `SO_REUSEADDR`),
   `mdns_disabled` (skip when `--no-mdns` or `--relay-only` is set for this data root's options).
8. `mdns_browse`. Calls `entangle_resonance::scan(timeout)`. Details: `{ "found": integer,
   "self_seen": bool, "particles": [ { "particle_id", "name", "addrs" } ] }` where `self_seen` compares with
   the saved particle id. Codes: `nothing_found` (warn), `only_self` (warn: local loop works, nothing from
   the LAN). Skip with `mdns_disabled` as above.
9. `repeater` (async). Reads `repeater::read_config(&data_root.join("repeater.json"))`
   (`pub(crate)`, `repeater.rs:261`). Not configured: skip `not_configured`. Steps:
   a. Resolve host and port from the URL (new `repeater::websocket_endpoint(url) -> Result<(String, u16)>`,
   defaults 80 for `ws`, 443 for `wss`); TCP connect with timeout; record `os_error`.
   b. If a node is running (`identity::is_running`), do not handshake (a second session with the same
   device key would replace the node's session, `server.rs:633-650`). Report the snapshot's
   `repeater.connected` and `last_error`. `connected: true` proves the pinned key matched.
   c. If no node is running and at least one usable group exists, call
   `entangle_repeater::client::connect(url, static_private, pinned_key, &group)` with the timeout, then
   drop the client. Map errors with the same `kind` table as `status`.
   Details: `{ "host", "fingerprint", "tcp": "ok" or "error", "tcp_os_error", "handshake": "ok" or
   "rejected" or "timeout" or "http" or "noise" or "skipped_node_running" or "skipped_no_group" or "error",
   "pinned_key_verified": bool or null, "source": "probe" or "snapshot" }`. Codes: `unreachable` (fail),
   `rejected` (fail, hint: "The repeater refused this device: the pinned key is wrong, or this device is
   not enrolled or was revoked. On the host, check `entangle repeater devices`."), `timeout` (warn),
   `not_connected` (warn, from snapshot with `last_error`).

### Firewall per OS

All firewall reads are unprivileged and read-only.

Windows: Windows Firewall COM API through the `windows` crate (`windows = { version = "0.62",
features = ["Win32_Foundation", "Win32_NetworkManagement_WindowsFirewall", "Win32_System_Com",
"Win32_System_Ole", "Win32_System_Variant"] }` as a `[target.'cfg(windows)'.dependencies]` of the
`entangle` crate). Rejected alternatives: `netsh advfirewall firewall show rule` output is localized and
unstable to parse; spawning PowerShell `Get-NetFirewallRule` costs one to three seconds and can fail to load
its module in spawned Windows PowerShell 5.1 processes (`docs/AGENT_SETUP.md:30-45`).

Procedure (on a dedicated `std::thread`, because COM apartment state must not leak into tokio workers):

1. `CoInitializeEx(None, COINIT_APARTMENTTHREADED)`; `CoCreateInstance::<_, INetFwPolicy2>(&NetFwPolicy2,
   None, CLSCTX_INPROC_SERVER)`.
2. `CurrentProfileTypes()` gives the active profile bitmask (`NET_FW_PROFILE2_DOMAIN` 1, `PRIVATE` 2,
   `PUBLIC` 4). For each active profile, `get_FirewallEnabled(profile)`.
3. `Rules()?._NewEnum()?` cast to `IEnumVARIANT`; for each item cast the `IDispatch` to `INetFwRule` and
   read `Name`, `Enabled`, `Direction` (inbound = `NET_FW_RULE_DIR_IN`), `Action`, `ApplicationName`,
   `Protocol` (6 TCP, 17 UDP, 256 any), `LocalPorts`, `Profiles`.
4. A rule "covers Entangle" when it is enabled, inbound, and either its `ApplicationName` equals
   `std::env::current_exe()` case-insensitively (after stripping a `\\?\` prefix), or its protocol is TCP or
   any and `LocalPorts` covers the configured link port (`*`, `Any`, a single port, comma list, or `a-b`
   range). The mDNS rule check is the same with UDP and port 5353.

Result mapping: firewall disabled on every active profile gives warn `firewall_off` (so `code == "ok"`
exactly when status is ok); an enabled inbound
block rule covering Entangle gives fail `blocked`; an allow rule covering every active profile gives ok;
allow rules exist but none covers an active profile gives warn `profile_not_covered`; no covering rule
gives warn `no_rule` with the documented rule command from `docs/SETUP.md:79-83` as the hint, with
`<abs-path>` replaced by `current_exe()`. Details: `{ "backend": "windows_com", "active_profiles":
["private"], "enabled_profiles": [...], "program_rules": [ { "name", "action", "profiles", "program" } ],
"port_rules": [...], "mdns_rules": [...] }`, at most 10 entries each. [INFERENCE] reading
`INetFwPolicy2` does not require elevation; the T0 Windows CI job proves it (see Tests).

Linux (best effort, never `sudo` or `pkexec`): if `/etc/ufw/ufw.conf` is readable, parse `ENABLED=yes|no`.
If enabled and `/etc/ufw/user.rules` is readable, look for ACCEPT rules with `--dport <link_port>` and
`-p tcp`, and `--dport 5353` with `-p udp`. If the rules file is not readable, return warn `not_checked`
with hint `sudo ufw status` (the documented command, `docs/SETUP.md:68-76`). No `ufw.conf`: skip
`no_known_firewall`; nftables and firewalld are reported as `not_checked` in v1. Details: `{ "backend":
"ufw" or "none", "enabled": bool or null, "rules_readable": bool, "tcp_rule": bool or null,
"udp_5353_rule": bool or null }`.

macOS (best effort): run `/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate` and
`--getblockall`; parse "enabled" or "disabled". [INFERENCE] these work unprivileged. Enabled firewall
without block-all gives warn `macos_prompt` ("macOS asks once per binary; allow incoming connections");
block-all gives fail `blocked`. Other OSes: skip `unsupported_os`.

### mDNS probe (`entangle-resonance/src/probe.rs`)

Ported from localsend-mcp-rust `src/protocol/discovery.rs` at `a348876`. The file starts with:

```rust
//! Per-interface multicast probe.
//!
//! Portions adapted from localsend-mcp-rust (https://github.com/leovoon/localsend-mcp-rust, commit a348876),
//! Copyright (c) 2026 Leo Voon, used under the MIT License:
//! <full MIT permission and warranty text copied from that repository's LICENSE>
```

The implementer copies the full MIT text from the upstream repository's `LICENSE` file (the read-only
research clone has the same file).

New dependencies of `entangle-resonance`: `socket2 = { version = "0.6", features = ["all"] }` and
`if-addrs = "0.15"` (the versions mdns-sd already pulls in, so the lock file gains no new versions).

Public API:

```rust
pub struct InterfaceProbe { pub name: String, pub address: Ipv4Addr, pub join: Result<(), ProbeError>, pub send: Option<Result<(), ProbeError>> }
pub struct ProbeError { pub kind: std::io::ErrorKind, pub os_error: Option<i32>, pub message: String }
pub struct ProbeReport { pub interfaces: Vec<InterfaceProbe>, pub default_route_send: Option<Result<(), ProbeError>>, pub receive_bind: Result<(), ProbeError>, pub responders: Vec<IpAddr> }
pub fn local_ipv4_interfaces() -> Vec<(String, Ipv4Addr)>;
pub async fn probe_interfaces(timeout: Duration, send: bool) -> ProbeReport;
fn dispatch_multicast<F, G>(interfaces: &[(String, Ipv4Addr)], send_on: F, send_default: G) -> (Vec<Option<Result<(), ProbeError>>>, Option<Result<(), ProbeError>>);
```

Behavior: one receive socket bound to `0.0.0.0:5353` with `SO_REUSEADDR` (and `SO_REUSEPORT` on Unix,
like mdns-sd), multicast loop on, `join_multicast_v4(224.0.0.251, iface)` per interface with the result
recorded per interface. Sends use a fresh socket per attempt (`create_probe_socket`, bound to port 0,
TTL 255 per RFC 6762, `set_multicast_if_v4`), payload = a standard DNS query for `_entangle._tcp.local`
PTR built by a small `query_packet()` function (12-byte header with id 0, one question). If every
interface send fails, one default-route send is attempted (the localsend fallback). Then the receive
socket is read until `timeout`; every source address of a well-formed DNS packet is added to `responders`.
IPv6 is out of scope for v1 (listed in Risks).

### Node changes for status

- `Particle` gains `started_at: chrono::DateTime<Utc>`, `repeater_last_error: StdMutex<Option<RepeaterError>>`
  (`struct RepeaterError { kind: &'static str, message: String, at: DateTime<Utc> }`), `mode: RunMode`
  (`enum RunMode { Serve, Node }`, passed by `main.rs`; M05 adds `Daemon`), and `log_file: Option<PathBuf>`.
- `node.rs:878-880` and the timeout arm at 890-900 store a classified `RepeaterError` instead of dropping
  it; a successful connect (line 902) clears it. Classification lives in
  `fn classify_repeater_error(&ClientError) -> &'static str` in `node.rs`: `WebSocket` whose inner
  tungstenite error is `Io` gives `unreachable`, `Http` gives `http`, `Io` gives `unreachable`, `Protocol`
  gives `rejected`, `Noise` gives `noise`, `HandshakeTimeout` gives `timeout`, `SessionClosed` gives
  `closed`, others `other`.
- `Resonator` (in `entangle-resonance`) starts a second thread on `daemon.monitor()` that folds
  `IpAdd`/`IpDel`/`Error` into `Arc<Mutex<MdnsHealth>>` (`struct MdnsHealth { joined: BTreeSet<IpAddr>,
  last_error: Option<String> }`); `Resonator::health(&self) -> MdnsHealth` clones it. Unknown
  (`#[non_exhaustive]`) events are ignored.
- `pub async fn status_report(&self) -> status::NodeStatus` assembles the `node` object.
- `fn spawn_status_snapshot(self: &Arc<Self>)` runs only when `_identity.persistent`, every 5 s until
  shutdown; `shutdown()` removes `run/status.json`.

### Logging

New options in `Options` (`config.rs`):

- `--log-format <text|json>`, env `ENTANGLE_LOG_FORMAT`, default `text`, `clap::ValueEnum` `LogFormat`.
- `--log-file <PATH>`, env `ENTANGLE_LOG_FILE`. Opened with `OpenOptions::new().create(true).append(true)`,
  mode 0600 on Unix (`OpenOptionsExt::mode`). Parent directory must exist; otherwise exit 1 with
  `could not open log file <path>: <error>`.

`logging::init` builds a `tracing_subscriber::registry()` with the `EnvFilter` from `--log-level` and two
`fmt::layer()`s: stderr (always) and the file (when set). Both use the chosen format. JSON layer settings:
`.json().flatten_event(true).with_current_span(false).with_span_list(false).with_ansi(false)`, giving one
object per line with `timestamp`, `level`, `target`, `fields` flattened (`message` plus event fields). The
file layer always uses `with_ansi(false)`. Stdout is never a log sink. Workspace change:
`tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }`.

The line format is the contract M05 reuses for `<data_root>/logs/daemon.log`.

## Implementation steps

1. Logging. Add `json` to the workspace `tracing-subscriber` features (`Cargo.toml:38`). Add `LogFormat`
   and the two options to `Options` (`config.rs`, and the `options()` helper in `config.rs` tests and in
   `node.rs:2950` tests). Create `crates/entangle/src/logging.rs` with `init`. Replace
   `main.rs:158-163` with `logging::init(&cli.options)?`. Update the `--log-level` doc string to "Logging
   filter; logs go to stderr and, with --log-file, to that file".
2. Status types and schema. Create `crates/entangle/src/status.rs` with `StatusReport`, `NodeStatus`,
   `ListenerStatus`, `MdnsStatus`, `RepeaterStatus`, `RepeaterErrorView`, `PeerCounts`, `OfflineIdentity`,
   `GroupRow`, `RepeaterConfigView`, all `#[derive(Serialize, Deserialize)]` with
   `#[serde(rename_all = "snake_case")]` enums. Add `schemas/status.json` (JSON Schema 2020-12,
   `additionalProperties: false` on every object, `enum` for every enum above). Add `collect_offline(&Options)`.
3. Repeater error capture. Add `RepeaterError`, `classify_repeater_error`, the field on `Particle`, and the
   store/clear calls at `node.rs:878-902`.
4. mDNS health. In `entangle-resonance/src/lib.rs` add `MdnsHealth`, the monitor thread in
   `Resonator::start`, `Resonator::health`, and join the monitor thread in `Resonator::shutdown`.
5. `Particle::status_report`, `RunMode`, `started_at`, `log_file`. `main.rs` passes `RunMode::Serve` or
   `RunMode::Node` to `Particle::start` (new parameter; update both `main.rs` call sites and all test call
   sites in `node.rs`).
6. Snapshot writer and reader: `spawn_status_snapshot`, removal in `shutdown`, `status::read_snapshot(root)
   -> Option<NodeStatus>` with the 15 s freshness and lock rules.
7. `status` command: `Command::Status { json: bool }` in `main.rs`; text renderer in `status.rs`; exit codes
   0/3/1 via `std::process::exit` like the existing `Peer` arm (`main.rs:212-218`).
8. Probe module in `entangle-resonance` (`probe.rs`, MIT header, new deps) with unit tests ported from
   localsend's four `dispatch_multicast` tests.
9. Doctor framework (`doctor/mod.rs`), checks `version`, `data_dir`, `identity`, `listener`, `groups`,
   `Command::Doctor { json, timeout_secs, skip, no_network }`, exit codes 0/4/5/1, `schemas/doctor.json`.
10. Firewall checks: `doctor/firewall.rs` with the Windows COM backend (new target dependency), Linux ufw
    reader (parsers as pure functions `parse_ufw_conf(&str)`, `ufw_rules_cover(&str, port, proto)`), macOS
    reader (`parse_socketfilterfw(&str)`).
11. Network checks: `mdns_interfaces`, `mdns_browse`, `repeater` (add `repeater::websocket_endpoint`; reuse
    `first_repeater_group` logic by moving it to `groups::first_usable_group(groups, key_ring)` and calling
    it from both `node.rs:417` and doctor).
12. Docs: `docs/SETUP.md` Troubleshooting adds `entangle status` and `entangle doctor` first, plus the new
    log flags in the Diagnostics bullet; `docs/playbooks/11-troubleshooting.md` step 1 becomes "run
    `entangle doctor`" with a table mapping doctor codes to the existing fixes; `docs/AGENT_SETUP.md`
    section 10 tells agents `status`/`doctor` are read-only and allowed; `docs/ARCHITECTURE.md` gets a
    "Diagnostics" paragraph (snapshot file, log formats); `README.md` command list if it has one.

## Tests

| Test | Crate / file | Tier | Asserts |
|---|---|---|---|
| `json_log_lines_are_objects_with_level_and_message` | `entangle`, `logging.rs` | T0 | a layer writing to a `Vec<u8>` via `MakeWriter` closure emits one JSON object per event with `level`, `target`, `message`, and a custom field flattened |
| `log_file_is_created_private_and_appended` | `entangle`, `logging.rs` | T0 | two opens append; Unix mode 0600 |
| `status_report_matches_schema_running` | `entangle`, `node.rs` tests | T0 | start a particle in a temp dir, `status_report()` serialized inside a `StatusReport` passes `assert_matches_schema` (existing helper, `node.rs:2880`) against `schemas/status.json` |
| `snapshot_written_only_by_lock_holder_and_removed_on_shutdown` | `entangle`, `node.rs` tests | T0 | first particle writes `run/status.json`; a second particle on the same root (ephemeral) does not change its `pid`; after `shutdown()` the file is gone |
| `stale_snapshot_is_ignored_without_lock` | `entangle`, `status.rs` | T0 | snapshot file present, lock free: `source == "offline"`, exit code 3 |
| `repeater_rejection_is_recorded_as_rejected` | `entangle`, `node.rs` tests | T0 | use `start_test_repeater` (`node.rs:3136`) without enrolling the particle; within 10 s `status_report().repeater.last_error.kind == "rejected"` |
| `repeater_unreachable_is_recorded` | `entangle`, `node.rs` tests | T0 | `repeater.json` pointing at a closed port gives `unreachable` |
| `classify_repeater_error_maps_every_variant` | `entangle`, `node.rs` | T0 | table test over `ClientError` variants |
| `dispatch_multicast_*` (4 tests ported) | `entangle-resonance`, `probe.rs` | T0 | per-interface success, default-route fallback, all-fail error aggregation with `os_error`, empty interface list |
| `query_packet_is_valid_dns` | `entangle-resonance`, `probe.rs` | T0 | header counts and encoded name bytes |
| `probe_reports_loopback_responder` | `entangle-resonance`, `probe.rs`, `#[ignore]` by default | T0 manual | on a host with multicast, own query is heard; run in M06 containers |
| `doctor_report_matches_schema` | `entangle`, `doctor/mod.rs` | T0 | `--no-network` report over a temp data root matches `schemas/doctor.json`; checks appear in enum order |
| `doctor_exit_code_follows_worst_status` | `entangle`, `doctor/mod.rs` | T0 | ok gives 0, warn 4, fail 5, skip counts as ok |
| `listener_probe_reports_port_in_use` | `entangle`, `doctor/mod.rs` | T0 | bind a port, run the listener check with that `link_port`: warn `port_in_use` |
| `data_dir_permissions_too_open` | `entangle`, `doctor/mod.rs`, `#[cfg(unix)]` | T0 | chmod 0644 on `noise_static.key` gives warn |
| `ufw_parsers` | `entangle`, `doctor/firewall.rs` | T0 | fixture strings for `ufw.conf` and `user.rules` |
| `socketfilterfw_parser` | `entangle`, `doctor/firewall.rs` | T0 | fixture strings |
| `windows_ports_cover` | `entangle`, `doctor/firewall.rs` | T0 | `*`, `Any`, `7337`, `5353,7337`, `7000-8000`, `80` |
| `windows_firewall_reads_without_elevation` | `entangle`, `doctor/firewall.rs`, `#[cfg(windows)]` | T0 (windows-latest CI) | the COM backend returns `backend: windows_com` and a non-empty `active_profiles` |
| `serve_stdout_is_pure_jsonrpc_with_json_logs` | M03 harness (`crates/entangle/tests/e2e/`, feature `lab`) | T1 | run `serve --log-format json --log-file <tmp>`; every stdout line parses as JSON-RPC; the log file has at least one JSON line whose `message` starts with "particle identity:" (the startup `info!` at `node.rs:344`) |
| `status_cli_reports_running_node` | M03 harness (feature `lab`) | T1 | with a lab node running, `entangle --data-dir <dir> status --json` exits 0 and `node.particle_id` equals that node's `nodes[i].particle_id` in `lab.json` |
| doctor in containers | [M06](M06-container-network-lab.md) | T2 | `mdns_interfaces` ok on `eth0`; `repeater` ok |
| doctor in Sandbox | [M07](M07-windows-sandbox-lab.md) | T3 | `firewall` goes from `no_rule` to ok after the rule is created |

## Acceptance

- `cargo test --workspace` passes on Linux, macOS and Windows CI (`.github/workflows/ci.yml`), and, once M03
  has landed, `cargo test -p entangle --features lab --test e2e -- --test-threads=1` passes.
- `entangle --data-dir <empty temp dir> status --json` prints a document valid against `schemas/status.json`
  with `"running": false`, `"source": "offline"`, and exits 3.
- With `entangle --data-dir D node` running in another terminal, `entangle --data-dir D status --json`
  exits 0, shows `"mode": "node"`, the node's `pid`, and `listener.port`.
- `entangle --data-dir D doctor --json --no-network` exits 0, 4 or 5 and the document is valid against
  `schemas/doctor.json`; `checks[*].id` is exactly `["version","data_dir","identity","listener","groups",
  "firewall","mdns_interfaces","mdns_browse","repeater"]`.
- On Windows without an Entangle rule, `doctor --json` shows `firewall` with code `no_rule` and a hint
  containing `New-NetFirewallRule -DisplayName "Entangle"` and the absolute exe path.
- `entangle serve --log-format json --log-file D/log.jsonl` (with an MCP client attached) writes JSON lines
  to the file and stderr, and nothing but JSON-RPC to stdout.
- A node whose repeater refuses it shows `repeater.last_error.kind: "rejected"` in `status --json`.

## Risks and open questions

- DECISION NEEDED: exit codes. Recommended default: status 0 running / 3 not running; doctor 0 ok / 4 warn /
  5 fail; 1 for internal errors in both. Alternative: always 0 and let callers read JSON.
- DECISION NEEDED: should `doctor` ever open a repeater session when no node is running? It is the only way
  to verify the pinned key, but it is a network action with the device key. Recommended default: yes, with
  `--no-network` to disable it, because it is the same handshake the node itself performs.
- DECISION NEEDED: add the `windows` crate (large, compile-time cost on Windows only) or shell out to
  PowerShell. Recommended default: the `windows` crate behind `cfg(windows)`.
- Windows: binding UDP 5353 for the receive probe may fail when another responder holds the port without
  `SO_REUSEADDR`. [INFERENCE] The probe reports `receive_unavailable` (warn) with the raw errno instead of
  failing. Sends still give per-interface diagnosis.
- The probe sends one small mDNS query per interface. That is ordinary mDNS traffic, but it is traffic;
  `--no-network` suppresses it.
- IPv6 multicast diagnosis is not covered; mdns-sd also advertises on IPv6. Follow-up if users report
  IPv6-only failures.
- The snapshot file reveals peer counts and the repeater host to any process that can read the data root.
  The data root is already private (0700 on Unix), so this adds no exposure.
- Pre-M04 binaries holding the lock produce `holder_unknown`. That is correct but may confuse users during
  upgrades; the hint says to reload the MCP client.
