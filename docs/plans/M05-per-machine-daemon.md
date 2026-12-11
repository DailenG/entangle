# M05: Per-machine daemon and thin `serve` bridge

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M02](M02-rmcp-sdk-port.md) (rmcp server and `serve_session`), [M03](M03-lab-fixtures-and-process-e2e.md) (T1 harness), [M04](M04-status-doctor-and-structured-logs.md) (`StatusReport`, `--log-file`, `run/status.json`) |
| Unblocks | [M08](M08-real-machine-lab.md), [M14](M14-multi-session-addressing-study.md); makes [M11](M11-receive-policy-and-approvals.md) approvals and [M09](M09-transfer-progress.md) progress work across MCP client reloads |
| Size | L |
| Wire protocol change | No (peer protocol stays 5; a new local IPC protocol is added) |
| Human touch points | Approving `entangle service install` on a real machine (it writes a per-user autostart entry); T4 acceptance on real Linux, macOS and Windows machines per M08 |

## Goal

Close issue #11. One long-lived `entangle daemon` per user, machine and data directory owns the identity,
discovery, link listener, transport and inbox. `entangle serve` (still the command every MCP client config
runs) becomes a thin stdio bridge that connects to that daemon over a user-private local IPC endpoint,
starting the daemon if none is running. MCP client reloads no longer take the machine off the network, and
several MCP clients on one machine share one persistent identity.

Acceptance from issue #11, restated as the definition of done:

- `/mcp reload` (or any MCP client restart) does not interrupt discovery or receiving. Peers keep seeing
  this machine as entangled (`state: "linked"` in their `find_entangled_particles`).
- Two MCP clients on one machine share one persistent identity.
- Both of these work on Linux, macOS and Windows.

## Current state

All references are to commit `a33763e`.

### Issue #11 (read with `gh issue view 11 -R DailenG/entangle --comments`; open, no comments)

- Problems listed: downtime on every reload, lost in-memory state, clashing clients getting an ephemeral
  identity because the second process cannot take `identity.lock`.
- Proposal: `entangle daemon` (one per user per machine), `serve` as thin bridge; Unix socket in the runtime
  dir with mode 0600; Windows named pipe with an ACL restricted to the current user; auto-start detached;
  optional `entangle service install|uninstall` (systemd user unit, launchd agent, Windows logon task);
  `entangle status` showing running state, version, identity, peers and IPC path.
- Open questions in the issue: IPC protocol ("JSON-RPC over NDJSON, reusing the existing MCP payload
  shapes"), version skew ("the bridge detects a mismatch and asks the daemon to restart itself"), stopping
  (`entangle daemon stop` plus an idle timeout when no service is installed), notification fan-out ("yes").

### CLI and process model (`crates/entangle/src/main.rs`)

- `Command` enum: `Serve`, `Node`, `Scan`, `Group`, `Peer`, `Repeater` (`main.rs:49-78`). No subcommand
  means `Serve` (`main.rs:170`).
- Logging is initialized once in `run()` with an `EnvFilter` from `--log-level`, writer stderr
  (`main.rs:156-163`), before the command is dispatched.
- `Command::Node` starts a `Particle` without MCP and waits for Ctrl-C (`main.rs:227-231`).
- `Command::Serve` creates `tokio::sync::mpsc::channel(64)` for notifications, starts the `Particle` with
  `Some(notify_tx)`, wraps it in `tools::ParticleTools`, and runs `entangle_mcp::Server::serve(stdin,
  stdout)` until stdin closes or Ctrl-C, then `node.shutdown()` (`main.rs:232-242`). So every MCP client
  process owns a full node.
- Human-only group commands exit 2 without a TTY (`main.rs:260-277`). They talk to a running node only
  through files in the data root: `identity::is_running(&data_root)` (`main.rs:465`, `499`, `547`, `584`)
  and group status files. The node reloads the group store every 2 s (`node.rs:584-587`). This file-based
  coordination works unchanged with a daemon.

### Options (`crates/entangle/src/config.rs`)

- `Options` is a clap `Args` struct flattened into the CLI with `global = true` on every field
  (`config.rs:7-66`): `--name`/`ENTANGLE_NAME`, `--context`/`ENTANGLE_CONTEXT`, `--link-port` (7337),
  `--peer`/`ENTANGLE_PEER`, `--data-dir`/`ENTANGLE_DATA_DIR`, `--max-payload-mb` (512), `--no-mdns`,
  `--relay-only`, `--log-level`, plus three hidden legacy flags.
- `Options::data_root()` is `--data-dir` or `dirs::data_dir()` (falling back to home, then `.`) joined with
  `entangle` (`config.rs:69-77`). On Windows that is `%APPDATA%\entangle` (also stated in
  `docs/playbooks/09-windows-omp.md:55-56`).
- There is no Entangle config file. All settings come from flags and environment variables set by the MCP
  client config.
- Struct literals of `Options` exist in tests at `config.rs:103`, `main.rs:1160` and `node.rs:2951`; every
  new field must be added there.

### Particle ownership (`crates/entangle/src/node.rs`)

- `Particle::start(options, notifications: Option<mpsc::Sender<Value>>)` (`node.rs:218-221`) calls
  `identity::claim(&root)` itself (`node.rs:223`), derives `data_dir = root.join(particle_id.short())`
  (`node.rs:243`), loads the persisted inbox (`node.rs:247`), binds the link listener on
  `0.0.0.0:<link_port>` with an ephemeral-port fallback (`node.rs:251-266`), starts mDNS
  (`node.rs:325`), and spawns `group_watch`, `static_peer_loop` and `repeater_loop` (`node.rs:337-342`).
- All 54 calls of `Particle::start(` in the crate pass `None` for notifications except `main.rs:234`
  (verified with `rg -nU "Particle::start\(\s*[^,]+,\s*Some" crates`).
- On a received sync the node persists the inbox item, pushes it to `self.inbox`, then calls
  `notifications.send(json!({"event": "state_sync_received", ...})).await` (`node.rs:2390-2414`). The send
  awaits channel capacity (64), so an MCP client that stops reading stdout eventually stalls the receive
  path.
- `observe` (`node.rs:1287-1388`) holds `self.inbox` (a `tokio::sync::Mutex<Vec<InboxItem>>`) across
  selection and collapse, so one call is atomic. Two facts matter for several clients:
  - `since_sync_id` that no longer exists in the inbox (for example, collapsed by another caller) yields
    `start = inbox.len()` (`node.rs:1327-1332`): the caller silently gets nothing, forever, until it drops
    the cursor.
  - `collapse: true` removes the items returned by this call (`node.rs:1347-1352`), which can include items
    another client has not seen.
- `identity_warning()` (`node.rs:391-408`) tells the user to "Close the other MCP client or old Entangle
  process, then reload" when the identity is ephemeral or the link port fell back.
- `shutdown()` (`node.rs:1205-1219`) stops the listener and mDNS; `wait_for_shutdown()` waits only for
  Ctrl-C (`node.rs:1200-1202`).
- `sync_state` resolves `file_path` with `PathBuf::from(args["file_path"])` (`node.rs:1656-1660`), that is,
  relative to the process working directory. Today that is the MCP client's working directory; in a daemon
  it would not be.
- In-flight inbound transfers are tracked in `in_flight: StdMutex<HashSet<String>>` (`node.rs:180`,
  guard at `node.rs:137-150`, used at `node.rs:2246`).

### Identity lock (`crates/entangle/src/identity.rs`)

- `claim(root)` opens `<root>/identity.lock`, calls `File::try_lock()` (`identity.rs:65`) and on
  `WouldBlock` logs and returns an ephemeral identity (`identity.rs:65-80`). It never fails because of
  contention.
- `Identity` keeps the lock `File` alive in `_lock: Option<File>` (`identity.rs:28-33`).
- `is_running(root)` reports `true` when `try_lock` returns `WouldBlock` (`identity.rs:123-135`).
- [INFERENCE] On Windows `LockFileEx` locks are per handle, so a second `claim` from the same process
  while the first `Identity` is alive also gets `WouldBlock`. The daemon must therefore pass its claimed
  identity into the particle instead of letting `Particle::start` claim again.

### MCP layer (`crates/entangle-mcp/src/lib.rs`, before M02)

- `ToolBackend::call(&self, tool, args)` is the backend boundary (`lib.rs:24-29`); the crate has no
  knowledge of networking. `Server::serve<R, W>(reader, writer)` already works on any `AsyncRead` and
  `AsyncWrite` pair (`lib.rs:48-52`) and forwards each notification as `notifications/message` with
  `logger: "entangle"` (`lib.rs:98-108`).
- After M02 (per [M02](M02-rmcp-sdk-port.md)): `entangle_mcp::EntangleServer::new(backend: Arc<dyn
  ToolBackend>)` implements rmcp `ServerHandler`; `entangle_mcp::serve_session(server, transport,
  notifications: mpsc::Receiver<Value>, ct: CancellationToken)` serves one session on any rmcp transport
  and forwards notifications with `peer.notify_logging_message` after the initialize handshake. Each
  session takes its own `mpsc::Receiver<Value>`; M02's ToolBackend is typed (`find_particles`,
  `sync_state(params, call: ToolCall)`, `observe`) instead of `call(tool, args)`.

