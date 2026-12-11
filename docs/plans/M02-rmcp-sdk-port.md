# M02: Port the MCP server to the official Rust SDK (rmcp 3.13.0)

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M01](M01-agent-rules-and-housekeeping.md) |
| Unblocks | [M03](M03-lab-fixtures-and-process-e2e.md), [M05](M05-per-machine-daemon.md), [M09](M09-transfer-progress.md), [M11](M11-receive-policy-and-approvals.md) |
| Size | M |
| Wire protocol change | No (MCP surface only; the peer link stays protocol 5) |
| Human touch points | Owner answers the DECISION NEEDED items below (defaults are usable as is) |

## Goal

Replace the hand-rolled JSON-RPC loop in `entangle-mcp` with the official Rust MCP SDK, `rmcp` pinned to
`=3.13.0`, without changing what agents see: same three tools, same argument names, limits and enums, same
output shapes, same server instructions, same `state_sync_received` push. The server must be written so that
[M05](M05-per-machine-daemon.md) can serve one session per IPC connection (named pipe or Unix socket) and,
optionally, Streamable HTTP, without touching tool code. `schemas/mcp-tools.json` becomes a generated
artifact checked by CI.

## Current state

All paths are relative to the repository root, at commit `a33763e`. rmcp paths are relative to
`~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/rmcp-3.13.0/` (and `rmcp-macros-3.13.0/`,
`schemars-1.2.3/`, `schemars_derive-1.2.3/` in the same directory).

### The entangle-mcp crate (356 lines, one file)

- Dependencies: `async-trait`, `serde_json`, `thiserror`, `tokio` (`io-util`, `sync`, `rt`, `macros`)
  (`crates/entangle-mcp/Cargo.toml:9-13`). No serde, no schemars.
- `pub const MCP_PROTOCOL_VERSION: &str = "2025-06-18";` (`crates/entangle-mcp/src/lib.rs:16`).
- `const TOOLS_JSON: &str = include_str!("../../../schemas/mcp-tools.json");` (`lib.rs:17`). The whole tool
  list, input and output schemas included, is hand-maintained in that file and served verbatim.
- Backend boundary, exactly:
  - `pub struct ToolError(pub String);` with `#[error("{0}")]` (`lib.rs:20-22`).
  - `#[async_trait] pub trait ToolBackend: Send + Sync { async fn call(&self, tool: &str, args: Value) -> Result<Value, ToolError>; }`
    (`lib.rs:24-29`). Tool dispatch is by string name; arguments are an untyped `serde_json::Value`.
  - `pub struct Server { backend: Arc<dyn ToolBackend>, notifications: mpsc::Receiver<Value>, log_level: Arc<Mutex<String>> }`
    (`lib.rs:31-36`), built by `Server::new(backend: Arc<dyn ToolBackend>, notifications: mpsc::Receiver<Value>) -> Self`
    (`lib.rs:40`).
  - `pub async fn serve<R, W>(self, reader: R, writer: W) -> Result<(), std::io::Error>` (`lib.rs:49`):
    newline-delimited JSON, one writer task fed by an `mpsc` channel of 128 (`lib.rs:54-63`), one spawned
    task per request (`lib.rs:83`), 2 s drain of the writer on EOF (`lib.rs:113`).
- Behavior of the hand-rolled loop:
  - Malformed JSON gets a `-32700` error with `"id": null` (`lib.rs:89-95`).
  - Every item from the notification channel is written as
    `{"method":"notifications/message","params":{"level":"info","logger":"entangle","data":<item>}}`
    (`lib.rs:98-108`), also before `initialize`.
  - `initialize` always answers `protocolVersion` `2025-06-18` whatever the client asked, `serverInfo`
    `{"name":"entangle","version":env!("CARGO_PKG_VERSION")}`, capabilities
    `{"tools":{"listChanged":false},"logging":{}}`, and the instructions text (`lib.rs:131-137`). The exact
    instructions string is on `lib.rs:136`.
  - `notifications/initialized` is ignored (`lib.rs:139`); every other notification, including
    `notifications/cancelled`, is dropped because `let id = id?;` returns early (`lib.rs:128`). There is no
    cancellation.
  - `ping` returns `{}` (`lib.rs:140`); `tools/list` returns `TOOLS_JSON["tools"]` (`lib.rs:141-150`).
  - `logging/setLevel` stores the level (`lib.rs:151-157`) but nothing reads it.
  - `tools/call` (`lib.rs:158-170`): success becomes `tool_result` (pretty-printed JSON text block,
    `structuredContent` = value, `isError: false`, `lib.rs:176-183`); a `ToolError` becomes
    `tool_error_result` (text = message, `structuredContent` = `{"error": message}`, `isError: true`,
    `lib.rs:185-191`). Unknown tools reach the backend and come back as a tool error
    (`crates/entangle/src/tools.rs:28`).
  - Unknown methods get `-32601` (`lib.rs:171`).
- Tests (`lib.rs:197-356`): a `Mock` backend (`lib.rs:203-216`), a raw-duplex `exchange` helper
  (`lib.rs:218`), `schema_tools_have_required_fields` (`lib.rs:232`, asserts no top-level
  `anyOf`/`oneOf`/`allOf`/`not`, the `human-only` and invite-code wording, the `seen`/`linked` enum, the
  `self.version`/`self.groups` fields, no `self.paired`), `handles_initialize_list_and_ping` (`lib.rs:299`),
  `errors_and_notifications_follow_json_rpc_rules` (`lib.rs:318`),
  `notification_has_no_response_and_tool_failures_are_tool_results` (`lib.rs:339`).

### The entangle side

- `ParticleTools { particle: Arc<Particle> }` implements `ToolBackend` by matching the tool name
  (`crates/entangle/src/tools.rs:10-31`):
  - `find_entangled_particles` calls `Particle::find_particles(&self, args: &Value) -> Value` (`crates/entangle/src/node.rs:1221`).
  - `sync_entangled_state` calls `Particle::sync_state(self: &Arc<Self>, args: Value) -> Result<Value, String>` (`node.rs:1499`).
  - `observe_entangled_states` calls `Particle::observe(&self, args: &Value) -> Value` (`node.rs:1287`).
- `entangle serve` (`crates/entangle/src/main.rs:232-242`): creates `mpsc::channel(64)`, passes the sender to
  `Particle::start(options, Some(notify_tx))` (`node.rs:218-221`), builds `entangle_mcp::Server`, and races
  `server.serve(tokio::io::stdin(), tokio::io::stdout())` against `ctrl_c`.
- Tracing goes to stderr with an `EnvFilter` from `--log-level` (`main.rs:158-163`). Stdout is MCP only
  (`docs/ARCHITECTURE.md:106-108`).
