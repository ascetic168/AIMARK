# Troubleshooting

## Marking fails

| Message / symptom | Meaning / fix |
|---|---|
| 標記失敗（原檔未動）：… | Your original was left untouched — the file is safe. The detail names the cause; the common ones are below |
| Requires sign-in | Marking needs a gateway session — sign in (the marking dialog offers the login directly) |
| `invalid_file` | The gateway could not accept the file: the content is unreadable as its type looks, the file is too small (PNG below about 28×28), the text is not UTF-8, or the package is damaged |
| `body_too_large` | The file is over **32 MB** — split or compress the material first |
| `no_active_wm_key` | The gateway has **no active watermark key** right now — an administrator must issue one in the admin console. Auto-marking pauses as a batch and resumes by itself about a minute later; manual marks simply retry |
| `revoked` | This document was **revoked** by your security team and can no longer be issued |
| Network errors | Transient failures retry automatically (three attempts with increasing waits); a persistent failure ends in the 失敗 list — check VPN / intranet reachability |

## Special files

| Symptom | Meaning |
|---|---|
| Encrypted / password-protected PDF refused | The gateway can only mark plaintext: remove the password, mark the PDF, protect it again |
| IRM-protected file refused | Take the file out of IRM protection, mark it, place it back under protection |
| File in OneDrive / a cloud-sync folder | After the marked version replaces the original, the **unmarked original can survive in the sync service's version history** — clean it up there as well; AIMARK shows this reminder in the marking dialog |

## Common questions

**Nothing happened when I right-clicked a file / folder.**
The right-click entries are registered per user (toggles in **設定**) or machine-wide by the MSI. Check the entry is enabled in settings, that the file type is supported, and that AIMARK is running — launching it while closed starts it and opens the marking dialog.

**A second window didn't open.**
AIMARK runs as a single instance. Launching it again (including `aimark mark <path>`) hands the request to the running window.

**Who can see what I marked?**
Every marking is recorded at the gateway under your account — document, copy number, title, time. Your security team sees the record as part of the audit trail; the **文件庫** tab shows the issuance history of your own documents.

**Does marking change how my files open?**
Images, Office documents, PDFs and text look and read exactly as before. Source and script files are marked in a way that can never affect program execution. AIMARK verifies after every marking that the replaced file really carries the marking before it reports success.

**Can I remove a marking later?**
AIMARK provides no removal function. Markings are issued by the gateway under audit, and re-marking an already-marked file only issues a new, audited copy number. On watched files (confidential folders and hand-marked files), edits that damage a marking are detected and the marking is refreshed automatically. If a document must genuinely leave the marked set — a false positive, a public release — contact your security team: revocation happens at the gateway, not in your file.

**I signed out and my folder files stopped marking.**
That is the offline queue working: files discovered while signed out wait in the queue (up to 1000) and are marked automatically — together with a catch-up sweep — right after you sign in again.

**My marking disappeared / a marked file looks unmarked now?**
If you edited the file, its marking coverage was refreshed automatically as a new copy — check the 活動紀錄 in the **自動標記** tab and the copy number in **文件庫**. If a file was replaced by someone else's copy (e.g. restored from sync history), mark it again; AIMARK will recognize it and offer to re-issue under its document.
