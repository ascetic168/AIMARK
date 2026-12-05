# Changelog

All notable changes to the AIMARK public project page and release pipeline
will be documented in this file. Product installers are versioned by the
internal build; see [Releases](https://github.com/ascetic168/AIMARK/releases)
for downloadable artifacts.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Trilingual project page: language switchers on the README, with full
  Traditional Chinese (`README.zh-TW.md`) and Simplified Chinese
  (`README.zh-CN.md`) counterparts of the product overview.
- Public project page with product overview, positioning within the
  AIGATE family, and licensing. Release pipeline and platform
  availability follow the first internal build.
- Release workflow updated for the multi-type client: the MSI smoke
  test now verifies the right-click verb on the supported-type
  allow-list (SystemFileAssociations, spot-checking PNG and Python
  files) and the「設為機密檔案目錄」folder verb, all removed on
  uninstall; release notes reflect the same.
- README describes the extended product behavior: marking across
  images, plain text, source code and Office documents; confidential
  folders with automatic marking of new files; re-checking of edited
  and hand-marked files so their marking stays complete.
- PDF support: marking, confidential-folder watching and the
  right-click verb cover `.pdf`; copied text from marked PDFs is
  intercepted at the gateway; release smoke test spot-checks the
  `.pdf` verb.
- PDF marking upgraded to zero visible traces: the per-page marker is
  now an invisible zero-width text layer (Type3 blank glyphs with a
  ToUnicode CMap mapping the four watermark codepoints) — copied text
  from marked PDFs still carries the evidence, with nothing visible in
  the copy. The earlier visible tag remains recognized for files
  marked by previous versions.
