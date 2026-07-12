# local-ai-memory-fleet

*The fleet/node companion to `local-ai-memory` (sibling folder) — the
remote-access layer, kept apart on purpose.*

This repo holds the pieces of the AI Memory Stack that reach beyond one
machine: turning a box into an always-on node, and driving the agent in a
persistent terminal cockpit.

- **`ai-memory-remote.sh`** (v2.10) — remote access & always-on setup for
  stack nodes. Role-aware (MAIN / NODE / SOLO): it sets up SSH + your public
  key, analyzes your connection and recommends a remote-access path —
  **WireGuard (fully local) first**, Tailscale for convenience or behind
  CGNAT, an optional Cloudflare DNS updater for dynamic IPs — plus a
  no-sleep + auto-restart power profile and a printed identity block.
- **`ai-memory-mux.sh`** (v1.2) — launches the agent in a mouse-driven
  two-pane tmux split (agent + terminal), with an ingest-on-start sweep of
  fast local sources so every session begins with a fresh vault index.
- **`ADVANCED-NETBOOT.md`** — a design **sketch** (not built) for zero-touch
  PXE/netboot provisioning of many machines at once.

> ## Status — read this first
>
> This is the **UNPROVEN, dangerous layer** of the family.
> **`ai-memory-remote.sh` has only ever run in a VM.** It edits `sshd`, and a
> mistake there is a *silent lockout of a possibly-headless box*, not a red
> error.
>
> Its guard-rails, as implemented:
>
> - Disabling SSH password auth is **interactive-only** — `--yes` can never
>   do it, and it happens only after a machine-verified key login.
> - `sshd_config` is **backed up and auto-restored** if the change goes wrong.
> - A **root-owned 15-minute auto-revert** is armed before the flip and is
>   never cancelled by the script itself.
>
> None of that has been exercised on a real remote node. **First-run rule:
> run it with a screen/console attached and keep a second way in.**

## Why a separate repo

Split out of `local-ai-memory` in July 2026 so the main product contains
**nothing that can lock you out of a machine**. Everything here is the same
posture as the main repo: **MIT, unsupported, GitHub issues off** — read the
code before you run it, fork it freely, no expectations either way.

Note: these scripts still expect the main stack's vault and agent to exist —
install and configure `local-ai-memory` first.