- The only push event is emitted after a received payload is persisted
  (`node.rs:2402-2414`): `{"event":"state_sync_received","sync_id","from_particle_id","from_name","kind","label","bytes"}`,
  sent with `notifications.send(..).await` (back-pressure, not `try_send`).
- Argument handling in the node is lenient and stays authoritative: `timeout_secs` is clamped to 5..=3600
  (`node.rs:1639-1643`), `limit` to 1..=100 (`node.rs:1288-1292`), `particle_ids` length is checked against
  `MAX_SEND_TARGETS = 32` (`node.rs:50`, `node.rs:1539-1543`), `state` counts as present even when it is
  JSON `null` (`args.get("state").is_some()`, `node.rs:1500`).
- The manifest advertises the three tool names as literals (`node.rs:275-279`).
- Node tests check real outputs against the output schemas in `schemas/mcp-tools.json`
  (`node.rs:3797-3798`, helper `assert_matches_schema` at `node.rs:2880`, which understands `type`, `enum`,
  `const`, `required`, `properties`, `items`; it does not resolve `$ref`).
- `AGENTS.md ("Working on a milestone", step 4)` tells contributors to update `schemas/mcp-tools.json` by hand (it is listed among the docs a
  change must update).

### Current tool schema (`schemas/mcp-tools.json`), every input field and constraint

`find_entangled_particles` (title "Find entangled particles"), `inputSchema` `additionalProperties: false`, no
`required`:

| Field | Type | Constraints | Default | Description (verbatim) |
|---|---|---|---|---|
| `context` | string | none | none | Only return particles whose project context ID equals this value. |
| `include_unentangled` | boolean | none | `false` | Also return discovered peers that are not yet linked (state `seen`). |

`sync_entangled_state` (title "Sync entangled state"), `additionalProperties: false`, no `required`:

| Field | Type | Constraints | Default | Description (verbatim) |
|---|---|---|---|---|
| `particle_id` | string | `minLength: 1` | none | One target particle ID (full ID or unambiguous prefix) from find_entangled_particles. |
| `particle_ids` | array of string | `minItems: 1`, `maxItems: 32`, items `minLength: 1` | none | Target particle IDs (full IDs or unambiguous prefixes). Duplicate targets are sent only once. |
| `group` | string | `minLength: 1` | none | Local group name or ID. Alone, send to all other members; with a particle target, pin the authenticating group. |
| `state` | any JSON (no `type`) | none | none | Arbitrary JSON value to deliver. Provide exactly one of `state` and `file_path`. |
| `file_path` | string | none | none | Path to a single regular file on this machine to deliver. Provide exactly one of `state` and `file_path`. |
| `label` | string | `maxLength: 200` | none | Short human-readable note describing the payload for the receiving agent. |
| `timeout_secs` | integer | `minimum: 5`, `maximum: 3600` | `120` | (none) |

`observe_entangled_states` (title "Observe entangled states"), `additionalProperties: false`, no `required`:

| Field | Type | Constraints | Default | Description (verbatim) |
|---|---|---|---|---|
| `group` | string | none | none | Only return items from this local group name or ID. |
| `since_sync_id` | string | none | none | Only return items received after this sync ID. |
| `collapse` | boolean | none | `false` | Remove returned items from the inbox (files stay on disk). |
| `limit` | integer | `minimum: 1`, `maximum: 100` | `20` | (none) |

Output schemas (unchanged by this milestone; listed so drift is visible in review):

- `find_entangled_particles`: `required: ["self","particles"]`. `self` requires `particle_id, name, version,
  protocol, link_port, context, tools, accepts, max_payload_bytes, groups, identity, link_port_fallback,
  repeater`, optional `warning`; enums `accepts[]` in `json|file`, `identity` in `persistent|ephemeral`;
  `repeater` requires `configured, connected, relay_only`. Each particle requires `particle_id, name,
  hostname, addrs, port, context, key_fingerprint, path, via_repeater, state, manifest, last_seen_secs,
  groups`; `path` is `["string","null"]` with enum `direct|repeater|null`; `state` enum `seen|linked`;
  `manifest` is `["object","null"]`.
- `sync_entangled_state`: `required: ["group","delivered"]`; `kind` enum `json|file`; `delivered` is
  `["boolean","integer"]`; `path` enum `direct|repeater`; `results[]` require `particle_id, name, ok`, with
  `route` enum `direct|repeater`.
- `observe_entangled_states`: `required: ["states","remaining"]`; each state requires all 14 fields; `trust`
  is `const: "untrusted"`; `kind` enum `json|file`.

### rmcp 3.13.0 facts this design relies on (verified in source)

- Package: `edition = "2024"`, `rust-version = "1.88"`, license Apache-2.0 (`Cargo.toml`). Heaviest new
  transitive MSRVs: `rmcp-macros 3.13.0` 1.88, `darling 0.24.1` 1.88, `sha2 0.11.3` 1.88, `jiff 1.1.1` 1.85,
  `tokio-util 0.7.20` 1.85, `schemars 1.2.3` 1.74. All are at or below the workspace `rust-version = "1.89"`
  (`Cargo.toml:16`). No MSRV change is needed.
- Features: `default = ["base64","chrono","macros","server"]`; `server = ["transport-async-rw","schemars",...]`;
  `transport-io = ["transport-async-rw","tokio/io-std","tokio/net"]`; `client`; `transport-child-process`;
  `transport-streamable-http-server` (`Cargo.toml` `[features]`).
- Transports: `rmcp::transport::stdio() -> (tokio::io::Stdin, tokio::io::Stdout)` (`src/transport/io.rs:20`,
  re-exported `src/transport.rs:130`); `stdio_pipes()` (`io.rs:43`). Any `(R, W)` pair of `AsyncRead` and
  `AsyncWrite` is a transport (`src/transport/async_rw.rs:27`), and so is any single duplex stream
  (`async_rw.rs:40`). Default maximum line is 16 MiB (`async_rw.rs:61`, `DEFAULT_MAX_LINE_LENGTH`).
  Unparsable lines are ignored without a reply (`async_rw.rs:767-778`).
- Streamable HTTP: `StreamableHttpService::new(service_factory: impl Fn() -> Result<S, std::io::Error> + Send + Sync + 'static, session_manager: Arc<M>, config: StreamableHttpServerConfig)`
  where `S: ServerHandler + Send + 'static` (`src/transport/streamable_http_server/tower.rs:1551-1572`);
  `StreamableHttpServerConfig::allowed_hosts` defaults to `localhost`, `127.0.0.1`, `::1` (`tower.rs:253`,
  `tower.rs:346`).
