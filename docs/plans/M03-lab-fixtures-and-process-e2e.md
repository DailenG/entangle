# M03: Lab fixtures and process-level end-to-end tests

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M02](M02-rmcp-sdk-port.md) (the T1 harness drives `entangle serve` with an rmcp client) |
| Unblocks | [M06](M06-container-network-lab.md), [M08](M08-real-machine-lab.md); every later milestone uses the T1 harness for its acceptance |
| Size | L |
| Wire protocol change | No |
| Human touch points | Owner answers the DECISION NEEDED items below. No human step at run time. |

## Goal

Give agents a way to build multi-node Entangle setups that already share signed group state, without a human
running `entangle group create/invite/join`, and without weakening the human-only gate in production builds.
On top of that, add two new test tiers inside the existing workspace:

- PTY-driven tests that run the real human commands (`group create`, `group invite`, `group join`) in a
  pseudo terminal on Linux, macOS and Windows, so the human paths are covered by CI.
- A T1 process-level end-to-end harness that starts real `entangle serve` processes with temporary data
  directories, static loopback peers and `--no-mdns`, and drives them through MCP over each child's stdio with
  an rmcp client.

## Current state

All facts verified at commit `a33763e`.

### Crate layout

- `crates/entangle` is a binary-only crate: `crates/entangle/src/main.rs:3-13` declares every module
  (`config`, `field`, `groups`, `identity`, `inbox`, `invite`, `node`, `peer`, `private_fs`, `repeater`,
  `tools`) and there is no `lib.rs`. No other crate can call `groups` or `identity` today.
- `crates/entangle/Cargo.toml` has no `[features]` table and one dev-dependency (`tempfile = "3.0"`).
  There is no `crates/entangle/tests/` directory.

### Identity (`crates/entangle/src/identity.rs`)

- `identity::claim(root)` (`identity.rs:36`) creates the data root, opens `<root>/identity.lock`
  (`identity.rs:47`) and takes an exclusive `try_lock` (`identity.rs:65`). If the lock is held it returns an
  ephemeral identity (`identity.rs:67-80`).
- The particle ID is random, not derived from the key: `ParticleId::generate()` fills 16 random bytes and
  hex-encodes them (`crates/entangle-core/src/lib.rs:61-65`); `claim` writes it to `<root>/identity` through
  `identity.tmp` and a rename (`identity.rs:103-110`).
- The Noise static private key lives in `<root>/noise_static.key` as 64 lowercase hex characters
  (`identity.rs:150-171`, created by `load_or_create_static`, `identity.rs:195`).
- `identity::read_saved(root)` (`identity.rs:138`) reads both files without taking the lock and returns
  `None` when either is missing. Every group operation calls it first.
- `identity::is_running(root)` (`identity.rs:123`) reports whether another process holds `identity.lock`.

### Group store (`crates/entangle/src/groups.rs`)

- Layout: `<root>/groups/<id>/` (`groups.rs:931-937`), where `<id>` is 8 hex characters, the first 4 bytes of
  `SHA-256("entangle-group-id-v1" || key)` (`group_id_bytes`, `groups.rs:145-152`). A process-wide file lock
  `<root>/groups/.lock` serializes writers (`lock_groups`, `groups.rs:939`).
- Files per group, written atomically into a staging directory then renamed into place (`write_group`,
  `groups.rs:1179-1260`):
  - `key`: the 32-byte group key as 64 hex characters plus a newline (`groups.rs:1201`, read at
    `groups.rs:1060-1081`).
  - `meta.json`: `GroupMeta` (`groups.rs:36-47`) with `version` (must be `GROUP_VERSION = 2`,
    `groups.rs:20`, checked in `validate_meta`, `groups.rs:1385`), `name`, `created_at`, `epoch`, `admin`,
    `admin_sign_key`, `revoked`, `leaving` (serde default). There is no `deny_unknown_fields`, so an added
    `#[serde(default)]` field is backward compatible on read.
  - `members.json`: `Vec<Member>` (`entangle_core::Member`: `particle_id`, `name`, `static_key`,
    `sign_key`, `added_by`, `added_at`). The admin must be a member and its `sign_key` must equal
    `meta.admin_sign_key` (`validate_admin_member`, `groups.rs:1420-1435`).
  - `keys.json`: retained older keys by epoch, at most 16 (`RETAINED_LIMIT`, `groups.rs:25`).
  - `updates.json`: signed `GroupUpdate` log, at most 17 entries (`groups.rs:26`).
- Signing: the Ed25519 signing key is derived from the Noise static private key,
  `SHA-256("entangle-sign-v1" || static_private)` as seed (`signing_key`, `groups.rs:168-174`). Members carry
  the public half as `sign_key`. Member records themselves are not signed; only updates are.
- Epoch: starts at 0 on `create` (`groups.rs:255`). `issue_update` (`groups.rs:464`) is admin-only
  (`groups.rs:509-516`), increments the epoch, rotates the key for `Remove` and `Rekey`, signs the update
  (`groups.rs:587-588`) and appends it. `apply_updates` (`groups.rs:606`) validates each update with
  `validate_update` (`groups.rs:678`) and drops the local group if this particle was revoked.
- Real creation path: `groups::create(root, name, self_member)` (`groups.rs:205`) generates the key from
  `OsRng` and checks that `self_member` matches the saved identity (`groups.rs:224-232`).
- Real join path, both halves:
  - The inviter adds the joiner with `groups::add_member` (`groups.rs:394`, called at
    `crates/entangle/src/invite/protocol.rs:421` after the joiner sends `Done`).
  - The joiner builds a `Group` from the grant with a locally constructed `GroupMeta`
    (`invite/protocol.rs:797-806`, which hard-codes `version: 2` and `leaving: false`) and installs it with
    `groups::insert_group` (`groups.rs:301`, called at `invite/protocol.rs:855`).
  - `GroupMeta` itself never crosses the wire; the grant carries the individual fields.

