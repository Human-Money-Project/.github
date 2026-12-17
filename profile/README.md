<div align="center">

<img src="https://raw.githubusercontent.com/Human-Money-Project/.github/main/profile/assets/logo.png" alt="Human Money Project Logo" width="96" />

# Human Money Project (HuMoCo)

**Money from people, for people — no banks, no blockchain.**

*"Trust people, verify math."*

</div>

---

**HuMoCo (Human Money)** is an open-source, offline-first value and trust ecosystem built from the bottom up for local communities, regional networks, and anyone who wants to exchange real value directly without central authorities. People create their own value promises — backed by real work, skills, goods, or voluntary guarantors — and communities freely define their own voucher standards without central planning, fixed exchange rates, or transaction fees.

> **Not a Blockchain:** HuMoCo uses **no global ledger, no mining, no staking, no gas fees, no central accounts or custody, and no global credit score**. Every voucher is an autonomous, self-contained JSON document (`ProofChain`) that works **100% offline**. All 6 ecosystem repositories are open source under the **Apache License 2.0**.

---

## How It Works in 30 Seconds

1. **Create:** Alice issues a voucher backed by her own work (for example, 10 hours of carpentry or repair work) under a community standard like **FreeTaler** or **Minuto**.
2. **Pass It On (Offline-First):** She pays Bob directly via QR code, file, messenger, or email — **zero internet required**. Bob can pass part of it to Carol, with automatic change splitting.
3. **Return & Settle:** Eventually the voucher circulates back to Alice, who honors it with the promised service. Value stays local and flows back to its creator instead of concentrating at the top.

*Live screenshots from `human-money-app` (`v0.9.1` Beta) using real offline **FreeTaler (`TEST-Taler`)** vouchers:*

<table>
  <tr>
    <td width="64%" valign="top">
      <img src="https://raw.githubusercontent.com/Human-Money-Project/.github/main/profile/assets/dashboard.png" alt="Desktop Dashboard with live FreeTaler balance and activity" width="100%" />
      <br /><sub><b>Desktop Dashboard:</b> Live FreeTaler balance, trust indicators, and verified transfer history.</sub>
    </td>
    <td width="36%" valign="top" align="center">
      <img src="https://raw.githubusercontent.com/Human-Money-Project/.github/main/profile/assets/mobile_dashboard.png" alt="Mobile Dashboard on smartphone viewport" width="100%" />
      <br /><sub><b>Mobile View:</b> Same full app for everyday use on Android and Desktop.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/Human-Money-Project/.github/main/profile/assets/send.png" alt="Send Vouchers with recipient trust badge and automatic change" width="100%" />
      <br /><sub><b>Send Vouchers:</b> Contact trust signal, automatic change splitting, and stealth privacy by default.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/Human-Money-Project/.github/main/profile/assets/create_voucher.png" alt="Create FreeTaler Voucher" width="100%" />
      <br /><sub><b>Create Voucher:</b> Issue FreeTaler, Minuto, or custom community vouchers in seconds.</sub>
    </td>
  </tr>
</table>

---

## How Everything Fits Together

```mermaid
flowchart TD
    APP["human-money-app (Desktop & Android Tauri v2 + React 19)"]
    CORE["human-money-core (Offline-First L1 ProofChain, SST V5, CEL, WASM)"]
    WOT["humoco-web-of-trust (Subjective Ego-Centric Web of Trust)"]
    PROTO["humoco-proto (Shared No-Unsafe Wire & Zero-Trust Verifier Kernel)"]
    SYNC["humoco-sync (Online Postbox: PHP >= 8.1 & Rust, N=1 Blind Lock)"]
    NODE["human-money-node (Notary Network: Phase-2 Cooperative Cells)"]

    APP --> CORE
    APP --> WOT
    CORE --> PROTO
    CORE -.->|"Optional v1.0"| SYNC
    PROTO --> SYNC
    PROTO --> NODE
    CORE -.->|"Optional Phase-2"| NODE
```