- Serving: `ServiceExt::serve(self, transport)` and `serve_with_ct(self, transport, ct: CancellationToken)`
  return a `RunningService` after the `initialize` handshake (`src/service.rs:418-446`);
  `RunningService::peer()` (`service.rs:1367`), `waiting()` (`service.rs:1390`), `Deref<Target = Peer<R>>`
  (`service.rs:1357`), `QuitReason { Cancelled, Closed, JoinError }` (`service.rs:1490`).
- Handshake: `ping` is answered before `initialize`; other notifications before the first request are
  dropped; after the `initialize` response requests are served without waiting for `notifications/initialized`
  (`src/service/server.rs:600-800`).
- Version negotiation: the server echoes the client's version if it is in `supported_protocol_versions()`
  and has an `initialize` handshake; otherwise it answers `get_info().protocol_version`
  (`src/service/server.rs:526-557`). Constants `ProtocolVersion::V_2025_06_18`, `V_2025_11_25`,
  `V_2026_07_28`, `LATEST = V_2026_07_28`, `NO_INITIALIZE = V_2026_07_28` (`src/model.rs:169-201`). Unknown
  strings deserialize to an owned version (`model.rs:283-298`). `supported_protocol_versions` defaults to
  every known version (`src/handler/server.rs:486`).
- Server info: `ServerConfig` (alias of `InitializeResult`, `model.rs:1400`) with `new(capabilities)`,
  `with_instructions`, `with_server_info`, `with_protocol_version` (`model.rs:1353-1382`);
  `Implementation::new(name, version)` (`model.rs:1768`). `InitializeResult::new` uses rmcp's own build env
  for `serverInfo`, so Entangle must set it explicitly.
- Tools: `#[tool_router]`, `#[tool(name, title, description, input_schema, output_schema, annotations, ...)]`
  (`rmcp-macros-3.13.0/src/tool.rs:63-82`), `#[tool_handler(router = ...)]` which fills `call_tool`,
  `list_tools`, `get_tool` and, only when absent, `get_info` (`rmcp-macros-3.13.0/src/tool_handler.rs:33-110`).
  The input schema is inferred from `Parameters<T>` through `schema_for_input::<T>()`
  (`src/handler/server/common.rs:97-109`), which uses `SchemaSettings::draft2020_12()`, keeps the root
  `$schema` and strips the root `title`/`description` (`common.rs:20-31`, `common.rs:74-93`). An explicit
  `output_schema = expr` (an `Arc<JsonObject>`) is applied with `Tool::with_raw_output_schema`
  (`src/model/tool.rs:210`). `ToolRouter::list_all` sorts tools by name (`src/handler/server/router/tool.rs:581-590`).
- Argument errors: `Parameters<T>` deserialization failure is turned into a tool result with
  `isError: true` and text `failed to deserialize parameters: ...` (`src/handler/server/tool.rs:242-245`,
  `router/tool.rs:144-156`). An unknown tool name is a JSON-RPC error `-32602` `tool not found`
  (`router/tool.rs:560-571`).
- Results: `CallToolResult::structured(value)` sets compact text, `structured_content`, `is_error: false`
  (`model.rs:4426-4434`); fields are public (`model.rs:4243-4258`); `ContentBlock::text`
  (`src/model/content.rs:280`).
- Request context: `RequestContext<RoleServer> { ct, id, meta, extensions, peer }` (`service.rs:1499-1507`) and
  it can be taken as a `#[tool]` argument (`common.rs:169`), as can a bare `CancellationToken`
  (`common.rs:178`), `Peer<RoleServer>` (`common.rs:220`) and `RequestMetaObject` (`common.rs:229`).
  `RequestMetaObject::get_progress_token()` (`src/model/meta.rs:439`).
- Cancellation: on `notifications/cancelled` the request's token is cancelled and its later response is
  dropped (`service.rs:2058-2066`, `service.rs:1849-1853`); the handler future is not aborted, so tools must
  watch `ct` themselves. Progress for a cancelled request is dropped by a per-request gate
  (`service.rs:661-678`, `service.rs:1890-1900`).
- Notifications: `Peer<RoleServer>::notify_logging_message(LoggingMessageNotificationParam)` and
  `notify_progress(ProgressNotificationParam)` (`src/service/server.rs:1004-1012`).
  `LoggingMessageNotificationParam::new(level, data).with_logger(..)` (`model.rs:2914-2927`). Logging is
  marked `#[deprecated]` (SEP-2577): the peer method (`service/server.rs:1006-1012`), the param type
  (`model.rs:2897-2902`) and `ServerCapabilities::logging` / `enable_logging` (`src/model/capabilities.rs:398-401`).
  `set_level` defaults to "method not found" (`handler/server.rs:509-515`).
- Client side for tests: `impl ClientHandler for ()` (`src/handler/client.rs:327`), overridable
  `on_progress`/`on_logging_message` (`handler/client.rs:214-226`), `Peer<RoleClient>::call_tool`,
  `list_all_tools` (`src/service/client.rs:1876`, `client.rs:2246`), `send_cancellable_request` returning a
  `RequestHandle` with a `progress_token` and `cancel()` (`service.rs:809-814`, `service.rs:933`,
  `service.rs:1137`). rmcp's own `tests/test_progress_subscriber.rs` shows the duplex pattern.
- schemars 1.2.3: plain `///` doc comments become `description` (a `title` only if the doc starts with `#`,
  `schemars-1.2.3/src/_private/rustdoc.rs:2-18`); `Option<T>` adds `"null"` to the type
  (`schemars-1.2.3/src/json_schema_impls/core.rs:8-25`); `u64` emits `"format": "uint64", "minimum": 0`
  (`json_schema_impls/primitives.rs:105-115`); `#[serde(default)]` inserts `default` unless
  `skip_serializing_if` says skip (`schemars_derive-1.2.3/src/schema_exprs.rs:772-801`);
  `#[serde(deny_unknown_fields)]` emits `additionalProperties: false`; field attributes
  `length(min, max)`, `range(min, max)`, `inner(...)`, container `transform = path` are supported
  (`schemars_derive-1.2.3/src/attr/validation.rs:162-215`, `attr/mod.rs:140`); `FnMut(&mut Schema)` is a
  `Transform` and `transform_subschemas` recurses (`schemars-1.2.3/src/transform.rs:134-144`).

## Scope

- Rewrite `crates/entangle-mcp` on rmcp 3.13.0: typed parameter structs, `#[tool]` methods, a
  `ServerHandler` type, a transport-agnostic `serve_session` entry point, push notifications, cancellation.
- Typed `ToolBackend` trait; adapt `crates/entangle/src/tools.rs` and `main.rs`.
- Hidden `entangle mcp-schema` subcommand that prints the tool list; regenerate `schemas/mcp-tools.json`
  from it; CI check that the committed file matches.
