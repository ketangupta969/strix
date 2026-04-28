# STRIX

**AML onboarding intelligence for the AI-fraud era.**

A full-stack KYC/AML onboarding platform demo built to detect AI-generated identity documents, screen against live FATF jurisdiction lists, and integrate UAE Pass + Emirates ID for regulated entities operating in the UAE.

> Most identity verification systems verify that the face in front of the camera matches the face on the document. They don't verify that the document itself is real. STRIX is what the second question looks like in production.

---

## What it does

STRIX runs a parallel detection pipeline across six forensic dimensions on every onboarding submission:

1. **Document forensics** — DCT kurtosis, spectral residual, copy-move detection, double-compression artifacts, EXIF metadata signatures, GAN/diffusion fingerprint detection
2. **MRZ & ICAO 9303 conformity** — check-digit validation, font/glyph anomaly detection, security feature inventory
3. **Biometric liveness** — 3D depth coherence, micro-expression entropy, deepfake artifact detection
4. **Jurisdiction risk** — live FATF blacklist/greylist (current as of Feb 13, 2026 plenary) + EU high-risk third countries + comprehensive sanctions
5. **Watchlist screening** — 8 sources: OFAC SDN, EU CFSP, UN, UK HMT, DFAT, SECO, Interpol, internal PEP/adverse-media
6. **UAE-specific reconciliation** — UAE Pass OAuth/OIDC envelope verification + Emirates ID NFC chip read against ICA's 42-field record

Every decision produces a named, explainable trigger taxonomy (AI-DOC-04, MRZ-FAIL-02, FATF-GL-22, OFAC-SDN-HIT, etc.) and a defensible audit trail that gets handed to the MLRO — not a black-box score.

---

## Demo views

The app has four navigable views (top-right nav):

| View | What's there |
|---|---|
| **Landing** | Hero, problem framing, architecture diagram, full signal library, jurisdiction engine (FATF/EU/sanctions), UAE Pass + Emirates ID integration sample |
| **Demo** | 6-step interactive onboarding wizard. Pick the AI-generated passport on Step 3 to see the forensic scan light up the adversarial document |
| **Dashboard** | Compliance cockpit with case queue, trigger frequency, and geographic risk distribution |
| **Forensics Lab** | Side-by-side genuine vs. adversarial passport analysis with DCT frequency chart and EXIF metadata diff |

---

## Run it locally

```bash
git clone https://github.com/YOUR_USERNAME/strix.git
cd strix
npm install
npm run dev
```

Open `http://localhost:5173` and the app will render with the dark forensic theme.

### Stack

- **React 18** + **Vite** (HMR dev server)
- **lucide-react** for icons
- **Google Fonts** (Instrument Serif, Geist, JetBrains Mono) loaded at runtime
- Single-file component architecture — all state and styling are inline, no CSS framework dependency
- ~2,400 lines of self-contained JSX

### Project structure

```
strix/
├── src/
│   ├── App.jsx          # The entire STRIX application
│   └── main.jsx         # React entry point
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## Reference data

- **FATF lists** are current as of the **February 13, 2026 plenary**. Kuwait and Papua New Guinea were newly added to the grey list at that plenary and are flagged as `NEW` in the UI.
- **Blacklist (call for action):** Iran, North Korea (DPRK), Myanmar
- **Grey list (increased monitoring):** 22 jurisdictions, full enumeration in `App.jsx` under `FATF_GREYLIST`

---

## Architecture (production)

The demo is a single React file, but the architecture it represents is the real shape of the system:

- **Event-driven backend** on Apache Kafka — each onboarding submission fans out to six detector services that run in parallel
- **Policy engine** consumes detector outputs, applies jurisdiction-specific thresholds, and emits a decision (PASS / REVIEW / BLOCK) with a full evidence pack
- **PostgreSQL** for case storage and audit log retention (7-year regulated minimum, point-in-time recovery)
- **Field-level encryption** for PII via KMS-backed keys; biometric templates never leave the secure enclave
- **OAuth 2.0 / OIDC** for UAE Pass, **JWT** for inter-service authentication
- **Detector layer is replaceable** — when a new diffusion model defeats one detector, swap it without touching policy

---

## Why this exists

Built as a portfolio demo for fintech/banking interviews where the role involves KYC/AML platform engineering. The pitch guide is in [`STRIX-pitch-guide.md`](./STRIX-pitch-guide.md).

## License

MIT — see [LICENSE](./LICENSE).

## Disclaimer

This is a portfolio demo, not a production compliance system. Reference data is point-in-time accurate but FATF lists update at every plenary. Do not use for actual onboarding decisions without proper regulatory review and live data feeds.
