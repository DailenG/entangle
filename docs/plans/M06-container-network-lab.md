# M06: Container network lab

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M03](M03-lab-fixtures-and-process-e2e.md) (lab fixtures, T1 harness), [M04](M04-status-doctor-and-structured-logs.md) (`status --json`, `doctor --json`, JSON logs); M03 itself depends on [M02](M02-rmcp-sdk-port.md) |
| Unblocks | Regression coverage for [M09](M09-transfer-progress.md), [M10](M10-multi-file-and-folder-sync.md), [M12](M12-repeater-multi-group-and-flow-control.md) |
| Size | M |
| Wire protocol change | No |
| Human touch points | One-time local Docker setup on a developer workstation (Docker Desktop, or Docker Engine inside WSL). None in CI. |

## Goal

A reproducible tier T2 network lab: two isolated Docker networks ("sites"), two Entangle nodes per site, one
Quantum Repeater attached to both sites, all provisioned without a TTY by the M03 lab fixtures. The M03 T1
harness drives the nodes over MCP from the host, injects faults (latency, loss, partitions, restarts) and
asserts end-to-end outcomes. It runs in GitHub Actions on every pull request that touches the network path
and locally on demand.

## Current state

Verified at commit `a33763e` unless marked otherwise.

- `Dockerfile` (26 lines) builds only the release `entangle` binary in `rust:1-bookworm`
  (`cargo build --release --locked -p entangle`, line 5), runs it on `debian:bookworm-slim` as uid/gid
  10001 with `HOME=/var/lib/entangle`, `VOLUME /var/lib/entangle`, `EXPOSE 7338`,
  `ENTRYPOINT ["/usr/local/bin/entangle"]`, `CMD ["repeater", "serve", "--listen", "0.0.0.0:7338"]`
  (lines 7-26). It is the repeater image documented in `docs/SETUP.md:353-369`. It has no `iproute2`, no
  lab feature, and is not suitable for nodes under fault injection.
- `.dockerignore` excludes only `target` and `.git`.
- `deploy/systemd/entangle-repeater.service:14` runs `entangle repeater serve --listen 0.0.0.0:7338`.
- CI (`.github/workflows/ci.yml`): job `check` (ubuntu-latest: fmt, clippy, test), job `build`
  (windows-latest, macos-latest: build + test), job `docker` (ubuntu-latest: `docker build .`, lines 33-38).
  `release.yml` builds per-target binaries; nothing runs containers.
- Repeater CLI: `RepeaterCommand::Serve { listen, path (default "/entangle"), root, no_requests }`
  (`crates/entangle/src/repeater.rs:114-127`). The store root defaults to `<data_root>/entangle-repeater`
  (`repeater_root`, `repeater.rs:174-176`). `serve` is not human-only; `invite`, `revoke`, `join`, `approve`,
  `leave` are (`human_only`, `repeater.rs:163-171`), and they exit 2 without a TTY (`repeater.rs:279-284`).
- A node learns its repeater only from `<data_root>/repeater.json` (`RepeaterConfig { url,
  repeater_public_key }`, `repeater.rs:157-160`), read at startup (`node.rs:285`) and polled every 30 s
  (`REPEATER_CONFIG_POLL`, `node.rs:45`; loop at `node.rs:784-800`). There is no flag or environment
  variable for the repeater. `repeater join` writes the file with `write_private_json`
  (`repeater.rs:725`).
- Enrollment without a human, as the tests do it:
  - Repeater crate tests: `enroll()` calls `Store::add_invite(secret, expiry, None)` on the server's store
    and then `client::enroll(url, key, server_public, secret, None)` over the network
    (`crates/entangle-repeater/src/integration_tests.rs:102-110`).
  - Node tests: `enroll_with_test_repeater` (`node.rs:3168-3190`) does the same and
    `write_repeater_config` writes `repeater.json` directly (`node.rs:3154-3166`).
  - Host approval of a request uses `Store::decide_device(key, label, approved)`
    (`crates/entangle-repeater/src/store.rs:182-201`, called from `repeater.rs:704`). It writes the same
    `devices.json` allowlist entry that invite enrollment writes (`consume_invite`, `store.rs:255-305`).