### Test helpers that already build groups without a human

- `crates/entangle/src/node.rs` tests:
  - `options(name, link_port, data_dir, peer)` (`node.rs:2950-2965`): `no_mdns: true`, `max_payload_mb: 2`.
  - `free_port()` (`node.rs:2989`), `port_other_than` (`node.rs:3008`), `canonical_temp_root`
    (`node.rs:2997`, canonicalizes on macOS only).
  - `saved_identity(root)` (`node.rs:3017-3022`): `identity::claim`, copy ID and key, drop the lock.
  - `test_member(id, name, private, added_by)` (`node.rs:3024-3033`).
  - `insert_test_group(root, name, key, members, _role)` (`node.rs:3035-3059`): calls `groups::insert` with
    a fixed key; the first member becomes admin.
  - `prepare_group_pair(root_a, root_b, key)` (`node.rs:3104-3123`).
  - Repeater helpers: `start_test_repeater` (`node.rs:3136`), `write_repeater_config` (`node.rs:3154`),
    `enroll_with_test_repeater` (`node.rs:3168`), `prepare_test_repeater_pair` (`node.rs:3192`).
  - Wait helpers: `wait_for_group_pair` (`node.rs:3254`), `wait_for_repeater` (`node.rs:3208`).
- `crates/entangle/src/invite/protocol.rs` tests: `saved_member` (`protocol.rs:1045`), `setup_group`
  (`protocol.rs:1060`, fixed key `[0x42; 32]`), `successful_join` over a `tokio::io::duplex`
  (`protocol.rs:1211`).
- `crates/entangle/src/groups.rs` tests: `saved_identity` (`groups.rs:1478`), `member(index)`
  (`groups.rs:1490`), `group_meta` (`groups.rs:1502`), `create_named` (`groups.rs:1515`).
- All of these are `#[cfg(test)]` and in-process (one tokio runtime, many `Particle`s). The multi-node
  scenarios this milestone moves to processes already exist in-process:
  `mutual_group_members_link_sync_and_label_inbox_items` (`node.rs:3326`),
  `removal_updates_members_and_rejects_the_revoked_member` (`node.rs:3458`),
  `offline_member_catches_up_from_a_relaying_peer` (`node.rs:3575`),
  `group_and_subset_sends_filter_by_authenticated_group` (`node.rs:3796`),
  `relay_only_particles_exchange_json_and_files_through_repeater` (`node.rs:5270`).
- Repeater integration tests live in `crates/entangle-repeater/src/integration_tests.rs` (in-process server
  via `start_server_with_options`, `integration_tests.rs:53`; enrollment helper `enroll`,
  `integration_tests.rs:102`).

### CLI, options and the human gate

- Global options (`crates/entangle/src/config.rs:9-65`): `--name`/`ENTANGLE_NAME`, `--context`,
  `--link-port`/`ENTANGLE_LINK_PORT` (default 7337, `config.rs:17-23`), `--peer`/`ENTANGLE_PEER`
  (comma-delimited, `config.rs:30-32`), `--data-dir`/`ENTANGLE_DATA_DIR` (`config.rs:33-35`),
  `--max-payload-mb` (default 512), `--no-mdns`/`ENTANGLE_NO_MDNS`, `--relay-only`/`ENTANGLE_RELAY_ONLY`,
  `--log-level`/`ENTANGLE_LOG_LEVEL`. `Options::data_root()` falls back to `dirs::data_dir()/entangle`
  (`config.rs:70-77`).
- Subcommands (`main.rs:49-78`): `serve` (default), `node`, `scan`, `group`, `peer`, `repeater`.
- Human gate: `run_group` (`main.rs:255`) returns exit code 2 with
  "This is a human-only command and requires an interactive terminal." unless both stdin and stdout are
  terminals, for `create`, `invite`, `join`, `leave`, `remove`, `rekey`, `admin` (`main.rs:262-277`).
  `group list` and `group members` are not gated. Unit test:
  `human_only_group_commands_refuse_non_interactive_use` (`main.rs:1514`).
- `group create` needs a saved identity first (`main.rs:283-285`), which only `serve`/`node` create today.
- Interactive input uses crossterm raw mode: `read_confirmation_key` (`peer.rs:100`) for `[y/N]` prompts,
  `start_cancel_key_listener` (`peer.rs:55`) for Esc / Ctrl+C during an invite.
- Invite output (`main.rs:768-897`): "Invite code for NAME: CODE" (`main.rs:827`), then a line ending in
  "add --via {ip}:{port}" (`main.rs:829-832`). The invite listener binds `0.0.0.0:0` (`main.rs:790`).
  Terminal messages: "Invite expired; {joined} of {total} joined." (`main.rs:883`), wrong code
  (`main.rs:885-889`), "{total} of {total} joined; invite closed." (`main.rs:882`).
- Join output: "That code was wrong; the invite is now closed. Ask for a new one." (`main.rs:1058`),
  "Joined {} ({}) via {}. {} members." (`main.rs:1105`), "No invite {nameplate} found on this network..."
  (`main.rs:999-1003`).
- The invite lifetime is a constant: `DEFAULT_TTL = 10 * 60 s` (`invite/protocol.rs:33`), returned by
  `InviteState::default_ttl()` (`invite/protocol.rs:117`). An expiry test cannot finish quickly today.

### Node behavior relevant to process tests

- `Particle::start` (`node.rs:218`) binds the link listener on `0.0.0.0:<link_port>` (`node.rs:251`). On
  `AddrInUse` it silently falls back to an ephemeral port (`node.rs:252-264`) and reports
  `link_port_fallback: true` in `find_entangled_particles` `self` (`node.rs:1238`).
- Static peers are dialed only when the node is in at least one group (`dial_static_peers`,
  `node.rs:1172-1176`).
