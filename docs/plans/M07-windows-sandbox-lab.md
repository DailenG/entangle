# M07: Windows Sandbox lab

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | [M03](M03-lab-fixtures-and-process-e2e.md) (lab fixtures), [M04](M04-status-doctor-and-structured-logs.md) (`doctor --json`, `status --json`, `--log-file`) |
| Unblocks | Confidence in Windows install, firewall and MCP registration changes; [M08](M08-real-machine-lab.md) Windows checklist can cite the verified script |
| Size | M |
| Wire protocol change | No |
| Human touch points | Once per workstation: enable Windows Sandbox (Pro, Enterprise or Education; virtualization on; feature enable from an elevated PowerShell; reboot). Nothing per run. |

## Goal

A tier T3 lab that proves the Windows user path end to end on a pristine Windows image: `install.ps1`
installs a locally built binary, the documented firewall rule script creates the rule, an omp `mcp.json`
is written in the documented shape, `entangle doctor --json` sees the rule, and two local Entangle
processes from the M03 fixtures link and exchange a JSON state over MCP. The host script returns one exit
code and a `result.json`. A reduced version of the same inside script runs on GitHub's `windows-latest`
runner where Windows Sandbox is not available.

## Current state

Verified at commit `a33763e` unless marked otherwise.

`install.ps1` (153 lines)

