# SigmaOS-acme Component Wiki

ACME certificate manager — certbot/acme.sh issue/renew/list.

## Overview

SigmaOS-acme is a SigmaOS component. **Kind:** system_tool · **Category:** sigmaos

**Provides:** `tls-certificates`

**Depends on:** (none)

**License:** GPL-3.0-or-later · **Maturity:** Stable

**Test evidence:** bash -n clean; live-verified where backend present

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

Run the build/test/lint gates before committing:

```sh
bash -n sigmaos-acme
./sigmaos-acme --help
```

See `AGENTS.md` and `COMPONENT.toml` for the full contract and agent rules.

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

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation details are established from the component repository's source, CI, and release evidence.*