- Port all four existing `entangle-mcp` tests; add rmcp-client in-process tests per tool and a golden
  schema test.
- Docs: `docs/ARCHITECTURE.md`, `AGENTS.md ("Working on a milestone", step 4)`, `docs/SETUP.md` (only if wording about the protocol changes).

## Non-goals

- Serving over a named pipe, Unix socket or HTTP (that is [M05](M05-per-machine-daemon.md); this milestone
  only proves the API fits).
- Progress notifications (that is [M09](M09-transfer-progress.md)).
- Typed output structs. Outputs stay `serde_json::Value` built by `node.rs`, and output schemas stay
  hand-written (see Design).
- Changing tool names, argument names, limits, output shapes or the instructions text.
- Supporting MCP `2026-07-28` (stateless lifecycle, logging deprecated).
- Changing `Particle` method signatures (`find_particles`, `sync_state`, `observe`), called about 50 times
  in `node.rs` tests.

## Design

### Crate layout

`entangle-mcp` stays a separate crate. Reasons: it keeps the rmcp dependency and its macros out of the
networking crates, it keeps the "no networking knowledge" boundary of `lib.rs:1-4`, and M05 needs a reusable
`ServerHandler` that is independent of `main.rs`. New files:

```
crates/entangle-mcp/
  Cargo.toml
  output-schemas.json        hand-written outputSchema per tool (moved out of schemas/mcp-tools.json)
  src/lib.rs                 re-exports, ToolBackend, ToolError, serve_session, McpServeError, constants
  src/params.rs              FindParticlesParams, SyncStateParams, ObserveStatesParams, schema transform
  src/server.rs              EntangleServer (tool router, ServerHandler impl, result helpers)
  tests/tools.rs             rmcp-client in-process tests (duplex)
  tests/raw_protocol.rs      ported raw JSON-RPC tests
  tests/schema.rs            golden schema and wording tests
```

### Dependencies

Workspace `Cargo.toml` `[workspace.dependencies]`:

```toml
rmcp = { version = "=3.13.0", default-features = false }
tokio-util = "0.7"
```

`crates/entangle-mcp/Cargo.toml`:

```toml
[dependencies]
async-trait.workspace = true
rmcp = { workspace = true, features = ["server", "macros", "transport-io"] }
serde.workspace = true
serde_json.workspace = true
thiserror.workspace = true
tokio = { workspace = true, features = ["io-util", "sync", "rt", "macros", "time"] }
tokio-util.workspace = true
tracing.workspace = true

[dev-dependencies]
rmcp = { workspace = true, features = ["server", "macros", "transport-io", "client"] }
tokio = { workspace = true, features = ["io-util", "sync", "rt", "macros", "time", "rt-multi-thread", "test-util"] }
```

`default-features = false` drops `base64` and `chrono`, which Entangle does not use. schemars is used through
rmcp's re-export (`use rmcp::schemars;`, `src/lib.rs:41` of rmcp) so the two can never disagree on the major
version. `Cargo.lock` must be committed with the change (the Dockerfile builds with `--locked`).

### Public API of entangle-mcp after M02

```rust
pub use rmcp;                                  // so M05 can name transports without a second pin
pub use tokio_util::sync::CancellationToken;

pub const MCP_PROTOCOL_VERSION: &str = "2025-06-18";   // preferred/fallback version
pub const SERVER_INSTRUCTIONS: &str = "<verbatim text of lib.rs:136>";
pub const TOOL_NAMES: [&str; 3] = ["find_entangled_particles", "sync_entangled_state", "observe_entangled_states"];

#[derive(Debug, thiserror::Error)]
#[error("{0}")]
pub struct ToolError(pub String);

/// Per-call context handed to the backend. M09 adds a progress field.
#[non_exhaustive]
pub struct ToolCall { pub cancel: CancellationToken }

#[async_trait]
pub trait ToolBackend: Send + Sync + 'static {
    async fn find_particles(&self, params: FindParticlesParams) -> Result<Value, ToolError>;
    async fn sync_state(&self, params: SyncStateParams, call: ToolCall) -> Result<Value, ToolError>;
    async fn observe(&self, params: ObserveStatesParams) -> Result<Value, ToolError>;
}

#[derive(Clone)]
pub struct EntangleServer { backend: Arc<dyn ToolBackend>, tool_router: ToolRouter<Self> }
impl EntangleServer {
    pub fn new(backend: Arc<dyn ToolBackend>) -> Self;
    pub fn tool_list() -> Vec<rmcp::model::Tool>;          // Self::tool_router().list_all()
    pub fn tool_list_json() -> serde_json::Value;          // {"tools": [...]}
}

#[derive(Debug, thiserror::Error)]
pub enum McpServeError {
    #[error("MCP initialization failed: {0}")]
    Initialize(#[from] rmcp::service::ServerInitializeError),
    #[error("MCP session task failed: {0}")]
    Join(#[from] tokio::task::JoinError),
}

pub async fn serve_session<T, E, A>(
    server: EntangleServer,
    transport: T,
    notifications: tokio::sync::mpsc::Receiver<serde_json::Value>,
    ct: CancellationToken,
) -> Result<(), McpServeError>
where
    T: rmcp::transport::IntoTransport<rmcp::RoleServer, E, A>,
    E: std::error::Error + Send + Sync + 'static;
```

`ToolCall` is `#[non_exhaustive]` with a `pub(crate) fn new(cancel)` so M09 can add `progress` without
changing the trait signature. The `Mock` in tests and `ParticleTools` only read its fields.

### Parameter structs (`src/params.rs`)

All three derive `Debug, Clone, Default, serde::Serialize, serde::Deserialize, schemars::JsonSchema`, carry
`#[serde(deny_unknown_fields)]` (gives `additionalProperties: false`) and
`#[schemars(transform = strip_integer_format)]`. Descriptions are `#[schemars(description = "...")]` with the
verbatim strings from the tables above (no `///` doc comments on fields, so rustdoc text cannot leak into the
schema). Optional strings use this exact pattern so the schema says `"type": "string"` (not
`["string","null"]`), is not `required`, and has no `"default": null`:

```rust
#[serde(default, skip_serializing_if = "Option::is_none")]
#[schemars(with = "String", description = "...")]
pub context: Option<String>,
```

Field list:

- `FindParticlesParams { context: Option<String>, include_unentangled: bool }`;
  `include_unentangled` has `#[serde(default)]` (schemars then emits `"default": false`).
