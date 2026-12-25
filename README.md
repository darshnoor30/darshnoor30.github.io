# Darshnoor Kaur — Cybersecurity Portfolio

[Portfolio](https://darshnoor30.github.io/) · [Interactive agent authorization lab](https://darshnoor30.github.io/TrustGuard-AI/) · [Public résumé](https://darshnoor30.github.io/Darshnoor_Kaur_Resume.pdf)

## Featured projects

| Project | Focus | Engineering evidence |
|---|---|---|
| [TrustGuard AI](https://github.com/darshnoor30/TrustGuard-AI) | AI agent authorization | Checked 120 combinations of permissions and proposed plans. Retrying each request with the same ID caused zero extra tool dispatches. [Interactive lab](https://darshnoor30.github.io/TrustGuard-AI/) · [218 Python tests](https://github.com/darshnoor30/TrustGuard-AI/actions/runs/51816138324) |
| [SentinelX](https://github.com/darshnoor30/SentinelX) | Security investigation | Traced findings to their source records. Of 62,403 records across five datasets, 60,946 were accepted and 1,457 retained a rejection reason. [249 backend tests and 15 browser workflows](https://github.com/darshnoor30/SentinelX/blob/main/docs/HOSTED_VALIDATION.md) |
| [Vajra Sentinel](https://github.com/darshnoor30/Vajra-Sentinel) | Incident response | Correlated Suricata alerts and added time-limited nftables blocks. A model alert alone cannot authorize containment. Verified with 38 tests and 90.4% coverage. |
| [FirewallGuard](https://github.com/darshnoor30/FirewallGuard) | Firewall policy auditing | Checked JSON and iptables-save rules for exposed services, duplicate rules and shadowing. Added 44 tests with 91% line coverage across audit, alignment and reporting modules. |

More projects · [SentinelScan](https://github.com/darshnoor30/SentinelScan) · [AegisScan](https://github.com/darshnoor30/AegisScan) · [SentinelNet](https://github.com/darshnoor30/SentinelNet) · [Phishing Email Detector](https://github.com/darshnoor30/phishing-email-detector)

## Site structure

- `index.html` — semantic content and project case studies
- `styles.css` — responsive layout, accessible states, and visual system
- `script.js` — navigation, progressive reveal, and reduced-motion-aware canvas effect
- `Darshnoor_Kaur_Resume.pdf` — current public résumé
- `resume.tex` — historical template, separate from the current PDF

## Local preview

```bash
npm ci
npm run dev
```

Production verification:

```bash
npm run build
```

## Accessibility and performance

- Semantic landmarks and heading order
- Keyboard-visible focus states and skip navigation
- Responsive layout down to narrow mobile widths
- Reduced-motion support
- Lazy-loaded project screenshot
- No client framework or runtime dependency
- GitHub Actions production-build verification

Live site: <https://darshnoor30.github.io/>
