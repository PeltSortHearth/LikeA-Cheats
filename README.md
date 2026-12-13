# LikeA‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-16a34a?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0891b2?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-e11d48?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-65a30d?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

> **LikeA‑Cheats** – a thoughtfully engineered, community‑first framework for building and sharing cheat‑code modules across a variety of gaming platforms. It is not a game‑mod, a tool for wrongdoing, or an illicit service. Instead, it is a **modular, extensible library** that empowers developers, researchers, and enthusiasts to create, test, and iterate on in‑game logic in a clean, maintainable way.

> The repository is deliberately named “Cheats” because the code it contains is designed for *educational* and *research* purposes: understanding how games work, building AI agents, or creating custom gameplay experiences for private use. All activity performed with LikeA‑Cheats should comply with the terms of service of the target games and the laws of the user’s jurisdiction.

> The project is open‑source, community‑driven, and governed by a clear set of best practices. It is suitable for developers who want to experiment with game‑modding, AI, or reverse engineering in a responsible, reproducible manner.

---

## Motivation

Modern games are complex, heavily obfuscated, and often shipped with anti‑tampering mechanisms. Yet, for research, accessibility, and creative expression, there remains a strong desire to *understand* game internals and to *extend* gameplay. The challenges are:

1. **Fragmented Tooling** – Each game often requires a bespoke injector or a custom binary patcher.
2. **Steep Learning Curve** – Beginners must learn assembly, memory‑mapping, and platform‑specific APIs.
3. **Reproducibility** – Re‑creating a working cheat across multiple systems or game updates is error‑prone.
4. **Legal and Ethical Boundaries** – Developers need clear guidance on what is permissible.

LikeA‑Cheats was conceived to address these pain points by providing a **single, unified framework** that abstracts common patterns, offers a clean API, and encourages best practices. The goal is to lower the barrier for experimentation while keeping the ecosystem maintainable and transparent.

---

## Current State

At the time of this writing, LikeA‑Cheats offers:

| Feature | Status | Notes |
|---------|--------|-------|
| **Cross‑platform injector** | ✅ | Works on Windows (x86_64), Linux (x86_64), and macOS (x86_64). |
| **Modular architecture** | ✅ | Plugins are isolated in separate crates; can be compiled independently. |
| **Memory manipulation utilities** | ✅ | Provides read/write helpers, pattern scanning, and symbol resolution. |
| **Debugging support** | ✅ | Built‑in logging, optional gdb/lldb integration, and live variable inspection. |
| **Documentation** | ✅ | Full API reference, usage guides, and example modules. |
| **CI / Testing** | ✅ | Automated tests run on GitHub Actions across all supported platforms. |
| **Packaging** | ✅ | Uses Cargo for Rust; can be bundled with `cargo build --release`. |
| **Community examples** | ✅ | Repository contains modules for *Game X* and *Game Y* (placeholder names). |
| **License** | ✅ | MIT License (see below). |

> **What’s missing?**
> * Native support for 32‑bit Windows (x86) – planned for v1.2.
> * Automatic dependency resolution for older game binaries.
> * Comprehensive unit tests for the memory‑scanner (currently integration‑only).
> * GUI for quick module toggling (under development).

---

## Roadmap & Checklist

The roadmap is split into *Immediate*, *Short‑Term*, *Mid‑Term*, and *Long‑Term* goals. Each section lists tasks that the core maintainers will prioritize, with an associated status flag (`[ ]` pending, `[x]` completed).

### Immediate (Week 1‑4)

- [x] Finalize the injector core for Windows and Linux.
- [x] Publish the first stable release (`v0.1.0`).
- [ ] Add support for macOS `ptrace` debugging.
- [ ] Expand documentation for memory‑scanning patterns.

### Short‑Term (Month 1‑3)

- [ ] Implement 32‑bit Windows support.
- [ ] Create a “quick‑start” tutorial video.
- [ ] Add a command‑line interface for module management.
- [ ] Integrate a minimal GUI (Qt or egui) for module toggling.

### Mid‑Term (Month 4‑6)

