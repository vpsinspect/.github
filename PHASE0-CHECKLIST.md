# Phase 0 exit checklist (SecureMyVPS + VpsInspect)

Aligned with the master guide **Phase 0** section. Update this file when an item moves state.

Last audit: **2026-12-12**.

## Exit criterion (both products)

Tagged `v0.0.1` dummy binary builds reproducibly, signs with **Cosign** + **GitHub attestations**, passes **OpenSSF Scorecard** + **zizmor**, verifies via `gh attestation verify`.

## Repository & CI

| Item | securemyvps | vpsinspect |
|------|:---:|:---:|
| Go module + stub CLI | ✓ | ✓ |
| `v0.0.1` tag + release assets (amd64/arm64, SHA256SUMS) | ✓ | ✓ |
| GitHub build attestation (`actions/attest-build-provenance`) | ✓ | ✓ |
| harden-runner, golangci-lint, govulncheck, zizmor | ✓ | ✓ |
| gitleaks in CI | PR pending | PR pending |
| Cosign + SBOM on release tags | PR pending | PR pending |
| OpenSSF Scorecard workflow | ✓ | ✓ |
| ShellCheck in CI | — | ✓ |
| Hermetic `unshare -rn` smoke test | — | ✓ |

## Namespace & distribution

| Item | Status |
|------|--------|
| `NAMESPACES.md` in org `.github` repo | ✓ |
| `homebrew-tap` repos created (no formulas yet) | ✓ |
| Go module proxy claimed (`v0.0.1`) | ✓ |
| npm names reserved | ✓ live (`0.0.0-reserved` on all four; verified 2026-12-12) |
| PyPI / RubyGems / Docker Hub squat | Names free; tokens not in vault yet |
| GHCR | Claims on first image push (deferred) |

## Step 7 — domains (manual at registrar)

| Item | securemyvps.com | vpsinspect.com |
|------|:---:|:---:|
| CAA records | ✓ | ✓ |
| DNSSEC (DS at parent) | Not seen in DNS lookup | Not seen in DNS lookup |
| Registrar 2FA + transfer lock | Confirm in Dynadot UI | Confirm in Dynadot UI |

## Governance (per master guide §7.1)

Org rulesets (PR + signed commits), Advanced Security defaults, and verified orgs are documented as **live** in the master guide. Re-spot-check when onboarding a second maintainer.

## After Phase 0

Next milestone is **v0.1**: read-only `vpsinspect` audit MVP + `securemyvps` remediation core and real-VM test matrix.