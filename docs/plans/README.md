# Entangle roadmap: plans and milestone specs

This folder holds the plan for Entangle's next stage and one implementation spec per milestone. The specs are
written for an agent (or a person) who has none of the conversations that produced them: each one states the
current code facts with `path:line` citations, the design, ordered implementation steps, the tests to add and
the acceptance commands.

Start with [`AGENTS.md`](../../AGENTS.md) at the repository root. It defines what an agent may do alone and
where it must stop.

> Every citation was checked at commit `a33763e` (version 0.7.1, protocol 5, 2026-12-11). Line numbers drift
> as code changes; when a cited line no longer matches, find the named symbol, and treat the code as the fact.

## Goals

1. **Make Entangle easy for agents to use well.** Port the MCP layer to the official Rust SDK, run one node per
   machine that many agent sessions share, report progress, send folders, and let a person or agent approve
   what arrives.
2. **Make development and testing nearly autonomous.** An agent should be able to build, test and prove a
   change across several processes, networks and Windows without a person at each machine. The person's
   remaining work is a short list of one-time setups, owner decisions, reviews and releases.
3. **Keep the security model intact.** Group membership stays the trust boundary, human-only commands stay
   human-only on real machines, and received content stays data, never instructions.

## Principles

- **Sandbox autonomy, production consent.** Anything that touches a real machine's trust (a real group, a
  host firewall, a hosted repeater, a release) stays human. Anything that uses throwaway keys on throwaway
  networks (temporary data dirs, loopback, containers, Windows Sandbox, the dedicated lab group) is the
  agent's to run, repeat and break.