- Repeater timings: reconnect backoff 1 s base, 60 s cap (`node.rs:47-48`), directory poll 15 s
  (`node.rs:46`), connect timeout 10 s (`node.rs:866-874`). Peers learned through the repeater directory are
  dialed through a tunnel (`node.rs:1065-1137`). A single-target sync (`particle_id`) reports the route as
  top-level `path` (`node.rs:1705`, schema `schemas/mcp-tools.json:135`); a group fan-out reports
  `results[].route` (`node.rs:1781`, schema `schemas/mcp-tools.json:148`); both are `direct` or `repeater`.
- Repeater sessions are keyed by device and use the first usable group (`node.rs:829-844`,
  `TODO(#34 phase 3)` at line 844). With one shared lab group this does not matter; a multi-group scenario
  waits for [M12](M12-repeater-multi-group-and-flow-control.md).
- Link framing has a 5 s per-frame idle timeout (`FRAME_IDLE_TIMEOUT`,
  `crates/entangle-link/src/lib.rs:20`). Fault injection must stay under that per chunk or the transfer is
  expected to fail.
- Known limit: one slow stream can delay other streams on the same repeater session
  (`docs/ARCHITECTURE.md:162-165`).
- M03 (from its spec, not yet implemented): cargo feature `lab` on the `entangle` crate, off by default;
  `entangle lab provision --nodes N --group NAME[,NAME] --out DIR [--base-port P]` writes
  `<out>/node-1..N/` data dirs and `<out>/lab.json` (schema_version 1; per node `name` `lab-node-<i>`,
  `data_dir`, `particle_id`, `link_port`, `peers`; per group `name`, `id`, admin node); lab groups carry
  `"lab": true` in `meta.json`; non-lab builds have no `lab` subcommand and refuse to load a data root that
  contains a lab group (`GroupError::LabFixture`); lab builds load lab groups only for `entangle lab ...`
  or when `ENTANGLE_LAB=1`; `lab provision` refuses a non-empty `--out` or a path inside the default data
  root. `LocalLauncher` starts nodes with `--bind-ip 127.0.0.1 --no-mdns --peer ...`. The T1 harness is the
  integration test target `e2e` in
  `crates/entangle/tests/e2e/` with `pub trait Launcher: Send + Sync { fn name(&self) -> &'static str; fn
  command(&self, node: &LabNode, args: &[&str]) -> tokio::process::Command; }` in `harness/launcher.rs`,
  `LocalLauncher`, `E2eNode::start(launcher,
  node)`, launcher selection by `ENTANGLE_E2E_LAUNCHER` (`local` default), golden transcripts in
  `crates/entangle/tests/e2e/golden/<scenario>.jsonl`, `ENTANGLE_E2E_BLESS=1` to regenerate. M03 has no
  repeater option; this spec adds one.
