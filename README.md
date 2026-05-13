# IMS REGISTER Call Flow — Wireshark-Based Reference

A single-page, self-contained HTML reference that explains the **IMS UE initial REGISTER** procedure end-to-end, derived directly from real Wireshark captures on the P-CSCF, S-CSCF/I-CSCF, and TAS. It covers the full path from the UE's first credential-less REGISTER, through the AKA challenge, the second authenticated REGISTER, the Cx/Sh Diameter exchanges, third-party REGISTER to the TAS/IPSMGW, and the `reg-event` NOTIFY back to the UE.

There is **no build step, no server, no dependencies** — open the HTML file in any modern browser and read.

---

## What's inside

The document is organized into six sections, mirroring how the flow actually unfolds on the wire:

| # | Section | What it covers |
|---|---------|----------------|
| 01 | **Nodes & Architecture** | UE, P-CSCF, I-CSCF, S-CSCF, HSS (via DRA), TAS, IPSMGW — plus a Diameter command-code legend for Cx and Sh |
| 02 | **Complete REGISTER Sequence** | A full top-to-bottom SVG sequence diagram of the entire flow, split into phases |
| 03 | **Phase-Wise Detailed Walkthrough** | Each phase explained step-by-step: SIP headers, Diameter AVPs, what gets stored where |
| 04 | **Document vs Reality — Side-by-Side** | What spec-text/wiki documentation typically says vs. what the Wireshark capture actually shows |
| 05 | **Debug Quick-Reference** | The fastest things to check when a UE refuses to register |
| 06 | **Pre-Flight Checklist Before Registration** | Upstream checks (LTE attach, P-CSCF discovery, HSS provisioning, iFC, DRA, IPSec) |

---

## The phases at a glance

The REGISTER flow is broken into the following phases inside the diagram:

- **Phase 0 — Pre-registration setup**
  LTE attach complete, P-CSCF address acquired via PCO/DHCP, NAPTR/SRV resolution done.
- **Phase 1 — First REGISTER (no credentials)**
  UE → P-CSCF → I-CSCF; I-CSCF does **UAR/UAA (Cx, 300)** with HSS to find the assigned S-CSCF.
- **Phase 2 — Auth challenge fetch**
  S-CSCF issues **MAR/MAA (Cx, 303)** to HSS, gets the AKA vector (RAND, AUTN, IK, CK), and returns `401 Unauthorized` with the WWW-Authenticate challenge to the UE.
- **Phase 3 — Second REGISTER (authenticated)**
  UE computes RES, sends a second REGISTER with `integrity-protected=yes` over the newly established IPSec SA.
- **Phase 4 — Server assignment & profile download**
  S-CSCF does **SAR/SAA (Cx, 301)** with HSS — registers the user, downloads the iFC (initial Filter Criteria).
- **Phase 5 — Third-party REGISTER fan-out**
  Per iFC trigger points, S-CSCF sends third-party REGISTERs to the **TAS** and **IPSMGW**.
- **Phase 6 — Sh exchanges**
  TAS pulls MMTel settings via **UDR/UDA (Sh, 306)**, registers itself with HSS via **PUR/PUA (Sh, 307)**, and subscribes to profile changes via **SNR/SNA (Sh, 308)**.
- **Phase 7 — reg-event NOTIFY**
  S-CSCF/P-CSCF NOTIFY the UE of the final registration state, and `200 OK` lands back at the UE.

---

## Diameter commands referenced

| Cmd | Name | Interface | Direction | Purpose |
|-----|------|-----------|-----------|---------|
| 300 | UAR / UAA | Cx | I-CSCF ↔ HSS | User Authorization — find assigned S-CSCF |
| 303 | MAR / MAA | Cx | S-CSCF ↔ HSS | Multimedia Auth — get AKA vector (RAND, AUTN, IK, CK) |
| 301 | SAR / SAA | Cx | S-CSCF ↔ HSS | Server Assignment — register user, download iFC |
| 306 | UDR / UDA | Sh | TAS ↔ HSS    | User Data Request — pull MMTel settings |
| 307 | PUR / PUA | Sh | TAS ↔ HSS    | Profile Update — register AS with HSS |
| 308 | SNR / SNA | Sh | TAS ↔ HSS    | Subscribe Notification — listen for profile changes |

---

## How to use this

**Just open the file.** No tooling required.

```bash
# macOS
open register_flow.html

# Linux
xdg-open register_flow.html

# Or serve it (optional, if you want to share over LAN)
python3 -m http.server 8080
# then visit http://localhost:8080/register_flow.html
```

### Printing / exporting to PDF

The document includes print styles, so it lays out cleanly when you "Print → Save as PDF" from the browser. Each phase block and the main sequence diagram are marked `page-break-inside: avoid` so they don't get sliced in half.

---

## When to reach for this doc

- You're **bringing up a new IMS deployment** and need to verify that every Cx/Sh round-trip is firing in the right order.
- You're **debugging a UE that won't register** — start at section 05 (Debug Quick-Reference) and 06 (Pre-Flight Checklist).
- You're **onboarding an engineer** to the IMS control plane and want a single page that maps SIP messages to Diameter side-effects.
- You're trying to **reconcile the spec/wiki with what the box actually does** — that's section 04.

---

## File layout

```
.
├── register_flow.html   # The entire reference (HTML + inline CSS + inline SVG)
└── README.md            # This file
```

The HTML is intentionally a single file — all CSS is inline in a `<style>` block, and the sequence diagram is inline SVG. Two Google Fonts (Fraunces, Inter, JetBrains Mono) are linked from the CDN; everything else is local.

---

## Caveats & scope

- The flow is derived from **a successful registration capture**. Failure paths (401 with stale nonce, 403 on UAA, SAR rejection, etc.) are mentioned in passing but are **not the focus** — section 05 lists the common ones.
- Identifiers in examples (e.g. `mnc053.mcc404.3gppnetwork.org`) come from the captured PLMN; substitute your own.
- IPSec/TLS details on the Gm interface are summarized, not exhaustive — the doc assumes you know roughly what an SA is.
- This is a **debugging reference**, not a 3GPP spec. When in doubt, **TS 24.229 / TS 29.228 / TS 29.229 are authoritative**.

---

## Status

`v1` — Wireshark-derived from P-CSCF + S-CSCF/I-CSCF + TAS captures of a successful UE initial registration. For IMS debugging reference only.