- **Port features, not code bases.** Ideas come from
  [`leovoon/localsend-mcp-rust`](https://github.com/leovoon/localsend-mcp-rust) (MIT): the `rmcp` SDK,
  progress notifications, folder transfer with hardened paths, an approval queue, per-interface multicast
  diagnostics. Its trust model (no authenticated identity, accept-any-certificate TLS, agent-editable
  configuration) is deliberately not adopted. Copied code keeps its MIT notice.
- **Wire changes are rare and deliberate.** Every change to bytes on the wire needs owner approval; M10 and
  M11 share one protocol bump (or one negotiation mechanism, see decision D2).
- **No consumer-specific features.** Downstream needs inform the design (see "Downstream use cases"), but
  coordination features are not built until a consumer commits (M14).

## Baseline facts (2026-12-11)

| Fact | Value |
|---|---|
| Commit | `a33763e` "fix: verify repeater identity during enrollment" |
| Version / protocol | 0.7.1 / `PROTOCOL_VERSION = 5` (`crates/entangle-core/src/lib.rs:10`) |
| MCP | Hand-written JSON-RPC over stdio, `MCP_PROTOCOL_VERSION = "2025-06-18"` (`crates/entangle-mcp/src/lib.rs:16`), 3 tools |
| MSRV / edition | `rust-version = "1.89"`, edition 2021 (`Cargo.toml`) |
| Tests | 189 pass, 1 ignored (`entangle-resonance` `tests::live_loopback_discovery`, real mDNS; it passes when run with `--ignored` on the Windows dev workstation) |
| Cold `cargo test --workspace` | about 2.5 minutes on the Windows dev workstation (rustc 1.100.0) |
| CI | `ci.yml`: fmt, clippy `-D warnings`, test on Ubuntu; build and test on Windows and macOS; `docker build .`. Last run on `main` green (2026-10-20). |
| Release | `release.yml` publishes on any pushed `v*` tag (5 targets) |
| Dev workstation | Windows 11, `gh` installed, WSL present, Docker not installed |
| `rmcp` | latest 3.13.0 (Apache-2.0, Rust 1.88); specs pin `=3.13.0` |

## Test tiers

| Tier | What it proves | Where | Human needed | Milestone |
|---|---|---|---|---|
| T0 | Units, wire formats, in-process loopback links and repeater | `cargo test --workspace`, CI | No | exists |
| T1 | Real `entangle serve` processes driven over MCP | Any machine, CI | No | [M03](M03-lab-fixtures-and-process-e2e.md) |
| T2 | Real mDNS, two subnets, repeater between them, loss, partitions | Docker Compose, CI on Ubuntu | Once (local Docker) | [M06](M06-container-network-lab.md) |
| T3 | Windows install, firewall rule, MCP client registration | Windows Sandbox; `windows-latest` runner | Once (enable Sandbox) | [M07](M07-windows-sandbox-lab.md) |
| T4 | Real machines and networks, long-running | Dedicated lab group and lab daemons | Once per host | [M08](M08-real-machine-lab.md) |

## Milestones

| ID | Spec | Depends on | Size | Wire change | Status | Issue |
|---|---|---|---|---|---|---|
| M01 | [Agent rules and housekeeping](M01-agent-rules-and-housekeeping.md) | none | S | No | Planned | |
| M02 | [rmcp SDK port](M02-rmcp-sdk-port.md) | M01 | M | No | Planned | |
| M03 | [Lab fixtures and process E2E (T1)](M03-lab-fixtures-and-process-e2e.md) | M02 | L | No | Planned | |
| M04 | [Status, doctor, structured logs](M04-status-doctor-and-structured-logs.md) | M01 | M | No | Planned | |
| M05 | [Per-machine daemon (issue #11)](M05-per-machine-daemon.md) | M02, M03, M04 | L | No (new local IPC) | Planned | |
| M06 | [Container network lab (T2)](M06-container-network-lab.md) | M03, M04 | M | No | Planned | |
| M07 | [Windows Sandbox lab (T3)](M07-windows-sandbox-lab.md) | M03, M04 | M | No | Planned | |
| M08 | [Real-machine lab (T4)](M08-real-machine-lab.md) | M03, M04, M05 | M | No | Planned | |
| M09 | [Transfer progress](M09-transfer-progress.md) | M02 | M | No | Planned | |
| M10 | [Multi-file and folder sync](M10-multi-file-and-folder-sync.md) | M02 (M09 soft) | L | Yes (v6, see D2) | Planned | |
| M11 | [Receive policy and approvals](M11-receive-policy-and-approvals.md) | M02, M10 | L | Yes (shares v6) | Planned | |
| M12 | [Repeater multi-group and flow control](M12-repeater-multi-group-and-flow-control.md) | none (M06 for T2 checks) | L | Repeater only, additive | Planned | |
| M13 | [LocalSend coexistence](M13-localsend-coexistence.md) | none | S | No | Planned | |
| M14 | [Multi-session addressing (study)](M14-multi-session-addressing-study.md) | M05 | S | No | Planned | |

Status values: `Planned`, `Agent-ready`, `In progress`, `In review`, `Done`, `Deferred`. Update the row in the
same pull request that changes the state.

```mermaid
flowchart LR
  M01 --> M02
  M01 --> M04
  M01 --> M12
  M01 --> M13
  M02 --> M03
  M02 --> M09
  M02 --> M10
  M03 --> M05
  M04 --> M05
  M02 --> M05
  M03 --> M06
  M04 --> M06
  M03 --> M07
  M04 --> M07
  M05 --> M08
  M05 --> M14
  M09 -.-> M10
  M10 --> M11
  M06 -.-> M12
```

### Suggested waves

Milestones in one wave can run in parallel (separate branches; each touches mostly different files).

| Wave | Milestones | Notes |
|---|---|---|
| 0 | M01 | Documentation and GitHub issues only |
| 1 | M02, M04, M12 (T0 parts), M13, M10 step 1 | M10 step 1 (Windows-safe `sanitize_name`) has no wire change and can ship alone; see M10 "Risks and open questions" |
| 2 | M03, M09 | Both need M02 merged |
| 3 | M05, M06, M07, M10 | M05 is the largest single item |
| 4 | M08, M11, M14 | M08 needs the person for one setup session per host |

`M02`, `M09`, `M10` and `M11` all touch `crates/entangle-mcp` and `schemas/mcp-tools.json`; land them in
order rather than in parallel. `M05` and `M03` both touch `crates/entangle/src/main.rs`.

## Owner decisions

Each spec ends with `DECISION NEEDED` items and a recommended default. Items not listed here can proceed on
their default. The items below change scope or are hard to reverse. The owner answered all of them on
2026-12-11: D1 differs from the spec's recommendation, D2 to D11 take the recommended answer.

| ID | Decision | Answer | Blocks |
|---|---|---|---|
| D1 | May agents merge their own pull requests when CI is green? | Decided 2026-12-11: yes. Agents merge their own pull requests once every CI check on the latest commit passed, except pull requests that `AGENTS.md` "Ask the owner first" reserves for the owner (wire changes, version bumps, files served to users from `main`, `.github/`). The spec had recommended that the owner merge | All |
| D2 | One protocol v6 bump shared by M10 and M11, or an additive negotiated feature list (`Manifest.features`, M14) that stays on protocol 5 | Decided 2026-12-11, as recommended: M10/M11 share one v6 bump in one release. M14: add an empty `features` field in the next release that touches `entangle-core` either way. If the field has shipped before M10 step 2, M10/M11 may negotiate through it instead of bumping | M10, M11, M14 |
| D3 | Lab tooling packaging: cargo feature `lab` or separate `entangle-lab` binary | Decided 2026-12-11, as recommended: cargo feature `lab`, with a CI check that release binaries reject `lab` | M03, M06, M07, M08 |
| D4 | Windows firewall check in `doctor`: add the `windows` crate (COM API) or shell out to PowerShell | Decided 2026-12-11, as recommended: the `windows` crate behind `cfg(windows)` | M04 |
| D5 | Change `install.ps1` to accept a local directory as its source (public behavior); `file:///` works only in Windows PowerShell 5.1, not in PowerShell 7 | Decided 2026-12-11, as recommended: ship the change, documented as for testing, checksum verification kept. `install.ps1` is served from `main`, so the owner merges this pull request (D1) | M07 |
| D6 | Are `entangle service install` and `uninstall` human-only (TTY gate) like group commands? | Decided 2026-12-11, as recommended: not TTY-gated (per-user autostart only); `AGENT_SETUP.md` lists them as needing the person's approval; never run against a real data root in tests | M05, M08 |
| D7 | Release numbering for the daemon release | Decided 2026-12-11, as recommended: `0.8.0` with protocol 5 unchanged | M05 |
| D8 | Repeater wire change sign-off and the default per-stream window | Decided 2026-12-11, as recommended: the owner signs off the wire change in the M12 pull request; 512 KiB window; 8 groups per session | M12 |
| D9 | Default receive policy and whether agents may approve pending syncs | Decided 2026-12-11, as recommended: groups without a policy keep today's behavior; `agent_may_approve: true` in the recommended policy | M11 |
| D10 | Should coordination features (presence, session addresses, leases) live in Entangle at all? | Decided 2026-12-11, as recommended: keep Entangle a transport plus minimal hooks; revisit only with a committed consumer | M14 |
| D11 | Build a LocalSend bridge into Entangle? | Decided 2026-12-11, as recommended: no; document side-by-side use first | M13 |

A changed answer is recorded in this table with its date, in the pull request that first depends on it.

## Downstream use cases

A downstream IT-operations tool is evaluating ways for several people's agent sessions to notice overlapping
work. It may use Entangle, a central service, or neither; that decision is made outside this repository. What
it has told us, stated generically:

- Overlap is infrequent, but it happens, and it is costly when it does.
- Urgent incidents are the common case: more than one person responds at once ("leap first, ask questions
  later"), so any coordination must never block an urgent action on a round trip.
- Two sessions can be working two different tasks (for example, two tickets) that touch the same target,
  such as one managed server. The sessions may run on different people's machines or on one machine, so
  overlap has to be matched by target, not by task.
- People work from different networks.

How this plan accommodates it without building for it:
- M05 gives one daemon per machine with many MCP sessions, which every option needs.
- M12 makes a machine reachable through the repeater for all of its groups.
- M14 compares session sub-addresses, topic broadcast, presence beacons and leases against a central
  service, and recommends the smallest change that keeps those options open. Nothing in M14 is built until a
  consumer commits in an issue here.

## One-time human setup

| Step | Needed by | Notes |
|---|---|---|
| Review `AGENTS.md` | M01 | Before any agent work; D1 to D11 were answered 2026-12-11 |
| Install Docker (Docker Engine inside WSL 2, or Docker Desktop) on the dev workstation | M06 local runs | CI needs nothing |
| Enable Windows Sandbox and reboot | M07 local runs | Windows Pro, Enterprise or Education; virtualization on |
| Per lab host: install the lab daemon, add the scoped firewall rule, run `group create` / `group join` for the lab group | M08 | Exact checklist in M08 |
| Approve protocol and repeater wire changes | M10, M11, M12 | Via D2 and D8 |
| Tag releases | Every release | Agents never push `v*` tags |

## Background

The plan came from an assessment of Entangle next to `localsend-mcp-rust` (an MCP server for the LocalSend
protocol). Summary of what each project brings:

| | Entangle | localsend-mcp-rust |
|---|---|---|
| Identity and trust | Persistent Noise static key, signed group membership | Ephemeral certificates, client accepts any certificate |
| Reach | LAN plus the Quantum Repeater | One LAN |
| MCP layer | Hand-written, schema kept by hand | `rmcp` with generated schemas, stdio and Streamable HTTP |
| Payloads | One JSON value or one file per sync | Up to 1000 files or a folder, text push |
| Inbound | Auto-accepted from members, persistent inbox | Approval queue with a 60 s timeout |
| Diagnostics | Logs | Per-interface multicast errors with OS errno |
| Tests | Unit, in-process multi-node, loopback repeater; CI on three OSes | Unit tests only; no CI |
