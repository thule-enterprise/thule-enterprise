> **Language:** **English** | [Italiano](README.it.md)

# Thule Enterprise

Cross-platform software tools and applications built around practical utility, transparent data processing, and user autonomy.

## Overview

**Thule Enterprise** develops modular desktop and mobile applications (targeting Android, Windows, and Linux) focused on assisted digitization, optical recognition, and structured analysis of everyday items such as product labels, packaging, and publications.

Our projects are designed so that deterministic local processing and verifiable data sources always come first, while artificial intelligence remains an optional, user-controlled layer rather than an opaque black box.

## Core Principles

- **Local-First & Transparent Pipeline:** Baseline extraction, barcode reading, spell-checking, and dictionary heuristics run locally on the user's device, keeping raw inputs and intermediate results inspectable.
- **Optional & Decoupled AI:** Vision and language models (such as Google Gemini or OpenRouter-compatible models) are invoked only upon explicit user request, using the user's own API keys.
- **Modular Architecture:** Shared OCR engines, spatial text reconstruction, and localization datasets are maintained in a reusable core library to ensure consistency across applications.
- **Privacy & Data Sovereignty:** Zero proprietary telemetry. No usage analytics, scan contents, or personal data are collected or stored on Thule Enterprise servers.
- **LLM-Assisted Development (*Vibe Coding*):** Code and documentation are developed in part through LLM-assisted workflows, with direct review and verification by the author. Broader ethical questions surrounding model training and LLM usage are addressed in other, more suitable, venues.

## Ecosystem & Repositories

The public repositories and accompanying resources are being prepared for initial release. Once published, each project under the profile will have its own dedicated repository with specific documentation, build instructions, and release notes:

- **Shared core** on [GitHub](https://github.com/thule-enterprise/shared-core) and [GitLab](https://gitlab.com/thule-enterprise/shared-core) — The shared foundational library powering the suite (multi-engine OCR orchestration, spatial layout reconstruction, JSON spell-checking datasets, and native platform plugins such as `windows_ocr_plugin`).
- **Thule Scan: Food** on [GitHub](https://github.com/thule-enterprise/thule-scan-food) and [GitLab](https://gitlab.com/thule-enterprise/thule-scan-food) — Cross-platform Flutter application for inspecting food and pantry labels via local heuristics, barcode lookup on Open Food Facts, and optional Vision Language Model analysis.

*(Additional applications and domain-specific modules will be listed here as they reach public release.)*

## Website & Updates

- **Official Website:** [thule.it](https://www.thule.it) — Project hub, release news, and dedicated application pages (available in English and Italian).
- **License:** Projects are distributed under open-source licenses (such as **GNU GPLv3**); please refer to the `LICENSE` file in each individual repository for specific terms.
