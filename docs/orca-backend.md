# Orca runtime backend

Orca is an experimental macOS backend in which the Orca app owns both the task worktree and terminal endpoint.
The crewmate harness remains the agent process launched inside that endpoint.
Firstmate agents load [`firstmate-orca`](../.agents/skills/firstmate-orca/SKILL.md) before operating or recovering this backend.

## Setup

Pick Orca when you already use the Orca macOS app and want Orca-managed worktrees and terminals instead of Treehouse plus a session multiplexer.
Orca is macOS-only and explicit-only.

Prerequisites:

- `/Applications/Orca.app` installed, running, and ready.
- The `orca` CLI, installed with `brew install orca`.
- The universal harness and toolchain requirements in [`configuration.md`](configuration.md#toolchain).

Select Orca with local `config/backend` containing `orca`, `FM_BACKEND=orca` for one launch, or an explicit request to Firstmate.
It is never auto-detected.

Before any spawn mutates repository state, Firstmate requires `orca status --json` to report `reachable=true` and `state="ready"`.
The first task for a project registers that repository with `orca repo add --path` when needed.
No manual repository registration is required.

Open the Orca app to watch a task's terminal.
Routine supervision uses the recorded endpoint through `bin/fm-peek.sh <id>` and `FM_HOME=<home> bin/fm-send.sh <id> '<text>'`.
Enter, Ctrl-C, Escape, and Ctrl-U are supported; Escape and Ctrl-U travel as raw terminal bytes.

`config/launch-env-allowlist` alone cannot scope worker credentials on Orca, because allowlisted values resolve from the Orca terminal's own environment.
When scoped worker credentials live in a tmux session, configure the [Orca environment source](configuration.md#orca-environment-source-configlaunch-env-tmux-session).

## Task shape and metadata

Each task has one Orca-managed git worktree and one Orca terminal.
`fm-spawn.sh` does not call Treehouse for Orca tasks.
The normal isolation and unlanded-work refusal rules still apply.

```text
backend=orca
window=fm-<id>
terminal=<orca terminal handle>
orca_worktree_id=<orca repo id>::<absolute worktree path>
worktree=<absolute Orca worktree path>
```

`window=` remains the caller-facing Firstmate alias.
`terminal=` and `orca_worktree_id=` are the backend authority used by operation and cleanup paths.
Orca returns `orca_worktree_id=` as that composite of the Orca repo id and the worktree path, and cleanup validation requires both halves rather than treating the value as a simple name.

`orca_worktree_id=` is issued by Orca and recorded verbatim, so firstmate treats it as an opaque selector and accepts both the legacy bare-id form and the current `<repo-id>::<absolute-worktree-path>` compound form, whose path half may contain spaces and ordinary filesystem punctuation.
A recorded id that is empty, whitespace-fringed, control-character-bearing, ambiguously double-separated, or non-absolute in its path half is refused as malformed and the task state is preserved.

## Secondmates

A secondmate on Orca shows up in the Orca app as its own project.
`fm-spawn.sh <id> <home> --secondmate --backend orca`, or a home whose `config/backend` is `orca`, registers the secondmate home itself with `orca repo add --path` and opens one terminal in that project's main worktree.
Firstmate never creates or removes an Orca worktree for a secondmate.
The agent runs directly in that terminal, never inside tmux, so its terminal title stays visible to Orca.

```text
backend=orca
window=fm-<id>
terminal=<orca terminal handle>
orca_worktree_id=<orca repo id>::<absolute home path>
worktree=<absolute home path>
home=<absolute home path>
```

The secondmate lifecycle works as it does on tmux.
`bin/fm-control.sh <id> interrupt|exit|relaunch`, `fm-send.sh` doorbells, `fm-crew-state.sh`, and the watcher's liveness tick all read the recorded terminal.
Agent state comes from the terminal's pty: `orca terminal show` names it, Orca's session inventory (`orca diagnostics memory`) names its process, and that shell's foreground process group decides `alive`, `dead`, or `ambiguous`.
A closed terminal, or a handle the running Orca no longer knows, reads `missing`.
That never proves the agent gone, so `exit` and `relaunch` refuse it, and the session-start liveness sweep respawns the secondmate instead.
The respawn, like every Orca secondmate launch, refuses while any session in the home's Orca project still runs an agent or cannot be read, so a terminal whose handle went stale is never joined by a second supervisor.
Retirement through `fm-teardown.sh` closes the terminal, removes the home, and then forgets the home's Orca project with `orca project setup-delete --force`, which keeps files on disk; a failure to forget only warns.

An existing tmux secondmate moves to Orca in place with `bin/fm-control.sh <id> relaunch --backend orca`, and an Orca secondmate moves to Rex with `--backend rex`.
Both moves prove the old agent stopped first, open the new endpoint, republish the record on it, and only then close the old tmux window or Orca terminal ([`agent-control.md`](agent-control.md#transactional-relaunch)).
They are the only backend moves; ships and scouts keep the backend they were dispatched on.

## Current lifecycle and safety

Spawn registers the repository, creates an independent worktree, reuses only the verified `result.terminal.handle` returned by Orca or creates a terminal explicitly, installs harness hooks, records metadata, and launches the selected harness.
Exact command flags and response parsing are owned by `bin/backends/orca.sh` and script help.

`fm-peek.sh` reads with `orca terminal read`.
An ordinary metadata-routed `fm-send.sh` text steer becomes a durable steering-inbox record, and only its best-effort constant doorbell passes through Orca's submit machinery.
On the typed plane, `fm-send.sh` verifies composer clearance through the fleet-wide classifier in `bin/fm-composer-lib.sh`, retrying Enter without retyping when a slash popup first fills an argument placeholder.
The composer read is one bounded read of the rendered screen (`orca terminal read --screen`), never the accumulated stream and never paged backward into scrollback, so a stale startup banner cannot compete with the bottom-anchored composer.
The stream is not the screen: it keeps stale repaint fragments and can lose the composer row, so it read an idle omp mate as `unknown` and omp with `/` typed as `empty`; a read Orca does not label `source: screen` therefore reads `unknown`.
A bare shell row is `unknown`, not an empty agent composer, and plain-text captures degrade a glyph row carrying trailing text to `unknown` rather than a false `pending`.
The watcher has no native Orca busy signal, so each harness adapter's semantic lifecycle supplies worker state.
Grok retains its isolated rendered-tail fallback.
AGY's readiness gate and busy reads use Orca's rendered screen rather than its output stream; [`verification/agy.md`](verification/agy.md) "Orca startup and busy reads" owns the evidence.

Cleanup keeps all shared Firstmate safety checks.
A scout still requires its report and completed decision inventory.
A ship still refuses dirty or unlanded work.
Before release, cleanup resolves the recorded Orca worktree id and verifies its path matches the recorded worktree path.
A missing, unreadable, or mismatched identity preserves metadata and stops rather than deleting anything.
After those checks, Firstmate closes the exact terminal and releases the exact worktree with Orca's worktree command.
It never raw-deletes an Orca worktree.
A close the CLI never attempted, because `orca` is not on the path, stops cleanup with the metadata intact even under `--force`: removing those records would leave nothing on disk naming a terminal that may still be live.
Reinstall the CLI and rerun; [`verification/runtime-backends.md`](verification/runtime-backends.md) "Endpoint close" owns what this arm can and cannot prove about its own close.

## Active limits

- Orca is macOS-only and explicit-only.
- The app must be running and report ready.
- The away-mode supervision daemon (`bin/fm-supervise-daemon.sh`) does not run on an Orca supervisor, so a secondmate on Orca supervises its own fleet through its ordinary session.
- A secondmate's Orca terminal that Orca no longer knows cannot be reclaimed in place; the liveness respawn opens a new one after the home's sessions read agent-free.
- Orca exposes no stable CLI version or protocol marker, so readiness is the compatibility gate rather than a version floor.
- Only the verified terminal-handle and worktree result fields are accepted; speculative response shapes are rejected.
- Orca's worktree shape is unverified against the spawn-time Claude workspace-trust check in `bin/fm-claude-trust.sh`, which refuses any path that is not a linked git worktree sharing the project's git common dir, so a claude spawn on Orca fails loudly at that check rather than launching if Orca clones instead of linking.

## Regression entry points

```sh
tests/fm-backend-orca.test.sh
tests/fm-spawn-orca-worktree.test.sh
tests/fm-backend.test.sh
tests/fm-bootstrap.test.sh
tests/fm-teardown-endpoint-safety.test.sh
```

[`verification/runtime-backends.md`](verification/runtime-backends.md#orca) records the real readiness and response-shape smoke.