- `SyncStateParams`:
  - `particle_id: Option<String>` with `length(min = 1)`.
  - `particle_ids: Option<Vec<String>>` with `#[schemars(with = "Vec<String>", length(min = 1, max = 32), inner(length(min = 1)))]`.
    The `32` must be written as a literal and a unit test asserts it equals `MAX_SEND_TARGETS` indirectly
    through the golden file (node keeps its own check).
  - `group: Option<String>` with `length(min = 1)`.
  - `state: Option<serde_json::Value>` with
    `#[serde(default, skip_serializing_if = "Option::is_none", deserialize_with = "present")]` and
    `#[schemars(with = "serde_json::Value", description = "...")]`, where
    `fn present<'de, D: Deserializer<'de>>(d: D) -> Result<Option<Value>, D::Error> { Value::deserialize(d).map(Some) }`.
    This keeps today's rule that `"state": null` is a JSON null payload, not "absent" (`node.rs:1500`).
  - `file_path: Option<String>`, `label: Option<String>` with `length(max = 200)`.
  - `timeout_secs: u64` with `#[serde(default = "default_timeout_secs")]` (returns 120) and
    `range(min = 5, max = 3600)`.
- `ObserveStatesParams { group: Option<String>, since_sync_id: Option<String>, collapse: bool, limit: u64 }`;
  `collapse` `#[serde(default)]`; `limit` `#[serde(default = "default_limit")]` (returns 20) and
  `range(min = 1, max = 100)`.

`strip_integer_format(schema: &mut schemars::Schema)`: if the schema object has a `format` in
`["uint","uint8","uint16","uint32","uint64","int","int8","int16","int32","int64"]`, remove it, and if the
format started with `uint` and `minimum` equals `0`, remove `minimum` too; then call
`schemars::transform::transform_subschemas(&mut strip_integer_format, schema)`. Explicit `range(min = 5)` has
already replaced `minimum: 0` with `5`, so explicit limits survive.

Resulting `inputSchema` is the current one plus a root `"$schema": "https://json-schema.org/draft/2020-12/schema"`
added by rmcp (`common.rs:20-31`). That key is the only accepted difference; the parity check in Acceptance
removes it before comparing.

Validation stays in `node.rs` (clamping, "exactly one of", prefix resolution). The schema limits are
advisory, exactly as today; serde only rejects wrong types and unknown fields.

### Output schemas

`crates/entangle-mcp/output-schemas.json` holds
`{"find_entangled_particles": {...}, "sync_entangled_state": {...}, "observe_entangled_states": {...}}`,
each value copied byte for byte from the current `outputSchema`. `server.rs` parses it once
(`std::sync::LazyLock<serde_json::Map<String, Value>>`) and exposes
`fn output_schema(tool: &str) -> Arc<rmcp::model::JsonObject>` (panics with
`"output-schemas.json has no object for {tool}"` if missing; a test covers all three). Keeping them
hand-written preserves inline nested objects, `["boolean","integer"]` unions and the `null` enum member,
none of which schemars reproduces without `$ref`/`anyOf`, and keeps `assert_matches_schema` in `node.rs`
working unchanged. Typed outputs are a possible later change (see Risks).

### Server (`src/server.rs`)

```rust
#[tool_router]
impl EntangleServer {
    #[tool(name = "find_entangled_particles", title = "Find entangled particles",
           description = "<verbatim>", output_schema = output_schema("find_entangled_particles"))]
    async fn find_entangled_particles(&self, Parameters(p): Parameters<FindParticlesParams>)
        -> Result<CallToolResult, rmcp::ErrorData> { Ok(outcome(self.backend.find_particles(p).await)) }

    #[tool(name = "sync_entangled_state", title = "Sync entangled state",
           description = "<verbatim>", output_schema = output_schema("sync_entangled_state"))]
    async fn sync_entangled_state(&self, Parameters(p): Parameters<SyncStateParams>,
        ctx: RequestContext<RoleServer>) -> Result<CallToolResult, rmcp::ErrorData> {
        let call = ToolCall::new(ctx.ct.clone());
        let result = tokio::select! {
            result = self.backend.sync_state(p, call) => result,
            () = ctx.ct.cancelled() => Err(ToolError("sync cancelled by the client".into())),
        };
        Ok(outcome(result))
    }

    #[tool(name = "observe_entangled_states", title = "Observe entangled states",
           description = "<verbatim>", output_schema = output_schema("observe_entangled_states"))]
    async fn observe_entangled_states(&self, Parameters(p): Parameters<ObserveStatesParams>)
        -> Result<CallToolResult, rmcp::ErrorData> { Ok(outcome(self.backend.observe(p).await)) }
}

#[tool_handler(router = self.tool_router)]
impl ServerHandler for EntangleServer {
    fn get_info(&self) -> ServerConfig { ... }
    fn supported_protocol_versions(&self) -> Cow<'static, [ProtocolVersion]> { ... }
    async fn set_level(&self, _: SetLevelRequestParams, _: RequestContext<RoleServer>) -> Result<(), ErrorData> { Ok(()) }
}
```

- `outcome(Result<Value, ToolError>) -> CallToolResult` reproduces `lib.rs:176-191`: on `Ok(v)` start from
  `CallToolResult::structured(v.clone())` and replace `content` with
  `vec![ContentBlock::text(serde_json::to_string_pretty(&v))]` (fallback `v.to_string()`); on `Err(e)` use
  `CallToolResult::structured_error(json!({"error": e.0}))` and replace `content` with
  `vec![ContentBlock::text(e.0)]`.
- `get_info`: `ServerConfig::new(caps).with_server_info(Implementation::new("entangle", env!("CARGO_PKG_VERSION"))).with_instructions(SERVER_INSTRUCTIONS).with_protocol_version(ProtocolVersion::V_2025_06_18)`,
  where `caps = ServerCapabilities::builder().enable_tools().enable_logging().build()` followed by
  `caps.tools.as_mut().expect("tools enabled").list_changed = Some(false)`. Mark the function
  `#[allow(deprecated)]` (logging capability is deprecated in rmcp 3.13).
- `supported_protocol_versions`: `Cow::Borrowed(&[ProtocolVersion::V_2025_06_18, ProtocolVersion::V_2025_11_25])`
  (a `const SUPPORTED: [ProtocolVersion; 2]`). Effect: a client asking for `2025-06-18` or `2025-11-25` gets
  its version echoed; anything else (older, unknown, `2026-07-28`) is answered `2025-06-18`, which is today's
  answer. Per-request `2026-07-28` metadata is rejected with "unsupported protocol version"
  (`service/server.rs:689-705`). See DECISION NEEDED below.
- `set_level` accepts any level and stores nothing. Today's stored level is never read (`lib.rs:151-157`),
  so storing it would be dead state. `state_sync_received` keeps being sent at `info` regardless.
- Unknown tool: rmcp answers JSON-RPC `-32602 tool not found` (`router/tool.rs:568-571`) instead of today's
  tool error. Accepted; it is the SDK's documented behavior.

### Push notifications

`serve_session` does this:

