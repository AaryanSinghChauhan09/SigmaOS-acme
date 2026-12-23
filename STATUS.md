# SigmaOS-acme — Status, Connections & AI Agent Development Rules

> **Last Inspected:** 2026-12-08 | **Component ID:** `sigmaos-acme` | **License:** `GPL-3.0-or-later`

## 1. Current Working Status

- **Description:** ACME certificate manager — certbot/acme.sh issue/renew/list.
- **Working State:** **Implemented (Tests Missing/Unverified)**
- **Component Metadata:** Name `sigmaos-acme` · Version `0.1.0` · Kind `system_tool` · Category `sigmaos`
- **Declared Maturity:** `Stable` | **Active Registry (`COMPONENTS-ACTIVE.toml`):** No
- **Test Evidence:** bash -n clean; live-verified where backend present
- **Next Milestone:** Tracked under `## What's next` below
- **Primary Language & Build:** `Shell / Config` (no build manifest)
- **Codebase Footprint:** 1 source file(s), 57 non-empty LOC, 0 dedicated test file(s), Unit/Inline Tests: No
- **CI Workflows:** `ci.yml`
- **Git State:** Branch `main` · Remote `https://github.com/AaryanSinghChauhan09/SigmaOS-acme.git` · Last Commit: `c887af7 (2026-12-08) docs: add AI-AGENT-STATUS.md (generated working/connection status + agent rules)` · Dirty Paths: 1

## 2. Connection Status (SigmaOS Fleet Interconnectivity)

- **Provides:** tls-certificates
- **Consolidation / Suite Status:** Standalone (not part of a consolidated suite in `CONSOLIDATION.toml`)
- **Fleet Control Plane (`SigmaOS`):** `tools-sigmaos.sh` Present · `AGENTS.md` Present · `COMPONENTS.toml` Not Registered
- **GitHub Wiki Staging (`wiki/`):** Present & Clean
- **Reverse Dependents (0):** None
- **Declared Dependencies (0, 0 unresolved):**
- None declared (`depends_on = []`).

## 3. AI Agent Rules for Future Development

### 3.1 Core SigmaOS Engineering Rules (Mandatory)

- **No Demo & No Stub:** Every scaffold or placeholder must be upgraded to real, tested, production-ready code. Never leave `todo!()`, `unimplemented!()`, or dummy outputs.
- **SigmaOS Identity Only:** Shipped code, comments, UI strings, and docs must carry SigmaOS identity only — never reference upstream/external project names in shipped code or UI.
- **Verification Gate:** Before marking any change done:
  - Run `bash -n` on every shell script and enforce `set -euo pipefail`.
- **Testing Standard (AAA + FIRST):** Write Fast, Isolated, Repeatable, Self-Validating, Timely tests using Arrange-Act-Assert, including deterministic failure-path tests.
- **Security & Git Hygiene:** Single `main` branch (feature branches only for tested work, merged after tests pass). Never commit secrets/keys/tokens; use env vars or SigmaOS secret manager. Maintain `GPL-3.0-or-later` licensing and SOLID/DRY/KISS/YAGNI principles.
- **Registry Sync:** Keep `COMPONENT.toml` truthful and run `make verify` in `SigmaOS` when changing `[contract]` `provides` or `depends_on`.

### 3.2 Domain-Specific Rules (Networking, VPN, Firewall, DNS & Protocols)

Architectural and reliability patterns inspired by mature open-source components in this domain:

- **Comparable Open-Source Inspirations:** WireGuard (minimalist cryptographic state machine); nftables & Unbound (rule compilation & validating DNS); Caddy & OpenSSH (privilege separation & automatic TLS/ACME).

- Treat all network bytes as untrusted: bound buffer allocations, enforce strict timeouts, and prevent amplification/DoS.
- Separate privileged socket/netlink binding from unprivileged protocol parsing.
- Use zero-copy slices/iterators where practical and avoid blocking async/event-loop threads.
- Test malformed packets, partial reads, connection resets, and TLS/auth failure paths deterministically.

## 4. Future Development Plan (Open-Source Inspired Roadmap)

### 4.1 Immediate Actions (Stabilize & Verify)

- [ ] Add AAA + FIRST unit and failure-path tests so working state advances to `Implemented & Tested`.

### 4.2 Architecture & Feature Roadmap (Networking, VPN, Firewall, DNS & Protocols)

1. Harden protocol state machines with strict framing bounds, backpressure, and privilege-separated packet parsing (WireGuard/OpenSSH pattern).
2. Add fuzzing/property-based tests for malformed wire frames, partial reads, and TLS/key-rotation edge cases.
3. Integrate telemetry hooks and automated nftables/firewall policy verification.

### 4.3 Debian-Track Readiness (Debian/Mint-style stability)

`sigmaos-acme` provides ACME certificate management used by Debian-track TLS flows:

- [ ] Signed `.deb` publish into `trixie-sigmaos` via `SigmaOS-pkgs-deb/scripts/publish-deb.sh` (maintainer GPG key `SIGMAOS_DEB_SIGN_KEY` from CI secrets).
- [ ] Repo served over HTTPS at `SIGMAOS_DEB_REPO_URL`; referenced when building the Debian live image.
- [ ] Installed-system verification on clean trixie: `apt install sigmaos-acme`; `piuparts` install/upgrade and `autopkgtest` smoke green in CI.
- [ ] acme client interoperates with Debian `certbot`/`acme.sh` (cert issuance/renewal, exit codes).

### 4.4 Maintenance & R&D (Debian-like stability)

- Track Debian `certbot`/`acme.sh` stable releases and backport safe certificate-management semantics compatible with SigmaOS identity.
- Maintain a compatibility matrix: every acme command vs. Debian reference behavior, with exit-code fidelity notes.
- Regression watch: run acme tests on every Debian point release in CI; record results in `wiki/Regression-matrix.md`.
- Research: reproducible certificate/fixture output for deterministic TLS-setup testing.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Stable`
- **Test evidence:** bash -n clean; live-verified where backend present
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
