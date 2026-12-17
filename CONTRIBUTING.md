# Contributing to Human Money Project (HuMoCo)

Thank you for your interest in contributing to **HuMoCo**! Whether you write Rust or TypeScript, run PHP hosting, translate the interface, author community voucher standards, or test everyday offline flows, your help is welcome.

---

## Ways to Contribute

* **App & UI (`human-money-app`):** React 19, TypeScript, Tailwind CSS v4, Tauri v2 (Desktop & Android), UX polish, and translations (EN, DE, ES, FR, IT).
* **Core Protocol & Cryptography (`human-money-core`, `humoco-proto`, `humoco-web-of-trust`):** Rust L1 vouchers, SST V5, CEL standards, WASM portability, wire codecs, and Web of Trust algorithms.
* **Layer-2 Servers (`humoco-sync`, `human-money-node`):** PHP ≥ 8.1 shared-hosting parity, Rust sync daemon, hoster guides, and Phase-2 cooperative notary cells.
* **Field Testing, Standards & Docs:** Real-world testing on Desktop/Android, designing regional voucher standards, improving documentation, and sharing clear bug reports.

---

## Local Multi-Repository Setup

The Rust crates link each other via relative sibling paths (`../humoco-proto`, `../human-money-core`, etc.), so clone the repositories side-by-side inside one parent folder:

```bash
mkdir humoco && cd humoco
git clone https://github.com/Human-Money-Project/humoco-proto.git
git clone https://github.com/Human-Money-Project/human-money-core.git
git clone https://github.com/Human-Money-Project/humoco-web-of-trust.git
git clone https://github.com/Human-Money-Project/humoco-sync.git
git clone https://github.com/Human-Money-Project/human-money-app.git
git clone https://github.com/Human-Money-Project/human-money-node.git
```

### Verification Commands by Repository

* **`humoco-proto` / `humoco-web-of-trust`:**
  ```bash
  cargo fmt --all -- --check
  cargo clippy --all-targets -- -D warnings
  cargo test
  cargo check --target wasm32-unknown-unknown
  ```
* **`human-money-core`:**
  ```bash
  cargo fmt --check
  cargo clippy --all-targets -- -D warnings
  cargo test
  cargo check --target wasm32-unknown-unknown
  ```
* **`humoco-sync`:**
  ```bash
  cd rust && cargo test
  ./tests/run.sh --target both --allow-missing-php
  ```
* **`human-money-app`:**
  ```bash
  npm ci
  ./run-tests.sh --quiet
  npm run i18n:check
  ```
* **`human-money-node`:**
  ```bash
  cargo fmt --all -- --check
  cargo clippy --all-targets -- -D warnings
  cargo test
  ```

---

## Pull Request Guidelines

1. Keep changes focused and small; explain **what** changed and **why** in your PR description.
2. Preserve offline-first sovereignty: Layer-1 vouchers (`human-money-core`) must continue to work 100% offline, and `humoco-proto` / `humoco-web-of-trust` must stay `#![forbid(unsafe_code)]` and `wasm32`-clean.
3. Add or update tests that genuinely cover the invariant you touched — never weaken existing assertions to make CI pass.
4. Never commit real private keys, mnemonics, personal backups, or server credentials.

## License

All repositories in `Human-Money-Project` are licensed under the **Apache License 2.0**. By submitting a contribution, you agree that your contribution will be licensed under the **Apache License 2.0**.