1. Pre-initialize buffering: run `server.serve_with_ct(transport, ct.clone())` inside a `tokio::select!`
   loop that also drains `notifications.recv()` into a `VecDeque<Value>` capped at 64 (drop the oldest and
   `tracing::debug!("dropped a pre-initialize notification")` when full). This keeps `node.rs:2403`
   (`send(..).await`) from blocking inbound transfers while a client has not finished `initialize`. Dropping is
   safe because every item is already persisted in the inbox (`node.rs:2390-2401`).
2. After `serve_with_ct` returns `Ok(running)`: take `let peer = running.peer().clone();`, then
   `let waiting = running.waiting();` (it consumes `running`; pin it with `tokio::pin!`), flush the buffer,
   then loop with `tokio::select!` over `notifications.recv()` and `&mut waiting`. For each item call, inside an
   `#[allow(deprecated)]` block,
   `peer.notify_logging_message(LoggingMessageNotificationParam::new(LoggingLevel::Info, data).with_logger("entangle"))`.
   A send error means the transport closed: break.
3. When the receiver closes, stop polling it and keep awaiting `waiting`. Cancelling `ct` needs no extra
   code: `serve_with_ct` ties the running service to that token (`service.rs:430-433`), so `waiting`
   resolves with `QuitReason::Cancelled`. Return `Ok(())` for `QuitReason::Closed` and
   `QuitReason::Cancelled`, `Err(McpServeError::Join)` when `waiting` returns a `JoinError` or
   `QuitReason::JoinError`.

The wire format is unchanged: `{"jsonrpc":"2.0","method":"notifications/message","params":{"level":"info","logger":"entangle","data":{"event":"state_sync_received",...}}}`.
`LoggingMessageNotificationParam` serializes `logger` only when set and `_meta` only when set
(`model.rs:2902-2912`).

M05 note: the session takes an `mpsc::Receiver<Value>`. A daemon that fans one event stream out to many
sessions gives each session its own receiver (for example a forwarder from a `broadcast::Receiver`); nothing
in `entangle-mcp` needs to change.

### Cancellation

- rmcp cancels `ctx.ct` on `notifications/cancelled` and drops the late response; the handler keeps running
  unless it watches the token (`service.rs:2058-2066`, `service.rs:1849-1853`).
- `find_entangled_particles` and `observe_entangled_states` are not raced: they are fast and `observe` with
  `collapse: true` mutates the inbox on disk, which must not be interrupted halfway.
- `sync_entangled_state` is raced against `ctx.ct.cancelled()`. Dropping the send future drops the Noise
  stream; the receiver's `PartialTransferGuard` already removes partial payloads on a broken stream
  (`node.rs:2313`), and a fan-out `JoinSet` (`node.rs:1756`) aborts its tasks when dropped. The one leak is
  the JSON outbox file, removed only after `result` at `node.rs:1710-1712`. Step 5 turns that cleanup into a
  drop guard.
- `ToolCall::cancel` is passed to the backend too, so later code (M09, M10) can check it between phases
  without relying on the race.

### stdio, stderr and shutdown

- `entangle serve` uses `entangle_mcp::rmcp::transport::stdio()` (same blocking tokio handles as today).
  `stdio_pipes()` is not adopted in M02; it only helps Linux and changes nothing observable.
- rmcp logs through `tracing` (for example `tracing::info!("client initialized")` in the default
  `on_initialized`, `handler/server.rs:701`, and `tracing::warn!` for every error response,
  `service.rs:2024`). Those go to stderr with everything else. To keep stderr as quiet as today, the
  filter built at `main.rs:159-161` appends `,rmcp=warn` when the user's `--log-level` string does not already
  contain `rmcp`.
- Shutdown: stdin EOF ends the session (`QuitReason::Closed`); Ctrl-C cancels `ct`. Tokio's stdin read is
  blocking and cannot be cancelled (`io.rs:13-19`); `main.rs` already exits the process after
  `node.shutdown()`, so this is not a hang in practice. [INFERENCE] If a hang shows up in M03 process tests,
  end `run()` with `std::process::exit` after shutdown.

### Schema generation

- Hidden CLI subcommand in `crates/entangle/src/main.rs` `enum Command` (`main.rs:49-78`):
  `#[command(hide = true)] McpSchema`, run as `entangle mcp-schema`. It prints
  `serde_json::to_string_pretty(&entangle_mcp::EntangleServer::tool_list_json())` plus a newline to stdout
  and exits 0. It must not start a `Particle` or claim the identity lock. A subcommand is preferred over an
  xtask because the repository has no xtask and the binary already depends on `entangle-mcp`.
- `schemas/mcp-tools.json` is regenerated with it and committed. Its tool order becomes alphabetical
  (`find`, `observe`, `sync`) because `list_all` sorts by name.
- CI (`.github/workflows/ci.yml`, job `check`, after `cargo test --workspace` on line 19):

  ```yaml
      - name: MCP tool schema is current
        run: |
          cargo run --quiet -p entangle -- mcp-schema > "$RUNNER_TEMP/mcp-tools.json"
          diff -u schemas/mcp-tools.json "$RUNNER_TEMP/mcp-tools.json" || {
            echo "schemas/mcp-tools.json is stale: run 'cargo run -p entangle -- mcp-schema > schemas/mcp-tools.json'"
            exit 1
          }
  ```

- A golden test (`tests/schema.rs`) compares parsed JSON values, so it is independent of key order and
  line endings; the CI step catches formatting drift.

## Implementation steps

1. Dependencies. Add `rmcp` and `tokio-util` to `[workspace.dependencies]` in `Cargo.toml` and the
   `entangle-mcp` dependency blocks shown in Design. Run `cargo update -p rmcp --precise 3.13.0` only if the
   resolver picks something else. Commit `Cargo.lock`. Commit: "build: add rmcp 3.13.0 to entangle-mcp".
2. Parameter structs. Create `crates/entangle-mcp/src/params.rs` with `FindParticlesParams`,
   `SyncStateParams`, `ObserveStatesParams`, `present`, `default_timeout_secs`, `default_limit`,
   `strip_integer_format`. Add unit tests (see Tests) for deserialization edge cases. Commit:
   "mcp: typed tool parameters with schemars".
3. Output schemas. Create `crates/entangle-mcp/output-schemas.json` by copying the three `outputSchema`
   objects verbatim from `schemas/mcp-tools.json` at `a33763e`. Commit with step 4.
