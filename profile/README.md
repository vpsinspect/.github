# VpsInspect

**Read-only** Linux VPS security audits: score a focused checklist, print a report or JSON, and optionally show a **hardening guide**. Nothing on the host is changed.

| You want… | Start here |
|---|---|
| Inspect and score a server | **[vpsinspect/vpsinspect](https://github.com/vpsinspect/vpsinspect)** — `audit.sh` or release binary |
| Step-by-step fixes after an audit | `vpsinspect --guide` / `--guide-only`, or **[SecureMyVPS](https://github.com/securemyvps/securemyvps)** |
| Safe automated remediations (plan / apply / undo) | **[securemyvps/securemyvps](https://github.com/securemyvps/securemyvps)** |

```text
  vpsinspect (this org)          securemyvps (sibling)
  ─────────────────────          ────────────────────
  audit + score + guide    ──►   plan → apply → undo
  never mutates the host           optional automation
```

```bash
# One-command read-only audit (amd64 / arm64)
curl -fsSL https://github.com/vpsinspect/vpsinspect/releases/latest/download/audit.sh | sudo bash
```

- Website: [vpsinspect.com](https://vpsinspect.com)
- Latest release: [vpsinspect/vpsinspect releases](https://github.com/vpsinspect/vpsinspect/releases)
- Pair with: [SecureMyVPS](https://github.com/securemyvps) · [securemyvps.com](https://securemyvps.com)

## Security & transparency

- Official releases use immutable `v*` tags, `SHA256SUMS.txt`, and Cosign / build provenance where published.
- CI uses least-privilege tokens and full commit-SHA–pinned actions.
- Report issues privately via **GitHub Private Vulnerability Reporting** ([`SECURITY.md`](https://github.com/vpsinspect/.github/blob/main/SECURITY.md)).