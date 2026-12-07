🦄 Unicorn Language

<div align="center">

A seed repository for the Unicorn Compiler — multi-dialect, multi-language, one unicorn.

https://img.shields.io/badge/status-seed%20%2F%20early%20dev-orange?style=for-the-badge
https://img.shields.io/badge/language-🦄%20Unicorn-purple?style=for-the-badge
https://img.shields.io/badge/dialects-15%2B-blueviolet?style=for-the-badge
https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge
https://img.shields.io/badge/license-MIT-yellow?style=for-the-badge

"Satu bahasa untuk semua bahasa."

</div>

---

🌱 What is this?

Unicorn Language is not just a programming language — it's a multi-dialect language ecosystem that unifies dozens of spoken languages and regional dialects into a single, coherent syntax layer.

This repository is the seed (bibit) of the Unicorn Compiler. Once the seed is stable, it will be bundled into the Unicorn Installer, which users can download and use to compile/run .uni programs in their preferred dialect.

Think of this repo as the kernel — small, portable, and ready to grow into something huge.

---

✨ Why Unicorn?

· 🌍 Polyglot by design — write once, read in your own dialect.
· 🧬 Dialect-first architecture — every dialect is a first-class citizen, not a translation hack.
· 🧩 Modular seed — small enough to fork, powerful enough to extend.
· 🚀 Bundled with the installer — one download, all dialects.
· 🦄 Zero-cost abstractions — because unicorns don't like waste either.

---

🗣️ Supported Languages & Dialects

Unicorn isn't a translator — it's a compiler with dialect backends. Each dialect maps to the same semantic core.

Region Language Dialects / Variants Status
🇮🇩 Indonesia Javanese Ngoko, Krama, Krama Inggil 🚧 Draft
🇮🇩 Indonesia Sundanese Lemes, Loma 🚧 Draft
🇮🇩 Indonesia Dayak (regional split) 📝 Planned
🇮🇩 Indonesia Betawi Standard, Slang 🚧 Draft
🇮🇩 Indonesia ...and others (TBD) 📝 Planned
🇬🇧 English UK English Standard 🚧 Draft
🇺🇸 English US English Standard 🚧 Draft
🇮🇳 English Indian English Standard 🚧 Draft
🇯🇵 Japanese Standard 敬語 / 標準語 🚧 Draft
🇯🇵 Japanese Slang 若者言葉 📝 Planned
🇵🇭 Philippines Standard Taglish / Filipino 🚧 Draft
🇵🇭 Philippines Slang Conyo, Beki 📝 Planned

✅ More dialects coming. Don't see yours? Open an issue — "I'm too lazy to write a lot, I'll do it later" is a valid PR title here. 😄

---

🏗️ Architecture

```
┌──────────────────────────────────────────────────┐
│                  .uni source file                │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   Lexer / Parser│  (dialect-agnostic core)
              └────────┬────────┘
                       │  AST
                       ▼
              ┌─────────────────┐
              │  Semantic Core  │  (Unicorn IR)
              └────────┬────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
   ┌─────────┐   ┌──────────┐   ┌──────────┐
   │ Dialect │   │  Dialect │   │  Dialect │   ...
   │ Javanese│   │ Japanese │   │ English  │
   └────┬────┘   └────┬─────┘   └────┬─────┘
        │             │              │
        ▼             ▼              ▼
   ┌─────────────────────────────────────┐
   │     Unicorn Installer (bundle)      │
   │  → compile, run, and package .uni   │
   └─────────────────────────────────────┘
```

· Frontend: parses .uni source with dialect-tagged tokens.
· Core: normalizes everything into Unicorn IR.
· Backend: dialect emitters / transpilers / interpreters.
· Installer: seeds the compiler into the user's machine (unicorn install).

---

📦 Installation

Option A — Use the Installer (recommended, once released)

```bash
# Download Unicorn Installer
curl -fsSL https://get.unicorn-lang.dev | sh
```

The installer bundles the seed compiler + all dialect packs + REPL.

Option B — Build from source (this repo)

```bash
git clone https://github.com/<your-org>/unicorn-language-seed.git
cd unicorn-language-seed

# Bootstrap the seed
make bootstrap

# Run the compiler
./unicorn --version
```

Requirements

· Rust 1.75+ (or Node 20+ for the JS seed — TBD)
· Git
· A little patience 🐢 (this is a seed repo, after all)

---

🚀 Quick Start

Create hello.uni:

```unicorn
# hello.uni — ditulis dalam dialek Jawa (Ngoko)
cetak("Sugeng rawuh ing Unicorn! 🦄")
```

Compile & run:

```bash
unicorn run hello.uni
# → Sugeng rawuh ing Unicorn! 🦄
```

Switch dialect with a flag:

```bash
unicorn run hello.uni --dialect=java-ngoko
unicorn run hello.uni --dialect=en-US
unicorn run hello.uni --dialect=ja-slang
```

Same file. Same semantics. Your dialect, your vibe.

---

🗺️ Roadmap

☑ Seed repo initialization
☑ Dialect registry skeleton
☐ Lexer + Parser for Unicorn IR v0.1
☐ Javanese dialect backend
☐ Sundanese dialect backend
☐ English (US / UK / IN) backends
☐ Japanese (standard + slang) backend
☐ Filipino (standard + slang) backend
☐ Betawi + Dayak backends
☐ Unicorn Installer v1.0 🎉
☐ Language Server Protocol (LSP) support
☐ Package manager: unicorn pkg

"I'm too lazy to write a lot, I'll do it later" — the official roadmap philosophy.
Features land when they land. PRs land faster.

---

🤝 Contributing

We accept:

· 🐛 Bug reports
· 💡 Dialect proposals
· 📚 Documentation (very welcome — this README needed it!)
· 🌍 New language backends
· 🧪 Test cases
· 🦄 Memes about unicorns

See CONTRIBUTING.md for the full guide.

Quick rules:

1. Fork → branch → PR.
2. Dialect PRs must include at least 10 sample programs.
3. Be nice. Unicorns are sensitive creatures.

---

📜 License

MIT © Unicorn Language Contributors — see LICENSE.

---

💬 Community

· 💬 Discord: coming soon
· 🐦 Twitter / X: coming soon
· 📧 Email: hello@unicorn-lang.dev

---

<div align="center">

🦄 Dibuat dengan ❤️, ☕, dan sedikit kemalasan yang produktif.

Sekian dan terima kasih. ✨

</div>