4. Server. Create `crates/entangle-mcp/src/server.rs` with `EntangleServer`, the three `#[tool]` methods,
   `outcome`, `output_schema`, the `ServerHandler` impl. Rewrite `crates/entangle-mcp/src/lib.rs`: delete
   `Server`, `dispatch`, `tool_result`, `tool_error_result`, `rpc_error`, `TOOLS_JSON`; keep
   `MCP_PROTOCOL_VERSION` and `ToolError`; add `SERVER_INSTRUCTIONS` (moved from `lib.rs:136`),
   `TOOL_NAMES`, `ToolCall`, the new `ToolBackend`, `McpServeError`, `serve_session`, and the `pub use`
   lines. Update the crate doc comment (`lib.rs:1-4`) to "MCP server for Entangle built on rmcp; tool
   implementations are injected through [`ToolBackend`]". Commit: "mcp: port the server to rmcp 3.13.0".
5. Outbox cleanup guard. In `crates/entangle/src/node.rs` `sync_state`, replace the manual
   `if cleanup { remove_file }` at `node.rs:1676-1678` and `node.rs:1710-1712` with a guard struct
   `OutboxFile { path: Option<PathBuf> }` whose `Drop` calls `std::fs::remove_file` (ignore errors) when
   `path` is `Some`. Behavior is unchanged when the future completes; a dropped future no longer leaks
   `<data_root>/<short id>/outbox/<uuid>.json`. Commit: "node: remove outbox payloads when a sync is dropped".
6. Adapter and CLI. Rewrite `crates/entangle/src/tools.rs`: `ParticleTools` implements the typed trait;
   each method converts params back with `serde_json::to_value(&params)` (infallible for these types; map an
   error to `ToolError(format!("invalid arguments: {e}"))`) and calls the existing `Particle` method;
   `find_particles` and `observe` wrap their `Value` in `Ok`. Change `Command::Serve` in `main.rs:232-242` to
   build `EntangleServer::new(Arc::new(ParticleTools::new(node.clone())))`, create a `CancellationToken`, and
   race `entangle_mcp::serve_session(server, entangle_mcp::rmcp::transport::stdio(), notify_rx, ct.clone())`
   against `ctrl_c` (on Ctrl-C: `ct.cancel()` and await the session up to 2 s with `tokio::time::timeout`).
   Log a session error with `tracing::warn!(%error, "MCP session ended with an error")`. Add the
   `,rmcp=warn` filter rule at `main.rs:159-161`. Replace the literal tool list at `node.rs:275-279` with
   `entangle_mcp::TOOL_NAMES.iter().map(|name| (*name).into()).collect()` (same strings, same order, so
   the wire manifest is unchanged). Commit: "entangle: serve MCP through rmcp".
7. Schema subcommand and regenerated file. Add `Command::McpSchema` (hidden) to `main.rs`, handle it before
   anything that touches the data directory, regenerate `schemas/mcp-tools.json`, add the CI step to
   `.github/workflows/ci.yml`. Commit: "mcp: generate schemas/mcp-tools.json from code".
8. Tests: port and add (see Tests). Commit: "mcp: rmcp client tests and golden schema".
9. Docs. `docs/ARCHITECTURE.md:14`: crate row becomes "MCP server on the official Rust SDK (rmcp), tool
   schemas and backend trait". `docs/ARCHITECTURE.md:106-108`: say MCP uses rmcp over newline-delimited stdio,
   negotiates `2025-06-18` or `2025-11-25`, and that the tool list is generated by `entangle mcp-schema`.
   `AGENTS.md ("Working on a milestone", step 4)`: replace "`schemas/mcp-tools.json`" with "regenerate `schemas/mcp-tools.json` with
   `cargo run -p entangle -- mcp-schema > schemas/mcp-tools.json` (inputs come from
   `crates/entangle-mcp/src/params.rs`, outputs from `crates/entangle-mcp/output-schemas.json`)". Add a
   `CHANGELOG`-style note only if the repository has one. Commit: "docs: MCP server on rmcp".

## Tests

All T0 (run by `cargo test --workspace`).

`crates/entangle-mcp/src/params.rs` unit tests:

- `state_null_is_present`: `{"particle_id":"a","state":null}` deserializes to `state == Some(Value::Null)`;
  `{"particle_id":"a"}` gives `None`.
- `defaults_match_schema`: empty object gives `timeout_secs == 120`, `limit == 20`, `collapse == false`,
  `include_unentangled == false`.
- `unknown_field_is_rejected`: `{"particle_idz":"a"}` fails with a message containing `unknown field`.
- `strip_integer_format_keeps_explicit_minimum`: schema of `SyncStateParams` has
  `properties.timeout_secs == {"type":"integer","minimum":5,"maximum":3600,"default":120}` exactly.

`crates/entangle-mcp/tests/schema.rs`:

- `tool_list_matches_committed_schema`: `EntangleServer::tool_list_json()` equals
  `serde_json::from_str(include_str!("../../../schemas/mcp-tools.json"))` as `Value`.
- `schema_tools_have_required_fields`: the body of `lib.rs:232-297`, ported to read
  `EntangleServer::tool_list_json()`; additionally assert each `inputSchema` has
  `additionalProperties == false` and no `$defs`, and every `inputSchema.properties.*` lacks `format`.
- `output_schemas_file_covers_every_tool`: `output-schemas.json` keys equal `TOOL_NAMES` as a set.
- `instructions_are_unchanged`: `SERVER_INSTRUCTIONS` equals the string at `lib.rs:136` (paste the literal).

`crates/entangle-mcp/tests/raw_protocol.rs` (raw newline JSON over `tokio::io::duplex(64 * 1024)`, server via
`serve_session(EntangleServer::new(Arc::new(Mock)), server_io, rx, ct)`; a helper sends lines and reads
response lines with a 2 s timeout per line):

- `handles_initialize_list_and_ping` (port of `lib.rs:299`): initialize with `"protocolVersion":"bad"` gets
  `"2025-06-18"`; `tools/list` returns 3 tools; `ping` returns `{}`; initialize result has
  `serverInfo.name == "entangle"`, `capabilities.tools.listChanged == false`, `capabilities.logging == {}`,
  `instructions == SERVER_INSTRUCTIONS`.
- `negotiates_2025_11_25`: initialize with `"2025-11-25"` gets `"2025-11-25"`; with `"2026-07-28"` gets
  `"2025-06-18"`.
