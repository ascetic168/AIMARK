# Getting started

AIMARK is the desktop marking client of the AIGATE family: it puts confidential marking on every employee's desktop, so marked documents can be issued by the people who own them. This guide takes you from installation to sign-in.

## Requirements

- Windows 10 or 11 (x64).
- A reachable company AIGATE gateway and a personal account on it, issued by your administrators. AIMARK never marks on its own: every marking is performed by the gateway, under your identity — that is what makes every marking auditable.
- No local prerequisites; the package is self-contained.

## Install

Two packages are published on the [Releases](https://github.com/ascetic168/AIMARK/releases) page, each with a `SHA256SUMS.txt` for verification:

| Package | Suited for |
|---|---|
| MSI installer | Managed fleets — machine-wide install, silent deployment with `msiexec /i <package> /qn`, GPO/Intune-ready. Registers the Explorer right-click entries for **every user on the machine**; they are removed automatically on uninstall. |
| Portable zip | Evaluation and per-user setups — extract and run `aimark.exe` directly. |

AIMARK runs as a **single instance**: launching it again (for example from a right-click marking) hands the request to the running window instead of opening a second one.

## Sign in

1. Launch AIMARK.
2. Enter the **伺服器位址** (server address — ask your administrators, e.g. `https://aigate.company.internal`), your **帳號** (account) and **密碼** (password), then choose **登入** (sign in).
3. Optionally tick **記住帳號**（於本機保存登入狀態）: your session token is then kept in **Windows Credential Manager**, and the next launch restores the session silently.

To sign out, use **登出** at the top of the window. This deletes the locally stored session token; you will need to sign in again.

## Settings

The **設定** (settings) tab manages:

- **伺服器** — the gateway address; **儲存** to save.
- **帳號** — the remembered account (session token in Windows Credential Manager). Unticking it and signing out deletes the local token.
- **檔案總管右鍵選單（支援的檔案類型）** — shows/hides the「標記為機密文件」right-click entry for supported file types. Written to HKCU (current user only) — the MSI manages the same entries machine-wide.
- **檔案總管右鍵選單（資料夾）** — shows/hides the「設為機密檔案目錄」folder entry, the main entry point of [confidential folders](confidential-folders.md).

## What marking does — and does not

- Marking **uploads a copy of your file to the company gateway** and replaces the original with the marked version. Every marking is recorded at the gateway: who issued which copy of which document, and when.
- A marked document carries an **invisible, attributable signature**: wherever a copy ends up, it identifies the document and its intended recipient — and the gateway blocks marked content from reaching external AI providers.
- Marking is **not encryption**: it changes nothing about who may open the file, and it does not make the file secret. It makes the file traceable.
- AIMARK only accepts **plaintext** files: IRM-protected files must be decrypted first, marked, then placed back under protection.

## Next

- [Marking files](marking-files.md) — mark a single file from Explorer
- [Confidential folders](confidential-folders.md) — folders whose contents stay marked automatically
- [Troubleshooting](troubleshooting.md) — errors, limits and answers
