# M08: Real-machine lab (T4)

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M05](M05-per-machine-daemon.md) (daemon, `service install`, `daemon restart`), [M03](M03-lab-fixtures-and-process-e2e.md) (`--bind-ip`, T1 harness conventions); uses the status command from [M04](M04-status-doctor-and-structured-logs.md) |
| Unblocks | T4 acceptance for later milestones (M09 to M13 on real networks) |
| Size | M |
| Wire protocol change | No |
| Human touch points | One-time setup per host (install lab daemon, firewall rule, MCP entry, group create/join); starting a standing executor agent session when a run needs one; retiring the lab |

## Goal

A small, permanent lab of two or three real machines (Windows, Linux, optionally macOS) that agents can use
without asking, because it is isolated from the owner's real Entangle setup:

- its own data directory, identity, link port, group and binary path on every host;
- a lab daemon per host that runs from logon/boot (M05 service install), next to the owner's normal daemon;
- a lab group `entangle-lab` created once by the human with the real human commands;
- a firewall rule scoped to the lab binary and the lab port;
- a documented way for agents to update the lab binary to any commit and to run playbook-08-style
  instructor/executor tests, and to report results without leaking host details into the public repository.

## Current state

All facts verified at commit `a33763e` unless they reference a sibling spec.

- Data directory selection: `--data-dir` / `ENTANGLE_DATA_DIR` (`crates/entangle/src/config.rs:33-35`);
  default `dirs::data_dir()/entangle` (`config.rs:69-76`). Identity is exclusive per data root through
  `<root>/identity.lock` (`crates/entangle/src/identity.rs:47-80`), so a second data root gives a second,
  independent identity on the same machine.
- Link port: `--link-port` / `ENTANGLE_LINK_PORT`, default 7337 (`config.rs:17-23`). On a busy port the node
  falls back to an ephemeral port (`crates/entangle/src/node.rs:252-262`) and reports
  `link_port_fallback: true` (`node.rs:1238`); static peers and port-scoped firewall rules then break.
- `--context` / `ENTANGLE_CONTEXT` (`config.rs:13-15`) is advertised and `find_entangled_particles` accepts a
  `context` filter (`crates/entangle/src/field.rs:202`).
- Production install locations: Windows `%LOCALAPPDATA%\Programs\entangle\bin\entangle.exe`
  (`docs/playbooks/09-windows-omp.md:22-26`, `docs/SETUP.md:160-163`); Unix `$HOME/.local/bin/entangle`
  (`docs/SETUP.md:162`). Default Windows data directory `%APPDATA%\entangle`
  (`docs/playbooks/09-windows-omp.md:55-56`).
- Firewall guidance (`docs/SETUP.md:60-102`):
  - Link TCP 7337 and mDNS UDP 5353 (`SETUP.md:62`); invites use a random ephemeral TCP port open only while
    the invite runs, and the docs forbid guessing a fixed port (`SETUP.md:64-66`).
  - Linux UFW: `sudo ufw allow 7337/tcp`, `sudo ufw allow 5353/udp`, only when UFW is active
    (`SETUP.md:68-76`).
  - Windows: program rule `New-NetFirewallRule -DisplayName "Entangle" -Direction Inbound -Program
    "<abs-path>" -Action Allow -Profile Private` (`SETUP.md:78-83`); mDNS rule on UDP 5353
    (`SETUP.md:85-90`).
  - macOS: the human allows incoming connections in the system firewall (`SETUP.md:92-96`).
  - Agents may only apply rules through an OS consent prompt, never with `sudo` or stored credentials
    (`SETUP.md:98-102`); `docs/playbooks/09-windows-omp.md:29-51` repeats this for Windows.