- Uses only .NET and core cmdlets on purpose ("Avoid script-module cmdlets that may not load when
  PSModulePath is polluted", line 7).
- Inputs: `ENTANGLE_VERSION` (default `latest`, line 75), `ENTANGLE_INSTALL_DIR` (default
  `%LOCALAPPDATA%\Programs\entangle\bin`, lines 76-84), `ENTANGLE_DOWNLOAD_BASE` (lines 86-92: if set,
  `TrimEnd('/')` and used as the base; else the GitHub releases URL).
- Downloads `entangle-x86_64-pc-windows-msvc.zip` and `SHA256SUMS` with `Invoke-WebRequest -Uri
  "$downloadBase/<name>" -OutFile ... -UseBasicParsing` (lines 102-103), verifies the checksum with a
  regex `^([0-9a-fA-F]{64})\s+(.+)$` per line (`Assert-Checksum`, lines 32-52, called at line 104), extracts with
  `System.IO.Compression.ZipFile` (lines 26-30), installs `entangle.exe`, keeps the previous binary as
  `entangle.exe.old` (lines 106-118), appends the install dir to the user `Path` (lines 120-138), and prints
  `Entangle executable: <path>` (line 142) and `Reload or restart your MCP client so it runs this
  version.` (line 148).
- There is no explicit local-file source. Behavior of `ENTANGLE_DOWNLOAD_BASE` set to a `file:///` URI,
  measured on the planning workstation on 2026-12-11 with a throwaway script run via `-File`:
  Windows PowerShell 5.1.26100 downloads it successfully; PowerShell 7.6 fails with
  `The 'file' scheme is not supported.` A plain directory path (`C:\x`) is turned into `C:\x/<name>`, which
  `Invoke-WebRequest` does not accept as a URL [INFERENCE, not measured].
- `docs/SETUP.md:34-41` documents the three variables; `ENTANGLE_DOWNLOAD_BASE` is "intended for testing".

Release packaging (`.github/workflows/release.yml`)

- Windows target `x86_64-pc-windows-msvc` built with `RUSTFLAGS=-C target-feature=+crt-static`
  (lines 22-27, 61-64), zipped with `README.md`, `LICENSE-MIT`, `LICENSE-APACHE` by `Compress-Archive`
  (lines 78-89). `SHA256SUMS` comes from `sha256sum entangle-*` (lines 122-124), i.e. `<hex>  <name>` lines.

Windows documentation

- Playbook 09: install with `irm .../install.ps1 | iex`; optional firewall program rule
  `New-NetFirewallRule -DisplayName "Entangle" -Direction Inbound -Program "<abs-path>" -Action Allow
  -Profile Private` and optional "Entangle mDNS" UDP 5353 rule; omp config at
  `$env:USERPROFILE\.omp\agent\mcp.json` with `{"mcpServers":{"entangle":{"command":"<abs-path>","args":["serve"]}}}`;
  default data directory `$env:APPDATA\entangle` (`docs/playbooks/09-windows-omp.md:15-82`). Its "It
  worked if" section says the Windows setup and firewall path "was not run locally" (lines 105-106).
- `docs/AGENT_SETUP.md:23-45`: write each Windows command to a temporary `.ps1` and run it with
  `powershell.exe -NoProfile -ExecutionPolicy Bypass -File <path>`; never inline `-Command`; in Windows
  PowerShell 5.1 spawned processes may not load module cmdlets, import by full path if needed.
- `docs/AGENT_SETUP.md:235-270`: the firewall rule script (`$exe`, `Get-NetFirewallRule` existence checks,
  `New-NetFirewallRule ... -Profile Private | Out-Null` for both rules) and the UAC launcher
  (`Start-Process -FilePath 'powershell.exe' -Verb RunAs -Wait -PassThru -ArgumentList @('-NoProfile',
  '-ExecutionPolicy', 'Bypass', '-File', "`"$script`"")`). Verification: `Get-NetFirewallRule -DisplayName
  'Entangle'` shows Enabled, Inbound, Allow, Private (lines 283-288).
- `docs/SETUP.md:79-89` repeats the two rule commands.

MCP over stdio (`crates/entangle-mcp/src/lib.rs`): protocol version `2025-06-18` (line 16); `tools/call`
results are `{ content: [{type: "text", text}], structuredContent: <value>, isError }` (lines 158-190).
`sync_entangled_state` takes `particle_id` and `state` (`schemas/mcp-tools.json`); a single-target result
has top-level `delivered: true` and `path` (`direct` or `repeater`) (`crates/entangle/src/node.rs:1696-1707`);
only a group fan-out has `results[].ok` and `results[].route`; `observe_entangled_states` takes `collapse`, `limit` and returns
`states[].state` and `remaining`. After [M02](M02-rmcp-sdk-port.md) the wire format stays MCP JSON-RPC
lines, so the inside script is unaffected.

Windows Sandbox (Microsoft Learn, read 2026-12-11)

- `.wsb` files are XML `<Configuration>` documents with `vGPU`, `Networking`, `MappedFolders`
  (`MappedFolder` with `HostFolder`, `SandboxFolder`, `ReadOnly`), `LogonCommand` (`Command`), `AudioInput`,
  `VideoInput`, `ProtectedClient`, `PrinterRedirection`, `ClipboardRedirection`, `MemoryInMB`. Values for
  the switches are `Enable`, `Disable`, `Default`. Relative host paths are not supported; mapped folders
  exist before the logon command runs; the host folder must exist; the default user is
  `WDAGUtilityAccount`; the logon command runs as the container user, which "should be an administrator
  account"; memory below the boot minimum is raised to 2048 MB; a `.wsb` can be started by invoking the
  file from a command line.
  https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file
- Only one instance can run at a time; supported on Pro, Enterprise, Pro Education/SE and Education, not
  Home. https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/
- Prerequisites: virtualization enabled in firmware, 4 GB RAM (8 recommended), two cores; enable via
  "Turn Windows features on or off" or `Enable-WindowsOptionalFeature -FeatureName
  "Containers-DisposableClientVM" -All -Online` as Administrator, then restart.
  https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-install
- Windows 11 24H2 and later ship a `wsb` CLI: `wsb start [--config <xml>]`, `wsb list`, `wsb exec` (no
  output capture, needs an active session), `wsb stop --id`, `wsb share`, `wsb connect`, `wsb ip`; `--raw`
  gives JSON. https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-cli

GitHub-hosted runners: "Windows virtual machines are configured to run as administrators with User
Account Control (UAC) disabled." (https://docs.github.com/en/actions/reference/runners/github-hosted-runners,
section "Administrative privileges", read 2026-12-11). So `New-NetFirewallRule` can run there without a
prompt. [INFERENCE] Hosted runners do not support nested virtualization, so Windows Sandbox cannot run in
GitHub Actions.

CI today: `.github/workflows/ci.yml` job `build` runs `cargo build --workspace` and `cargo test --workspace`
on `windows-latest` (lines 21-32). Nothing runs `install.ps1` except the release workflow's trigger path
filter (`release.yml:7-11`), which only builds.

## Scope

- `install.ps1`: accept a local directory in `ENTANGLE_DOWNLOAD_BASE`.
- `lab/windows/entangle.wsb` (template), `lab/windows/run-lab.ps1` (host), `lab/windows/inside.ps1`
  (guest), `lab/windows/README.md` (one-time human setup and usage).
- `result.json` schema.
- CI job `windows-lab` running `inside.ps1` directly on `windows-latest`.

## Non-goals

- Testing omp itself (omp is not installed in the Sandbox); the lab validates the config file and launches
  the configured command with a raw MCP handshake.
- Multi-machine Windows tests ([M08](M08-real-machine-lab.md)).
- Changing `install.sh` (a symmetric local-directory change can follow; not required here).
- UAC prompt behavior on a real desktop (the Sandbox user is already an administrator).
- mDNS between Sandbox and host.

## Design

### Overview

```
host: run-lab.ps1
  build release entangle.exe (crt-static)  +  build lab entangle.exe (feature lab, crt-static)
  package dist\entangle-x86_64-pc-windows-msvc.zip + SHA256SUMS
  copy lab build to in\tools\entangle.exe; copy install.ps1, inside.ps1, expected.json into in\
  write .run\entangle.wsb  ->  start Sandbox  ->  wait for out\result.json  ->  stop Sandbox
sandbox (C:\lab\in read-only, C:\lab\out writable): inside.ps1
  install (release build) -> firewall -> doctor (release build) -> mcp.json
  -> lab provision (lab build) -> two MCP sessions (lab build) link and sync -> result.json
```

Two binaries are needed because of M03's safeguard: a release build refuses to load a data root that
contains a lab group (`GroupError::LabFixture`, M03 section "The `lab` marker and the refusal"), and only a
lab build with `ENTANGLE_LAB=1` loads one. So:

- The installed release binary (`$exe`) is used for everything a user does: install, PATH, `--version`,
  firewall rule (its path is the rule's program), `doctor` against a plain data dir, and the `mcp.json`
  launch against the default data root. Running `doctor` as `$exe` matters: the M04 Windows firewall check
  matches program rules against `current_exe()`.
- The lab build (`C:\lab\in\tools\entangle.exe`, `$labExe`) is used only to provision fixtures inside the
  guest and to run the two linked nodes and their `status` checks, with `ENTANGLE_LAB=1`. Both builds come
  from the same commit. Loopback traffic between them is not filtered by Windows Firewall, so the program
  rule not covering `$labExe` does not matter [INFERENCE].

Layout under `-LabRoot` (default `<repo>\target\windows-lab`, inside the git-ignored `target`):

| Path | Content |
|---|---|
| `in\dist\entangle-x86_64-pc-windows-msvc.zip`, `in\dist\SHA256SUMS` | release-shaped package of the locally built binary |
| `in\install.ps1` | copy of the repository's `install.ps1` |
| `in\inside.ps1` | copy of `lab\windows\inside.ps1` |
| `in\tools\entangle.exe` | lab-feature build of the same commit (never installed, never on PATH) |
| `in\expected.json` | `{ "schema_version": 1, "version": "<entangle --version of the build>" }` |
| `out\` | `result.json`, `logs\node-1.jsonl`, `logs\node-2.jsonl`, `install.log` |
| `.run\entangle.wsb` | generated configuration |

### `install.ps1` change: local directory source

After `$downloadBase` is computed (`install.ps1:86-92`), add:

```powershell
$localSource = $null
if (-not [string]::IsNullOrWhiteSpace($env:ENTANGLE_DOWNLOAD_BASE) -and $env:ENTANGLE_DOWNLOAD_BASE -notmatch '^[A-Za-z][A-Za-z0-9+.-]*://') {
    $localSource = [IO.Path]::GetFullPath($env:ENTANGLE_DOWNLOAD_BASE)
    if (-not [IO.Directory]::Exists($localSource)) {
        throw "ENTANGLE_DOWNLOAD_BASE is neither a URL nor an existing directory: $localSource"
    }
}

function Get-InstallerFile([string]$Name, [string]$Destination) {
    if ($null -ne $localSource) {
        [IO.File]::Copy((Join-Path $localSource $Name), $Destination, $true)
    } else {
        $null = Invoke-WebRequest -Uri "$downloadBase/$Name" -OutFile $Destination -UseBasicParsing
    }
}
```

and replace lines 102-103 with `Get-InstallerFile $archiveName $archivePath` and
`Get-InstallerFile 'SHA256SUMS' $sumsPath`. Checksum verification is unchanged, so a local source gets the
same integrity check. `.NET` calls keep the file's "no script-module cmdlets" rule. `docs/SETUP.md:40`
changes the description to "Override the Entangle archive and `SHA256SUMS` location: a base URL, or a
local directory containing both files; intended for testing."

### `lab/windows/entangle.wsb` (committed template)

```xml
<Configuration>
  <vGPU>Disable</vGPU>
  <Networking>Enable</Networking>
  <AudioInput>Disable</AudioInput>
  <VideoInput>Disable</VideoInput>
  <ProtectedClient>Disable</ProtectedClient>
  <PrinterRedirection>Disable</PrinterRedirection>
  <ClipboardRedirection>Disable</ClipboardRedirection>
  <MemoryInMB>4096</MemoryInMB>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>__LAB_ROOT__\in</HostFolder>
      <SandboxFolder>C:\lab\in</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>
    <MappedFolder>
      <HostFolder>__LAB_ROOT__\out</HostFolder>
      <SandboxFolder>C:\lab\out</SandboxFolder>
      <ReadOnly>false</ReadOnly>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <Command>powershell.exe -NoProfile -ExecutionPolicy Bypass -File C:\lab\in\inside.ps1 -LabRoot C:\lab</Command>
  </LogonCommand>
</Configuration>
```

`run-lab.ps1` replaces `__LAB_ROOT__` with the XML-escaped absolute lab root
(`[Security.SecurityElement]::Escape`) and writes `.run\entangle.wsb`. The template is never launched
directly (relative paths are unsupported). Networking is enabled so the guest has a network connection
profile for the firewall profile check; the two Entangle processes talk over `127.0.0.1`.

### `lab/windows/run-lab.ps1` (host)

Parameters: `-LabRoot <path>` (default `<repo>\target\windows-lab`), `-TimeoutSeconds <int>` (default 900),
`-SkipBuild`, `-PrepareOnly` (build and package, then exit 0; used by CI), `-KeepOpen` (do not
stop the Sandbox at the end, for debugging). Starts with `$ErrorActionPreference = 'Stop'` and
`Set-StrictMode -Version 3`. Run with `powershell.exe -NoProfile -ExecutionPolicy Bypass -File
lab\windows\run-lab.ps1` (or `pwsh -File`); the script itself must work in both.

Steps:

1. Preflight (skipped with `-PrepareOnly`):
   - `Test-Path "$env:windir\System32\WindowsSandbox.exe"`; if false, exit 20 with
     `Windows Sandbox is not enabled on this machine. A person must enable it once; see lab/windows/README.md.`
   - Running instance: if `Get-Command wsb -ErrorAction SilentlyContinue` succeeds, parse
     `wsb list --raw` and exit 21 with `A Windows Sandbox is already running; only one instance is allowed.`
     when it lists one. Otherwise check `Get-Process -Name 'WindowsSandbox*' -ErrorAction SilentlyContinue`
     [INFERENCE: process names; implementation step 1 records the real names].
2. Build (unless `-SkipBuild`), exit 23 on failure:
   - `cargo build --release --locked -p entangle --target-dir target\windows-lab-release` with
     `$env:RUSTFLAGS = '-C target-feature=+crt-static'` set for this call only (matches `release.yml`; the
     guest has no Visual C++ runtime guarantee). The separate target dir keeps the RUSTFLAGS change from
     invalidating the normal `target` cache.
   - `cargo build --release --locked -p entangle --features lab --target-dir target\windows-lab-tools`,
     with the same `RUSTFLAGS`. This build is copied into the guest as a tool, never installed.
3. Fresh lab root: remove and recreate `in`, `out`, `.run`. Create `out\logs`.
4. Package: copy the release `entangle.exe`, `README.md`, `LICENSE-MIT`, `LICENSE-APACHE` into a staging
   folder, `Compress-Archive` it to `in\dist\entangle-x86_64-pc-windows-msvc.zip`, compute SHA-256 with
   .NET (`[Security.Cryptography.SHA256]::Create()`, the pattern in `docs/AGENT_SETUP.md:34-36`) and write
   `in\dist\SHA256SUMS` as `"<hex>  entangle-x86_64-pc-windows-msvc.zip"` plus LF, UTF-8 without BOM.
5. Copy `target\windows-lab-tools\release\entangle.exe` to `in\tools\entangle.exe`.
6. Copy `install.ps1` and `lab\windows\inside.ps1` into `in\`; write `in\expected.json` with the version
   string from `& <release exe> --version`.
7. If `-PrepareOnly`, exit 0.
8. Write `.run\entangle.wsb` from the template; `Start-Process -FilePath <wsb path>` (file association,
   the documented way to start a configuration file).
9. Wait: every 2 s check `out\result.json` until `-TimeoutSeconds`; exit 22 with `Timed out waiting for
   out\result.json; the Sandbox window shows the inside script's console.` on timeout (do not stop the
   Sandbox in that case, so the human or agent can look).
10. Parse `result.json` (`ConvertFrom-Json`); exit 24 if it fails to parse or `schema_version` is not 1.
    Print one line per step: `<status> <name> <duration_ms>ms <error>`.
11. Stop the Sandbox unless `-KeepOpen`: with `wsb`, `wsb stop --id <id>` for the id from `wsb list --raw`;
    otherwise `Stop-Process` on the processes found in step 1.
12. Exit 0 when `overall` is `pass`, else 1.

### `lab/windows/inside.ps1` (guest, and CI runner)

Parameters: `-LabRoot <path>` (default `C:\lab`), `-Ci` (switch). Windows PowerShell 5.1 compatible, no
em dash characters, `$ErrorActionPreference = 'Stop'`, `Set-StrictMode -Version 3`.

Guard (first statement after parameters): continue only if `$env:USERNAME -eq 'WDAGUtilityAccount'`, or
`-Ci` is set and `$env:GITHUB_ACTIONS -eq 'true'`. Otherwise write `inside.ps1 changes system settings
(firewall, PATH, network profile) and only runs in Windows Sandbox or GitHub Actions.` to stderr and
`exit 30`. This keeps it from ever running on a developer or production machine.

Helpers:

- `Invoke-LabStep -Name <string> -Script <scriptblock>`: runs the block, catches exceptions, appends
  `{ name, status, duration_ms, detail, error }` to `$script:Steps`. A block may return a hashtable as
  `detail` and may call `Skip-LabStep '<reason>'` (throws a marker the helper turns into `skip`).
- `Write-Utf8NoBom -Path -Text`: `[IO.File]::WriteAllText($Path, $Text, (New-Object Text.UTF8Encoding $false))`
  (Windows PowerShell 5.1 `Set-Content -Encoding UTF8` writes a BOM).
- MCP client: `Start-McpSession -Exe -Arguments` creates a `System.Diagnostics.Process` with
  `UseShellExecute = $false`, `RedirectStandardInput = $true`, `RedirectStandardOutput = $true`,
  `RedirectStandardError = $false` (logs go to `--log-file` and the console),
  `StandardOutputEncoding = UTF8 without BOM`. `Send-McpRequest -Session -Method -Params` writes one line
  of `ConvertTo-Json -Compress -Depth 20` with an incrementing `id` and reads lines until a response with
  that `id` arrives, skipping notifications. Reading uses one pending `StandardOutput.ReadLineAsync()` task
  stored on the session object and `Task.Wait(ms)`, so a timeout never starts a second concurrent read.
  `Send-McpNotification` writes a line without `id`. `Stop-McpSession` closes stdin and waits up to 10 s
  for exit. Payloads are ASCII only (the .NET Framework stdin writer uses the console input encoding).
  Handshake: `initialize` with `{ protocolVersion: "2025-06-18", capabilities: {}, clientInfo: { name:
  "entangle-windows-lab", version: "1" } }`, then `notifications/initialized`.

Steps, in this order (names are fixed; they are the `result.json` step names):

| Step | Action | Pass condition |
|---|---|---|
| `environment` | record `[Environment]::OSVersion.Version`, `$PSVersionTable.PSVersion`, user, admin role (`WindowsPrincipal.IsInRole(Administrator)`) | always passes; detail only |
| `install` | set `$env:ENTANGLE_DOWNLOAD_BASE = "$LabRoot\in\dist"`, remove `ENTANGLE_VERSION` and `ENTANGLE_INSTALL_DIR`; run `powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$LabRoot\in\install.ps1"`, tee output to `out\install.log` | exit 0; output has `Entangle executable: <path>` with `<path>` = `$env:LOCALAPPDATA\Programs\entangle\bin\entangle.exe`; the file exists |
| `path` | read user `Path` from `[Environment]::GetEnvironmentVariable('Path','User')`; run `& $exe --version` | install dir present in user Path; version equals `expected.json` |
| `doctor_before` | `& $exe --data-dir <work>\plain doctor --json --no-network` (`<work>` is `C:\lab\work`, or `<LabRoot>\work` with `-Ci`; `plain` is an empty directory) | exit 0, 4 or 5 and JSON parses; firewall check code is `no_rule` or `firewall_off` (recorded) |
| `firewall_rule` | write `$env:TEMP\entangle-firewall.ps1` with the rule script from `docs/AGENT_SETUP.md:239-254` (both rules, `$exe` substituted), and the launcher from lines 261-270 as `$env:TEMP\entangle-firewall-launch.ps1`; run the launcher with `powershell.exe -NoProfile -ExecutionPolicy Bypass -File` | launcher exit 0 |
| `firewall_verify` | `Get-NetFirewallRule -DisplayName 'Entangle'` and its `Get-NetFirewallApplicationFilter`; same for `Entangle mDNS` with `Get-NetFirewallPortFilter`; import `NetSecurity` by full path if the cmdlet is not recognized (`docs/AGENT_SETUP.md:39-45`) | Enabled True, Direction Inbound, Action Allow, Profile Private, Program equals `$exe`; mDNS rule UDP 5353 |
| `network_profile` | `Get-NetConnectionProfile`; if a profile is not Private, `Set-NetConnectionProfile -InterfaceIndex <i> -NetworkCategory Private` | category Private afterwards; with `-Ci`, a failure becomes `skip` |
| `doctor_after` | same doctor command | firewall check status `ok` with code `ok`, or status `warn` with code `firewall_off` (M04 rates a disabled firewall profile as `warn`); with `-Ci` and a skipped `network_profile`, `warn` `profile_not_covered` is also accepted |
| `mcp_config` | write `$env:USERPROFILE\.omp\agent\mcp.json` = `{ "mcpServers": { "entangle": { "command": $exe, "args": ["serve"] } } }` (playbook 09 shape) with `Write-Utf8NoBom`; read back with `ConvertFrom-Json` | file has no BOM (first byte `0x7B`); `command` equals `$exe`; `args` equals `["serve"]` |
| `mcp_config_launch` | start the configured `command` with the configured `args` as an MCP session; `initialize`; `tools/list`; stop | `serverInfo` present; tool names include `find_entangled_particles`, `sync_entangled_state`, `observe_entangled_states`; process exits within 10 s after stdin closes |
| `link` | `& $labExe lab provision --nodes 2 --group lab --out <work>\fixtures` (exit 0); with `$env:ENTANGLE_LAB = '1'`, for node 1 and 2 start `& $labExe --data-dir <node-i> --name lab-node-<i> --link-port <port i> --bind-ip 127.0.0.1 --no-mdns --peer <peers> --log-format json --log-file <out>\logs\node-<i>.jsonl serve` (the M03 launch line; values from `lab.json`); poll `find_entangled_particles` on node 1 every second | within 30 s the other particle appears with `state: linked` and `path: direct` |
| `json_sync` | node 1 `sync_entangled_state` `{ particle_id: <node 2 id>, state: { lab: "windows", n: 1 } }`; node 2 `observe_entangled_states` `{ collapse: true }` | sync `delivered` true, `path` `direct`; observe `states[0].state` equals the sent object; `remaining` 0 |
| `status_running` | `& $labExe --data-dir <node-1> status --json` (with `ENTANGLE_LAB=1`) | exit 0, `running` true, `node.mode` `serve`, `node.identity` `persistent` |
| `shutdown` | `Stop-McpSession` for both | both exit within 10 s |
| `status_stopped` | same status command | exit 3, `running` false |

After the steps (also on unexpected errors, in a `finally`), write `result.json` to `out\result.json.tmp`
then rename to `out\result.json` (the host polls for the final name only).

### `result.json` schema (schema_version 1)

```json
{
  "schema_version": 1,
  "environment": "sandbox",
  "entangle_version": "entangle 0.8.0",
  "started_at": "2026-12-11T17:00:00Z",
  "finished_at": "2026-12-11T17:02:10Z",
  "os_version": "10.0.26100.0",
  "powershell_version": "5.1.26100.1",
  "is_admin": true,
  "overall": "pass",
  "steps": [
    { "name": "install", "status": "pass", "duration_ms": 5120, "detail": { "exe": "C:\\Users\\WDAGUtilityAccount\\AppData\\Local\\Programs\\entangle\\bin\\entangle.exe" }, "error": null }
  ],
  "doctor_before": { },
  "doctor_after": { }
}
```

| Field | Type | Values |
|---|---|---|
| `environment` | string enum | `sandbox`, `ci` |
| `overall` | string enum | `pass` when no step has `fail`, else `fail` |
| `steps[].name` | string enum | the 15 step names above, in that order; every name appears exactly once (a step not reached is `skip` with `error: "not reached"`) |
| `steps[].status` | string enum | `pass`, `fail`, `skip` |
| `doctor_before`, `doctor_after` | object or null | the parsed M04 doctor document |

A JSON Schema copy lives at `lab/windows/result.schema.json`; `run-lab.ps1` checks only `schema_version`,
`overall` and the step list, to stay dependency-free.

### CI job `windows-lab`

Added to `.github/workflows/ci.yml`:

```yaml
  windows-lab:
    runs-on: windows-latest
    timeout-minutes: 40
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
        with:
          key: windows-lab
      - name: Prepare lab inputs
        shell: pwsh
        run: powershell.exe -NoProfile -ExecutionPolicy Bypass -File lab\windows\run-lab.ps1 -PrepareOnly -LabRoot "$env:RUNNER_TEMP\lab"
      - name: Run inside steps on the runner
        shell: pwsh
        run: powershell.exe -NoProfile -ExecutionPolicy Bypass -File lab\windows\inside.ps1 -LabRoot "$env:RUNNER_TEMP\lab" -Ci
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: windows-lab-result
          path: ${{ runner.temp }}/lab/out
```

`inside.ps1 -Ci` exits 0 when `overall` is `pass`, else 1, so the job fails on any failed step. What the
runner covers and what it does not:

| Concern | Sandbox | `windows-latest` |
|---|---|---|
| Pristine image, no prior Entangle | yes | yes [INFERENCE: runner images do not ship Entangle] |
| `install.ps1` from a local package, user PATH | yes | yes |
| Firewall rule creation (admin, no prompt) | yes (admin user) | yes (admin, UAC disabled, per GitHub docs) |
| Network profile change to Private | yes | maybe; [INFERENCE] the Azure VM profile may refuse; step becomes `skip` |
| Two processes link and sync over MCP | yes | yes |
| Windows Firewall actually enforcing | yes [INFERENCE] | unknown; doctor reports `firewall_off` if disabled |

### One-time human setup (`lab/windows/README.md`)

1. Confirm the edition is Pro, Enterprise or Education (`Settings > System > About`), and that
   virtualization is enabled in firmware.
2. In an elevated PowerShell, run a file `enable-sandbox.ps1` containing:
   ```powershell
   Enable-WindowsOptionalFeature -FeatureName 'Containers-DisposableClientVM' -All -Online
   ```
   with `powershell.exe -NoProfile -ExecutionPolicy Bypass -File enable-sandbox.ps1`, then reboot.
3. Start Windows Sandbox once from the Start menu and close it, to confirm it works.

Agents never perform these steps; `run-lab.ps1` exits 20 and prints the README path when the feature is
missing.

Per run (agent or human): `powershell.exe -NoProfile -ExecutionPolicy Bypass -File lab\windows\run-lab.ps1`.
Close any open Sandbox first (only one instance).

## Implementation steps

1. `install.ps1` local directory source, `docs/SETUP.md:40` wording. Verify manually with a local folder
   in both Windows PowerShell 5.1 and PowerShell 7 (`-File` scripts), and record the result in the PR.
   While Windows Sandbox is running during development, record its process names with
   `Get-Process -Name '*Sandbox*'` and put them into `run-lab.ps1` step 1 and step 11.
2. `lab/windows/entangle.wsb`, `lab/windows/result.schema.json`, `.gitignore` entry `lab/windows/.run/`
   (the default lab root is already under the ignored `target`).
3. `lab/windows/inside.ps1`: guard, helpers, MCP client, steps `environment` through `doctor_after`.
4. `inside.ps1` steps `mcp_config` through `status_stopped`, `result.json` writer.
5. `lab/windows/run-lab.ps1` with all parameters and exit codes.
6. `lab/windows/README.md` (human setup, usage, exit-code table, troubleshooting: timeout means look at
   the Sandbox console window).
7. CI job `windows-lab`.
8. Playbook 09 "It worked if": replace "The Windows setup and firewall path was not run locally" with a
   sentence pointing to the lab and its last verified date, once a run passes.

## Tests

| Test | Where | Tier | Asserts |
|---|---|---|---|
| `run-lab.ps1` full run | developer workstation with Sandbox | T3 | exit 0; `result.json` `overall: pass`, all 15 steps `pass` |
| `windows-lab` CI job | GitHub `windows-latest` | T3 reduced | exit 0; steps `install`, `firewall_rule`, `firewall_verify`, `mcp_config`, `mcp_config_launch`, `link`, `json_sync`, `status_running`, `status_stopped` pass; `network_profile` pass or skip |
| guard refusal | developer workstation, no Sandbox | T0 manual | `powershell.exe -NoProfile -ExecutionPolicy Bypass -File lab\windows\inside.ps1` exits 30 and changes nothing |
| install local source, Windows PowerShell 5.1 and 7 | developer workstation | T0 manual | `install.ps1` with `ENTANGLE_DOWNLOAD_BASE` set to a local folder and `ENTANGLE_INSTALL_DIR` set to a temp folder installs and prints `Entangle executable:` |
| checksum mismatch | developer workstation | T0 manual | tampered zip makes `install.ps1` throw `SHA-256 mismatch for entangle-x86_64-pc-windows-msvc.zip` |
| `--version` check without Sandbox | `run-lab.ps1 -PrepareOnly` | T0 | exit 0, `in\dist\SHA256SUMS` has one line matching the install.ps1 regex |

## Acceptance

- On a workstation with Windows Sandbox enabled: `powershell.exe -NoProfile -ExecutionPolicy Bypass -File
  lab\windows\run-lab.ps1` exits 0 within 15 minutes, `target\windows-lab\out\result.json` has
  `"overall": "pass"`, `doctor_before.checks` firewall code `no_rule`, `doctor_after.checks` firewall
  status `ok`.
- With the Sandbox feature disabled, the same command exits 20 with the documented message.
- With a Sandbox already open, it exits 21.
- The `windows-lab` CI job is green and uploads `windows-lab-result`.
- `git grep -nE -- "(powershell(\.exe)?|pwsh)[^|]* -Command" lab/windows .github/workflows` prints nothing
  (every PowerShell invocation uses `-File`).

## Risks and open questions

- DECISION NEEDED: `Networking` in the `.wsb`. Recommended default: `Enable`, needed for a connection
  profile so the firewall profile logic is exercised. Alternative: `Disable` for a smaller attack surface;
  then `network_profile` and the firewall profile comparison are skipped. The guest runs only our own
  binaries and listens on the Hyper-V default switch NAT, not the LAN [INFERENCE].
- DECISION NEEDED: ship the `install.ps1` local-directory change (public, user-visible behavior) or rely
  on `file:///` URIs, which work only in Windows PowerShell 5.1 (measured above). Recommended default: ship
  the change; it is small, documented as for testing, and keeps checksum verification.
- [INFERENCE] The logon command runs elevated (the container user is an administrator and Sandbox has no
  UAC prompt flow). The `environment` step records `is_admin`; if it is false, `firewall_rule` fails with a
  clear error and the spec must switch the logon command to a scheduled task as SYSTEM.
- [INFERENCE] Starting a `.wsb` through `Start-Process` returns before the Sandbox is ready; readiness is
  detected only through `result.json`. The 900 s default covers a cold first boot.
- `wsb exec` cannot return output and needs an active session (Microsoft docs), so it is not used to drive
  steps; the logon command plus mapped folders is the control channel.
- Hosted runners may change their firewall or profile defaults; the CI expectations accept `firewall_off`
  and a skipped profile change, and the artifact shows which case ran.
- Windows Sandbox is a single instance: the lab cannot run while the developer uses Sandbox for something
  else, and two agents cannot run it in parallel on one machine.
