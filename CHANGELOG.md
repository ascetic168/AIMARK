# Changelog

All notable changes to the AIMARK public project page and release pipeline
will be documented in this file. Product installers are versioned by the
internal build; see [Releases](https://github.com/ascetic168/AIMARK/releases)
for downloadable artifacts.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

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
