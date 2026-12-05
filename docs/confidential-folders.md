# Confidential folders

A confidential folder (機密檔案目錄) is a folder whose supported files mark themselves: everything already there is marked, new files are picked up as they appear, and edited files are re-checked — the folder stays fully marked without anyone running a marking pass by hand.

## Designate a folder

Two entry points:

- Right-click the folder in Explorer → 「設為機密檔案目錄」(*set as confidential folder*).
- In AIMARK's **自動標記** (auto-mark) tab, press **＋ 加入機密目錄…** and pick the folder.

Either way, AIMARK asks for **one explicit confirmation** first, because it changes what happens to files in that folder:

> 之後此目錄（含所有子目錄）下可處理的檔案將自動標記，並以已標記檔案直接取代原檔——不逐檔確認。
> 已標記的檔案自動跳過；標記失敗時原檔不動。可隨時在本分頁移除目錄。
>
> (*From now on, processable files in this folder — including all subfolders — are marked automatically and replaced by their marked versions, without per-file confirmation. Already-marked files are skipped automatically; on failure the original is left untouched. You can remove the folder in this tab at any time.*)

The folder-level opt-in **is** the confirmation point — after it there are no per-file dialogs. Designate only folders whose contents are meant to be confidential.

## What the watch does

- **Initial sweep** — right after designation (and after each sign-in), AIMARK walks the folder tree recursively and marks every existing unmarked supported file.
- **New files** — picked up as they appear. A file is only marked once it is complete: files mid-copy or mid-download are left alone until their size has settled for a couple of seconds.
- **Never touched** — temporary and lock files (`.tmp`, `.part`, `.crdownload`, `.partial`, Office `~$` lock files, AIMARK's own temporary files) and files that are already marked.
- **Edits** — when a marked file is edited and the change leaves its marking incomplete, AIMARK re-marks it as the **next copy** (序號 +1) of the same document: the edited copy is a new copy. Files whose marking is still complete are left alone.
- **Hand-marked files** — files you marked yourself anywhere on disk are watched individually under the same policy.
- **Offline queue** — candidates discovered while you are signed out queue up (up to 1000 files, deduplicated). After the next sign-in the queue flushes automatically, followed by the catch-up sweep. The tab shows this state: 等待登入——發現的檔案先入佇列，登入後自動補標.
- **Failures** — a file that cannot be marked keeps its original untouched and lands in the **失敗** list, with **重試** / **全部重試** / **清除清單**. Transient problems (network, brief server errors) retry automatically with increasing waits; permanent problems (unreadable content, revoked documents) do not.
- **Activity log** — the tab's 活動紀錄 records every outcome (已標記 / 略過 / 失敗 / 訊息) with time, file and details.

## Paused marking

If the gateway reports that its watermark authentication key is temporarily unavailable — for example while keys are being rotated and an administrator has not issued the new one yet — auto-marking **pauses as a batch** instead of failing file by file, and resumes automatically about a minute later (re-pausing if the key is still missing). Both transitions appear in the activity log. Nothing is lost: candidates wait in the queue.

## Removing a folder

Remove it in the **自動標記** tab. Removing stops the watch — files already marked simply stay marked.

## Status line

The tab's status line summarizes the watch at a glance: 監看中（N 個目錄；含所有子目錄）＋追蹤 N 個手工標記檔——編輯後覆蓋不足自動補新 (*watching N folders, all subfolders included, plus N individually tracked hand-marked files — edits that dilute a marking are automatically topped up*).