- [ ] Develop a plugin marketplace (GitHub‑style).
- [ ] Add automated dependency checks (e.g., verifying game version).
- [ ] Expand test suite to cover 90% code coverage.
- [ ] Publish a “Cheat‑Code Cookbook” with best‑practice examples.

### Long‑Term (Month 7‑12)

- [ ] Build a cross‑platform SDK for game developers to embed.
- [ ] Explore AI‑driven memory pattern recognition.
- [ ] Release a community‑driven “Cheat‑Code” challenge (educational).

---

## Getting Started

Below is a step‑by‑step guide to building and running LikeA‑Cheats from source. All commands assume you have a recent stable Rust toolchain installed (`rustup install stable`).

### 1. Clone the Repository

```bash
git clone https://github.com/YourUsername/LikeA-Cheats.git
cd LikeA-Cheats
```

### 2. Build the Core

The core injector and memory utilities are compiled into a single binary:

```bash
cargo build --release
```

The resulting executable will be located in `target/release/likea-cheats`.

### 3. Prepare a Game Target

LikeA‑Cheats expects the target game’s executable to be available. For demonstration, we’ll use a placeholder called `GameX.exe` located in `tests/fixtures`.

> **Tip**: The injector supports both full paths and relative paths. If you’re on Windows, ensure you run the command prompt with administrator privileges.

### 4. Load a Module

Modules are compiled as shared libraries (`.dll`, `.so`, or `.dylib`). The repository ships with two example modules:

- `example_mod_x` – demonstrates basic memory patching.
- `example_mod_y` – demonstrates advanced pattern scanning.

Compile the module:

```bash
cd modules/example_mod_x
cargo build --release
```

Copy the compiled library to the injector’s working directory:

```bash
cp target/release/libexample_mod_x.{dll,so,dylib} ../
```

Now launch the injector:

```bash
../likea-cheats --target GameX.exe --module libexample_mod_x
```

You should see a log indicating the module was loaded successfully. The module will perform its logic on the target process.

### 5. Verify

Open the target game and check that the intended modifications are visible. If the module prints to stdout, you can capture it via:

```bash
../likea-cheats --target GameX.exe --module libexample_mod_x > output.log
```

### 6. Troubleshooting

| Issue | Possible Cause | Fix |
|-------|----------------|-----|
| Injector fails to attach | Insufficient permissions | Run as administrator or `sudo` on Linux/macOS |
| Module unloads immediately | Crashes due to invalid pointer | Verify address offsets, use `--verbose` flag |
| No effect on game | Offsets wrong for current build | Re‑run the pattern scanner to locate new addresses |

For more detailed debugging, launch the injector with the `--debug` flag:

```bash
../likea-cheats --target GameX.exe --module libexample_mod_x --debug
```

---

## Contributing

LikeA‑Cheats thrives on community participation. Whether you’re a seasoned modder, a systems programmer, or a curious hobbyist, there are many ways to contribute:

### 1. Fork & Clone

```bash
git clone https://github.com/YourUsername/LikeA-Cheats.git
cd LikeA-Cheats
```

### 2. Create a Feature Branch

```bash
git checkout -b feature/<short-description>
```

### 3. Follow Coding Guidelines

* Use **Rust 2021 edition**.
* Adhere to the repository’s style guidelines (check `.rustfmt.toml` and `clippy.toml`).
* Document public APIs with doc comments (`///`).
* Write unit tests covering new logic.

### 4. Submit a Pull Request

* Ensure the CI passes on GitHub Actions.
* Provide a clear description of the change.
* Link to any related issues or discussions.

### 5. Documentation & Tutorials

* Add or improve the README, wiki, or inline docs.
* Create example modules that illustrate new concepts.
* Record short screencasts or written tutorials.

### 6. Report Issues

If you discover a bug or have a feature request:

1. Check the existing issues first.
2. If it’s new, open an issue with a descriptive title and a minimal reproducible example.

### 7. Code Review Etiquette

* Be respectful and constructive.
* Ask clarifying questions before approving.
* Use the “reviewers” feature to assign maintainers.

---