- Playbook 08 (`docs/playbooks/08-agents-coordinating-a-test-across-machines.md`):
  - Placeholders `<GROUP>`, `<INSTRUCTOR HOSTNAME>`, `<EXECUTOR HOSTNAME>`, `<TEST PLAN>`, `<ALLOWED SCOPE>`
    (lines 11-18); particles are found by `<hostname>-` name prefix (lines 14-15, 56-57, 116-118).
  - Agents never run group-changing or repeater commands (lines 33-35, 59-60, 111-112).
  - Instructor protocol: one step per `sync_entangled_state` with a `request` object, confirm
    `delivered: true`, poll `observe_entangled_states {"group":..., "collapse":true}` every 15 s for up to
    10 minutes per step, match replies by `from_particle_id`, `state.type`, `state.step` (lines 62-87).
  - Final report format: per step commands, exit code, verbatim output, PASS/FAIL/BLOCKED (lines 89-92).
  - Executor: refuses anything outside `<ALLOWED SCOPE>`, runs Windows steps from temporary `.ps1` files
    with `-File` (lines 120-123), replies with a `response` object carrying `stdout`/`stderr` tails
    (lines 137-144), stops after 15 minutes without requests (line 131).
  - Lines 57 and 117 say state `"entangled"`; the tool reports `"linked"` (`field.rs:207-210`). M01 fixes
    the playbook; the M08 prompts use `"linked"`.
- Received files are stored at `<data_root>/<short id>/inbox/<sync_id>/<file name>` (`node.rs:2306-2315`)
  and stay on disk after collapse (`docs/SETUP.md:227-228`).
- Peers with a different protocol version do not link (`node.rs:2573`, `PROTOCOL_VERSION = 5` in
  `crates/entangle-core/src/lib.rs:10`).
- From [M05](M05-per-machine-daemon.md) (sibling spec, not code yet):
  - `entangle [global options] service install|uninstall|status [--dry-run]`; install bakes the given global
    options into the unit command line `<exe> <options.to_args()> daemon --started-by service
    --idle-timeout-secs 0 --log-file <data_root>/logs/daemon.log` (the Windows task action runs `daemon start`
    with the same arguments instead of the foreground `daemon`), where `<exe>` is
    `fs::canonicalize(current_exe())` at install time.
  - One instance per data root; a non-default data root gets the suffix `-<hash8>`: systemd user unit
    `~/.config/systemd/user/entangle-<hash8>.service`, launchd agent
    `~/Library/LaunchAgents/io.github.daileng.entangle.<hash8>.plist`, Windows task
    `\Entangle\Daemon-<hash8>` (logon trigger, current user, no admin).
  - IPC endpoint derived from the data root (`<runtime_base>/entangle/<hash16>.sock`, Windows
    `\\.\pipe\entangle-<hash16>`), so the lab daemon and the owner's daemon do not collide. `serve` with the
    same `--data-dir` connects to that daemon, or auto-starts one with its own options.
  - `entangle [--data-dir DIR] daemon restart`; a newer bridge stops an older daemon and starts its own exe.
  - Logs at `<data_root>/logs/daemon.log`; status snapshot `<data_root>/run/status.json` (M04).

## Scope

- Fixed lab layout per OS (paths, port, names, context).
- One-time human setup checklist per OS.
- Lab updater scripts (`scripts/lab/update-lab.sh`, `scripts/lab/update-lab.ps1`) that move the lab binary
  to a given commit without human steps, with health check and rollback.
- Lab self-check scripts (`scripts/lab/selfcheck.sh`, `scripts/lab/selfcheck.ps1`).
- T4 prompts and test plans in `docs/lab/`: `t4-instructor.md`, `t4-executor.md`, `t4-plans/T4-01..T4-04`.
- Result reporting format and location, per-run cleanup, lab retirement checklist.

## Non-goals

- Any product code change. The lab uses M05 and M04 features as specified there.
- A repeater in T4. Repeater paths are covered by [M06](M06-container-network-lab.md); adding a lab repeater
  is a later decision.