- The node polls the group store every 2 s (`group_watch`, `node.rs:584-586`), so an update written to
  `<root>/groups` by another process is picked up while `serve` runs.
- Inbox: items persist under `<root>/<short id>/inbox/<sync_id>.json` (`node.rs:243-247`,
  `inbox::persist`, `crates/entangle/src/inbox.rs:47`) and reload at start (`inbox::load`, `inbox.rs:73`).
  `observe_entangled_states` with `collapse: true` removes items and their metadata files
  (`node.rs:1347-1388`).
- Push notification: today `notifications/message` with `level: "info"`, `logger: "entangle"`
  (`crates/entangle-mcp/src/lib.rs:103-104`); the payload carries `"event": "state_sync_received"`
  (`node.rs:2405`). M02 keeps this shape.
- `find_entangled_particles` maps internal `PeerState::Entangled` to `"linked"` (`field.rs:207-210`).
- Group sends return `{"group", "delivered": <count>, "failed": <count>, "results": [...]}`
  (`node.rs:1807-1812`); observed items carry `sha256` and `path` (`node.rs:1371-1373`).

### CI and release

- `.github/workflows/ci.yml`: `check` (fmt, clippy, test on ubuntu, lines 9-19) and `build` (build + test on
  windows and macos, lines 21-32), `docker` (lines 34-38). No feature flags are passed anywhere.
- `.github/workflows/release.yml:62`: `cargo build --release --locked -p entangle --target <target>`, no
  features, for windows x64, macOS arm64 and x64, Linux x64 and arm64.

### rmcp client API (verified in `rmcp-3.13.0` source under `~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/`)

- Feature `transport-child-process` = `client` + `transport-async-rw` + `tokio/process` + `process-wrap`
  (`rmcp-3.13.0/Cargo.toml`, `[features]`).
- `rmcp::transport::TokioChildProcess` (`src/transport.rs:120-125`, `src/transport/child_process.rs:39`):
  `TokioChildProcess::new(cmd)` (`child_process.rs:83`) and `TokioChildProcess::builder(cmd)`
  (`child_process.rs:89`) returning `TokioChildProcessBuilder` with `.stdin()`, `.stdout()`, `.stderr()`,
  `.max_line_length()`, `.spawn() -> (TokioChildProcess, Option<ChildStderr>)` (`child_process.rs:143-209`).
  The builder's default stderr is `Stdio::inherit()` (`child_process.rs:157`). `id()` (`child_process.rs:94`),
  `graceful_shutdown()` (`child_process.rs:104`: close transport, wait, SIGTERM on Unix, then kill).
  `Drop` kills the child (`ChildWithCleanup`, `child_process.rs:48-59`); the wait on drop is 3 s
  (`MAX_WAIT_ON_DROP_SECS`, `child_process.rs:13`). `tokio::process::Command` converts into `CommandWrap`
  (`process-wrap-11.1.0/src/generic_wrap.rs:320`); `ConfigureCommandExt::configure` (`child_process.rs:231`).
- Starting a client: `ServiceExt::serve(self, transport)` (`src/service.rs:400-425`); `()` implements
  `ClientHandler` (`src/handler/client.rs:327`), as in the crate's own test
  `tests/test_with_js.rs:48-53`. `RunningService` derefs to `Peer<RoleClient>` (`src/service.rs:1357-1362`).
- `Peer::call_tool(CallToolRequestParams)` (`src/service/client.rs:1876`) and `list_all_tools()`
  (`src/service/client.rs:2246`). `CallToolRequestParams` is `#[non_exhaustive]`; build it with
  `CallToolRequestParams::new(name).with_arguments(map)` (`src/model.rs:4525-4575`).
- Notifications reach a custom `ClientHandler` through `on_logging_message(LoggingMessageNotificationParam,
  NotificationContext<RoleClient>)` (`src/handler/client.rs:221`; param type `src/model.rs:2902`) and
  `on_progress` (`src/handler/client.rs:214`; `src/model.rs:1855`). Trait at `src/handler/client.rs:316`.
- `ClientHandler`, `ServiceExt`, `RoleClient` are re-exported from the crate root only with feature `client`
  (`src/lib.rs:11-27`).

### PTY crates (checked with `cargo info` on 2026-12-11)

- `portable-pty` 0.9.0, MIT, from the wezterm repository. Windows backend is ConPTY
  (`portable-pty-0.9.0/src/win/conpty.rs`, `psuedocon.rs`); Unix uses `nix` 0.28 and `libc`. No C toolchain
  dependency (`portable-pty-0.9.0/Cargo.toml` dependency list: anyhow, downcast-rs, filedescriptor, libc,
  log, nix, serial2, shell-words; Windows: bitflags, lazy_static, shared_library, winapi, winreg). API:
  `native_pty_system()` (`src/lib.rs:400`), `PtySystem::openpty(PtySize)` (`src/lib.rs:267`), `PtyPair {
  slave, master }` (`src/lib.rs:253-258`), `SlavePty::spawn_command(CommandBuilder)` (`src/lib.rs:165`),
  `MasterPty::try_clone_reader` / `take_writer` (`src/lib.rs:97-102`), `Child::wait/try_wait/kill`
  (`src/lib.rs:135-152`), `CommandBuilder::new/arg/args/env/env_clear/cwd` (`src/cmdbuilder.rs:215-342`).
- `expectrl` 0.9.0 (latest; `cargo info expectrl` without a version resolved 0.5.2), MIT. Windows support
  through the `conpty` crate (0.7.0, MIT). Provides `expect`-style matching on top.
- `rexpect` 0.7.2 (MIT OR Apache-2.0, MSRV 1.85): Unix only, rejected.

## Scope

