# Marking files

Mark a single file when you want it traceable from now on. Marking is performed by the AIGATE gateway: AIMARK uploads your file, the gateway issues the marked version under your identity, and AIMARK replaces the original with it.

## Supported types

| Type | Extensions |
|---|---|
| Images | `.png` |
| PDF | `.pdf` |
| Office documents | `.docx` `.docm` `.xlsx` `.xlsm` `.pptx` `.pptm` |
| Plain text | `.txt` `.md` `.log` |
| CSV / TSV data files | `.csv` `.tsv` |
| Source / scripts / config | about 50 extensions — e.g. `.py` `.js` `.ts` `.jsx` `.tsx` `.java` `.kt` `.rs` `.go` `.c` `.cpp` `.h` `.cs` `.php` `.rb` `.sh` `.bash` `.zsh` `.ps1` `.sql` `.yaml` `.yml` `.toml` … |

Files of other types are not offered the marking entry. A few limits apply:

- Files up to **32 MB**.
- PNG images at least **28×28 pixels**.
- Text, source and CSV files are accepted in **UTF-8, Big5 (cp950), GBK or GB18030**. Files in a legacy encoding are strictly transcoded to UTF-8 by the gateway when marked — the file that replaces your original is always UTF-8 (transcoded CSVs gain a UTF-8 BOM so Excel displays Chinese correctly). The response discloses the source encoding.
- **Encrypted or password-protected PDFs** are refused — decrypt first (see [Troubleshooting](troubleshooting.md)).
- **IRM-protected files** are refused — decrypt from protection, mark, place back under protection.

In CSV files the watermark never touches your data integrity: clusters embed only inside text cell values — the first column of every row, empty cells and numeric/date/currency-style fields are never touched, and column count, delimiters, line endings and quoting are preserved.

## Mark from Explorer

1. Right-click a supported file → 「標記為機密文件」(*Mark as confidential document*). Signing in first is required — if you are not signed in, the dialog offers the login.
2. The dialog shows the file name and size, then:
   - **文件標題** (document title) — the title this document is registered under at the gateway; defaults to the file name.
   - **重發文件** (re-issue) — for a file that belongs to a document marked before: press **選既有** to pick the existing document and issue this file as its next copy (序號 +1), or leave it empty to register a new document.
   - If the file already carries a marking, AIMARK warns you first: marking again issues a **new copy number of the same document**.
   - If the file sits in a cloud-sync folder (OneDrive and the like), AIMARK reminds you: ⚠ 此檔位於雲端同步資料夾——取代後原檔仍可能留存於同步服務的版本歷史 (*after replacement the original may survive in the sync service's version history*). Clean up there too — see [Troubleshooting](troubleshooting.md).
3. Choose **標記並取代原檔** (*mark and replace the original*). While the upload runs you see 上傳中——伺服器嵌入簽章… (*uploading — the server embeds the signature*).
4. On success the file has been replaced and the dialog confirms: ✔ 標記完成，已取代原檔, with the document's **識別碼** (identifier), its registered title and the copy number (doc_id／序號). AIMARK's local self-check has verified that the replaced file carries the marking.
5. **取消** closes without touching the file. If marking fails, your **original is untouched** — the failure line reads 標記失敗（原檔未動）, and **重試** retries.

The same dialog can be started from the command line: `aimark mark <path>`.

## What happens to the original

The marked version **replaces the original**: after marking, the unmarked copy is gone from disk — the original is destroyed on a best-effort basis (this is exactly why the cloud-sync reminder matters). The replacement is written atomically: a temporary file is completed first and swapped in with a single rename, so a failure or power loss mid-way always leaves the original as it was. While marking runs, AIMARK also guards against clobbering your edits: if you change the file during the upload, the stale marked copy is discarded and the file is re-marked from its newer content.

## Staying marked

Files you marked by hand are kept under AIMARK's watch — even outside any confidential folder: if a later edit leaves the marking incomplete, AIMARK re-marks the file automatically as the next copy of the same document. The same policy governs [confidential folders](confidential-folders.md); the **文件庫** (library) tab shows each file's marking status and the issuance history of your documents at the gateway.

## Does marking change the file?

Images, Office documents, PDFs and text look and read exactly as before — that is the point. Source and script files are marked in a way that can never affect program execution. Either way, what you gain is invisible: the evidence only surfaces when the gateway or your security team examines the content.