### rmcp 3.13.0 facts used here (source under `~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/rmcp-3.13.0`)

- Feature `server` enables `transport-async-rw` (`Cargo.toml:124-129`, `transport-async-rw` at
  `Cargo.toml:151-154`).
- A `(R, W)` tuple of `AsyncRead + AsyncWrite` halves implements `IntoTransport` (`src/transport/async_rw.rs:27-37`);
  any combined `AsyncRead + AsyncWrite` stream is split automatically (`async_rw.rs:40-50`). Framing is
  newline-delimited JSON with a 16 MiB default line cap (`async_rw.rs:54-61`, `with_max_line_length` at
  `async_rw.rs:153`). So a Unix socket or named pipe stream can be served directly.
- `ServiceExt::serve_with_ct(transport, ct)` (`src/service.rs:438-447`) waits for initialize, then returns
  a `RunningService`.
- Streamable HTTP server: feature `transport-streamable-http-server` (`Cargo.toml:184-188`);
  `StreamableHttpService::new(factory, Arc<SessionManager>, StreamableHttpServerConfig)`
  (`src/transport/streamable_http_server/tower.rs:1556-1572`); `LocalSessionManager` derives `Default`
  (`src/transport/streamable_http_server/session/local.rs:34-40`). `StreamableHttpServerConfig::default()`
  allows only `localhost`, `127.0.0.1`, `::1` hosts (`tower.rs:339-352`); `with_allowed_hosts`
  (`tower.rs:357`), `enforce_origin_validation` (`tower.rs:377`), `with_cancellation_token` (`tower.rs:407`).
  A host entry without a port matches any port (`host_is_allowed`, `tower.rs:1102-1116`).
- `ServerHandler::on_initialized(context: NotificationContext<RoleServer>)` (`src/handler/server.rs:697`)
  receives `context.peer: Peer<RoleServer>` (`src/service.rs:1559-1564`).

### Platform APIs (verified in the registry sources)

- `tokio 1.53.2` (the locked version, `Cargo.lock:1525-1526`): `named_pipe::ServerOptions`
  (`src/net/windows/named_pipe.rs:1734`) with `first_pipe_instance` (`:2051`), `reject_remote_clients`
  (`:2164`, default `true` at `:1773`), `create` (`:2275`) and `unsafe create_with_security_attributes_raw(addr,
  attrs: *mut c_void)` (`:2304`); `NamedPipeServer::connect` (`:192`); `ClientOptions::open` (`:2512`)
  with `ERROR_PIPE_BUSY` retry guidance (`:947-975`). `UnixStream::peer_cred()` (`src/net/unix/stream.rs:967`).
- `windows-sys 0.61.2` is already in `Cargo.lock` (`Cargo.lock:1891-1893`). Features and symbols:
  `Win32_Security_Authorization` (`ConvertStringSecurityDescriptorToSecurityDescriptorW`,
  `ConvertSidToStringSidW`, `SDDL_REVISION_1`), `Win32_Security` (`SECURITY_ATTRIBUTES`,
  `GetTokenInformation`, `TokenUser`, `EqualSid`), `Win32_System_Threading` (`OpenProcessToken`,
  `OpenProcess`, `GetCurrentProcess`, `PROCESS_QUERY_LIMITED_INFORMATION`, `DETACHED_PROCESS`,
  `CREATE_NEW_PROCESS_GROUP`, `CREATE_BREAKAWAY_FROM_JOB`), `Win32_System_Pipes`
  (`GetNamedPipeServerProcessId`), `Win32_System_Console` (`GetStdHandle`, `STD_*_HANDLE`),
  `Win32_Foundation` (`LocalFree`, `SetHandleInformation`, `HANDLE_FLAG_INHERIT`, `CloseHandle`).
- `dirs 6.0.0`: `runtime_dir()` is `$XDG_RUNTIME_DIR` on Linux and `None` on macOS and Windows
  (`src/lib.rs:161-175`).
- `libc 0.2.190` is already in `Cargo.lock` (`Cargo.lock:835-836`); `subtle 2.6.1` is already a direct
  dependency of `entangle` (`crates/entangle/Cargo.toml`).

### Private files (`crates/entangle/src/private_fs.rs`)

- `create_private_directory` creates and chmods a directory to 0700 on Unix and rejects non-directories
  (`private_fs.rs:34-49`). `atomic_write` writes 0600 files atomically (`private_fs.rs:94-124`). Windows
  relies on the inherited profile ACL; there is no Windows ACL code in the repository.

### Client registration and installer

- omp: `$env:USERPROFILE\.omp\agent\mcp.json` with `"command": "<abs-path>", "args": ["serve"]`
  (`docs/AGENT_SETUP.md:302-314`, `docs/playbooks/09-windows-omp.md:53-68`). Claude Code:
  `claude mcp add --scope user entangle -- <abs-path> serve` (`docs/AGENT_SETUP.md:323-329`).
- `AGENT_SETUP.md:146-150` tells agents an old process can hold the identity lock and port after an upgrade
  and to have the human quit MCP clients; agents never kill processes.
- `AGENT_SETUP.md:152-153` expects `--help` to list `serve`, `node`, `scan`, `group`, `peer`, `repeater`.
- `install.ps1:113-118` renames a running `entangle.exe` to `entangle.exe.old` and copies the new binary to
  the same path (renaming a running image is allowed on Windows). `install.sh:55-57` stages and `mv -f`s.
- The Windows firewall rule is per program path (`AGENT_SETUP.md:239-245`). A daemon started from the same
  executable path is covered by the same rule.
- `groups.rs:100-103`: `MissingIdentity` tells the user to "start Entangle once (for example, open your MCP
  client)".

### CI

- `.github/workflows/ci.yml`: `cargo test --workspace` on ubuntu (job `check`) and on windows-latest and
  macos-latest (job `build`). M03 adds the `e2e` job on all three.

## Scope

1. `entangle daemon` (foreground run), `entangle daemon start|stop|restart`.
2. `entangle serve` as bridge with auto-start, version-skew handling, legacy in-process fallback and
   `--no-daemon`.
3. Local IPC endpoint: Unix domain socket (Linux, macOS), named pipe (Windows), both restricted to the
   current user, with a small preamble and a control channel (`ping`, `status`, `stop`).
4. Per-session MCP inside the daemon via rmcp `transport-async-rw`; notification fan-out; per-session
   working directory for relative `file_path`.
5. Inbox consistency for several clients: exact collapse by sync ID and a cursor that cannot go silent.
6. Idle timeout for auto-started daemons.
7. `entangle status` reads the daemon over IPC (shape owned by M04).
8. Optional Streamable HTTP endpoint on loopback with a bearer token, off by default.
9. `entangle service install|uninstall|status` for systemd user units, launchd agents and Windows Task
   Scheduler logon tasks, without admin rights.