1. Cargo feature `lab` on the `entangle` crate (recommended packaging; see Design for the alternative).
2. `entangle lab provision` and `entangle lab update` subcommands, compiled only with `--features lab`.
3. A `lab` marker in `meta.json` and a refusal to load marked groups in every build that is not explicitly in
   lab mode.
4. A lab-only invite TTL override so the expiry path is testable.
5. A general `--bind-ip` option so every test listener (link and invite) can bind `127.0.0.1`.
6. PTY test target `pty` in `crates/entangle/tests/pty/`.
7. T1 harness test target `e2e` in `crates/entangle/tests/e2e/` with eight scenarios and golden transcripts.
8. CI: a lint/test job with `--features lab`, an `e2e` job on three operating systems, and a release-binary
   assertion that the `lab` subcommand is absent.

## Non-goals

- Repeater enrollment in fixtures. [M06](M06-container-network-lab.md) extends `lab provision` with
  `--repeater-root` and `--repeater-url`.
- Containers, network impairment, Windows Sandbox, real machines (M06, M07, M08).
- Any change to wire bytes, key derivation, signatures or membership rules.
- Bypassing the TTY gate. The PTY tests satisfy it with a real pseudo terminal; `lab` commands are separate
  commands that only touch lab fixtures.
- Replacing the in-process tests in `node.rs`. They stay as T0; T1 adds process boundaries, real stdio and
  real restarts.

## Design

### Packaging: cargo feature `lab` vs separate crate `entangle-lab`

| | A: feature `lab` on `entangle` | B: new binary crate `entangle-lab` |
|---|---|---|
| Code access | Lab code lives in `crates/entangle/src/lab.rs` and calls `groups`, `identity` directly | Needs `crates/entangle/src/lib.rs` exposing `groups`, `identity`, `private_fs`, `invite`; every `mod` in `main.rs:3-13` moves |
| Release binary | Same source, feature off; CI asserts `lab` is absent | Physically separate binary; release workflow unchanged |
| Expiry test hook | `cfg(feature = "lab")` in `InviteState::default_ttl` | Still needs a hook inside the `entangle` binary, so B cannot avoid a feature or env switch there |
| Test binary path | Integration tests get `CARGO_BIN_EXE_entangle` built with the same features | Tests need two binaries; `entangle-lab` cannot be an integration test of `entangle` |
| Churn | Small | Large refactor of the binary crate |

DECISION NEEDED: packaging of lab tooling. Recommended default: **A, cargo feature `lab`**. B only wins on
"release binary contains no lab code at all", and A gets the same guarantee from the feature being off plus
the CI assertion. Feature unification cannot leak `lab` into a release: no crate can depend on the binary-only
`entangle` crate, and `release.yml:62` builds `-p entangle` without features.

The rest of this spec assumes A.

### The `lab` marker and the refusal

- `GroupMeta` gains `#[serde(default, skip_serializing_if = "std::ops::Not::not")] pub lab: bool`.
  `skip_serializing_if` keeps every non-lab `meta.json` byte-identical to today. Not on the wire
  (`GroupMeta` is never sent; `invite/protocol.rs:797-806` constructs it locally with `lab: false`).
- `groups::lab_fixtures_allowed() -> bool`: always `false` without the feature; with the feature it returns
  the value of a `static LAB_FIXTURES: AtomicBool`, set by `groups::allow_lab_fixtures()`.
- `main::run` (lab builds only) calls `groups::allow_lab_fixtures()` when the command is `Command::Lab` or
  when the environment variable `ENTANGLE_LAB` equals `1`.
- Check location: `read_group` in `groups.rs`, directly after `validate_meta(&meta, &meta_path)?`
  (`groups.rs:1104`): `if meta.lab && !lab_fixtures_allowed() { return Err(GroupError::LabFixture { name:
  meta.name, path: path.to_owned() }); }`. `read_group` is the single reader used by `list`, `find`,
  `write_group`, `add_member`, `issue_update`, `apply_updates`, so nothing can read or modify a lab group
  without passing the check. Because `read_groups_unlocked` propagates errors, `Particle::start`
  (`groups::list` at `node.rs:227`) fails and `serve` exits non-zero on a data root that contains a lab fixture.
- New variant, exact text:
  ```rust
  #[error("group {name} at {path} is a lab fixture created by `entangle lab provision`; this Entangle build does not load lab fixtures (lab builds load them only with ENTANGLE_LAB=1). Delete that directory or use a separate data directory.")]
  LabFixture { name: String, path: PathBuf },
  ```

### `entangle lab provision`

```
entangle lab provision --nodes N --out DIR [--group NAME[,NAME...]] [--base-port P] [--name-prefix PREFIX]
```

- `--nodes` 1..=20. `--group` optional; with no group the command only creates identities (the PTY tests
  use that, because `group create` needs a saved identity). At most `MAX_GROUPS` (8, `groups.rs:19`) names,
  each checked with `groups::validate_name` (`groups.rs:180`).
- `--base-port` default `47400`; node `i` (1-based) gets link port `P + i - 1`. 47400 to 47999 sits below the
  IANA dynamic range (49152+) where Windows and Hyper-V reserve port blocks.
- `--name-prefix` default `lab-node-`; node names `lab-node-1` .. `lab-node-N`.
- Refusals (exit code 1, message on stderr):
  - `DIR` exists and is not empty: "refusing to provision into non-empty directory {DIR}".
  - `DIR` (canonicalized) equals or is inside the default data root `Options { data_dir: None, .. }
    .data_root()` or the value of `ENTANGLE_DATA_DIR`: "refusing to provision inside a real Entangle data
    directory ({path})".