1. **Layer 1 — Autonomous Offline-First Vouchers ([`human-money-core`](https://github.com/Human-Money-Project/human-money-core)):**
   Core flows (issuing, verifying, paying, receiving, and trust piggybacking) always work **100% offline**. Deliberate offline double-spending mathematically exposes the offender's identity via **Shared-Signature Traps (SST V5)** when paths converge, while honest mistakes (such as restoring an older backup) preserve a transparent **social reconciliation** path with the affected party. Communities define custom standards in TOML + CEL (such as **FreeTaler** for testing or **Minuto** for time-backed credit).

2. **Social Layer — Subjective Web of Trust ([`humoco-web-of-trust`](https://github.com/Human-Money-Project/humoco-web-of-trust)):**
   People rate only contacts they actually know on four simple levels (0–3), building an ego-centric trust graph with **zero global credit scores**. The app cleanly separates *"Do I know and trust the issuer?"* (social trust) from *"Was double-spending checked online?"* (technical lock check) — formal **guarantors** carry real cryptographic/legal liability, while Web of Trust ratings carry social responsibility only.

3. **Two Permanently Coexisting Optional Layer-2 Paths (100% Zero-Knowledge Servers, Zero Forced Cloud):**
   - **Online Postbox ([`humoco-sync`](https://github.com/Human-Money-Project/humoco-sync)) — Launch v1.0 Focus:** Encrypted cloud backups, marketplace cards, contact sync, ticket-authenticated async inbox, and a **strictly single-server (`N = 1`) blind collision lock** per voucher. Runs in **5 minutes** on ordinary **PHP ≥ 8.1 shared web hosting** (7-file ZIP) or as a lightweight Rust daemon, with guided host relocation and orderly server sunset.
   - **Notary Network ([`human-money-node`](https://github.com/Human-Money-Project/human-money-node)) — Active Phase-2 (`v2.0.0-alpha.1`):** Cooperative **notary cells with trust-based alliances** (*HMNN v2+*) over blind 1-RTT HTTPS — **zero blockchain, zero Proof-of-Work, and `0 €` protocol clearing**. Embedded `branch_allowance` keeps 95–99% of everyday transfers globally stamp-free, giving communities a natural reason to cooperate when they want strong worldwide stranger-protection.

Both Layer-2 backends coexist permanently on equal footing and are never mixed inside the same payment bundle. Desktop and Mobile (**Android**) are co-equal, with **Mobile primary in daily life**.

### Ecosystem Repositories

| Repository | Current Version | Role |
|---|---|---|
| [`human-money-app`](https://github.com/Human-Money-Project/human-money-app) | `0.9.1` Beta | Desktop & Android Tauri v2 + React 19 client (5 locales, Simple/Expert UI, Marketplace, Quick-PIN, Social Recovery) |
| [`human-money-core`](https://github.com/Human-Money-Project/human-money-core) | `0.8.0` (WASM `0.6.0`) | Sovereign L1 Rust engine (`ProofChain`, SST V5, CEL rules, encrypted `FileStorage`, `N = 1` client, `wallet-cli`) |
| [`humoco-sync`](https://github.com/Human-Money-Project/humoco-sync) | `0.4.1` | Zero-knowledge comfort sync & `N = 1` blind collision lock server (`php/` ≥ 8.1 + Rust daemon) |
| [`humoco-web-of-trust`](https://github.com/Human-Money-Project/humoco-web-of-trust) | `0.4.0` | Standalone `#![forbid(unsafe_code)]`, WASM-ready subjective Web of Trust (`humoco-wot`) with zero cross-repo deps |
| [`humoco-proto`](https://github.com/Human-Money-Project/humoco-proto) | `0.3.0` | Shared `#![forbid(unsafe_code)]`, `wasm32`-clean wire formats & zero-trust verifiers for `N = 1` locks and Phase-2 `hmnn` |
| [`human-money-node`](https://github.com/Human-Money-Project/human-money-node) | `2.0.0-alpha.1` | Active Phase-2 HMNN v2+ cooperative notary cells & trust-based alliances (`crates/humoco-node/` over `humoco-proto::hmnn`) |

---

## Try It & Get Involved

* **Try the app in 30 seconds (no server needed):** Download a Desktop installer or Android APK from [`human-money-app` Releases](https://github.com/Human-Money-Project/human-money-app/releases) and start 100% offline with built-in **FreeTaler** vouchers. Available in **5 languages** (English, German, Spanish, French, Italian).
* **Run a community sync postbox:** Upload the 7-file PHP archive from [`humoco-sync`](https://github.com/Human-Money-Project/humoco-sync) (or export a pre-configured ZIP directly from **Settings** in the app) to any PHP ≥ 8.1 webspace, or spin up the Rust daemon.
* **Contribute:** Whether you work in **Rust & cryptography**, **React / Tauri / Android**, **PHP & hosting**, **translations**, **custom voucher standards**, or **everyday field testing**, you are warmly invited to join — read our [**Contributing Guide**](https://github.com/Human-Money-Project/.github/blob/main/CONTRIBUTING.md), browse the [**FAQ**](https://github.com/Human-Money-Project/human-money-app/blob/HEAD/docs/faq/FAQ.md), or see [**Support**](https://github.com/Human-Money-Project/.github/blob/main/SUPPORT.md).

---

## Status, License & Community

* **Pre-Launch Beta (`v0.9.1` → `v1.0`):** Ready for community pilots, experimentation, and developer evaluation — not yet intended for high-value production use. HuMoCo is **not** a cryptocurrency, investment vehicle, or financial product.
* **License:** All repositories in this organization are licensed under the [**Apache License 2.0**](https://www.apache.org/licenses/LICENSE-2.0).
* **Community:** Supported by the [**Menschlich Miteinander**](https://menschlich-miteinander.org/en/) association — *"Redesigning the tools of exchange — for more self-determination, genuine community, and living diversity."*
