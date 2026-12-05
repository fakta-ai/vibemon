# Changes from upstream

This branch is upstream's release named in the branch (`patched/<tag>`) plus the changes listed here, and nothing
else. `git diff <tag>..patched/<tag>` shows all of them. Changes 2 to 4 are written so they can be offered upstream;
once an upstream release contains one, it is dropped from the next branch.

## At every upgrade

1. Cut `patched/<new tag>` from upstream's new tag.
2. Apply change 1 as a command, not by cherry-pick: `git rm -r -q .github/workflows`, then restore
   `.github/workflows/build.yml` from the previous branch.
3. Cherry-pick the other changes in order, resolving conflicts where they show, and this file last.
4. Run upstream's tests for the crates each change touches, and the checks named under each change.
5. Tag the branch's head `v<new version>-p1`. Each later build on the same branch takes the next `-p<N>`; a tag is
   never moved or reused. The tag runs `build.yml` (below).

## Checks and builds

`.github/workflows/build.yml` runs on every tag `v*-p*` on a `patched/*` branch, on a dispatch naming one, and on every
pull request into a `patched/*` branch. It uses upstream's own build files only: the toolchain `rust-toolchain.toml`
pins (`rustup show`), upstream's formatter settings, `cargo clippy --workspace --all-targets -D warnings`, `cargo test
--workspace` (but the guest agent), and as root the guest agent's tests, which set file ownership, and the node's
network end-to-end tests (`VMON_EGRESS_NETNS_TEST=1`, `egress` and `net::hook`), and
for a tag upstream's release packaging for x86_64 Linux (`scripts/package-rust-release.sh`, smoke-run by
`scripts/release-smoke.sh`), kept as the run's artifact. Nothing is published.

Run the lints and the formatter with the pinned nightly, as the workflow does; other toolchains can report lints in
upstream's code that the pinned one does not.

## 1. Upstream's workflows are removed

- **What:** every file under `.github/workflows/` that came from upstream is deleted; `build.yml` is the only
  workflow.
- **Why:** they build, release and publish for upstream's own infrastructure and must not run from a fork.
- **Files:** `.github/workflows/*`.
- **Check after an upgrade:** `git ls-tree -r --name-only HEAD .github/workflows` lists only `build.yml`, which the
  workflow itself checks on every tag.

## 2. NixOS images boot their own systemd

- **What:** a `fromImage` template whose `/etc/os-release` says `ID=nixos` and which holds a system profile
  (`/nix/var/nix/profiles/system/init`) is recorded as a systemd image and boots with `init=/usr/sbin/init`, linked to
  that stage-2 init, which activates `/etc` and starts systemd. Provisioning installs nothing and writes no units on
  such an image: its own configuration declares the packages, the user `user` (with the sudoers line
  `user ALL=(ALL:ALL) NOPASSWD: ALL`, which the user step then finds) and an `envd` unit running `/usr/bin/envd`. A
  NixOS image without a system profile keeps upstream's path (the agent as PID 1).
- **Why:** upstream treats NixOS as an unknown distribution and boots the agent as PID 1, so none of the units a NixOS
  configuration declares start; `/etc` on NixOS is generated read-only, so upstream's provisioning could not install
  units there either. Guests that run their own init need it to be PID 1.
- **Files:** `node/src/build/provision.rs`, `docs/src/concepts/templates.md`, `docs/src/concepts/architecture.md`,
  `ARCHITECTURE.md`.
- **Check after an upgrade:** `cargo test -p vmon-node --lib build::provision` passes
  (`nixos_boots_its_own_systemd_init` among them), the provisioning script still runs the NixOS snippet before the
  distribution selector (`provision_script`), and `boot_init` still maps `E2B_INIT_SYSTEM='systemd'` to
  `/usr/sbin/init`.

## 3. Guest TCP forwarded instead of proxied

- **What:** `vmon serve --egress-tcp-proxy false` (`VMON_EGRESS_TCP_PROXY`, default `true`) starts no transparent
  egress proxy on a Linux node. A TAP then gets no `REDIRECT` and no `ACCEPT` to a proxy port: guest TCP is forwarded
  through the TAP's NAT like UDP, under the same per-sandbox CIDR chains (always-denied ranges, `allowOut`,
  `denyOut`), and the guest reaches no host service. The node advertises neither `egress-domains` nor `egress-proxy`,
  so the driver places policies with domains, `rules` or `egressProxy` on other nodes (or answers 503).
- **Why:** behind the proxy every guest connection is re-dialled by the host, so it leaves with the host's TCP stack
  and as a socket of the node process. Forwarded, it leaves as the guest opened it, and the host's routing, NAT,
  accounting and firewall rules apply to it as a packet of the guest's address, for example to route a sandbox's
  traffic through a chosen gateway.
- **Files:** `node/src/egress/mod.rs`, `node/src/egress/linux.rs`, `node/src/config.rs`, `node/src/lib.rs`,
  `node/tests/sandbox_vm.rs`, `src/serve.rs`, `docs/src/reference/serve.md`, `docs/src/operate/networking.md`,
  `ARCHITECTURE.md`.
- **Check after an upgrade:** `cargo test -p vmon-node --lib egress` passes
  (`without_the_proxy_tcp_is_forwarded_under_the_cidr_policy` among them), and as root on Linux with
  `VMON_EGRESS_NETNS_TEST=1` both end-to-end tests pass: `netns_redirect_end_to_end` (with the proxy) and
  `netns_forwarded_tcp_end_to_end` (without it). Every place upstream builds hooks or policy chains (`hook_rules`,
  `policy_specs`) still takes the proxy's port or its absence, and every use of the proxy handles its absence.

## 4. Network hook, with sandbox metadata on the node

- **What:** `vmon serve --net-hook <PATH>` (`VMON_NET_HOOK`, Linux TAP networking, unset by default) runs an operator
  command when a sandbox's TAP attaches, once the TAP is ready and before the sandbox's VMM starts (create, fork,
  resume), and when it detaches, once the VMM has stopped and before the TAP is reused or deleted. The command gets
  `VMON_HOOK_EVENT` (`attach`/`detach`), `VMON_HOOK_SANDBOX_ID`, `VMON_HOOK_TAP`, `VMON_HOOK_HOST_IP` and
  `VMON_HOOK_GUEST_IP` in an otherwise cleared environment (plus `PATH`), and on stdin one JSON object with the event,
  the sandbox's ID, team, template and E2B metadata, and the TAP's name, MAC, addresses and prefix. A non-zero exit, a
  start error or 30 s without exiting fails the attach, and with it the sandbox's start; `detach` then runs for the
  same attachment. A failing detach is logged. To give the hook the metadata, the driver now passes a sandbox's
  metadata to its node at create and resume (`CreateSandbox.metadata`, `ResumeSandbox.metadata`, and the paused
  state's `SandboxMeta.metadata` for resumes on another node), and the node keeps it with the sandbox.
- **Why:** per-sandbox host networking (routing a sandbox's traffic through a chosen gateway, accounting,
  firewalling) has to be in place before the guest's first packet and removed after its last, and has to know which
  sandbox a TAP belongs to; the hook gives the host that moment and that identity without adding any routing policy
  to vibemon.
- **Files:** `node/src/net/hook.rs`, `node/src/net/mod.rs`, `node/src/sandbox/mod.rs`, `node/src/sandbox/meta.rs`,
  `node/src/sandbox/handover.rs`, `node/src/api.rs`, `node/src/config.rs`, `node/src/lib.rs`,
  `node/tests/sandbox_vm.rs`, `driver/src/lifecycle.rs`, `driver/src/lifecycle/tests.rs`, `src/serve.rs`,
  `docs/src/reference/serve.md`, `docs/src/operate/networking.md`, `ARCHITECTURE.md`.
- **Check after an upgrade:** `cargo test -p vmon-node --lib net::hook` passes, and as root on Linux with
  `VMON_EGRESS_NETNS_TEST=1` so does `attach_runs_before_the_first_guest_packet`; `cargo test -p vmon-driver
  lifecycle` passes (the create and resume requests carry the metadata). In `SandboxManager::boot` the hook's `attach`
  still runs after the TAP lease is acquired and before `VmRuntime::launch`, every failure path after it runs
  `detach` before releasing the lease, and `retire` runs `detach` after the VMM is reaped and before the lease is
  released.
