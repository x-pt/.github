# 🧰 X-PT · X Project Template

<div align="center">

**Ship production-ready GitHub projects in minutes.**

Modern, opinionated Cookiecutter scaffolds with CI/CD, quality gates, containers, and release automation built in.

[![Website](https://img.shields.io/badge/Website-x--pt.github.io-blueviolet?style=flat-square&logo=github)](https://x-pt.github.io)
[![Template](https://img.shields.io/github/stars/x-pt/template?style=flat-square&label=template&logo=github)](https://github.com/x-pt/template)
[![CI](https://github.com/x-pt/template/actions/workflows/ci.yml/badge.svg)](https://github.com/x-pt/template/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/x-pt/template?style=flat-square&logo=github&label=release)](https://github.com/x-pt/template/releases/latest)
[![Cookiecutter](https://img.shields.io/badge/Powered%20by-Cookiecutter-D4AA00?style=flat-square&logo=cookiecutter&logoColor=white)](https://github.com/cookiecutter/cookiecutter)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](https://github.com/x-pt/template/blob/main/LICENSE.md)

</div>

## 🚀 Quick Start

Use [uv](https://docs.astral.sh/uv/) for a zero-install run:

```bash
uvx cookiecutter gh:x-pt/template
```

Or install Cookiecutter once:

```bash
uv tool install cookiecutter
cookiecutter gh:x-pt/template
```

Pick a template, answer a few prompts, and get a project with modern tooling, CI/CD, and sensible defaults — ready to push.

## 📦 Templates & Live Examples

Every template has generated example repositories so you can preview the result before scaffolding:

| Template | Modern toolchain                                                    | Live examples                                                                                             |
| :------: | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
|   `py`   | Python 3.14–3.15 · `uv` · `uv_build` · ruff · ty · pytest 9 · prek  | [example-py](https://github.com/x-pt/example-py)                                                          |
|   `go`   | Go 1.26–1.27 · Cobra · Viper · GolangCI-Lint v2 · GoReleaser · prek | [example-go](https://github.com/x-pt/example-go)                                                          |
|   `rs`   | Rust 1.100+ · Rust 2024 · Cargo · rustfmt · clippy · husky-rs       | [example-rs](https://github.com/x-pt/example-rs)                                                          |
|   `ts`   | Node 22 / 24 / 26 · Vite+ · pnpm · Husky · commitlint               | [example-ts](https://github.com/x-pt/example-ts)                                                          |
|  `cxx`   | C++11–26 · CMake Presets / XMake · spdlog · cpp-httplib · GoogleTest · clang-format · prek | [CMake](https://github.com/x-pt/example-cxx-cmake) · [XMake](https://github.com/x-pt/example-cxx-xmake)   |
|  `cuda`  | CUDA 13.3.1 · CMake / XMake · GoogleTest · clang-format · prek      | [CMake](https://github.com/x-pt/example-cuda-cmake) · [XMake](https://github.com/x-pt/example-cuda-xmake) |

## ✨ What's Inside

- **Modern toolchains by default** — Python 3.14+ with uv + `uv_build` and pytest 9 TOML configs, Go 1.26+, Rust 1.100+ / 2024, Node 22/24/26 with Vite+, CUDA 13.3.1, and C++11–26 with CMake/XMake.
- **Automated quality gates** — version-matrix CI, prek/Husky/husky-rs Git hooks, commitizen/commitlint, rumdl, and Renovate with readable versions (no digest pinning).
- **Release ready** — git-cliff release notes and GitHub releases with cross-platform binaries, Python wheels/sdists, npm tarballs, SHA-256 checksums, and multi-stage Debian Trixie / Ubuntu 24.04 container images.
- **Batteries-included hygiene** — SECURITY, CODE_OF_CONDUCT, CONTRIBUTING, issue/PR templates, changelogs, and troubleshooting docs.
- **Kept in sync** — shared Cookiecutter metadata and generated example repositories updated automatically after CI passes.

## 🤝 Contributing

Ideas, bug reports, and pull requests are welcome.

- Browse the templates and docs: [x-pt/template](https://github.com/x-pt/template)
- Read the contributing guide: [CONTRIBUTING.md](https://github.com/x-pt/template/blob/main/CONTRIBUTING.md)
- Report a security issue privately: [SECURITY.md](https://github.com/x-pt/template/blob/main/SECURITY.md)

## 📄 License

MIT © X-PT · See [LICENSE.md](https://github.com/x-pt/template/blob/main/LICENSE.md).

<div align="center">

Maintained by [**@pplmx**](https://github.com/pplmx) · *To infinity and beyond* 🚀

</div>
