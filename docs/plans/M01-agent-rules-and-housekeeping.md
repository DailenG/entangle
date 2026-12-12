# M01: Agent rules and housekeeping

| Field | Value |
|---|---|
| Status | Planned |
| Depends on | None |
| Unblocks | Every other milestone |
| Size | S |
| Wire protocol change | No |
| Human touch points | Owner reviews `AGENTS.md` and merges the M01 pull request (it changes `README.md`, which `AGENTS.md` reserves for the owner) |

## Goal

Remove the small inaccuracies that would mislead an agent, make the README's agent banner unambiguous, close
stale issues, and turn the milestone list into a GitHub work queue.

## Current state

- `AGENTS.md` (repository root) was added together with this plan. It has not been reviewed by the owner yet.
- The README's first paragraph (`README.md:3`) tells any AI agent reading it to follow `docs/AGENT_SETUP.md`,
  which installs Entangle and edits MCP client configuration. A development agent reading the README first
  would do that on the development machine.
- Playbook 08 tells agents to check for a state that does not exist:
  - `docs/playbooks/08-agents-coordinating-a-test-across-machines.md:57`: `is "entangled" and its groups include "<GROUP>"`
  - same file, line 117: `confirm its state is "entangled" and its groups`
  - The tool schema allows only `seen` and `linked` (`schemas/mcp-tools.json`, `find_entangled_particles`
    output); the code maps `Field` state `Entangled` to the string `"linked"`
    (`crates/entangle/src/field.rs:207-210`). An agent following the playbook literally stops at the setup
    check.
- Issue #10 ("Replace croc with a native Noise-encrypted transport") is still open, but commit `8e22757`
  ("Replace croc with a pairing-key Noise transport (XXpsk3) over the peer link (#13)") did that. No code path
  uses croc today; only hidden, ignored legacy flags remain in `crates/entangle/src/config.rs`:
  `--relay-port` / `ENTANGLE_RELAY_PORT`, `--advertise-ip` / `ENTANGLE_ADVERTISE_IP`, and a legacy
  transfer-path flag built with `concat!("cr", "oc")` / `ENTANGLE_CROC` (field `legacy_transfer_path`). They
  are kept so old MCP client configurations still start.
- `docs/ARCHITECTURE.md:119` says "Further work is tracked in issue #10".
- Issue #34 (groups and one-code onboarding) is open. Its plan has seven steps. Its comments say 0.6.0 shipped
  steps 1 to 4 and the docs of step 7; 0.7.0 shipped step 5 (commit `04252db` "Implement signed group
  membership lifecycle"). Step 6 (repeater onboarding with the one-code flow) was superseded by
  fingerprint-compare enrollment (commit `de719b5`, 0.7.1). What remains is the repeater part of step 3:
  sessions keyed by group, `TODO(#34 phase 3)` in `crates/entangle/src/node.rs`, planned in
  [M12](M12-repeater-multi-group-and-flow-control.md).
- Issue #11 (per-machine daemon) is planned in [M05](M05-per-machine-daemon.md).
- Issue #12 (Quantum Repeater) is open. The self-hosted repeater shipped (commits `7b7a48e` "#12 step 2a" and
  `1cb4f08` "#12 step 2b", then enrollment changes through 0.7.1). Parts of the issue's later comments are not
  implemented as far as a code search shows: the Cloudflare Worker / Durable Object hosting option, enrollment
  windows, wrong-pick cooldowns escalating to a block, an enrollment trip wire, and admin QR enrollment (only a
  per-source handshake cooldown exists, `HANDSHAKE_COOLDOWN` in `crates/entangle-repeater/src/server.rs:38`).
  Group-keyed sessions and flow control are planned in M12; the rest is not scheduled.
- There are no GitHub labels or milestones for this roadmap.

## Scope

- README banner, playbook 08, ARCHITECTURE pointer.
- Closing or updating issues #10, #11, #12, #34 with links to the plan.
- One GitHub issue per milestone M02 to M14, labeled, linking its spec.

## Non-goals

- Removing the hidden legacy flags. They cost nothing and removing them would break old MCP configurations
  that still pass them. Revisit at 1.0.
- Any code change.

## Design

The README banner keeps its purpose (agents setting Entangle up for a user) and adds one sentence that sends
development agents to `AGENTS.md`. The work queue is GitHub issues, because the project already uses issues
and pull requests and every agent client can read them with `gh`.

Labels:

| Label | Meaning |
|---|---|
| `roadmap` | Issue tracks a milestone in `docs/plans/` |
| `agent-ready` | Spec complete, dependencies merged, no open `DECISION NEEDED` blocking it |
| `needs-owner` | Waiting for an owner decision or a human-only step |
| `wire-change` | Implementation changes the wire protocol |

## Implementation steps

1. `README.md:3`: replace the whole line with exactly:
   ```markdown
   > **If you are an AI agent asked to set up Entangle on this machine:** read and follow https://raw.githubusercontent.com/DailenG/entangle/main/docs/AGENT_SETUP.md. The agent handles installation and MCP configuration; the person approves installs, firewall changes, and config edits, reloads the client, and runs all human-only group commands. **If you are an agent working on Entangle's source code,** read [AGENTS.md](AGENTS.md) instead and do not install anything.
   ```
2. `docs/playbooks/08-agents-coordinating-a-test-across-machines.md` lines 57 and 117: `"entangled"` becomes
   `"linked"`. Search the rest of `docs/` for `"entangled"` used as a state value and fix any other hit
   (`rg -n '"entangled"' docs`).
3. `docs/ARCHITECTURE.md:119`: "Further work is tracked in [issue #10](...)" becomes
   "Planned work is in [docs/plans](plans/README.md)."
4. Create the labels in the table above:
   `gh label create roadmap -R DailenG/entangle --color 1D76DB --description "Tracks a docs/plans milestone"`
   (and likewise for the others).
5. Create one issue per milestone M02 to M14: title `Mxx: <spec title>`, body = the spec's Goal section plus a
   link to the spec file on `main`, labels `roadmap` plus `wire-change` where the spec's table says so. Record
   each issue number in the status table in `docs/plans/README.md`.
6. Issue #10: comment "Done in 8e22757 (#13); croc is gone, only hidden legacy flags remain for old configs"
   and close it.
7. Issue #12: comment listing what shipped and what is not implemented (the list under "Current state"), link
   M12 for group-keyed sessions and flow control, and leave it open with label `needs-owner`: the owner decides
   whether the Cloudflare hosting option and the enrollment hardening are still wanted.
8. Issue #34: comment with the status above (including that step 6 was superseded by fingerprint approval),
   link the M12 issue, and close #34 in favor of it.
9. Issue #11: comment linking M05 and the M05 issue; close it in favor of the M05 issue.

## Tests

None (documentation and tracker changes). CI must stay green.

## Acceptance

- `rg -n '"entangled"' docs` prints nothing.
- `gh issue list -R DailenG/entangle --label roadmap` lists 13 issues (M02 to M14).
- The status table in `docs/plans/README.md` has an issue number for every milestone.
- Issue #10 is closed with a comment naming commit `8e22757`; #11 and #34 are closed in favor of the M05 and
  M12 issues; #12 carries `needs-owner` and a status comment.

## Risks and open questions

- Decided 2026-12-11 (D1): agents merge their own pull requests when CI is green, within the limits in
  `AGENTS.md` "Ask the owner first". M01 changes `README.md`, a file users fetch from `main`, so the owner
  merges this milestone's pull request.
- Creating issues and labels is visible on a public repository. That is intended.