- Docker documents that containers on the same user-defined bridge network can talk, and that a bridge
  network isolates them from containers not connected to it
  (https://docs.docker.com/engine/network/drivers/bridge/).
- This workstation has no Docker. GitHub-hosted `ubuntu-*` runners ship Docker Engine and the Compose
  plugin [INFERENCE: true for current runner images; the existing `docker` CI job depends on it].

## Scope

- `lab provision` repeater extension (`--repeater-root`, `--repeater-url`).
- `lab/Dockerfile.lab`, `lab/compose.yaml`, `lab/provision.sh`, `lab/README.md`.
- `DockerLauncher` and `NetLab` fault helpers in the M03 harness.
- Scenario tests `netlab_*` with golden transcripts.
- CI job `netlab`.
- Local run notes, including the one-time Docker setup on Windows.

## Non-goals

- Changing the production `Dockerfile` or the repeater image.
- Multi-group repeater behavior (after [M12](M12-repeater-multi-group-and-flow-control.md)).
- Throughput benchmarking. Timings are recorded, not asserted, except where a scenario says so.
- macvlan/ipvlan or real LAN attachment.

## Design

### Topology

```
        site-a (172.30.1.0/24, internal)          site-b (172.30.2.0/24, internal)
   node-a1   node-a2        repeater (both)        node-b1   node-b2
   lab-node-1 lab-node-2   ws://repeater:7338      lab-node-3 lab-node-4
```

- Every node is in the single lab group `lab` and has the repeater configured.
- Within a site, nodes find each other by mDNS and link directly (`path: direct`).
- Across sites there is no IP route (Docker bridge isolation), so links use the repeater
  (`path: repeater`).
- Both networks are `internal: true`: no outbound internet, no published ports. The driver reaches nodes
  only through `docker compose exec`.

### Lab-only repeater provisioning (extension of M03 `lab provision`)

New optional flags, valid only together:

- `--repeater-root DIR`: repeater store directory to create.
- `--repeater-url URL`: URL written into every node's `repeater.json`; validated with
  `repeater::websocket_host` (`repeater.rs:193-215`).

Behavior, all offline (no server running, no network):

1. Refuse with exit 1 and `lab provision: --repeater-root must be an empty or missing directory` if the
   directory exists and is not empty, and with `lab provision: refusing to use the default repeater store
   <path>` if it equals `repeater_root(options, None)` computed for the default data root (same guard style
   as M03's default-data-root refusal).
2. `let store = entangle_repeater::store::Store::new(root); let private = store.key()?;` (creates
   `repeater.key`, `store.rs:134-153`).
3. For each provisioned node: `store.decide_device(entangle_transport::public_key(&node_static_private),
   Some(format!("lab-node-{i}")), true)?` (same function as host approval).
4. For each node: write `<node>/repeater.json` with `{ url, repeater_public_key: hex(public_key(private)) }`
   through `repeater::write_private_json` (`repeater.rs:725`; make it `pub(crate)`).
5. Write `<repeater-root>/lab-repeater.json` with `{ "schema_version": 1, "lab": true, "url": ...,
   "fingerprint": <short fingerprint> }` and add to `lab.json` a top-level `repeater` object `{ "root",
   "url", "public_key", "fingerprint" }`.

No real-device path changes: `repeater invite/join/approve` and their TTY gate are untouched. The lab
binary is built only with the `lab` feature, which release builds never enable (M03 adds the CI assertion).

### Images: `lab/Dockerfile.lab`

Two runtime targets share one final layout so the host can choose between building inside Docker and
copying a binary built on the host.

```dockerfile
# syntax=docker/dockerfile:1
FROM rust:1-bookworm AS builder
WORKDIR /src
COPY . .
RUN cargo build --release --locked -p entangle --features lab

FROM ubuntu:24.04 AS runtime-base
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates iproute2 \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --gid 10001 entangle \
    && useradd --uid 10001 --gid 10001 --create-home --home-dir /var/lib/entangle --shell /usr/sbin/nologin entangle \
    && mkdir /lab && chown 10001:10001 /lab
COPY lab/provision.sh /usr/local/bin/lab-provision.sh
ENV HOME=/var/lib/entangle ENTANGLE_LAB=1
ENTRYPOINT ["/usr/local/bin/entangle"]

FROM runtime-base AS runtime-source
COPY --from=builder /src/target/release/entangle /usr/local/bin/entangle

FROM runtime-base AS runtime-prebuilt
COPY lab/.bin/entangle /usr/local/bin/entangle
```

- `runtime-source` is the default for local runs (works from Windows, WSL or Linux).
- `runtime-prebuilt` is for CI: the runner builds with `cargo build --release --locked -p entangle
  --features lab` (cached by `Swatinem/rust-cache`) and copies the binary to `lab/.bin/entangle`. The CI
  job pins `runs-on: ubuntu-24.04` so the host glibc matches the `ubuntu:24.04` base. A bookworm-built
  binary (glibc 2.36) also runs on ubuntu 24.04.
- `lab/.bin/` is added to `.gitignore`. `.dockerignore` is unchanged (it does not exclude `lab/`).
- The `mkdir /lab && chown` line matters: Docker initializes a new named volume from the image directory,
  so `/lab` is writable by uid 10001.

### `lab/provision.sh`

```sh
#!/bin/sh
set -eu
if [ -f /lab/nodes/lab.json ]; then
    echo "lab already provisioned"
    exit 0
fi
exec /usr/local/bin/entangle lab provision \
    --nodes 4 --group lab --out /lab/nodes \
    --repeater-root /lab/repeater --repeater-url ws://repeater:7338/entangle
```

Re-provisioning requires `docker compose down -v` (deletes the volume).

### `lab/compose.yaml`

```yaml
name: entangle-lab

x-node: &node
  image: entangle-lab:local
  init: true
  user: "10001:10001"
  entrypoint: ["sleep", "infinity"]
  cap_add: [NET_ADMIN]
  volumes:
    - lab:/lab
  environment:
    ENTANGLE_LAB: "1"
    ENTANGLE_LOG_FORMAT: json
    ENTANGLE_LOG_LEVEL: "info,mdns_sd=debug"
  depends_on:
    provision:
      condition: service_completed_successfully
    repeater:
      condition: service_healthy

services:
  provision:
    image: entangle-lab:local
    build:
      context: ..
      dockerfile: lab/Dockerfile.lab
      target: ${ENTANGLE_LAB_BUILD:-runtime-source}
    user: "10001:10001"
    network_mode: none
    entrypoint: ["/usr/local/bin/lab-provision.sh"]
    volumes:
      - lab:/lab

  repeater:
    image: entangle-lab:local
    container_name: entangle-lab-repeater
    init: true
    user: "10001:10001"
    cap_add: [NET_ADMIN]
    command: ["--log-format", "json", "repeater", "serve", "--listen", "0.0.0.0:7338", "--root", "/lab/repeater"]
    volumes:
      - lab:/lab
    depends_on:
      provision:
        condition: service_completed_successfully
    healthcheck:
      test: ["CMD", "bash", "-c", "exec 3<>/dev/tcp/127.0.0.1/7338"]
      interval: 2s
      timeout: 2s
      retries: 15
    networks: [site-a, site-b]

  node-a1:
    <<: *node
    container_name: entangle-lab-node-a1
    hostname: node-a1
    networks: [site-a]
  node-a2:
    <<: *node
    container_name: entangle-lab-node-a2
    hostname: node-a2
    networks: [site-a]
  node-b1:
    <<: *node
    container_name: entangle-lab-node-b1
    hostname: node-b1
    networks: [site-b]
  node-b2:
    <<: *node
    container_name: entangle-lab-node-b2
    hostname: node-b2
    networks: [site-b]

networks:
  site-a:
    name: entangle-lab-site-a
    internal: true
    ipam:
      config:
        - subnet: ${ENTANGLE_LAB_SUBNET_A:-172.30.1.0/24}
  site-b:
    name: entangle-lab-site-b
    internal: true
    ipam:
      config:
        - subnet: ${ENTANGLE_LAB_SUBNET_B:-172.30.2.0/24}

volumes:
  lab:
    name: entangle-lab-data
```

Service to fixture mapping (constant in the harness, `NetLab::SERVICES`): `node-a1` = `node-1`,
`node-a2` = `node-2`, `node-b1` = `node-3`, `node-b2` = `node-4`.

Containers idle (`sleep infinity`) because an MCP server is a stdio process: the driver starts `entangle
serve` inside a container with `docker compose exec -T`, and closing its stdin ends the server (the MCP loop
ends on EOF and `serve` shuts the node down, `main.rs:232-242`). Only one `serve` per data dir runs at a
time, so the node keeps its persistent identity. After [M05](M05-per-machine-daemon.md), a follow-up can
run `entangle daemon` as the container command instead; nothing here depends on it.

### Driver: `DockerLauncher` and `NetLab`

New file `crates/entangle/tests/e2e/harness/docker.rs`:

```rust
pub struct DockerLauncher { pub compose_file: PathBuf, pub service_for: fn(&LabNode) -> String }
impl Launcher for DockerLauncher {
    fn command(&self, node: &LabNode, args: &[&str]) -> tokio::process::Command;
    fn name(&self) -> &'static str { "docker" }
}
```

`command` builds `docker compose -f <compose_file> exec -T <service> entangle --data-dir
/lab/nodes/node-<i> --name lab-node-<i> --link-port <link_port from lab.json> <args...>`. It never adds
`--no-mdns`, `--peer` or `--bind-ip`: inside the lab, discovery is real and peers are in other containers.
`ENTANGLE_LAB=1` comes from the compose environment, so the lab binary loads the lab groups. `lab.json` is
read from the volume with `docker compose exec -T node-a1 cat /lab/nodes/lab.json` and parsed into the M03
`LabManifest`; its `data_dir` values are already container paths because provisioning ran inside the
`provision` container. Launcher selection: `ENTANGLE_E2E_LAUNCHER=docker`, compose file from
`ENTANGLE_LAB_COMPOSE` (default `<workspace>/lab/compose.yaml`).

New file `crates/entangle/tests/e2e/harness/netlab.rs`:

```rust
pub struct NetLab { compose_file: PathBuf }
impl NetLab {
    pub async fn up(&self) -> anyhow::Result<()>;              // docker compose up -d --wait
    pub async fn down(&self) -> anyhow::Result<()>;            // docker compose down -v
    pub async fn exec_json(&self, service: &str, args: &[&str]) -> anyhow::Result<serde_json::Value>; // status/doctor/scan --json
    pub async fn disconnect(&self, network: &str, container: &str) -> anyhow::Result<()>; // docker network disconnect
    pub async fn connect(&self, network: &str, container: &str) -> anyhow::Result<()>;
    pub async fn restart(&self, service: &str) -> anyhow::Result<()>;   // docker compose restart <service>
    pub async fn netem(&self, service: &str, subnet: &str, spec: &str) -> anyhow::Result<()>;
    pub async fn clear_netem(&self, service: &str, subnet: &str) -> anyhow::Result<()>;
    pub async fn logs(&self, out_dir: &Path) -> anyhow::Result<()>;    // docker compose logs --no-color per service
}
```

`netem` runs, as root inside the container (the services have `NET_ADMIN`, but uid 10001 has no effective
capabilities, so `-u 0` is required):

```sh
docker compose -f lab/compose.yaml exec -T -u 0 <service> bash -c \
  'dev=$(ip -o -4 addr show to <subnet> | awk "{print \$2}"); tc qdisc replace dev "$dev" root netem <spec>'
```

Selecting the device by subnet works for single-network nodes and for the two-network repeater.
`clear_netem` runs `tc qdisc del dev "$dev" root` and ignores "No such file or directory".

### Timers

Real timers make cross-site discovery take up to the 15 s directory poll and repeater recovery up to the
60 s backoff cap. Lab builds read three environment variables, compiled only with `feature = "lab"`, in
`Particle::start` after the atomics are created (`node.rs:303-305`):

| Variable | Sets | Lab default in compose |
|---|---|---|
| `ENTANGLE_LAB_REPEATER_DIRECTORY_POLL_MS` | `repeater_directory_poll_ms` | `2000` |
| `ENTANGLE_LAB_REPEATER_RECONNECT_BASE_MS` | `reconnect_base_ms` | `250` |
| `ENTANGLE_LAB_REPEATER_RECONNECT_CAP_MS` | `reconnect_cap_ms` | `5000` |

The compose `x-node` environment sets them. Scenario `netlab_real_timers_recover` unsets them (via
`exec -e VAR=` empty values meaning "use the default") to keep one test on production timings.

### Scenarios

All in `crates/entangle/tests/e2e/scenarios/netlab.rs`, each `#[tokio::test]` with
`#[ignore = "needs the M06 Docker lab"]`, run with `--ignored netlab_ --test-threads=1`. Each starts from a
fresh `NetLab::up()` only once per test binary run (a `tokio::sync::OnceCell<NetLab>`), stops all `serve`
processes it started, and clears netem in a drop guard. Default wait for "linked" is 30 s.

| Test | Steps | Assertions |
|---|---|---|
| `netlab_mdns_stays_inside_a_site` | `exec_json(node-a1, ["scan","--json","--timeout-secs","5"])` while all four serve | result contains lab-node-1 (self) and lab-node-2, none of lab-node-3/4 |
| `netlab_links_direct_in_site_and_via_repeater_across` | start four `E2eNode`s, poll `find_entangled_particles` on node-a1 | lab-node-2 `state: linked`, `path: direct`; lab-node-3 and lab-node-4 `state: linked`, `path: repeater` |
| `netlab_json_sync_across_sites` | node-a1 `sync_entangled_state` JSON to lab-node-3 | result `delivered: true`, `path: repeater`; node-b1 `observe_entangled_states` returns the exact JSON; golden transcript |
| `netlab_file_sync_across_sites_8mib` | 8 MiB deterministic file (seeded bytes) node-b2 to lab-node-1 | result `delivered: true`, received file SHA-256 equals sent |
| `netlab_group_fanout_reaches_both_sites` | node-a1 sends to group `lab` | three targets ok; routes: lab-node-2 `direct`, lab-node-3/4 `repeater` |
| `netlab_repeater_restart_recovers` | `restart("repeater")`, then JSON a1 to b1 | within 30 s `status --json` on node-a1 shows `node.repeater.connected: true` again and the sync succeeds |
| `netlab_site_partition_and_heal` | `disconnect("entangle-lab-site-b", "entangle-lab-repeater")`; sync a1 to b1; `connect` back | during the partition the sync result for lab-node-3 is an error (no panic, no hang beyond the call timeout) and `status` on node-b1 shows `node.repeater.last_error.kind` in [`unreachable`, `timeout`, `closed`]; after heal the sync succeeds within 30 s |
| `netlab_node_leaves_site` | `disconnect("entangle-lab-site-a", "entangle-lab-node-a2")` | node-a1 eventually stops listing lab-node-2 as linked, or a sync to it fails cleanly; after `connect` it links again |
| `netlab_latency_and_loss_on_repeater_path` | `netem(repeater, site-b subnet, "delay 150ms 20ms loss 2%")`; 8 MiB a1 to b1 | transfer succeeds; elapsed recorded in the transcript as a normalized field |
| `netlab_heavy_loss_fails_cleanly` | `netem(node-b1, site-b subnet, "loss 60%")`; 8 MiB a1 to b1 with `timeout_secs: 30` | call returns an error result within 45 s; node-b1 inbox has no partial item (`PartialTransferGuard`, `node.rs:111-137`) |
| `netlab_head_of_line_is_documented` | concurrent 64 MiB a1 to b1 and JSON a2 to b2 | both complete; JSON latency recorded (not asserted); feeds [M12](M12-repeater-multi-group-and-flow-control.md) |
| `netlab_status_and_doctor_inside_containers` | `exec_json(node-a1, ["status","--json"])`, `exec_json(node-a1, ["doctor","--json"])` | status `running: true`, `node.repeater.connected: true`; doctor `mdns_interfaces` ok with an `interfaces[].name` of `eth0`, `repeater` ok (from snapshot), `firewall` skip `no_known_firewall` |
| `netlab_real_timers_recover` | timers unset; restart repeater | `node.repeater.connected: true` within 90 s (60 s cap + 15 s poll + margin) |

Golden transcripts live in `crates/entangle/tests/e2e/golden/netlab_*.jsonl`, using M03's normalization
(IDs, ports, timestamps, paths, `elapsed_ms`). Fault steps are recorded in the transcript as
`{"lab_action": "netem", "service": "...", "spec": "..."}` lines so a golden diff shows the fault too.

On any failure the scenario calls `NetLab::logs(target/netlab-logs/<test>)` and writes each node's
`status --json` and `doctor --json` there before panicking.

### CI job

Added to `.github/workflows/ci.yml`:

```yaml
  netlab:
    runs-on: ubuntu-24.04
    timeout-minutes: 40
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
        with:
          key: netlab
      - name: Build lab binary
        run: |
          cargo build --release --locked -p entangle --features lab
          mkdir -p lab/.bin
          cp target/release/entangle lab/.bin/entangle
      - name: Build lab images
        env:
          ENTANGLE_LAB_BUILD: runtime-prebuilt
        run: docker compose -f lab/compose.yaml build
      - name: Run network lab
        env:
          ENTANGLE_E2E_LAUNCHER: docker
          ENTANGLE_LAB_BUILD: runtime-prebuilt
        run: cargo test --locked -p entangle --features lab --test e2e -- --ignored netlab_ --test-threads=1
      - name: Collect logs
        if: always()
        run: |
          mkdir -p target/netlab-logs
          docker compose -f lab/compose.yaml logs --no-color > target/netlab-logs/compose.log || true
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: netlab-logs
          path: target/netlab-logs
      - name: Tear down
        if: always()
        run: docker compose -f lab/compose.yaml down -v
```

Trigger: on every pull request and push to `main` (same `on:` as the file). If runtime becomes a problem,
DECISION below proposes path filters.

### Local runs

`lab/README.md` documents:

- Linux with Docker Engine and the Compose plugin:
  `docker compose -f lab/compose.yaml up -d --build --wait` then
  `ENTANGLE_E2E_LAUNCHER=docker cargo test -p entangle --features lab --test e2e -- --ignored netlab_ --test-threads=1`,
  then `docker compose -f lab/compose.yaml down -v`.
- Windows workstation (no Docker today, WSL present). One-time human setup, either:
  - Docker Desktop with the WSL 2 backend (https://docs.docker.com/desktop/features/wsl/). Check that its
    license terms fit the organization. Then the commands above work from PowerShell or Git Bash on
    Windows with `runtime-source` (the image compiles the Linux binary inside Docker, so no Linux
    toolchain is needed on the host).
  - Docker Engine inside a WSL 2 Ubuntu distribution (https://docs.docker.com/engine/install/ubuntu/),
    with systemd enabled in WSL. Run everything, including `cargo test`, inside that WSL shell from the
    repository path under `/mnt/c/...` or a clone in the WSL filesystem (faster).
  In both cases the developer installs Docker, an agent never does.
- Interactive poking: `docker compose -f lab/compose.yaml exec node-a1 entangle --data-dir /lab/nodes/node-1 status`
  (works while a scenario's `serve` is running in that container).
- `ENTANGLE_LAB_SUBNET_A` / `_B` override the subnets if `172.30.1.0/24` or `172.30.2.0/24` collide with a
  local network.

### Safeguards

- Everything provisioned is lab state: `lab: true` groups (M03), `lab-repeater.json` marker, the named
  volume `entangle-lab-data`. Nothing touches a real data dir or a real repeater store.
- Networks are `internal`, so the lab cannot reach the internet or the LAN, and no port is published.
- `--repeater-root` refuses non-empty directories and the default repeater store.
- Production human gates are unchanged; the lab never runs `group` or `repeater` human commands.

## Implementation steps

1. `lab provision` repeater extension in the M03 lab module: flags, refusals, `Store::key`,
   `decide_device`, `repeater.json`, `lab-repeater.json`, `lab.json.repeater`; make
   `repeater::write_private_json` `pub(crate)`. Unit tests (below).
2. Lab timer environment variables in `Particle::start` behind `#[cfg(feature = "lab")]`, with a unit test.
3. `lab/Dockerfile.lab`, `lab/provision.sh` (mode 0755 in git: `git update-index --chmod=+x`),
   `lab/compose.yaml`, `.gitignore` entry `lab/.bin/`.
4. Harness: `harness/docker.rs` (`DockerLauncher`), `harness/netlab.rs` (`NetLab`), launcher selection for
   `docker` in the M03 launcher factory.
5. Scenarios part 1: `netlab_mdns_stays_inside_a_site`, `netlab_links_direct_in_site_and_via_repeater_across`,
   `netlab_json_sync_across_sites`, `netlab_file_sync_across_sites_8mib`, `netlab_group_fanout_reaches_both_sites`,
   `netlab_status_and_doctor_inside_containers` and their golden files.
6. Scenarios part 2 (faults): restart, partition, node leaves, latency, heavy loss, head-of-line, real timers.
7. CI job `netlab`.
8. `lab/README.md`; a short "Network lab" section in `docs/ARCHITECTURE.md` pointing to it; `AGENTS.md`
   test-tier table entry for T2 (owned by the planner; send the line to the planner if `AGENTS.md` has no
   T2 row yet).

## Tests

| Test | Crate / file | Tier | Asserts |
|---|---|---|---|
| `provision_enrolls_nodes_with_repeater_store` | `entangle` (lab module, `#[cfg(feature = "lab")]`) | T0 | after provisioning 2 nodes, `Store::device_allowed(node_key)` is true for both; each `repeater.json` parses with `repeater::read_config` and pins `public_key(store.key())` |
| `provision_refuses_nonempty_repeater_root` | same | T0 | exit error with the exact message |
| `provisioned_pair_connects_to_in_process_repeater` | `entangle`, `node.rs` tests with `feature = "lab"` | T0 | start `entangle_repeater::server::serve` on the provisioned root and two particles on the provisioned data dirs; `wait_for_repeater_sessions` (`node.rs:3237`) succeeds |
| `lab_timer_env_overrides_apply` | `entangle`, `node.rs` tests, `feature = "lab"` | T0 | env set, `repeater_directory_poll_ms` reads the value |
| `netlab_*` (13 scenarios above) | `entangle` `--test e2e`, `scenarios/netlab.rs` | T2 | as in the table |

## Acceptance

- `docker compose -f lab/compose.yaml up -d --build --wait` exits 0 on Linux and on Windows with Docker
  Desktop; `docker compose -f lab/compose.yaml ps` shows `repeater` healthy and four nodes running.
- `ENTANGLE_E2E_LAUNCHER=docker cargo test -p entangle --features lab --test e2e -- --ignored netlab_ --test-threads=1`
  passes all 13 `netlab_` tests.
- The `netlab` CI job is green on a pull request and uploads `netlab-logs`.
- `docker compose -f lab/compose.yaml down -v` removes the containers, both networks and the
  `entangle-lab-data` volume.
- `git grep -n "approve\|invite" lab/` shows no repeater or group human command used by the lab.

## Risks and open questions

- [INFERENCE] mDNS multicast works between containers on the same user-defined bridge (the Linux bridge
  forwards link-local multicast). `netlab_mdns_stays_inside_a_site` proves or disproves it on the first
  run. If it fails, fallback: pass `--peer` entries for same-site nodes from `lab.json` (M03 already
  computes peers) and record mDNS as unsupported in containers.
- DECISION NEEDED: lab timer overrides (`ENTANGLE_LAB_*` variables) add lab-only code to `node.rs`.
  Recommended default: accept them, compiled only with the `lab` feature, with one real-timer scenario.
  Alternative: real timers everywhere, about 10 extra minutes per CI run.
- DECISION NEEDED: run `netlab` on every pull request or only when paths change. Recommended default:
  every pull request until the run time exceeds 15 minutes, then add `paths` filters for `crates/**`,
  `lab/**`, `Cargo.lock`.
- DECISION NEEDED: local developer Docker option. Recommended default: Docker Engine inside WSL 2 (no
  license question, closest to CI). Docker Desktop is fine where its license applies.
- Default subnets may collide with a developer's networks; overridable by environment variables.
- `tc netem` on `internal` networks still works (it shapes the container's own interface).
- The 5 s frame idle timeout (`entangle-link/src/lib.rs:20`) makes heavy-loss transfers fail by design;
  `netlab_heavy_loss_fails_cleanly` asserts a clean failure, not success.
- `docker compose exec -T` forwards stdin and stdout byte-exact, which MCP over stdio needs. [INFERENCE]
  verified in step 5 by the JSON sync golden transcript.
