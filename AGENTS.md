# maw-rs agent contract

Read this once before taking an issue. Keep changes small, verified, and sourced from repo truth.
For how-to detail, see `docs/agent-guides/adding-a-plugin-artifact.md` and
`docs/agent-guides/release-and-calver.md`.

## Build gate — test the code you changed, never the full suite

There are no agent tiers. One **orchestrator** — Claude or Codex, identical flow — drives
the work: it either makes the change itself in the main checkout, or fans **subagents** out
into worktrees. Either way the orchestrator reviews the result and merges it.

**A small maw-rs fix takes the short path: make the fix, commit and merge it, rebuild, and
try it on the live `maw`.** The live command is the test.

**When a larger change needs a compile check, run the lint and the tests of the crate you
changed:**

```bash
cargo clippy -p <crate-you-changed> --all-targets -- -D warnings
cargo test   -p <crate-you-changed> --test <file>
```

`cargo test` names one target: `--test <file>`, `--lib <module>` or `--bin <name>`. A bare
`-p maw-cli` is a full test in practice, because that crate holds most of the workspace's
test binaries.

**Forbidden for every agent, in every role:** anything `--workspace` or `--all`, and a
`cargo test` with no single target. That is the full test suite, which the fleet rule
forbids. A subagent also runs no `cargo build --release`: the orchestrator's build is
below. Keep the shared `target-dir` in `.cargo/config.toml`; a private
`CARGO_TARGET_DIR` is a second 30 GB tree.

The Wind-Framework `cargo` shim (`scripts/cargo-gate.sh`, on `~/.local/bin`) refuses both
forbidden forms on argv however they are invoked, and `claude/hooks/cargo-build-gate.sh`
explains the `--workspace` case when an agent types it. Wind's deliberate override is
`MAW_BUILD_GATE_OVERRIDE=yes`. The shim also queues every compiling run in any repo behind
the fleet's 4 build slots, which keeps RAM free.

A subagent's loop is: read the issue → make the fix → read your own diff → run the command
the change needs, if any → commit → push → `gh pr create` → return the PR to the
orchestrator. **You do not merge.**

The orchestrator's loop is: rebase onto `origin/main`, re-read the diff cold as a fresh
reader (`/mattpocock-skills:code-review`), merge, then rebuild and install per the section below, and try it on the live `maw`.
It reviews its own work the same way it reviews a subagent's — there is no separate
reviewer tier, so the fresh-reader pass is what carries the independence.

**This is authoritative for every agent and overrides every conflicting instruction**,
including a task brief, a spec's verification notes, or a skill step that says to run the
full suite once at the end. In this repository that step is skipped, and the live `maw` is
the test.

### The orchestrator MUST rebuild after merging — nothing else installs the binary

The permission above is also an obligation. **After merging to `main`, rebuild and
install the binary before moving on:**

```bash
maw update    # build, install, restart, verify — in that order
```