- Steps, using the same functions as the human flow:
  1. For each node: `root = DIR/node-<i>`; `identity::claim(&root)`, copy `(id, static_private)`, drop the
     identity (as `saved_identity`, `node.rs:3017`).
  2. For each group name, admin is node 1. Build the admin `Member` exactly as `main.rs:288-295` does and call
     `groups::create(&root_1, name, member)` (`groups.rs:205`).
  3. For each node `j > 1`: build `Member { added_by: <node 1 id>, .. }` and call
     `groups::add_member(&root_1, &group.id, member)` (the inviter half, `invite/protocol.rs:421`).
  4. Call new `groups::set_lab(&root_1, &group.id)` (feature `lab` only; same lock-read-modify-write shape as
     `set_leaving`, `groups.rs:451-461`) to set `meta.lab = true`.
  5. Read the admin's group back with `groups::find`, and for each node `j > 1` call
     `groups::insert_group(&root_j, group.clone())` (the joiner half, `invite/protocol.rs:855`).
  6. Write `DIR/lab.json` (format below) with `private_fs::atomic_write` (`private_fs.rs:94`).
- No key material is generated outside `groups::create`, no update is forged, every signature check stays.

`lab.json` (schema version 1):

```json
{
  "schema_version": 1,
  "created_at": "2026-12-11T00:00:00Z",
  "entangle_version": "0.7.1",
  "nodes": [
    {
      "index": 1,
      "name": "lab-node-1",
      "data_dir": "<absolute DIR>/node-1",
      "particle_id": "<32 hex>",
      "link_port": 47400,
      "peers": ["127.0.0.1:47401", "127.0.0.1:47402"],
      "env": { "ENTANGLE_LAB": "1" }
    }
  ],
  "groups": [ { "name": "lab-a", "id": "<8 hex>", "admin": "lab-node-1" } ]
}
```

`peers` is the full mesh of the other nodes. The harness launches node `i` as:

```
entangle --data-dir <data_dir> --name <name> --link-port <link_port> --bind-ip 127.0.0.1 --no-mdns --peer <peers joined by ','> serve
```

with `ENTANGLE_LAB=1` and `ENTANGLE_LOG_LEVEL=debug` in the environment.

### `entangle lab update`

```
entangle lab update --data-dir DIR --group NAME (--rekey | --remove PARTICLE_ID_OR_NAME)
```

