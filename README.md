# AIMARK

![Release](https://img.shields.io/github/v/release/ascetic168/AIMARK)

**English** · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md)

**The desktop companion of AIGATE — turn your own confidential documents into traceable ones, yourself, in one click.**

## Why AIMARK

Your confidential documents are only protected if they are marked. Until now, marking was a central team's job — slow, and it covered a fraction of the documents that matter. AIMARK puts marking on every employee's desktop:

- 🔏 **Mark it yourself, keep working.** Right-click a file, one click, and your confidential document carries the invisible, attributable signature issued by your company's AIGATE gateway — identifying the document and its intended recipient wherever a copy ends up. Supported types: images (PNG), plain text, CSV/TSV data files, source code and scripts, Office documents (Word/Excel/PowerPoint), and PDF.
- 📁 **Mark the whole folder, keep it marked.** Designate confidential folders — every supported file in them is marked automatically, new files are picked up as they appear, and edited files are re-checked so their marking stays complete as the content grows. Files you marked by hand anywhere on disk are kept under the same watch.
- 🗑️ **The original does not survive.** AIMARK replaces your file with the marked confidential version, so unmarked copies of confidential material don't linger on disk.
- 🛡️ **It feeds the checkpoint.** Marked content is what the AIGATE gateway intercepts: a simple copy-paste of your marked document cannot pass through the gateway to an external cloud — the attempt is blocked and your security team is notified.
- 🔑 **Nothing to protect on your machine.** AIMARK holds no secrets: the gateway performs the marking server-side, and every marking is recorded — who issued which copy of which document, and when.

## How it works

```mermaid
graph LR
    U[Employee] -->|1. pick file| A[AIMARK desktop]
    A -->|2. upload plaintext copy| G[AIGATE gateway]
    G -->|3. marked document| A
    A -->|4. replace original| D[Confidential document on disk]
    G -. marking recorded .-> SEC[Security / audit trail]
```

AIMARK is a thin client for your company's AIGATE gateway (internal deployment): it never sees marking keys and cannot produce markings on its own. If the gateway is unreachable, marking simply fails — by design, marked documents only ever come from the audited gateway.

Full usage guides live in [docs/](docs/getting-started.md): **[Getting started](docs/getting-started.md)** · **[Marking files](docs/marking-files.md)** · **[Confidential folders](docs/confidential-folders.md)** · **[Troubleshooting](docs/troubleshooting.md)**.

## Availability

Prebuilt Windows packages — an MSI installer (GPO/Intune-ready silent deployment) and a portable zip — are published on the [Releases](https://github.com/ascetic168/AIMARK/releases) page, each accompanied by `SHA256SUMS.txt`.

AIMARK v1 targets **Windows 10/11 (x64)**, matching GPO/Intune-managed fleets. Support for additional platforms (macOS, Linux) is under evaluation for future releases; the underlying watermark codec itself is platform-independent.

## License

AIMARK is proprietary software — all rights reserved, see [LICENSE](LICENSE). The source code of this project is not publicly available; prebuilt installers are provided for evaluation and licensed deployment. For licensing inquiries, contact the maintainer via GitHub.