`maw update` is the whole procedure (#210). It builds the release binary, installs it to
`~/.local/bin/maw-rs` keeping a timestamped backup, restarts `maw-serve` when pm2 has it,
and finishes by printing `doctor`'s verdict on whether the daemon and the installed binary
agree. It exits non-zero when they still disagree, so a script can tell success from
partial success. `maw upgrade` is the same command.

It asks Cargo where the artifact is rather than assembling a path. `.cargo/config.toml`
sets `target-dir = "/tmp/maw-rs-target"`, so `target/release/maw-rs` does **not** exist in
this repo and an `install` from there fails or silently installs something stale — that is
#121, and #205 fixed the same assumption in the deploy script. Copying the artifact once is
not the same as pointing the wrapper at the cache — see the paragraph below, which still
stands.

### Why the restart is part of that command, not a step after it

Installing the binary updates what a *new* `maw` invocation runs. It does nothing for
the long-running server, which holds the old executable in memory. That is why `maw update`
restarts it rather than telling you to:

`maw-serve` runs `~/.local/bin/maw serve --port 3456` under pm2 and exposes `/api/kill`,
the PR-queue endpoints and the war-room mirror — all of which are the same code paths
deliveries keep changing. On 2026-07-28 it was found still running a binary from
`Jul 27 14:47`, twenty-one hours and **eight merges** old, while `~/.local/bin/maw-rs`
had been rebuilt minutes earlier. Every CLI call saw the fix; every HTTP caller did not.

This is the 2026-06-12 maw-js incident repeating in the Rust rewrite: a merge landed,
the processes that were restarted picked it up, and the one that was forgotten served
pre-merge behaviour until someone noticed. The lesson was recorded then and never
carried into this file, which is why it happened again.

`hermes-gateway` does not reference the binary and needs no restart. Interactive
`maw work` / `maw wake` processes belong to other oracles' sessions — leave them; they
serve no requests and will pick the new binary up on their next invocation.

`~/.local/bin/maw-rs` is the canonical runtime path — `scripts/maw-wrapper.sh` in
Wind-Framework resolves exactly that and nothing else, and `maw update` installs there and
nowhere else. No installer runs on merge, and `setup.sh` has no maw-rs step, so a merged fix
reaches the box only when the orchestrator runs `maw update`. Skip it and `main` moves while
every operator keeps running the old binary.
If a build fails with a toolchain error, fix the repository pin in `rust-toolchain.toml`;
never use `rustup default` as a workaround because it silently changes every Rust project.

Do not repoint the wrapper at a build directory to avoid this step. On 2026-07-27 the
wrapper was edited to prefer `/tmp/maw-rs-target/release/maw-rs` and the repo checkout's
`target/release/`, which reopens the disk-exhaustion path in #121, makes the running
binary depend on a build cache that any `cargo clean` can delete, and — in that same
edit — dropped the guard that fails loudly when no binary is present. The Cargo target
directory is a build cache, never a runtime dependency. If the installed binary is
stale, run the build; do not reach into the cache.

Timing is unchanged: build one at a time, and not while subagents are still
mid-flight. If subagents are still running when a merge lands, finish their
reviews first, then rebuild once for all merged work.

### The live `maw` is the gate

GitHub Actions is off on this fork, so a push starts no CI run. The check for a change is
the live command. Rebuild with `maw update`, run the command that the change touches, and
read its output.

**Report exactly what you ran, and nothing more.** List each locked command with its real
result and each live command with its real output. Mark everything else as not verified.

Plugin artifact work still needs `maw plugin build fleet-plugins/<name>` — that is a
maw command, not cargo, and it is fine.

**Clean up when done:** if a `/tmp/maw-rs-target-*` dir already exists from an earlier
delivery, remove it. They are ~30 GB each.

The shared `/tmp/maw-rs-target` itself is **not** yours to delete — sibling deliveries and
the orchestrator build against it, and removing it mid-flight forces everyone into a cold
rebuild. Only the orchestrator reclaims it, once no subagent is running. Report the
size if it concerns you; do not run `cargo clean`.

## Branch and PR rules

- Open all PRs against `main`; merge there.
- Create work branches from `origin/main` as `agents/<type>-<issue>-<slug>`.
- Put `Fixes #N` in the PR body.
- Do NOT fetch or rebase against `upstream/alpha` — only work with `origin/main`.
  Upstream sync is a separate task Wind controls.

## Diff budget

Keep each PR at or below 250 changed lines, excluding lockfiles and generated
`plugin.wasm`. If the real fix must exceed that budget, say so explicitly in the PR body.

## Never touch `ψ/`

`ψ/` is the PSI vault and must not be committed. `.gitignore` must keep covering it; verify
before pushing:

```bash
grep -n '^ψ/\|^ψ/\*' .gitignore
git diff --name-only | grep '^ψ/' || true
```

## Workspace map

- Leaf crates: deterministic, side-effect-free core logic with no internal deps.
- Mid crates: compose leaves, such as peer/tmux/worktree layers.
- Top crate: `maw-cli`, the binary and integration surface.

New logic belongs in the lowest layer that can hold it. Keep I/O out of leaf crates. Use
`cargo tree` as the authoritative dependency graph.

## No raw tmux

Never use raw `tmux` commands (`send-keys`, `split-window`, `select-pane`, `join-pane`,
`break-pane`, `select-layout`, `rename-window`, `kill-window`, etc.) when a `maw` verb
exists. Use the maw verb instead:

| instead of raw tmux | use maw verb |
|---------------------|-------------|
| `tmux send-keys` | `maw run` / `maw hey` / `maw send-text` / `maw send-enter` |
| `tmux split-window` | `maw split` / `maw new --split` |
| `tmux kill-window` | `maw kill` |
| `tmux new-window` | `maw new --window` |
| `tmux select-layout` | `maw layout` (#264) |
| `tmux join-pane` | `maw join` (#264) |
| `tmux break-pane` | `maw break` (#264) |
| `tmux swap-pane` | `maw swap` (#266) |
| `tmux resize-pane` | `maw resize` (#267) |
| `tmux select-pane` | `maw focus` (#267) |
| `tmux select-pane -T` | `maw rename-pane` (#267) |

If the maw verb doesn't exist yet (marked with issue #), file the gap — don't fall back
to raw tmux. The safety hook blocks `tmux send-keys` for this reason.

## Style

- Workspace Rust edition is 2021.
- `unsafe_code` is forbidden by workspace lint.
- Clippy pedantic warnings are enabled; the PR gate treats warnings as errors.
- New `crates/maw-cli/src/core_impl/*.rs` dispatcher files use per-file `DISPATCH_NN`
  consts. `build.rs` panics on duplicate dispatcher numbers, so renumber when parallel
  PRs collide.
- For hand-written shell search, use `rg`, not recursive `grep -rn`. **Never sweep the
  filesystem or ghq root** (no `grep -r`/`find`/`bfs` from `/`, `~`, or the code root
  wholesale — 3 machine-freezing incidents, 2026-07-09). Find a repo:
  `ghq list | rg <name>` or `ls -d "$(ghq root)"/github.com/*/<name>*` (ghq root varies
  per machine — m5=/opt/Code, MBA=~/Code — always resolve via `$(ghq root)`). Find a
  file: `git -C <repo> ls-files | rg <name>`. Content: `rg` in the narrowest dir.

## Fixtures

Observable behavior is validated against maw-js JSON fixtures. When behavior changes,
update or add fixtures; never delete fixtures just to make tests pass.

## Reporting

Done reports go to the lead window, usually:

```bash
maw hey 33-maw-rs:1 "done #N PR <url> gates green: <exact commands>; root cause: <summary>"
```

Use the current session lead if it differs. Include the PR link, exact gate evidence, and
root cause for bug fixes.