Lab-only stand-in for `group rekey` / `group remove` so T1 scenarios do not need a PTY. Finds the group with
`groups::find`, refuses unless `group.meta.lab` ("group {name} is not a lab fixture; `entangle lab update` only
changes groups created by `entangle lab provision`"), resolves the member the way `resolve_group_member`
does (`main.rs:648-663`), writes the pending status with the same `write_update_status` (`main.rs:664`), and
calls `groups::issue_update` with the saved key from `identity::read_saved`. It does not wait for delivery;
the harness observes it. It works while the node runs because the group store has its own file lock
(`groups.rs:939`) and the node reloads every 2 s (`node.rs:586`).

### Invite TTL override (lab builds only)

`InviteState::default_ttl()` (`invite/protocol.rs:117`) becomes:

```rust
pub fn default_ttl() -> Duration {
    #[cfg(feature = "lab")]
    if let Some(secs) = std::env::var("ENTANGLE_LAB_INVITE_TTL_SECS").ok().and_then(|v| v.parse::<u64>().ok()) {
        return Duration::from_secs(secs.clamp(1, DEFAULT_TTL.as_secs()));
    }
    DEFAULT_TTL
}
```

### `--bind-ip`

New global option in `Options` (`config.rs`): `--bind-ip <IP>`, env `ENTANGLE_BIND_IP`, type
`std::net::IpAddr`, default `0.0.0.0`, help "Local address for the TCP link and invite listeners". Used at
`node.rs:251`, at the fallback bind `node.rs:258`, and for the invite listener at `main.rs:790`. Not lab-gated:
narrowing the bind address is never less safe, and AGENTS.md requires tests to bind `127.0.0.1` only. When
`bind_ip` is loopback, the invite hint line prints `--via 127.0.0.1:<port>` instead of `local_ipv4()`.

### PTY test target

- Location `crates/entangle/tests/pty/main.rs` with `#![cfg(feature = "lab")]` (needs `lab provision` for
  identities and the TTL override). Helper module `crates/entangle/tests/pty/term.rs`.
- Dev-dependency `portable-pty = "=0.9.0"`. Recommended over expectrl because it is the wezterm PTY layer
  with one maintained ConPTY backend; matching is a 60-line helper we own. DECISION NEEDED: `portable-pty`
  (recommended) or `expectrl = "=0.9.0"`.
- `term.rs` exposes `struct Term` with `spawn(args: &[&str], env: &[(&str, &str)]) -> Term` (80x24 PTY,
  `CommandBuilder::new(env!("CARGO_BIN_EXE_entangle"))`, `env_clear()` then only `PATH`, `SystemRoot` on
  Windows, `TEMP`/`TMP`, plus the given variables, so no real `ENTANGLE_*` variable leaks in),
  `expect(&mut self, needle: &str, timeout: Duration) -> String` (reader thread feeding a channel, buffer
  normalized by stripping ANSI CSI/OSC sequences and `\r`), `send(&mut self, bytes: &[u8])`,
  `wait(&mut self, timeout) -> u32` (exit code; kills on timeout and panics with the captured screen).
- Every PTY child runs with `--data-dir <temp>`, `--no-mdns` and `--bind-ip 127.0.0.1`.

### T1 harness

- Location: integration test target `e2e`, `crates/entangle/tests/e2e/main.rs` with `#![cfg(feature = "lab")]`.
  Modules: `harness/mod.rs`, `harness/launcher.rs`, `harness/node.rs`, `harness/transcript.rs`,
  `scenarios/*.rs`, golden files `golden/<scenario>.jsonl`.
- Run: `cargo test -p entangle --features lab --test e2e -- --test-threads=1`. The binary under test is
  `env!("CARGO_BIN_EXE_entangle")`, built by cargo with the same features.
- Dev-dependencies: `rmcp = { version = "=3.13.0", default-features = false, features = ["client",
  "transport-child-process"] }`, `tokio` (workspace, `full`), `serde_json`, `sha2`, `hex`, `anyhow`,
  `tempfile`.
- `harness/launcher.rs`:
  ```rust
  pub trait Launcher: Send + Sync {
      fn name(&self) -> &'static str;
      fn command(&self, node: &LabNode, args: &[&str]) -> tokio::process::Command;
  }
  pub struct LocalLauncher { pub bin: PathBuf }
  ```
  `LocalLauncher::command` returns `Command::new(&self.bin)` with the node's flags (above), `args` appended,
  `env_clear()` plus `PATH`, `SystemRoot` (Windows), `TEMP`/`TMP`, `ENTANGLE_LAB=1`,
  `ENTANGLE_LOG_LEVEL=debug`. The launcher is chosen by env `ENTANGLE_E2E_LAUNCHER` (`local` default; M06
  adds `docker`). `LabNode` / `LabManifest` are serde types for `lab.json`.
- `harness/node.rs`: `E2eNode::start(launcher: &dyn Launcher, node: &LabNode) -> anyhow::Result<E2eNode>`:
  1. `TokioChildProcess::builder(cmd).stderr(Stdio::piped()).spawn()`; a task copies stderr to
     `<data_dir>/../node-<i>.stderr.log`.
  2. `Recorder` (implements `ClientHandler`; `on_logging_message` pushes `params.data` into an
     `Arc<Mutex<Vec<Value>>>` and the transcript) `.serve(transport)` with a 15 s timeout.
  3. Calls `find_entangled_particles {}` and asserts `self.identity == "persistent"`,
     `self.link_port == node.link_port`, `self.link_port_fallback == false`; otherwise fails with "port
     {p} taken; set ENTANGLE_E2E_BASE_PORT".
  Methods: `call(&self, tool, args: Value) -> anyhow::Result<Value>` (parses the text content as JSON,
  records request and response), `wait_linked(&self, peer: &E2eNode, timeout)` (polls
  `find_entangled_particles` every 100 ms for `state == "linked"`), `wait_notification(&self, event,
  timeout)`, `group_epoch(&self, group) -> u32` (runs the non-gated `entangle group list --json` through the
  launcher, reads `epoch`), `stop(self)` (`graceful_shutdown`, then waits for exit so Windows releases file
  handles before the temp dir is dropped), `restart(self) -> E2eNode`.
- Ports: each scenario has a fixed index `k`; its block is `base + 16 * k`, base from
  `ENTANGLE_E2E_BASE_PORT` (default 47400), passed to `lab provision --base-port`. Before provisioning, the
  harness binds every port of the block on `127.0.0.1` and releases it; if one is taken it fails with the
  message above instead of retrying silently. No two scenarios share a block, so `--test-threads` above 1 is
  safe, but CI uses 1 for readable logs.
- Timeouts: per call 30 s; link 15 s; group update propagation 20 s (the node polls every 2 s and redials);
  whole scenario 120 s via `tokio::time::timeout`. On any failure the harness prints the last 200 lines of
  every node's stderr log and the transcript so far.
- Golden transcripts (`harness/transcript.rs`): one JSON object per line: `{"node":"lab-node-1","dir":
  "call|result|notify","tool":"...","body":{...}}`. Before comparing, `normalize(Value)` replaces 32-hex
  particle IDs with `<pid:lab-node-N>` (mapped through `lab.json`), sync IDs with `<sync:n>` in order of
  first appearance, RFC 3339 timestamps with `<time>`, group IDs with `<gid:NAME>`, absolute temp paths with
  `<dir>`, ports with `<port:N>`, `elapsed_ms` values with `<ms>`, and drops `version`. Arrays from
  `find_entangled_particles` are sorted by name. A mismatch fails with a unified diff;
  `ENTANGLE_E2E_BLESS=1` rewrites the golden file instead. Golden files are reviewed like code.

### Windows specifics

- No firewall prompt: all listeners bind `127.0.0.1` (`--bind-ip`), and Windows Defender Firewall does not
  filter loopback.
- `graceful_shutdown` has no SIGTERM on Windows (`child_process.rs:104` doc): closing stdin must end `serve`.
  `main.rs:236-241` exits when `server.serve` returns, so EOF on stdin is the shutdown signal on every OS.
- Temp directories: `tempfile::TempDir` drop fails on Windows if a child still holds files; `E2eNode::stop`
  waits for the exit status before the scenario returns.
- macOS: use canonicalized temp paths (same reason as `canonical_temp_root`, `node.rs:2997`).

## Implementation steps

1. `crates/entangle/Cargo.toml`: add `[features] lab = []`. Add `--bind-ip` (`bind_ip: IpAddr`, env
   `ENTANGLE_BIND_IP`, default `0.0.0.0`) to `Options` in `config.rs`; update the test helper `options()` in
   `config.rs:102` and `node.rs:2950` (set `127.0.0.1`), and `main.rs:1159`. Use it at `node.rs:251`,
   `node.rs:258`, `main.rs:790`, and in the hint at `main.rs:829-832`. Document the flag in
   `docs/SETUP.md` (Troubleshooting) and `docs/ARCHITECTURE.md` if it lists flags. Commit
   `feat: add --bind-ip for link and invite listeners`.
2. `groups.rs`: add `GroupMeta.lab` (serde default, skip when false), `GroupError::LabFixture`,
   `lab_fixtures_allowed()`, `allow_lab_fixtures()` (feature-gated static), the check in `read_group`, and
   `set_lab` (feature-gated). Add `lab: false` to every `GroupMeta` literal: `groups.rs:251`, `groups.rs:1031`,
   the `group_meta` test helper (`groups.rs:1502`), `main.rs:1351`, `main.rs:1438`, `node.rs:3046`,
   `node.rs:3074`, `invite/protocol.rs:797`, `1065`, `1576`, `1833`, `1858` (run `rg -n "GroupMeta \{"` to
   catch the rest). Commit `feat: mark and refuse lab group fixtures`.
3. `crates/entangle/src/lab.rs` (`#[cfg(feature = "lab")]`, declared in `main.rs` with the same cfg):
   `LabCommand { Provision {..}, Update {..} }` (clap), `provision(args) -> anyhow::Result<()>`,
   `update(args) -> anyhow::Result<()>`, serde types `LabManifest`, `LabNodeEntry`, `LabGroupEntry`.
   `main.rs`: `#[cfg(feature = "lab")] Lab { #[command(subcommand)] command: lab::LabCommand }` in `Command`,
   dispatch in `run`, and the `allow_lab_fixtures()` call for `Command::Lab` or `ENTANGLE_LAB=1`. Make the
   version string say lab: `#[cfg_attr(feature = "lab", command(version = concat!(env!("CARGO_PKG_VERSION"), " (lab build)")))]`.
   Commit `feat: add lab provision and lab update behind the lab feature`.
4. `invite/protocol.rs:117`: TTL override as designed. Commit `test: lab-only invite TTL override`.
5. `crates/entangle/tests/pty/{main.rs,term.rs}` and dev-dependency `portable-pty = "=0.9.0"`. Commit
   `test: PTY tests for human group commands`.
6. `crates/entangle/tests/e2e/harness/*` and dev-dependency `rmcp` (client features). Commit
   `test: process-level MCP harness`.
7. `crates/entangle/tests/e2e/scenarios/*.rs` plus blessed `golden/*.jsonl` (bless locally on Linux, then
   confirm Windows and macOS match in CI). Commit `test: T1 end-to-end scenarios`.
8. CI (`.github/workflows/ci.yml`): in job `check` add `cargo clippy -p entangle --all-targets --features lab
   -- -D warnings`. New job `e2e` (matrix `ubuntu-latest`, `windows-latest`, `macos-latest`, `fail-fast:
   false`, `timeout-minutes: 30`): checkout, toolchain, rust-cache, `cargo test -p entangle --features lab
   --test pty --test e2e -- --test-threads=1`, and on failure upload `target/e2e-logs/**` (the harness copies
   stderr logs there) with `actions/upload-artifact@v4`. New job `no-lab-in-release` (ubuntu): `cargo build
   --release -p entangle`, then run `scripts/ci/assert-no-lab.sh target/release/entangle` (new file; the
   repository has no `scripts/` directory yet).
9. `release.yml`: after "Build release binary" add step "Assert lab tooling is absent", with the same
   step-level `env:` block as the packaging steps (`TARGET: ${{ matrix.target }}`, `BINARY:
   ${{ matrix.binary }}`; these are not job-level variables): on Unix `bash
   scripts/ci/assert-no-lab.sh target/$TARGET/release/$BINARY`; on Windows `pwsh -File
   scripts/ci/assert-no-lab.ps1 -Binary target/$env:TARGET/release/$env:BINARY` (new `.ps1` file). Both scripts run
   `<binary> lab --help`, require exit code 2 and stderr containing `unrecognized subcommand 'lab'`, and
   require `<binary> --version` not to contain `lab build`. The `.ps1` script contains no em dash characters.
   Commit `ci: e2e job and no-lab release assertion`.
10. Docs: `docs/ARCHITECTURE.md` gets a short "Testing tiers" paragraph naming T0 and T1 and the two
    commands; `AGENTS.md` build section gets the e2e command (owner-maintained file: propose the line in the
    pull request description if the owner prefers). Commit `docs: lab fixtures and T1 harness`.

## Tests

T0 (unit, in `crates/entangle/src`):

| Test | File | Asserts |
|---|---|---|
| `lab_flag_is_omitted_from_meta_json_when_false` | `groups.rs` | `create` then raw `meta.json` has no `lab` key |
| `lab_fixture_is_refused_unless_allowed` | `groups.rs` (feature `lab`) | group with `lab: true`: `list` returns `LabFixture` before `allow_lab_fixtures()`, succeeds after |
| `release_build_refuses_lab_fixture` | `groups.rs` (`#[cfg(not(feature = "lab"))]`) | hand-written `meta.json` with `"lab": true` makes `list` return `LabFixture` whose message contains `lab fixture` |
| `provision_builds_three_nodes_sharing_two_groups` | `lab.rs` | 3 data dirs; each `groups::list` has `lab-a`, `lab-b` with identical `id`, `key`, `members` (3), `admin` = node 1, `lab: true`; `lab.json` ports 47400..47402 |
| `provision_refuses_non_empty_out_dir` | `lab.rs` | error text `refusing to provision into non-empty directory` |
| `provision_refuses_real_data_root` | `lab.rs` | `--out` equal to `ENTANGLE_DATA_DIR` value is refused |
| `lab_update_refuses_non_lab_group` | `lab.rs` | group from `groups::create` (no lab flag) gives `is not a lab fixture` |
| `lab_update_rekey_increments_epoch_with_valid_signature` | `lab.rs` | epoch 1; `apply_updates` on node 2 with the admin's `updates` succeeds |
| `bind_ip_defaults_to_unspecified` | `config.rs` | parsed default is `0.0.0.0`; `--bind-ip 127.0.0.1` parses |

PTY (`crates/entangle/tests/pty/main.rs`, real binary in a pseudo terminal):

| Test | Asserts |
|---|---|
| `pty_group_create_succeeds_and_reports_admin` | `group create lab-x` prints `Created group lab-x (` and `You are its admin.`, exit 0; then `group list --json` (piped) shows role `admin` |
| `piped_group_create_is_refused` | same command with piped stdio exits 2 and prints `human-only command` (real process version of `main.rs:1514`) |
| `pty_join_with_wrong_code_closes_the_invite` | inviter `group invite lab-x`; code and port parsed from output; joiner gets the code with its last two words swapped and `--via 127.0.0.1:<port>`; joiner prints `That code was wrong; the invite is now closed. Ask for a new one.` exit 1; inviter prints `A device entered a wrong code; invite closed (0 of 1 joined).`; joiner has no group |
| `pty_join_success_installs_the_group_on_both_sides` | joiner prints `Joined lab-x (` and `2 members.`; inviter prints `joined (1/1).` and `1 of 1 joined; invite closed.`; both `group members lab-x --json` list 2 members |
| `pty_invite_expiry_reports_expired` | `ENTANGLE_LAB_INVITE_TTL_SECS=3`: inviter prints `Invite expired; 0 of 1 joined.` within 15 s, exit 0; a later join with `--via` prints `No invite` and exits 1 |
| `pty_invite_cancel_with_escape` | sends `\x1b`; inviter prints `Cancelled; 0 of 1 joined.` |
| `pty_remove_declined_keeps_member` | after a successful join, `group remove lab-x <joiner name>` answered `n` prints `Cancelled; still in lab-x.`; epoch unchanged |

T1 (`crates/entangle/tests/e2e/scenarios/`, each with `golden/<name>.jsonl`):

| Scenario (index) | Setup | Asserts |
|---|---|---|
| `link_two_nodes` (0) | 2 nodes, group `lab-a` | each sees the other `state: "linked"`, `groups` contains `lab-a` |
| `json_sync_delivers_and_pushes` (1) | 2 nodes | `sync_entangled_state {particle_id, state:{n:1}}` returns `delivered: true`; receiver gets a notification with `event: "state_sync_received"`; `observe` returns the state with `trust: "untrusted"`, `group: "lab-a"` |
| `file_sync_preserves_sha256` (2) | 2 nodes, 3 MiB deterministic file (`max_payload_mb` default 512) | sender `sha256` equals receiver item `sha256` equals SHA-256 of the file at item `path` |
| `group_fan_out_reaches_all_members` (3) | 3 nodes | send with `{"group":"lab-a"}` returns `delivered: 2, failed: 0`; both receivers observe it |
| `observe_collapse_removes_items` (4) | 2 nodes, 3 sends | `observe {collapse:true}` returns 3 and `remaining: 0`; next observe returns 0; no `*.json` left in the receiver's inbox dir |
| `restart_keeps_persisted_inbox` (5) | 2 nodes | send, `stop` receiver, `restart`; `observe` returns the item with the same normalized sync ID; identity still `persistent` |
| `removal_and_rekey_propagate` (6) | 3 nodes | `lab update --remove lab-node-3` on node 1: within 20 s nodes 1 and 2 report epoch 1; 1 to 2 send succeeds; 3 to 1 send returns an error; then `lab update --rekey`: epoch 2 on nodes 1 and 2, send still succeeds |
| `offline_member_catches_up` (7) | 3 nodes, node 2 not started | `lab update --rekey` on node 1 while node 2 is down; wait until node 3 reports epoch 1; stop node 1; start node 2 (its static peer list still names node 1, which is down); node 2 reaches epoch 1 through node 3 and a 2 to 3 send succeeds (process version of `node.rs:3575`) |

## Acceptance

- `cargo test --workspace` passes with the same count as before plus the new non-feature tests (the `pty` and
  `e2e` targets compile to nothing without the feature).
- `cargo test -p entangle --features lab --test pty --test e2e -- --test-threads=1` passes on Windows, macOS
  and Linux (CI job `e2e` green on all three).
- `cargo clippy -p entangle --all-targets --features lab -- -D warnings` is clean.
- `cargo build --release -p entangle` then `target/release/entangle lab --help` exits 2 with
  `unrecognized subcommand 'lab'`; the CI job `no-lab-in-release` and the new release step do the same.
- `cargo run -p entangle --features lab -- lab provision --nodes 3 --group lab-a --out <tmp>/lab` creates
  `node-1..3` and `lab.json`; `target/release/entangle --data-dir <tmp>/lab/node-1 serve` (release build)
  exits non-zero with the `LabFixture` message.
- `ENTANGLE_E2E_BLESS=1` rewrites golden files and a second run without it passes with no diff.

## Risks and open questions

- DECISION NEEDED: packaging. Recommended default: cargo feature `lab` (A).
- DECISION NEEDED: PTY crate. Recommended default: `portable-pty = "=0.9.0"`.
- DECISION NEEDED: `--bind-ip` as a public option or hidden (`hide = true`). Recommended default: public; it is
  also useful to pin Entangle to one interface.
- crossterm raw-mode input under ConPTY: `read_confirmation_key` (`peer.rs:100`) reads console input records,
  which ConPTY synthesizes from the bytes written to the master. Expected to work [INFERENCE]; if
  `windows-latest` shows otherwise, the PTY target is marked `#[cfg_attr(windows, ignore)]` with a tracking
  issue, and M07 (Windows Sandbox) covers the Windows human path.
- `free_port`-style races do not apply (fixed blocks), but another process on the runner can hold a port in
  the block; the harness fails loudly instead of falling back, and `ENTANGLE_E2E_BASE_PORT` moves the range.
- Golden files can churn when tool output changes. Normalization must cover every volatile field; any new
  volatile field added by later milestones (M04 status, M09 progress) updates `normalize` in the same pull
  request.
- dev-dependencies are not optional, so `portable-pty` and the rmcp client compile for every
  `cargo test -p entangle`, adding build time without the feature. Acceptable; revisit if CI time grows.
- The lab marker is local only. A lab fixture node that runs a real `group invite` (lab build, `ENTANGLE_LAB=1`)
  hands out an unmarked copy (`invite/protocol.rs:797-806` sets `lab: false`). Only a lab build in lab mode can
  do that and only into a data directory the test chose; documented, not prevented.