10. Docs and T0/T1 tests; T3/T4 hooks for M07 and M08.

## Non-goals

- Changing the peer wire protocol, groups, the repeater, or any human gate. Group and repeater operator
  commands keep their TTY gate and keep talking to the node through files.
- A system-wide (root/SYSTEM) service. Everything is per user.
- Transparent reconnection of a bridge to a restarted daemon in the middle of an MCP session (replaying
  `initialize` and failing in-flight requests). A bridge whose daemon goes away exits; the MCP client
  restarts it. See Risks.
- Multi-session addressing (sessions as addressable endpoints). That is the [M14](M14-multi-session-addressing-study.md) study.
- Firewall changes. The daemon runs the same executable, so existing rules apply.
- Removing `entangle node`. It stays a diagnostic in-process node without IPC.

## Design

### Process roles

| Process | Started by | Owns | Lives |
|---|---|---|---|
| `entangle daemon` | bridge auto-start, `daemon start`, service manager, or a human in a terminal | identity lock, `Particle`, IPC listener, optional HTTP listener, `run/status.json` (M04) | until `daemon stop`, a signal, or idle timeout |
| `entangle serve` (bridge) | MCP client | nothing persistent; one IPC connection | until stdin closes or the daemon connection closes |
| `entangle serve --no-daemon` | MCP client with `ENTANGLE_NO_DAEMON=1` | full in-process `Particle` (today's behavior) | until stdin closes |
| `entangle node` | human | full in-process `Particle`, no IPC | until Ctrl-C |

One daemon serves one data root. Different `--data-dir` values give independent daemons with independent
identities and endpoints, so tests and the M08 lab daemon can run next to the user's real daemon.

### IPC endpoint naming

`ipc::endpoint(options) -> Result<Endpoint, IpcError>` in `crates/entangle/src/daemon/ipc.rs`:

1. If `--ipc-path` / `ENTANGLE_IPC_PATH` is set, use it verbatim (Unix: socket path; Windows: must start
   with `\\.\pipe\`, else error `ENTANGLE_IPC_PATH on Windows must start with \\.\pipe\`).
2. Otherwise compute `data_root = options.data_root()`, `create_dir_all`, `canonical = fs::canonicalize`.
   - Windows: `hash = sha256(format!("{user_sid}\n{canonical}"))`, where `user_sid` is the string SID of
     the current process token user (`OpenProcessToken`, `GetTokenInformation(TokenUser)`,
     `ConvertSidToStringSidW`). Named pipes live in one machine-wide namespace, so the SID keeps users
     apart.
   - Unix: `hash = sha256(canonical as bytes)`.
   - `hash16` = first 16 lowercase hex characters; `hash8` = first 8 (used for service names).
3. Windows path: `\\.\pipe\entangle-<hash16>`.
4. Unix path: `<runtime_base>/entangle/<hash16>.sock` where `runtime_base` is, in order:
   `dirs::runtime_dir()` (Linux `$XDG_RUNTIME_DIR`); on macOS `std::env::temp_dir()` (the per-user
   `$TMPDIR` under `/var/folders`) when `$TMPDIR` is set; else `/tmp/entangle-<euid>`. The final
   directory (`<runtime_base>/entangle`, or `/tmp/entangle-<euid>` itself in the last case) is created
   with `private_fs::create_private_directory` (0700) and then checked: owner uid must equal
   `libc::geteuid()`, else `refusing IPC directory {path}: owned by uid {uid}, expected {euid}`.
5. Unix socket paths longer than 103 bytes fail with `IPC socket path is too long ({n} bytes): {path}; set
   ENTANGLE_IPC_PATH to a shorter path` (macOS `sun_path` is 104 bytes including the terminator).

`Endpoint` is `enum Endpoint { Unix(PathBuf), Pipe(String) }` with `Display` (used in status and errors).
The same function is used by the daemon, the bridge, `status`, `daemon stop`, and `service install`, so all
agree for a given data root.

### IPC security

Unix (`daemon/ipc/unix.rs`):

- Daemon: after taking the identity lock, if the socket path exists, try `UnixStream::connect`; success
  means another daemon uses this path: exit with `IPC path {path} is in use by another Entangle daemon`.
  Otherwise `remove_file` the stale socket, `UnixListener::bind`, then `set_permissions(0o600)`. The 0700
  parent directory already blocks other users between bind and chmod.
- Daemon, per accepted stream: `stream.peer_cred()?.uid() == geteuid()`, else drop the stream and log
  `rejected IPC client with uid {uid}` at warn.
- Client: before connecting, check the parent directory owner uid and that mode `& 0o077 == 0`; after
  connecting, check `stream.peer_cred()?.uid() == geteuid()`. Failure: `refusing to talk to IPC server at
  {path}: not owned by this user`.
- Daemon removes the socket file on clean shutdown.

Windows (`daemon/ipc/windows.rs`):

- Security descriptor from SDDL `D:P(A;;GA;;;{user_sid})` (protected DACL, one ACE granting generic all to
  the current user only; no Everyone, no Administrators, no SYSTEM). Build it with
  `ConvertStringSecurityDescriptorToSecurityDescriptorW(sddl, SDDL_REVISION_1, &mut psd, null_mut())`;
  keep `psd` in `struct PipeSecurity { descriptor: PSECURITY_DESCRIPTOR }` for the daemon's lifetime and
  `LocalFree` it in `Drop`. Each instance is created with `SECURITY_ATTRIBUTES { nLength, lpSecurityDescriptor:
  psd, bInheritHandle: 0 }` passed to `ServerOptions::create_with_security_attributes_raw`. This is the only
  `unsafe` in the module; each block has a `// SAFETY:` comment.
- `ServerOptions::new().first_pipe_instance(true).reject_remote_clients(true)` for the first instance (fails
  if any process already owns the name: exit with `named pipe {name} already exists; another process owns
  it`); later instances use `first_pipe_instance(false)`. Accept loop follows the tokio pattern: create the
  next instance before handing the connected one to a task.
- Client: `ClientOptions::new().open(name)`; on `ERROR_PIPE_BUSY` sleep 50 ms and retry within the overall
  connect deadline. After open, verify the server: `GetNamedPipeServerProcessId(handle, &mut pid)`,
  `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, 0, pid)`, `OpenProcessToken(.., TOKEN_QUERY, ..)`,
  `GetTokenInformation(TokenUser)`, `EqualSid` with the current user SID. Mismatch: `refusing to talk to
  IPC server at {name}: owned by another user`. This defeats pipe-name squatting by another account; a
  squatter can only deny service, which the daemon reports.
- Low-integrity processes cannot open the pipe (default medium mandatory label) [INFERENCE]; that is
  intended.

Dependencies (`crates/entangle/Cargo.toml`):

```toml
[target.'cfg(windows)'.dependencies]
windows-sys = { version = "0.61", features = [
    "Win32_Foundation",
    "Win32_Security",
    "Win32_Security_Authorization",
    "Win32_System_Console",
    "Win32_System_Pipes",
    "Win32_System_Threading",
] }

[target.'cfg(unix)'.dependencies]
libc = "0.2"
```

### IPC protocol

Bytes on the stream are newline-delimited JSON. Every connection starts with exactly one preamble line from
the client and one reply line from the daemon (each at most 4096 bytes; the daemon closes the stream if the
preamble does not arrive within 5 s). `IPC_VERSION: u32 = 1` in `daemon/preamble.rs`.

Client preamble:

```json
{"entangle_ipc":1,"mode":"mcp","client_version":"0.8.0","client_pid":4242,"cwd":"/home/u/project","options_digest":"<64 hex>"}
```

- `mode`: `"mcp"` or `"control"`.
- `cwd`: the bridge's `std::env::current_dir()` (omitted for control).
- `options_digest`: SHA-256 hex of the canonical JSON of the network-affecting options
  `{name, context, link_port, peer (sorted), no_mdns, relay_only, max_payload_mb, bind_ip}` (`bind_ip`
  from M03). Used only to warn about mismatches.

Daemon reply:

```json
{"entangle_ipc":1,"ok":true,"daemon_version":"0.8.0","protocol":5,"pid":4321,"particle_id":"<32 hex>","options_digest":"<64 hex>","options":{"name":"...","context":null,"link_port":7337,"peer":[],"no_mdns":false,"relay_only":false,"max_payload_mb":512,"bind_ip":"0.0.0.0"}}
```

or `{"entangle_ipc":1,"ok":false,"error":"<message>"}` followed by close. A client preamble whose
`entangle_ipc` differs from the daemon's gets `unsupported IPC version {n}; this daemon speaks 1`.

After a successful `mcp` preamble the stream carries plain MCP (rmcp newline-delimited JSON-RPC) in both
directions until either side closes. The daemon must keep the `tokio::io::BufReader` it used to read the
preamble and pass that same reader to rmcp, so no buffered byte is lost; the bridge never sends MCP bytes
before it has read the reply.

Control mode carries one JSON request per line and one reply per line:

| Request | Reply |
|---|---|
| `{"method":"ping"}` | `{"result":{"pong":true}}` |
| `{"method":"status"}` | `{"result":<M04 StatusReport>}` |
| `{"method":"stop"}` | `{"result":{"stopping":true}}`, then the daemon shuts down |
| anything else | `{"error":"unknown method {m}"}` |

Rejected alternative: a bespoke JSON-RPC protocol mirroring tool calls (the issue's first idea). Carrying
MCP itself means the daemon runs the same `EntangleServer` as stdio, `initialize` (with client info and
capabilities) reaches the daemon, new MCP features (progress in M09, approvals in M11) need no IPC changes,
and the bridge stays a byte pump.

### Daemon internals (`crates/entangle/src/daemon/mod.rs`)

`pub async fn run(options: Options, args: DaemonRunArgs) -> anyhow::Result<i32>`:

1. `data_root = options.data_root()`; `create_private_directory(data_root/run)` and `(data_root/logs)`.
2. `identity::claim_exclusive(&data_root)`:
   - `Ok(identity)` (persistent; ephemeral is never acceptable for a daemon).
   - `Err(ClaimError::Held)`: connect in control mode and `ping`. If it answers, print `An Entangle daemon
     is already running for {data_root} (pid {pid}).` and return exit code 0 (idempotent for service
     managers). If it does not answer, print `Another Entangle process holds {data_root}/identity.lock but
     does not answer on {endpoint}. It is an older Entangle serve or an "entangle node"; quit the MCP client
     or terminal that started it, then retry.` and return 3.
   - `Err(ClaimError::Io(..))`: error, exit 1.
3. `let (notify_tx, _) = tokio::sync::broadcast::channel::<Value>(256);`
4. `Particle::start_with(options.clone(), RunMode::Daemon, identity, Some(notify_tx.clone()))` (`RunMode`
   comes from M04, which passes it to `Particle::start`; M05 adds the `Daemon` variant).
5. Bind the IPC listener (above). Bind the HTTP listener if `--http-listen` is set (below).
6. Start the M04 status snapshot writer with `mode: "daemon"` and the `daemon` object
   `{ipc_path, clients, idle_timeout_secs, started_by}`.
7. Main loop `tokio::select!` over: accepted IPC streams (spawn `handle_connection`), the idle timer, the
   stop signal (a `CancellationToken` fired by control `stop`), `tokio::signal::ctrl_c()`, and on Unix
   `tokio::signal::unix::signal(SignalKind::terminate())` (systemd and launchd stop with SIGTERM).
8. Shutdown: stop accepting, cancel the session token (every `serve_session` gets a child token), give
   sessions 2 s, `particle.shutdown().await` (which, per M04, removes `run/status.json`), remove the Unix
   socket file, return 0. Dropping the `Identity` releases the lock.

`handle_connection(stream, ctx)`:

- Read the preamble with a 5 s timeout. Unix: peer uid check first.
- `control`: loop reading requests until EOF.
- `mcp`: increment `ctx.clients` (an `AtomicU32`), build
  `SessionTools { particle: Arc<Particle>, cwd: CwdPolicy::Fixed(preamble.cwd) }` (new type in
  `crates/entangle/src/tools.rs` implementing `ToolBackend`; it replaces `ParticleTools`), `let rx =
  fanout::session_receiver(&ctx.notify_tx);`, then
  `entangle_mcp::serve_session(EntangleServer::new(Arc::new(tools)), (reader, write_half), rx, ctx.ct.child_token())`.
  On return, decrement `clients` and record `last_client_left = Instant::now()`.
- If the options digest differs, log at info `client {client_pid} started with different settings: {fields}`
  (field names only).

`pub enum CwdPolicy { Process, Fixed(PathBuf), AbsoluteOnly }` decides how `SessionTools::sync_state` (the
M02 typed `ToolBackend::sync_state(params: SyncStateParams, call: ToolCall)`) treats a relative
`params.file_path` before calling `Particle::sync_state`:
`Process` passes it through (in-process `serve --no-daemon` and the legacy fallback, whose working
directory is the client's), `Fixed(dir)` joins it to the bridge's working directory (IPC sessions), and
`AbsoluteOnly` (HTTP sessions) returns `file_path must be absolute when Entangle is reached over HTTP`.
Absolute paths always pass through unchanged.

Notification fan-out (`crates/entangle/src/daemon/fanout.rs`):

```rust
pub fn session_receiver(tx: &broadcast::Sender<Value>) -> mpsc::Receiver<Value>
```

subscribes, spawns a task that forwards each value into an `mpsc::channel(64)`, maps
`RecvError::Lagged(n)` to one `{"event":"notifications_lagged","missed":n}` value (clients should then
call `observe_entangled_states`), and ends on `RecvError::Closed` or when the mpsc receiver is dropped.
`Particle` sends with `let _ = tx.send(value);` (no await, no error when nobody listens), so a slow or absent
client can never stall a transfer. Every connected session receives every notification.

Idle timeout:

- `--idle-timeout-secs <N>` / `ENTANGLE_DAEMON_IDLE_TIMEOUT_SECS`, default `0` (never) for foreground and
  service runs. The bridge auto-start passes the value of `ENTANGLE_DAEMON_IDLE_TIMEOUT_SECS` if set, else
  `1800`.
- The timer checks every 5 s: exit when `idle_timeout_secs > 0`, `clients == 0`, no in-flight inbound
  transfer (`Particle::is_busy()`, new: `!in_flight.is_empty()` or an outbound send in progress, tracked by
  a new `outbound: AtomicU32` incremented in `sync_state`), and `last_client_left` (or daemon start) is
  older than the timeout. Log `idle for {n} s with no MCP clients; stopping` at info.

### Bridge (`crates/entangle/src/daemon/bridge.rs`)

`pub async fn run(options: Options) -> anyhow::Result<()>` called for `Command::Serve` unless
`options.no_daemon`:

1. `endpoint = ipc::endpoint(&options)?`.
2. `connect_mcp(&endpoint, deadline)`: connect, send the `mcp` preamble, read the reply.
3. Not reachable (`NotFound`, `ConnectionRefused`, Windows `ERROR_FILE_NOT_FOUND`):
   - If `identity::is_running(&data_root)` is true, a daemon may be starting: retry connect every 100 ms for
     up to 10 s. If the lock is still held and nothing answers, fall back to legacy in-process mode (step 7)
     and log at warn `the Entangle identity is held by a process that does not answer on {endpoint} (an
     older Entangle?); running this MCP server in-process with a temporary identity`.
   - Else spawn the daemon (`spawn::detached`, below), then retry connect with backoff 50 ms doubling to
     500 ms for up to 10 s. Failure: error `could not start the Entangle daemon; see
     {data_root}/logs/daemon.log` (exit 1).
4. Version check on the reply (`preamble::compare_versions(bridge, daemon)` parses `major.minor.patch`,
   ignoring a pre-release suffix; equal triples with different strings count as older):
   - daemon older: log at info `restarting Entangle daemon {old} to run {new}`; open a control connection,
     send `stop`, wait until `identity::is_running` is false (poll 100 ms, up to 10 s; failure:
     `the running Entangle daemon (pid {pid}) did not stop within 10 s`), then go to step 3 (spawn).
   - daemon newer: log at warn `this MCP server is Entangle {bridge} but the daemon is {daemon}; reload or
     restart the MCP client to use the new version` and continue.
5. If `options_digest` differs, log at warn `the running Entangle daemon (pid {pid}) uses different
   settings ({fields}); run "entangle daemon restart" from a terminal with the settings you want`.
6. Pump: task A copies stdin to the IPC write half and shuts the write half down on EOF; task B copies the
   IPC read half to stdout and flushes. When B ends (daemon closed): if stdin had already reached EOF,
   exit 0; else log at error `lost the connection to the Entangle daemon; reload the MCP client` and call
   `std::process::exit(1)` (tokio stdin reads cannot be cancelled, see rmcp `src/transport/io.rs:15-17`).
7. Legacy in-process mode (also `--no-daemon` / `ENTANGLE_NO_DAEMON=1`): today's `Command::Serve` body,
   adapted to the broadcast channel (`fanout::session_receiver`) and `SessionTools { cwd: CwdPolicy::Process }` (the
   process working directory is the client's, so relative paths already work).

The bridge never writes `run/status.json` and never takes the identity lock.

### Detached spawn (`crates/entangle/src/daemon/spawn.rs`)

`pub fn detached(options: &Options, run: &DaemonRunArgs) -> anyhow::Result<u32>` (returns the child pid):

- Program: `std::env::current_exe()?`.
- Arguments: `options.to_args()` (new `Options` method: every option whose value differs from its clap
  default, as explicit flags, always including `--data-dir <canonical data root>`), then `daemon
  --started-by auto --idle-timeout-secs <n>`, plus `--log-file <data_root>/logs/daemon.log` (M04 flag)
  unless the user set one. The environment is inherited.
- `stdin`, `stdout`, `stderr`: `Stdio::null()`.
- Unix: `CommandExt::process_group(0)` and `pre_exec(|| { if libc::setsid() == -1 { return
  Err(io::Error::last_os_error()) } Ok(()) })` so the daemon leaves the client's session and does not get
  its SIGHUP. Rust std opens files close-on-exec, so no client pipe leaks into the daemon.
- Windows: before spawning, clear inheritance on the bridge's own standard handles
  (`SetHandleInformation(GetStdHandle(STD_INPUT_HANDLE|STD_OUTPUT_HANDLE|STD_ERROR_HANDLE),
  HANDLE_FLAG_INHERIT, 0)`), because they came inheritable from the MCP client and `CreateProcess` with
  inherited handles would keep the client's pipe open after the bridge exits [INFERENCE: verified by the
  T1 test `bridge_exit_closes_stdout`]. Then `creation_flags(DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP |
  CREATE_BREAKAWAY_FROM_JOB)`. If spawn fails with `ERROR_ACCESS_DENIED` (the client's job object forbids
  breakaway), retry without `CREATE_BREAKAWAY_FROM_JOB` and log at warn `the MCP client does not allow
  child processes to outlive it; the Entangle daemon may stop when the client exits. Run "entangle service
  install" to start it at logon instead.`
- Log rotation: in `main.rs` `run()`, before tracing init, when the command is `Daemon` and a log file is
  set, `daemon::log::rotate_if_larger(path, 10 * 1024 * 1024)` renames `daemon.log` to `daemon.log.1`
  (replacing it). M04 owns the line format.

### CLI changes (`crates/entangle/src/main.rs`, `config.rs`)

- `Options` gains (global, so every command sees them):
  - `--ipc-path <PATH>` / `ENTANGLE_IPC_PATH`, `Option<PathBuf>`, help "Local IPC endpoint of the Entangle
    daemon (default: derived from the data directory)".
  - `--no-daemon` / `ENTANGLE_NO_DAEMON`, `bool`, help "serve: run the node inside this process instead of
    using the per-machine daemon".
- `Command` gains:

```rust
/// Run or control the per-machine Entangle daemon.
Daemon {
    #[command(subcommand)]
    action: Option<DaemonAction>,
    #[command(flatten)]
    run: DaemonRunArgs,
},
/// Install or remove the per-user autostart entry for the daemon.
Service {
    #[command(subcommand)]
    command: ServiceCommand,
},
```

  `DaemonAction { Start, Stop, Restart }`. `DaemonRunArgs { started_by: StartedBy (value_enum auto|service|foreground,
  default foreground), idle_timeout_secs: u64 (env ENTANGLE_DAEMON_IDLE_TIMEOUT_SECS, default 0),
  http_listen: Option<SocketAddr> (env ENTANGLE_HTTP_LISTEN) }`. `ServiceCommand { Install { dry_run: bool },
  Uninstall, Status }`. `Command::Status` comes from M04; M05 only changes its data source.
- Behavior:
  - `entangle daemon`: foreground run (logs to stderr and, if set, the log file).
  - `entangle daemon start`: if a daemon answers `ping`, print `Entangle daemon already running (pid {pid},
    {endpoint}).`, exit 0; else spawn detached (with `--started-by auto` unless the run args say otherwise),
    wait up to 10 s for `ping`, print `Started Entangle daemon (pid {pid}, {endpoint}).`.
  - `entangle daemon stop`: control `stop`, then wait up to 10 s for the identity lock to be released;
    print `Stopped Entangle daemon (pid {pid}).`. Nothing answering and lock free: `No Entangle daemon is
    running for {data_root}.` exit 0. Lock held but nothing answering: the "does not answer" message from
    daemon step 2, exit 1. It never kills a process.
  - `entangle daemon restart`: stop (ignoring "not running"), then start.
  - `Command::Serve`: `bridge::run` unless `no_daemon`.
  - `Command::Node` unchanged.
- `node.rs` `identity_warning()` text in daemon mode only ever concerns the port: keep the message, but
  replace "Close the other MCP client or old Entangle process, then reload." with "Run \"entangle status\"
  to see which Entangle process holds it." (shown in all modes; the old advice about MCP clients is wrong
  once clients share a daemon).
- `groups.rs:100-103` message becomes `this machine has no saved Entangle identity in {0} yet; run
  "entangle daemon start" (or open your MCP client) using the same data directory, then retry`.

### `entangle status`

M04 defines `entangle status [--json]`, the `StatusReport` (schema version 1, `schemas/status.json`), the
snapshot file `<data_root>/run/status.json`, `mode` values `daemon`, `node`, `serve`, and a nullable
`daemon` object `{ipc_path, clients, idle_timeout_secs, started_by}`. M05:

- answers control `status` with `particle.status_report()` plus the `daemon` object filled in;
- makes `entangle status` try, in order: control `status` over IPC (1 s connect deadline), then the M04
  snapshot rules, then offline facts;
- includes `ipc_path` even when no daemon runs (computed from the data root), so the issue's "shows the IPC
  path" holds in every state.

### Inbox consistency with several clients

All sessions share one `Particle`, so the inbox mutex already serializes calls. Two changes remove the
cross-client hazards found above (`node.rs:1327-1352`):

1. New optional argument `collapse_ids: string[]` (1 to 100 sync IDs) on `observe_entangled_states`.
   It removes exactly those items (whether or not this call returns them) and adds `collapsed: string[]`
   (the IDs actually removed) to the result. Passing both `collapse: true` and `collapse_ids` is an error:
   `use either collapse or collapse_ids, not both`. `collapse: true` keeps its meaning for single-client
   setups.
2. A `since_sync_id` that is not in the inbox restarts from the oldest item instead of returning nothing,
   and the result includes `cursor_found: false` (present only when `since_sync_id` was given). Callers
   dedupe by `sync_id`.

The tool schema (wherever M02 leaves it; `schemas/mcp-tools.json:160-206` today, where `inputSchema` has
`additionalProperties: false`) gains both input and output fields. `AGENT_SETUP.md` step 9 changes its advice
to "collapse with `collapse_ids` listing the items you acted on".

### Optional Streamable HTTP endpoint (`crates/entangle/src/daemon/http.rs`)

Off unless `--http-listen <ADDR>` / `ENTANGLE_HTTP_LISTEN` is given to the daemon.

- `ADDR` must be a loopback `SocketAddr` (`ip().is_loopback()`), else `--http-listen must be a loopback
  address (127.0.0.1 or ::1); got {addr}`. No default port; documentation uses `127.0.0.1:7339` (7338 is
  the repeater's default).
- Token: `<data_root>/run/http-token`, 64 lowercase hex characters from 32 `rand::rngs::OsRng` bytes,
  created with `private_fs::atomic_write` when missing and reused when present (so client configs survive
  restarts). Rotation: delete the file and restart the daemon. On Windows the file inherits the profile ACL
  of `%APPDATA%`.
- Router: `axum::Router::new().route_service("/mcp", service).layer(axum::middleware::from_fn(require_bearer))`.
  `require_bearer` compares the `Authorization` header with `Bearer <token>` using
  `subtle::ConstantTimeEq`; mismatch or absence returns `401` with `WWW-Authenticate: Bearer`.
- `service = StreamableHttpService::new(factory, Arc::new(LocalSessionManager::default()), config)` with
  `config = StreamableHttpServerConfig::default().with_allowed_hosts(["localhost", "127.0.0.1", "::1"])
  .enforce_origin_validation().with_cancellation_token(ct.child_token())` (shape copied from
  localsend-mcp-rust `src/main.rs:206-267`, MIT, plus the bearer layer and origin enforcement that file
  does not have; keep its MIT notice in a comment if code is copied verbatim).
- Notifications for HTTP sessions: `entangle-mcp` adds `EntangleServer::with_notification_source(self,
  source: Arc<dyn Fn() -> mpsc::Receiver<Value> + Send + Sync>) -> Self`; when set, its `on_initialized`
  spawns a forwarder from a fresh receiver to `context.peer` (same `notify_logging_message` call as
  `serve_session`). IPC and stdio sessions do not set it, so nothing is delivered twice. The factory passes
  `move || fanout::session_receiver(&notify_tx)`.
- Dependencies: `axum = { version = "0.8", default-features = false, features = ["http1", "tokio"] }` in
  `entangle`; rmcp feature `transport-streamable-http-server` enabled in `entangle-mcp` behind a crate
  feature `http` that `entangle` turns on.
- Client config example (Claude Code): `claude mcp add --transport http entangle
  http://127.0.0.1:7339/mcp --header "Authorization: Bearer <token>"` [INFERENCE: flag names per the
  client's own docs at implementation time].

### `entangle service install|uninstall|status` (`crates/entangle/src/daemon/service.rs`)

All per user, no admin rights. Rendering is pure (`render_systemd`, `render_launchd`, `render_task_xml`
return `String`) so it is unit-tested; installation shells out to the OS tool.

- Command line baked into every unit: `<exe> <options.to_args()> daemon --started-by service
  --idle-timeout-secs 0 --log-file <data_root>/logs/daemon.log`, where `<exe>` is
  `fs::canonicalize(std::env::current_exe()?)` at install time.
- Instance suffix: none when the canonical data root equals the canonical default data root, else
  `-<hash8>`.
- `--dry-run` prints the file path and contents and changes nothing.

Linux (systemd user unit):

- Path `$XDG_CONFIG_HOME/systemd/user/entangle{suffix}.service` (default `~/.config/systemd/user`).
- Contents:

```ini
[Unit]
Description=Entangle daemon ({data_root})

[Service]
Type=simple
ExecStart={exe} {args}
Restart=on-failure
RestartSec=5
RestartPreventExitStatus=3

[Install]
WantedBy=default.target
```

- Install: write the file (0644), `systemctl --user daemon-reload`, `systemctl --user enable --now
  entangle{suffix}.service`. Uninstall: `systemctl --user disable --now ...`, remove the file,
  `daemon-reload`. If `systemctl --user` fails (no user manager), print the error and `systemd user
  services are unavailable in this session; start the daemon with "entangle daemon start" instead`.
- Starting at boot before login needs `loginctl enable-linger <user>`; `service install` prints that hint
  and never runs it.

macOS (launchd agent):

- Path `~/Library/LaunchAgents/io.github.daileng.entangle{.hash8}.plist`; `Label` equals the file stem.
- Keys: `ProgramArguments` (exe and args), `RunAtLoad` true, `KeepAlive` `{SuccessfulExit: false}`,
  `ProcessType` `Background`, `StandardErrorPath` `<data_root>/logs/launchd.err` (captures panics before
  logging starts).
- Install: write the file, `launchctl bootstrap gui/<uid> <plist>`. Uninstall: `launchctl bootout
  gui/<uid>/<label>`, remove the file.

Windows (Task Scheduler logon task):

- Task name `\Entangle\Daemon` or `\Entangle\Daemon-<hash8>`.
- Registered with `schtasks.exe /Create /TN <name> /XML <temp file> /F` from an XML document (UTF-16 LE
  with BOM, as `schtasks` requires [INFERENCE]): `LogonTrigger` with `UserId` = current `DOMAIN\user`;
  `Principal` with `LogonType` `InteractiveToken` and `RunLevel` `LeastPrivilege`; settings
  `MultipleInstancesPolicy` `IgnoreNew`, `DisallowStartIfOnBatteries` false, `StopIfGoingOnBatteries`
  false, `ExecutionTimeLimit` `PT5M`; one `Exec` action running `<exe> <args minus "daemon ..."> daemon
  start --started-by service --idle-timeout-secs 0`. The action is `daemon start` (not the foreground
  `daemon`) because the task process itself would hold a console window open; `daemon start` spawns the
  detached daemon and exits (a console window may flash once at logon, see Risks).
- Uninstall: `schtasks.exe /Delete /TN <name> /F`. Status: `schtasks.exe /Query /TN <name> /XML` parsed for
  the command line.
- No `schtasks` invocation goes through PowerShell, so no quoting issues; the binary calls
  `std::process::Command::new("schtasks.exe")` directly.

`service status` prints `installed: yes|no`, the unit path or task name, and the baked command line.

### Migration

- MCP client configs stay as they are: `"args": ["serve"]` now starts a bridge. `ENTANGLE_*` variables in
  client configs keep working: they reach the bridge, the bridge forwards them to an auto-started daemon,
  and a mismatch with an already running daemon is reported as a warning.
- Data directory layout is unchanged; new entries are `run/` (M04 snapshot, `http-token`) and `logs/`.
- First start after upgrading from 0.7: an old 0.7 `serve` from a client that has not been reloaded holds
  the lock and has no IPC, so a new bridge falls back to in-process mode with today's ephemeral warning.
  Once all clients are reloaded, the next bridge starts the daemon.
- Release line: DECISION NEEDED below (protocol stays 5, so 0.7.x and the new release interoperate).

## Implementation steps

1. Identity and particle plumbing. `identity.rs`: add `pub enum ClaimError { Held, Io(IdentityError) }` and
   `pub fn claim_exclusive(root: &Path) -> Result<Identity, ClaimError>` (same file logic as `claim`, but
   `WouldBlock` returns `Held` and every other failure returns `Io` instead of an ephemeral identity);
   refactor `claim` to call it and map errors to `ephemeral()`. `node.rs`: add
   `Particle::start_with(options, mode: RunMode, identity: Identity, notifications:
   Option<broadcast::Sender<Value>>)` and `RunMode::Daemon`; `start(options, mode, notifications)` (M04's
   signature) becomes `claim` plus `start_with`. Change the notifications field and parameter to
   `broadcast::Sender<Value>` and the send at `node.rs:2402-2414` to `let _ = notifications.send(..)`.
   Add `Particle::is_busy()` and the `outbound` counter. Add `daemon/fanout.rs` and use it in
   `main.rs` `Command::Serve`. Commit `refactor: exclusive identity claim and broadcast notifications`.
2. Inbox. `observe`: `collapse_ids`, `collapsed`, `cursor_found`, the either-or error; schema and
   `AGENT_SETUP.md` step 9 wording. Commit `feat: exact collapse and resilient cursor in observe`.
3. `SessionTools` and `CwdPolicy` in `tools.rs` (replacing `ParticleTools`), relative `file_path` resolution and
   the HTTP error message. Commit `refactor: per-session tool backend`.
4. `daemon/ipc.rs`, `daemon/ipc/unix.rs`, `daemon/ipc/windows.rs`: `Endpoint`, `endpoint()`, listener and
   connector with all checks; dependencies (`windows-sys`, `libc`). Options `--ipc-path`. Commit
   `feat: user-private IPC endpoint for Unix sockets and named pipes`.
5. `daemon/preamble.rs`: types `ClientPreamble`, `DaemonReply`, `ControlRequest`, `ControlReply`
   (serde), `IPC_VERSION`, `compare_versions`, `options_digest`, `read_line_limited(reader, 4096,
   Duration)`. Commit `feat: IPC preamble and control messages`.
6. `daemon/mod.rs`: `run`, `handle_connection`, control methods, idle timer, signals, shutdown;
   `main.rs` `Command::Daemon` (foreground) and `DaemonRunArgs`; log rotation hook. Commit
   `feat: entangle daemon`.
7. `daemon/spawn.rs`, `daemon/bridge.rs`, `Options::to_args`, `--no-daemon`; `Command::Serve` uses the
   bridge; `daemon start|stop|restart`. Commit `feat: serve bridges to the daemon and auto-starts it`.
8. `entangle status` over IPC and the `daemon` object (on top of M04). Commit `feat: status reads the
   daemon over IPC`.
9. `daemon/http.rs`, `entangle-mcp` feature `http` and `with_notification_source`. Commit `feat: optional
   loopback Streamable HTTP endpoint with bearer token`.
10. `daemon/service.rs` and `Command::Service`. Commit `feat: entangle service install for systemd, launchd
    and Task Scheduler`.
11. M03 harness: `LocalLauncher` sets `ENTANGLE_NO_DAEMON=1` by default (existing goldens unchanged); add
    `LaunchMode::{InProcess, Daemon}` to `E2eNode::start`, per-node `ENTANGLE_IPC_PATH` (Unix
    `<lab dir>/node-<i>.sock`; Windows `\\.\pipe\entangle-e2e-<random hex>-<i>`) and a teardown that runs
    `entangle daemon stop` and waits for exit before the temp dir is dropped. Add the T1 scenarios below.
    Commit `test: daemon end-to-end scenarios`.
12. Docs: `docs/ARCHITECTURE.md` (process model section, IPC security, known limits), `docs/SETUP.md`
    (daemon, status, service, HTTP endpoint), `docs/AGENT_SETUP.md` (step 2 help list adds `daemon`,
    `status`, `service`; replace "quit every MCP client" advice with `entangle status` and `entangle daemon
    restart`, which the human runs; `service install` is listed with the actions that need the human's
    approval), `docs/playbooks/09-windows-omp.md`, `docs/playbooks/11-troubleshooting.md` (daemon not
    starting, lock held by an old process, "lost the connection" after an upgrade), `groups.rs` message.
    Commit `docs: per-machine daemon`.

## Tests

T0 (unit, `cargo test -p entangle`):

| Test | File | Asserts |
|---|---|---|
| `claim_exclusive_reports_held` | `identity.rs` | second `claim_exclusive` on the same root while the first `Identity` lives returns `ClaimError::Held`; `claim` still returns ephemeral |
| `endpoint_is_stable_and_per_data_root` | `daemon/ipc.rs` | same root twice gives the same endpoint; two roots differ; result matches `entangle-<16 hex>` |
| `endpoint_override_wins` | `daemon/ipc.rs` | `ipc_path` set returns it verbatim; on Windows a value without `\\.\pipe\` is an error |
| `unix_socket_path_length_is_checked` (cfg unix) | `daemon/ipc.rs` | a 120-byte override fails with `too long` |
| `unix_socket_is_0600_in_0700_dir` (cfg unix) | `daemon/ipc/unix.rs` | after bind, socket mode `0o600`, dir mode `0o700` |
| `unix_refuses_foreign_owned_dir` (cfg unix) | `daemon/ipc/unix.rs` | ownership check with an injected expected uid that differs returns the `refusing IPC directory` error |
| `pipe_dacl_grants_only_current_user` (cfg windows) | `daemon/ipc/windows.rs` | create a pipe, read its DACL with `GetSecurityInfo(DACL_SECURITY_INFORMATION)`: one ACE, its SID equals the token user SID |
| `pipe_name_squatting_is_detected` (cfg windows) | `daemon/ipc/windows.rs` | a second `first_pipe_instance(true)` on the same name fails with the "already exists" error |
| `preamble_round_trip_and_limits` | `daemon/preamble.rs` | serialize and parse both directions; a 5000-byte line is rejected; a missing line times out |
| `compare_versions_orders_semver` | `daemon/preamble.rs` | `0.7.1 < 0.8.0`, `0.8.0 == 0.8.0`, `0.8.0-rc.1` vs `0.8.0` counts as older |
| `options_digest_ignores_peer_order` | `daemon/preamble.rs` | same peers in different order give the same digest; changing `context` changes it |
| `fanout_delivers_to_every_session_and_reports_lag` | `daemon/fanout.rs` | two receivers both get a value; a receiver that lags 300 values gets one `notifications_lagged` with `missed > 0` |
| `send_without_sessions_does_not_block` | `node.rs` | receiving a sync with a broadcast sender and zero subscribers completes |
| `observe_collapse_ids_removes_only_listed` | `node.rs` | 3 items; `collapse_ids: [second]` returns `collapsed: [second]`, `remaining: 2`, the inbox file of `second` is gone, others stay |
| `observe_collapse_and_collapse_ids_conflict` | `node.rs` | both set returns the either-or error |
| `observe_missing_cursor_restarts` | `node.rs` | `since_sync_id` of a collapsed item returns all items and `cursor_found: false` |
| `relative_file_path_uses_session_cwd` | `tools.rs` | `CwdPolicy::Fixed(dir)` with `file_path: "a.txt"` hashes `dir/a.txt`; `CwdPolicy::AbsoluteOnly` returns the HTTP error; an absolute path is unchanged under all three policies |
| `to_args_round_trips_through_clap` | `config.rs` | `Options` with non-default fields, `to_args()`, parsed again, equals the original |
| `systemd_unit_renders` | `daemon/service.rs` | rendered text contains `ExecStart=` with the canonical exe, `--started-by service`, `RestartPreventExitStatus=3` |
| `launchd_plist_renders` | `daemon/service.rs` | parses as XML; `Label` equals the file stem; `KeepAlive.SuccessfulExit` is false |
| `task_xml_renders` | `daemon/service.rs` | contains `LogonTrigger`, `InteractiveToken`, `LeastPrivilege`, and the `daemon start` action |
| `instance_suffix_only_for_custom_root` | `daemon/service.rs` | default root gives no suffix; a temp root gives `-<8 hex>` |
| `http_listen_rejects_non_loopback` | `daemon/http.rs` | `0.0.0.0:7339` and `192.168.1.2:7339` are rejected with the loopback message |

T1 (M03 harness, `crates/entangle/tests/e2e/scenarios/daemon_*.rs`, run with `cargo test -p entangle
--features lab --test e2e -- --test-threads=1`; scenario indexes 20 to 31 reserved for M05):

| Scenario (index) | Asserts |
|---|---|
| `daemon_reload_keeps_node_reachable` (20) | nodes A and B in daemon mode, linked; stop A's bridge (simulated reload); B's `find_entangled_particles` still shows A `linked` on every 200 ms poll for 5 s; B's `sync_entangled_state` to A returns `delivered: true` while A has no bridge; a new A bridge's `observe` returns that item |
| `daemon_two_clients_share_identity` (21) | two bridges on A's data dir: both `self.particle_id` equal, `self.identity == "persistent"`, no `self.warning`; `entangle status --json` shows `daemon.clients == 2` |
| `daemon_notifications_fan_out` (22) | two bridges on A; B sends; both A bridges receive `state_sync_received` with the same `sync_id` |
| `daemon_collapse_ids_across_clients` (23) | B sends 2 items; bridge A1 collapses item 1 by id; bridge A2 `observe` returns only item 2; A2 with `since_sync_id` = item 1 gets `cursor_found: false` and item 2 |
| `daemon_version_skew_restarts_older` (24) | daemon started with the debug-only env `ENTANGLE_TEST_VERSION_OVERRIDE=0.0.1` (compiled only with `cfg(debug_assertions)`); a normal bridge connects, the daemon pid changes, the new daemon reports the real version, identity stays persistent |
| `daemon_stop_releases_lock` (25) | `entangle daemon stop` prints `Stopped Entangle daemon`, exit 0; `identity.lock` can be locked by the test afterwards; socket file removed (Unix) |
| `daemon_idle_timeout_exits` (26) | `ENTANGLE_DAEMON_IDLE_TIMEOUT_SECS=3`; after the only bridge exits, the daemon exits within 15 s |
| `daemon_relative_file_path_uses_bridge_cwd` (27) | bridge started with working dir `D` containing `f.bin`; `sync_entangled_state {file_path: "f.bin"}` succeeds with the file's SHA-256 |
| `daemon_legacy_fallback_when_lock_held` (28) | `entangle node` holds A's data dir; a bridge on A answers within 15 s with `self.identity == "ephemeral"` and `self.warning` present |
| `bridge_exit_closes_stdout` (29) | auto-start path; after closing the bridge's stdin, the harness sees EOF on the bridge's stdout and the bridge exit within 3 s while the daemon keeps running |
| `daemon_http_requires_bearer` (30) | daemon with `--http-listen 127.0.0.1:<port>`: raw HTTP POST `initialize` without token gets 401; with `Host: evil.example` and the token gets 403; with token and `Host: 127.0.0.1:<port>` gets 200 |
| `daemon_ipc_rejects_bad_preamble` (31) | raw connect, send `hello\n`: the daemon replies `ok: false` and closes; a following normal bridge still works |

T3 ([M07](M07-windows-sandbox-lab.md)): in Windows Sandbox as a standard user: `entangle service install`
succeeds without elevation, the task appears under `\Entangle\`, sign-out and sign-in starts the daemon
(`entangle status` shows `started_by: service`), `service uninstall` removes it; the detached auto-start
survives closing the parent PowerShell window.

T4 ([M08](M08-real-machine-lab.md)): on one Linux, one macOS and one Windows lab machine, using the lab data
directory: the issue #11 acceptance below, with real MCP clients (omp `/mcp reload`, a second client).

## Acceptance

1. `cargo test --workspace` and `cargo clippy --workspace --all-targets -- -D warnings` pass on all three
   CI operating systems; the new T0 tests run (the platform-specific ones on their platform).
2. `cargo test -p entangle --features lab --test e2e -- --test-threads=1` passes in the CI `e2e` job on
   ubuntu-latest, windows-latest and macos-latest, including scenarios 20 to 31.
3. Issue #11 acceptance, on each of Linux, macOS and Windows (T4, per M08 with the lab data directory):
   - With omp connected, a peer polls `find_entangled_particles` every second; the human runs
     `/mcp reload` in omp; the peer shows this machine `linked` on every poll, and a sync sent during the
     reload is returned by `observe_entangled_states` after it.
   - A second MCP client (for example Claude Code with the same `serve` registration and data dir) and
     omp both report the same `self.particle_id` with `self.identity == "persistent"` and no warning.
4. `entangle status` with a daemon running prints running state, version, particle ID and name, peer list
   and the IPC path; `entangle status --json | jq .daemon.ipc_path` matches the formula in this spec.
5. `entangle daemon stop` stops it; the next `serve` start auto-starts a new daemon.
6. `entangle service install --dry-run` prints a unit containing `daemon --started-by service`; on a
   lab machine `service install` then reboot (or sign-out and sign-in) leaves a running daemon with no MCP
   client open.

## Risks and open questions

- DECISION NEEDED: default idle timeout for auto-started daemons. Recommended default: 1800 s (30 min) after
  the last client leaves and no transfer is in flight; services and foreground runs never time out. A
  machine that must stay reachable with no client open should use `service install`.
- DECISION NEEDED: whether `entangle service install|uninstall` is human-only (TTY gate like group
  commands). Recommended default: not TTY-gated (it changes only per-user autostart and is useful in T3
  automation), but `AGENT_SETUP.md` lists it among the actions an agent must get the human's approval for,
  and agents never run it against a real data root in tests.
- DECISION NEEDED: release number. Recommended default: `0.8.0` with protocol 5 unchanged; `AGENT_SETUP.md`
  "same release line" wording becomes "protocol 5 (0.7.x or 0.8.x)".
- DECISION NEEDED: Windows console flash at logon. A console-subsystem `entangle.exe` started by Task
  Scheduler with `InteractiveToken` opens a console window briefly before `daemon start` detaches.
  Recommended default: accept it in M05; if the owner objects, add a tiny GUI-subsystem launcher binary
  (`entangle-launch.exe`, `#![windows_subsystem = "windows"]`) in a follow-up milestone.
- DECISION NEEDED: mid-session reconnect in the bridge. Recommended default: no (non-goal); the bridge exits
  and the client restarts it. Revisit if users hit "lost the connection" outside upgrades.
- Job objects: some MCP clients on Windows may place children in a job with kill-on-close and no breakaway
  [INFERENCE]; the daemon then dies with the client. The fallback warning points to `service install`.
  Verify per client in T4.
- Linux: a client launched as a systemd scope can have its whole cgroup stopped on exit, taking a detached
  daemon with it [INFERENCE]. Same mitigation (`service install`).
- macOS 15 local network privacy: a launchd agent doing mDNS may trigger a "find devices on local
  networks" prompt or be silently denied [INFERENCE]. T4 on macOS must check discovery from a service-started
  daemon.
- Windows `Task Scheduler` registration of a per-user `LogonTrigger` by a standard user is expected to work
  without elevation [INFERENCE]; T3 verifies. If it needs elevation, fall back to an `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
  value with the same command line, and document it.
- Task Scheduler may end the task's process tree when `ExecutionTimeLimit` hits [INFERENCE]. The action only
  runs `daemon start`, which exits in about a second, and the daemon is spawned with breakaway; T3 checks
  the daemon is still running after 10 minutes.
- Upgrades on Windows: the installer renames the running exe to `entangle.exe.old` (`install.ps1:113-118`).
  If an old daemon still runs from `.old` during the next upgrade, `Remove-Item` of `.old` fails silently and
  `Move-Item -Force` may then fail [INFERENCE]. Mitigation in docs: the installer note tells the user to run
  `entangle daemon stop` before upgrading; a later installer change can call it automatically (owned by the
  installer, outside M05).
- Version skew with several clients: when a newer bridge restarts an older daemon, bridges of clients that
  were not reloaded lose their connection and exit; their clients must be reloaded, which the installer
  already asks for ("Reload or restart your MCP client so it runs this version.").
- Settings conflicts: two client configs with different `ENTANGLE_CONTEXT` or `--name` now share one daemon;
  the first one to auto-start wins and the other gets a warning. Per-session context is a topic for M14.
- `entangle node` holding the lock blocks the daemon by design; the bridge falls back to in-process mode.
  Documented in troubleshooting.
- Fact for the index: this spec adds M03 and M04 as dependencies (T1 harness and `StatusReport`), which the
  planner's dependency list did not state.
