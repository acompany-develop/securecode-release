> [!NOTE]
> This repository is being prepared for public release. It will remain private until Phase 1 binary distribution begins.

# SecureCode

A secure coding agent from Acompany that enables AI-assisted development without exposing confidential source code.

[![SecureCode demo](https://img.youtube.com/vi/QCwp4IbuP2I/maxresdefault.jpg)](https://youtu.be/QCwp4IbuP2I?si=Qx4Za7sfdluWB0Ca)

[Product site](https://www.acompany.tech/) | [Contact](https://www.acompany.tech/contact) | [日本語](./README.md)

## Overview

SecureCode sends confidential source code to a Confidential Computing environment and runs LLM inference inside a sealed execution region. This keeps in-flight data invisible to infrastructure providers, model providers, and any other third party while still delivering AI-assisted coding.

It targets engineering organizations that handle proprietary code and want to add code generation, review, refactoring, bug fixing, and test generation to their existing terminal-centric workflow without disruption.

## Highlights

- **Confidential code protection**: Inference runs inside a Trusted Execution Environment, protecting source code I/O and LLM processing
- **Workflow fit**: Terminal-first UX that drops directly into day-to-day development
- **Audit-ready**: Records and visualizes AI usage logs so you can trace who used AI on which codebase and when
- **Models**: Open-weight LLMs including GPT-OSS, Qwen3.5, and Qwen3-Coder-Next

## Installation

### macOS / Linux

<!-- TODO: finalize install script URL before going public -->
```bash
curl -fsSL https://raw.githubusercontent.com/acompany-develop/securecode-release/main/scripts/install.sh | sh
```

After installation, the `securecode` command will be available on your PATH.

### Windows

<!-- TODO: finalize Windows distribution format before going public -->
Download the latest Windows binary from [Releases](https://github.com/acompany-develop/securecode-release/releases).

### Requirements

- macOS 12+ (arm64 / x64)
- Linux glibc 2.28+ or musl (arm64 / x64)
- Windows 10+ (arm64 / x64)

## Quick Start

### 1. Set your API key

SecureCode requires an API key issued by Acompany. Please [contact us](https://www.acompany.tech/contact) to request one.

```bash
export SECURECODE_API_KEY=<your-api-key>
```

### 2. Launch in your project directory

```bash
cd /path/to/your/project
securecode
```

A TUI will start an interactive coding-assistance session.

<!-- TODO: add screenshots before going public -->

## Support

- **Sales / general inquiries**: https://www.acompany.tech/contact
- **Bug reports / feature requests**: [Issues](https://github.com/acompany-develop/securecode-release/issues) in this repository

## License

- This software is distributed as a proprietary binary. The applicable license agreement is bundled with each release archive.
- Licenses of bundled third-party dependencies are listed in the `THIRD-PARTY-LICENSES.txt` shipped with each release.
- SecureCode is a fork built on top of [opencode](https://github.com/sst/opencode) (MIT). Upstream copyright and license information is included in `THIRD-PARTY-LICENSES.txt`.

## Links

- Product: https://www.acompany.tech/
- Press release: https://prtimes.jp/main/html/rd/p/000000128.000046917.html
- Demo video: https://youtu.be/QCwp4IbuP2I

---

Copyright © 2026 Acompany Inc. All rights reserved.