- Automating group membership. `entangle-lab` membership changes are human-only, like any real group.
- A non-LLM executor that runs commands received over Entangle (see Risks).
- Running T4 in CI. T4 runs only when an agent or the owner starts it.

## Design

### Lab layout (identical on every host)

| Item | Windows | Linux | macOS |
|---|---|---|---|
| Lab root `<LABROOT>` | `%LOCALAPPDATA%\entangle-lab` | `~/.local/share/entangle-lab` | `~/Library/Application Support/entangle-lab` |
| Lab binary `<LABBIN>` | `<LABROOT>\bin\entangle.exe` | `<LABROOT>/bin/entangle` | `<LABROOT>/bin/entangle` |
| Lab data dir `<LABDATA>` | `<LABROOT>\data` | `<LABROOT>/data` | `<LABROOT>/data` |
| Source checkout | `<LABROOT>\src` | `<LABROOT>/src` | `<LABROOT>/src` |
| Build output | `<LABROOT>\target` (`CARGO_TARGET_DIR`) | same | same |
| Agent work area | `<LABROOT>\work\<run id>` | same | same |
| Run reports | `<LABROOT>\runs\<run id>` | same | same |

- Link port 7347 (the owner's daemon keeps 7337). Lab particle names are role names, never host names:
  `lab-win-1`, `lab-linux-1`, `lab-mac-1`. Context `entangle-lab`. Group `entangle-lab`.
- Every lab command line carries the same global options, in this order:
  `--data-dir <LABDATA> --link-port 7347 --name <lab name> --context entangle-lab`.
- The lab binary is a normal (non-`lab`-feature) release build. The T4 group is a real group created by the
  human, so lab fixtures from M03 are not involved and `ENTANGLE_LAB` is never set on lab hosts.
- `ENTANGLE_DATA_DIR` is set only inside lab scripts and the lab MCP entry, never in the user's global
  environment, so the owner's normal Entangle keeps its default data directory.
- `<LABROOT>\bin` is user-writable and outside the production install path, so the firewall rule can be
  scoped to the lab binary only, and updating it never needs elevation.
- Discovery: mDNS stays on (it is part of what T4 tests). The lab context and group keep lab particles out of
  the owner's agent views: the owner's daemon is not in `entangle-lab`, so it never links lab particles.

### Run identity

A run id is `<UTC yyyymmddThhmmssZ>-<first 8 hex of the commit>`, for example `20261211T150000Z-a33763e0`.
It names the work area and the report directory and is sent in every T4 message `label`.

### Lab updater

`scripts/lab/update-lab.sh --rev <40-hex commit> [--delay-secs N] [--rollback] [--install-only] [--dry-run]`
and the PowerShell twin `scripts/lab/update-lab.ps1 -Rev <40-hex commit> [-DelaySecs N] [-Rollback]
[-InstallOnly] [-DryRun]` (run with `powershell.exe -NoProfile -ExecutionPolicy Bypass -File`). `--dry-run`
prints every command it would run and changes nothing. `--install-only` stops after step 4 (used once during
setup, before a daemon or group exists). The environment variable `ENTANGLE_LAB_ROOT` overrides `<LABROOT>`
for script tests only. Behavior:

1. Refuse unless `<LABROOT>/lab-host.json` exists (written during setup; holds the lab name and OS) and
   `--rev` is 40 lowercase hex characters.
2. `git -C <LABROOT>/src fetch origin`, `git -C <LABROOT>/src checkout --detach <rev>`. Refuse if the
   checkout has local changes.
3. `cargo build --release --locked -p entangle` with `CARGO_TARGET_DIR=<LABROOT>/target` (separate from any
   development target directory, so it never waits on another build's lock).
4. Copy the result to `<LABBIN>.new`. Keep the current binary as `<LABBIN>.prev` (Windows:
   `entangle.prev.exe`). Windows cannot overwrite a running executable but can rename it: rename
   `entangle.exe` to `entangle.prev.exe`, then `entangle.new.exe` to `entangle.exe`. Unix: `mv` over the
   path (atomic replace).
5. If `--delay-secs N` is given, print `scheduled restart in N s` and continue in a detached child after N
   seconds (used for protocol-changing commits; see the run procedure).
6. `<LABBIN> <lab global options> daemon restart` (M05). The service unit or task keeps pointing at the same
   path, so it starts the new binary at next logon/boot too.
7. Health check, up to 60 s: `<LABBIN> <lab global options> status --json` (M04) exits 0 with
   `running: true`, `node.mode` `daemon`, `node.version` equal to the version in the new build's
   `--version`, `node.identity` `persistent`, a `groups[]` entry with `name` `entangle-lab`,
   `node.listener.port` 7347 and `node.listener.fallback` false.
8. On health-check failure, restore `<LABBIN>.prev` the same way, `daemon restart`, print
   `update failed; rolled back to <old version>`, exit 1. `--rollback` performs only this restore.
9. Print one final line, exactly: `lab updated: <lab name> <old version> -> <new version> (<rev>)`.

### Self-check

`scripts/lab/selfcheck.sh` / `selfcheck.ps1`: read-only; prints JSON with `lab_name`, binary `--version`,
the M04 status fields above, `service status` output for the lab data root, and `entangle --data-dir
<LABDATA> group members entangle-lab --json` (not gated, `crates/entangle/src/main.rs:262-270`). It never
prints IP addresses or host names; `group members` already shows only particle names and fingerprints.

### MCP access for agents

Agents talk to the lab daemon through a second MCP server entry named `entangle-lab` in their client:

```json
{
  "mcpServers": {
    "entangle-lab": {
      "command": "<LABBIN, absolute, JSON-escaped>",
      "args": ["--data-dir", "<LABDATA>", "--link-port", "7347", "--name", "<lab name>", "--context", "entangle-lab", "serve"]
    }
  }
}
```

The human adds it during setup (AGENTS.md forbids agents from editing MCP client configuration unless a spec
says so; this spec gives that step to the human). The bridge reaches the running lab daemon through the
M05 IPC endpoint derived from `<LABDATA>`; if the daemon is down, the bridge starts it with the same options.

### T4 test runs (playbook-08 style)

- Roles: the host whose agent starts the run is the instructor; every other lab host is an executor.
- Executor sessions: an LLM agent session on each executor host, started by the human with
  `docs/lab/t4-executor.md` (one paste, standing). It differs from playbook 08's executor prompt in these
  values: `<GROUP>` is `entangle-lab`; the partner is found by name `lab-*` and context `entangle-lab`
  instead of a host name; it uses the `entangle-lab` MCP tools only; it polls every 60 s and stops after 4
  hours without a request; its `<ALLOWED SCOPE>` is fixed (below).
- Fixed executor scope (copied verbatim into `t4-executor.md`):
  - read and write inside `<LABROOT>/work/<run id>` only, where `<run id>` matches the request's `label`;
  - run `scripts/lab/selfcheck.*` and `scripts/lab/update-lab.* --rev <40-hex> [--delay-secs N]` from
    `<LABROOT>/src`;
  - run `<LABBIN> <lab global options>` with `status`, `doctor`, `group list`, `group members`, `peer list`,
    `--version`;
  - delete files under `<LABDATA>/<short id>/inbox/` whose `sync_id` was received during the current run;
  - nothing else: no installs, no elevation, no firewall, no network tools, no other directories, never a
    group-changing or repeater command.
- Instructor: the agent starting the run uses `docs/lab/t4-instructor.md` (playbook 08's instructor prompt
  with the same value changes) plus one test plan file:

| Plan | Steps | Pass when |
|---|---|---|
| `T4-01-link-and-json.md` | selfcheck on every host; JSON round trip to each executor | all hosts on the same version; every send `delivered: true`; replies within 2 minutes |
| `T4-02-file-integrity.md` | executor writes a 64 MiB file of `SHA-256(run id)`-seeded bytes in its work area, sends it back with `file_path`; instructor checks SHA-256 | received `sha256` equals the executor's reported hash and the hash of the file at `path` |
| `T4-03-group-fan-out.md` | instructor sends one `{"group":"entangle-lab"}` message; each executor replies with its received `sync_id` | `delivered` equals executor count, `failed: 0`, every executor replies |
| `T4-04-update-and-relink.md` | instructor sends `update-lab --rev <rev>` to each executor, waits for each reply, then updates itself; then repeats T4-01 | every host reports the new version and T4-01 passes |

- Run procedure (instructor agent):
  1. Pick the commit under test (normally the pull request head) and create the run id.
  2. Run `update-lab` locally first only if the commit does not change `PROTOCOL_VERSION`; otherwise follow
     step 3 order.
  3. For a protocol-changing commit, send each executor `update-lab --rev <rev> --delay-secs 90`, collect
     every reply (sent before the delayed restart), then update the instructor host, then wait 120 s and run
     T4-01. Old and new protocol versions cannot link (`node.rs:2573`), so the order matters.
  4. Run the requested plans in order T4-01, then the others; stop at the first BLOCKED.
  5. Write the report, run cleanup.

### Reporting

- The instructor writes `<LABROOT>/runs/<run id>/report.md` with: run id, commit, plan names, per step the
  playbook 08 report fields (`docs/playbooks/08-agents-coordinating-a-test-across-machines.md:89-92`), the
  final verdict, and each host's selfcheck JSON.
- Sanitizing before anything leaves the host: only lab names (`lab-win-1` etc.), `<LABROOT>` instead of
  absolute paths, no IP addresses, host names, user names, MAC addresses or network names. The instructor
  checks the file against those rules before posting.
- The instructor posts it with `gh pr comment <pr> -R DailenG/entangle --body-file
  <LABROOT>/runs/<run id>/report.md` (or as an issue comment on the milestone issue when there is no pull
  request), with the first line `T4 <PASS|FAIL|BLOCKED> <run id>`.
- Reports are never committed to the repository.

### Per-run cleanup

- Every agent ends with `observe_entangled_states {"group":"entangle-lab","collapse":true}` until
  `remaining` is 0 for items of this run (items from other runs are reported, not collapsed).
- Executors delete `<LABROOT>/work/<run id>` and the inbox directories of this run's received files.
- The instructor sends `{"type":"request","step":"done","run":"<run id>"}`; executors stay standing for the
  next run (they do not exit on `done`, unlike playbook 08 line 145), and stop on idle timeout.

## Implementation steps

1. `scripts/lab/update-lab.sh` and `scripts/lab/update-lab.ps1` as designed (POSIX `sh` plus `git`/`cargo`;
   PowerShell 5.1 compatible; no em dash characters). Commit `feat: lab updater scripts`.
2. `scripts/lab/selfcheck.sh` and `scripts/lab/selfcheck.ps1`. Commit `feat: lab selfcheck scripts`.
3. `scripts/lab/lab-env.sh` / `lab-env.ps1`: one place that defines `<LABROOT>`, `<LABBIN>`, `<LABDATA>`,
   port 7347, context, and reads the lab name from `<LABROOT>/lab-host.json`; both other scripts source it.
   Commit `refactor: shared lab environment`.
4. `docs/lab/setup.md`: the per-OS one-time checklists below, verbatim. Commit `docs: real-machine lab setup`.
5. `docs/lab/t4-instructor.md`, `docs/lab/t4-executor.md`, `docs/lab/t4-plans/T4-01..T4-04` with the values
   above. Commit `docs: T4 prompts and plans`.
6. `docs/lab/retire.md`: the retirement checklist below. Commit `docs: lab retirement`.
7. `AGENTS.md` autonomy section already allows T4 "within the scope that milestone writes down"; propose a
   one-line pointer to `docs/lab/setup.md` in the pull request description (owner-maintained file).
8. Validation run: after the human finishes setup on two hosts, the implementing agent runs T4-01 and T4-04
   and posts the report on the M08 pull request.

### One-time human setup checklists (content of `docs/lab/setup.md`)

Order matters: the daemon must run once before `group create` or `group join`, because group commands need a
saved identity (`crates/entangle/src/main.rs:283-285`).

**Windows host (`lab-win-1`)**

1. Install the Rust toolchain for your user (rustup) and Visual Studio Build Tools with the C++ workload if
   not present (Build Tools needs an administrator; one time).
2. Clone the repository: `git clone https://github.com/DailenG/entangle "$env:LOCALAPPDATA\entangle-lab\src"`.
3. Create `<LABROOT>\lab-host.json` with `{"lab_name":"lab-win-1","os":"windows"}`.
4. First build and install: run `powershell.exe -NoProfile -ExecutionPolicy Bypass -File
   "$env:LOCALAPPDATA\entangle-lab\src\scripts\lab\update-lab.ps1" -Rev <current main commit> -InstallOnly`.
5. Install the lab daemon (M05), from a normal PowerShell, writing the command into `install-lab.ps1` and
   running it with `-File`:
   ```powershell
   $lab = Join-Path $env:LOCALAPPDATA 'entangle-lab'
   & "$lab\bin\entangle.exe" --data-dir "$lab\data" --link-port 7347 --name lab-win-1 --context entangle-lab service install
   & "$lab\bin\entangle.exe" --data-dir "$lab\data" --link-port 7347 --name lab-win-1 --context entangle-lab service status
   ```
   Expect task `\Entangle\Daemon-<hash8>` and a running daemon.
6. Firewall (elevated PowerShell, written to `lab-firewall.ps1`, run with `-File`; consent through UAC):
   ```powershell
   $exe = Join-Path $env:LOCALAPPDATA 'entangle-lab\bin\entangle.exe'
   New-NetFirewallRule -DisplayName 'Entangle Lab link' -Direction Inbound -Program $exe -Protocol TCP -LocalPort 7347 -Action Allow -Profile Private
   ```
   Keep or add the mDNS rule from `docs/SETUP.md:88-90`. The network the lab hosts share must be the Private
   profile (`Get-NetConnectionProfile`).
7. Add the `entangle-lab` MCP entry (above) to the agent client and reload the client.
8. Group membership (first lab host only creates; the others join):
   - Creator: in an interactive terminal,
     `& "$lab\bin\entangle.exe" --data-dir "$lab\data" --link-port 7347 --name lab-win-1 --context entangle-lab group create entangle-lab --invite <number of other lab hosts>`.
   - The invite listens on a random port (`docs/SETUP.md:64-66`) that the port-scoped rule does not cover.
     For the duration of the invite only, add a program-scoped rule and remove it when the invite ends:
     ```powershell
     New-NetFirewallRule -DisplayName 'Entangle Lab invite (temporary)' -Direction Inbound -Program $exe -Protocol TCP -Action Allow -Profile Private
     # after the invite reports "N of N joined; invite closed."
     Remove-NetFirewallRule -DisplayName 'Entangle Lab invite (temporary)'
     ```
   - Joiner (when this host joins instead): `group join <code> --via <inviter address>:<port>` with the same
     global options; no firewall change is needed on the joiner.
9. Verify: `scripts\lab\selfcheck.ps1` shows `entangle-lab` with every lab host, and `group members
   entangle-lab` lists them.

**Linux host (`lab-linux-1`)**

1. Install rustup for your user, `git`, and a C linker (`build-essential` or equivalent) if not present.
2. `git clone https://github.com/DailenG/entangle ~/.local/share/entangle-lab/src`.
3. `~/.local/share/entangle-lab/lab-host.json`: `{"lab_name":"lab-linux-1","os":"linux"}`.
4. `sh ~/.local/share/entangle-lab/src/scripts/lab/update-lab.sh --rev <current main commit> --install-only`.
5. Daemon (M05) and boot start without login:
   ```sh
   LAB=~/.local/share/entangle-lab
   "$LAB/bin/entangle" --data-dir "$LAB/data" --link-port 7347 --name lab-linux-1 --context entangle-lab service install
   sudo loginctl enable-linger "$USER"
   systemctl --user status 'entangle-*.service'
   ```
6. Firewall, only when `sudo ufw status` reports active (`docs/SETUP.md:68-76`). UFW cannot scope by
   program; scope by port and source network instead:
   ```sh
   sudo ufw allow proto tcp from <LAB SUBNET> to any port 7347 comment 'entangle-lab link'
   sudo ufw allow proto udp from <LAB SUBNET> to any port 5353 comment 'entangle-lab mdns'
   ```
   If this host creates the group, allow the invite only while it runs:
   `sudo ufw allow proto tcp from <LAB SUBNET> to any port 32768:60999 comment 'entangle-lab invite (temporary)'`,
   then `sudo ufw delete allow proto tcp from <LAB SUBNET> to any port 32768:60999` after the invite closes
   (32768:60999 is the Linux default ephemeral range, `/proc/sys/net/ipv4/ip_local_port_range`).
7. MCP entry, group create/join, verify: as Windows steps 7 to 9 with Linux paths.

**macOS host (`lab-mac-1`, optional)**

1. Xcode command line tools (`xcode-select --install`), rustup for your user, `git`.
2. `git clone https://github.com/DailenG/entangle "$HOME/Library/Application Support/entangle-lab/src"`.
3. `lab-host.json`: `{"lab_name":"lab-mac-1","os":"macos"}`; then
   `sh "$HOME/Library/Application Support/entangle-lab/src/scripts/lab/update-lab.sh" --rev <current main commit> --install-only`.
4. Daemon (M05): `service install` with the lab global options; expect
   `~/Library/LaunchAgents/io.github.daileng.entangle.<hash8>.plist`.
5. Firewall: if the Application Firewall is on
   (`/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate`), allow the lab binary:
   `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --add "<LABBIN>"` and
   `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --unblockapp "<LABBIN>"`. The macOS firewall cannot
   scope by port. See Risks for binary updates.
6. MCP entry, group join, verify: as above.

### Retirement checklist (content of `docs/lab/retire.md`)

1. Stop T4 use: close executor sessions.
2. On each non-admin host, human: `group leave entangle-lab` with the lab global options. On the admin host
   last: `group leave entangle-lab` (allowed once it is the only member, `main.rs:559-572`).
3. `<LABBIN> <lab global options> service uninstall` (M05), then confirm `service status` reports not
   installed.
4. Remove the firewall rules: Windows `Remove-NetFirewallRule -DisplayName 'Entangle Lab link'` (elevated,
   `.ps1` with `-File`); Linux `sudo ufw delete allow proto tcp from <LAB SUBNET> to any port 7347` and the
   5353 lab rule; macOS `socketfilterfw --remove "<LABBIN>"`.
5. Remove the `entangle-lab` MCP entry and reload the client.
6. Delete `<LABROOT>` entirely. Linux: `sudo loginctl disable-linger "$USER"` if nothing else needs it.
7. The owner's normal Entangle (default data root, port 7337, its own service) is untouched by every step.

## Tests

| Test | Tier | Where | Asserts |
|---|---|---|---|
| `update_lab_rejects_bad_rev` | T0 (script test) | `crates/entangle/tests/lab_scripts.rs` (`#![cfg(feature = "lab")]`; runs `update-lab.sh` on Unix and `update-lab.ps1` on Windows; skips with a printed reason when `git`, `sh` or `powershell.exe` is missing) | `--rev abc` exits 1 with `rev must be 40 lowercase hex characters`; missing `lab-host.json` exits 1 with `not a lab host` |
| `update_lab_dry_run_prints_plan` | T0 | same file | `--dry-run --rev <40 hex>` with `ENTANGLE_LAB_ROOT=<temp>` prints the fetch, build, swap and restart commands with the temp paths and changes nothing |
| `selfcheck_output_contains_no_addresses` | T0 | same file, against a node started by the M03 harness with a temp lab root | selfcheck JSON parses, contains `lab_name`, and matches no IPv4/IPv6 regex and not the machine host name |
| T4-01 to T4-04 | T4 | lab hosts | as in the plan table |

`ENTANGLE_LAB_ROOT` (scripts only) overrides `<LABROOT>` for these tests; production lab hosts never set it.

## Acceptance

- On two lab hosts set up with `docs/lab/setup.md`: `scripts/lab/selfcheck.*` on each prints the same
  version, `entangle-lab` with two members, link port 7347, no fallback, and the owner's normal daemon still
  reports its own identity and port 7337 (`entangle status` without `--data-dir`).
- `update-lab.* --rev <commit>` run by an agent (no human action) ends with
  `lab updated: lab-<x> <old> -> <new> (<commit>)`, and a reboot of the host (Linux) or a logoff/logon
  (Windows) brings the lab daemon back on the new version.
- A T4-01 and a T4-04 run started by an agent produce a `T4 PASS <run id>` comment on the M08 pull request,
  with no host names or addresses in it.
- After the run, `observe_entangled_states {"group":"entangle-lab"}` returns `remaining: 0` on every host and
  `<LABROOT>/work/<run id>` does not exist.

## Risks and open questions

- DECISION NEEDED: how lab hosts get binaries. Options: build from source on each host (needs a toolchain;
  no CI change) or download a CI artifact with `gh run download` (needs `gh auth` on each host and a CI job
  that uploads per-target binaries for non-release commits). Recommended default: build from source.
- DECISION NEEDED: lab port. Recommended default: 7347, below the dynamic range and next to 7337.
- DECISION NEEDED: executor sessions are LLM sessions started by the human. A standing non-LLM responder that
  runs only allowlisted actions (`selfcheck`, `update-lab`, echo, send-back of a named work file) would make
  T4 fully unattended, but it is a remote-command surface. Recommended default: do not build it now; revisit
  after T4 has run for a few milestones.
- Windows logon-task daemons run only while the lab user is logged on (M05 uses a logon trigger). A Windows
  lab host must stay logged on (locked screen is fine). [INFERENCE] that a locked session keeps the task
  running; verify during the validation run.
- Windows Firewall program rules match the executable path, so replacing the file at `<LABBIN>` keeps the rule
  valid. [INFERENCE]; the validation run (T4-04 on the Windows host as executor) confirms it.
- macOS Application Firewall approvals for an ad-hoc signed binary may be invalidated by a rebuild [INFERENCE].
  If T4-04 shows the macOS host unreachable inbound after an update, keep the macOS host outbound-only (it
  dials the others over mDNS discovery; links are bidirectional once open) or have the human re-run step 5.
- A protocol-changing commit cuts the instructor off from executors until both sides are updated; the
  delayed-restart order in the run procedure handles it. If an executor fails its health check and rolls back,
  the instructor reports BLOCKED and a human checks that host.
- The playbook 08 state name (`"entangled"`, lines 57 and 117) is wrong at `a33763e`; T4 prompts must use
  `"linked"` even if M01 has not landed yet.
- Lab hosts share a LAN with the owner's normal daemons. Lab particles advertise over mDNS on the same
  network but share no group with the owner's daemon, so they never link; `entangle scan` on any machine
  shows them, which is expected.