- `errors_follow_json_rpc_rules` (port of `lib.rs:318`, adjusted): after initialize, `{"id":1,"method":"mystery"}`
  gets `-32601`; a malformed line gets no reply and the next `ping` still answers (rmcp ignores unparsable
  input, `async_rw.rs:767-778`; today's `-32700` reply is intentionally gone).
- `tool_failures_are_tool_results` (port of `lib.rs:339`): `tools/call` for a Mock tool that returns
  `ToolError("failed by test")` yields `isError: true`, text containing `failed by test`, and
  `structuredContent == {"error":"failed by test"}`.
- `set_level_is_accepted`: `logging/setLevel` with `{"level":"warning"}` returns `{}`.

`crates/entangle-mcp/tests/tools.rs` (rmcp client over `tokio::io::duplex`; client is a
`RecordingClient` implementing `ClientHandler` whose `on_logging_message` pushes into an
`mpsc::UnboundedSender`; the Mock backend records the params it received):

- `find_entangled_particles_round_trips_params`: call with `{"context":"x","include_unentangled":true}`;
  Mock receives exactly those; result has `structured_content` equal to the Mock value and pretty text.
- `sync_entangled_state_passes_state_and_defaults`: call with `{"group":"work","state":{"a":1}}`; Mock
  receives `timeout_secs == 120`, `state == Some(json!({"a":1}))`.
- `observe_entangled_states_round_trips_params`: `{"group":"g","since_sync_id":"s","collapse":true,"limit":5}`.
- `bad_argument_type_is_a_tool_error`: `{"limit":"ten"}` yields `is_error == Some(true)` and text starting
  with `failed to deserialize parameters:`; the Mock is not called.
- `unknown_tool_is_a_protocol_error`: calling `nope` yields `ServiceError::McpError` with code `-32602`.
- `push_notification_reaches_client`: after the client initializes, send
  `json!({"event":"state_sync_received","sync_id":"s1"})` into the session's notification sender; the client
  receives a logging message with `level == Info`, `logger == Some("entangle")`, `data["sync_id"] == "s1"`
  within 2 s.
- `notifications_before_initialize_are_delivered_after_it`: push one item before the client connects,
  then initialize; the client receives it.
- `cancel_stops_a_running_sync`: Mock `sync_state` creates a guard whose `Drop` sets an `AtomicBool`, then
  awaits `std::future::pending::<()>()`; the client uses `send_cancellable_request` then
  `handle.cancel(None)`; the flag becomes true within 2 s (the server dropped the backend future) and no
  response is delivered. (Do not make the Mock wait on `call.cancel` and then set the flag: the server's
  `select!` may drop the future first.)
- `session_ends_on_eof`: dropping the client side makes `serve_session` return `Ok(())` within 2 s.

`crates/entangle/src/main.rs` or `crates/entangle/tests/` (T0):

- `mcp_schema_subcommand_prints_tool_list`: run the `McpSchema` handler into a `Vec<u8>` (factor the body
  into `fn write_mcp_schema(out: &mut impl Write) -> io::Result<()>`) and parse it; 3 tools.
- `manifest_tools_match_mcp_tool_names` in `node.rs` tests: the manifest `tools` equals `TOOL_NAMES` and the
  set of names in `EntangleServer::tool_list()`.

Existing node tests keep passing unchanged, including the output-schema checks at `node.rs:3870-3983`.

## Acceptance

Run from the repository root:

1. `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`, and
   `cargo test --workspace` all succeed.
2. `cargo run --quiet -p entangle -- mcp-schema > target/mcp-tools.json` then
   `git diff --no-index --exit-code schemas/mcp-tools.json target/mcp-tools.json` prints nothing.
3. Input and output parity with the hand-written schema (needs `jq` 1.6 or newer; on Windows
   `winget install jqlang.jq`, in Git Bash):

   ```bash
   git show a33763e:schemas/mcp-tools.json > target/old-tools.json
   jq -S '.tools | sort_by(.name) | map({name, title, description, inputSchema, outputSchema})' target/old-tools.json > target/a.json
   jq -S '.tools | sort_by(.name) | map({name, title, description, inputSchema: (.inputSchema | del(."$schema")), outputSchema})' schemas/mcp-tools.json > target/b.json
   diff target/a.json target/b.json
   ```

   `diff` prints nothing.
4. Manual stdio smoke (any shell): `entangle --no-mdns --data-dir <temp dir> serve` (global flags,
   `crates/entangle/src/config.rs:34`, `config.rs:53`), then paste
   `{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"t","version":"0"}}}`
   and `{"jsonrpc":"2.0","id":2,"method":"tools/list"}`; stdout shows exactly two JSON lines (protocol
   `2025-06-18`, three tools) and nothing else; logs appear only on stderr.
5. CI job `check` shows the "MCP tool schema is current" step green.

## Risks and open questions

- DECISION NEEDED: supported MCP versions. Default: `2025-06-18` and `2025-11-25`, fallback `2025-06-18`.
  `2026-07-28` is excluded because it removes `initialize`, deprecates logging, and moves server push to
  `subscriptions/listen` (`handler/server.rs:573-596`); whether omp and Claude Code already speak it is
  unknown [INFERENCE]; `state_sync_received`
  would need a new delivery path. Revisit when omp and Claude Code negotiate `2026-07-28`.
- DECISION NEEDED: keep `notifications/message` for `state_sync_received` although rmcp marks logging
  deprecated (SEP-2577). Default: keep it (it is what clients surface today and what
  `docs/AGENT_SETUP.md:525` tells agents to react to). Alternative for a later milestone: a resource
  `entangle://inbox` plus `notifications/resources/updated`.
- DECISION NEEDED: typed output structs. Default: not in M02. Hand-written output schemas avoid `$ref`,
  `anyOf` and the `node.rs` matcher rewrite. Revisit if output drift becomes a problem; the golden test and
  node schema checks already catch shape drift for tested paths.
- Behavior changes agents may notice, all accepted: malformed JSON lines get no `-32700` reply; unknown
  tool is `-32602` instead of a tool error; wrong argument types and unknown fields are tool errors with
  rmcp's text (no `structuredContent`) instead of node's messages; requests before `initialize` (other than
  `ping`) are refused; push notifications are held until `initialize` completes; inline JSON messages over
  16 MiB are refused by the transport (`async_rw.rs:61`), so very large `state` values must be sent with
  `file_path` instead.
- Edition mismatch: rmcp is edition 2024, Entangle 2021. Macro output is compiled in the Entangle crate.
  [INFERENCE] rmcp's `async fn` trait methods and macros work in 2021 crates (common in published servers);
  if not, set `edition = "2024"` for `entangle-mcp` only (`rust-version` 1.89 allows it).
- Deprecation warnings: CI runs clippy with `-D warnings` (`ci.yml:18`). Every use of logging APIs
  (`enable_logging`, `LoggingMessageNotificationParam`, `notify_logging_message`, the client
  `on_logging_message` in tests) needs a local `#[allow(deprecated)]`; do not add a crate-wide allow.
- License: rmcp is Apache-2.0; Entangle is `MIT OR Apache-2.0` (`Cargo.toml:18`). Compatible; no notice file
  change needed because no rmcp source is copied.
- The process-level harness in [M03](M03-lab-fixtures-and-process-e2e.md) is the first test of the real
  stdio path; M02 tests use in-process duplex streams only.
