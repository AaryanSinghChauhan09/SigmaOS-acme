# SigmaOS-acme

ACME certificate manager — certbot/acme.sh issue/renew/list.

## Overview

`SigmaOS-acme` — ACME certificate manager — certbot/acme.sh issue/renew/list. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## Debian-Track Readiness (Debian/Mint-style stability)

`sigmaos-acme` provides ACME certificate management used by Debian-track TLS flows:

- [ ] Signed `.deb` publish into `trixie-sigmaos` via `SigmaOS-pkgs-deb/scripts/publish-deb.sh` (maintainer GPG key `SIGMAOS_DEB_SIGN_KEY` from CI secrets).
- [ ] Repo served over HTTPS at `SIGMAOS_DEB_REPO_URL`; referenced when building the Debian live image.
- [ ] Installed-system verification on clean trixie: `apt install sigmaos-acme`; `piuparts` install/upgrade and `autopkgtest` smoke green in CI.
- [ ] acme client interoperates with Debian `certbot`/`acme.sh` (cert issuance/renewal, exit codes).

## Maintenance & R&D (Debian-like stability)

- Track Debian `certbot`/`acme.sh` stable releases and backport safe certificate-management semantics compatible with SigmaOS identity.
- Maintain a compatibility matrix: every acme command vs. Debian reference behavior, with exit-code fidelity notes.
- Regression watch: run acme tests on every Debian point release in CI; record results in `wiki/Regression-matrix.md`.
- Research: reproducible certificate/fixture output for deterministic TLS-setup testing.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
