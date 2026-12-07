# AIMARK

**English** · **繁體中文** · [简体中文](README.zh-CN.md)

![Release](https://img.shields.io/github/v/release/ascetic168/AIMARK)

**AIGATE 的桌面好搭檔——自己動手，一鍵將手中的機密文件轉為可追蹤文件。**

## 為什麼需要 AIMARK

機密文件只有在被標記之後，才算真正受到保護。過去，標記是中央團隊的工作——又慢，而且只涵蓋了重要文件中的一小部分。AIMARK 把標記能力放到每一位員工的桌面上：

- 🔏 **自己標記，工作不中斷。** 對檔案按右鍵、一鍵完成，你的機密文件便帶上由公司 AIGATE 閘道簽發的隱形、可歸因簽章——無論副本流落到哪裡，都能識別文件本身與其指定收受者。支援類型：影像（PNG）、純文字、CSV/TSV 資料檔、原始碼與指令稿、Office 文件（Word/Excel/PowerPoint），以及 PDF。
- 📁 **整個資料夾標記，持續保持已標記。** 指定機密資料夾——其中所有支援的檔案自動標記，新出現的檔案自動納入，被編輯過的檔案會重新檢查，讓標記隨內容成長保持完整。你在磁碟任何位置手動標記過的檔案，也會納入同樣的看守。
- 🗑️ **原始檔案不留存。** AIMARK 以「已標記的機密版」直接取代你的檔案，讓未標記的機密副本不會留在磁碟上。
- 🛡️ **與關卡聯手把關。** 被標記的內容正是 AIGATE 閘道攔截的對象：把已標記文件複製貼上，不可能透過閘道送到外部雲端——嘗試會被擋下，並通知你的資安團隊。
- 🔑 **你的機器上沒有需要保護的機密。** AIMARK 不持有任何機密：標記由閘道在伺服器端執行，每一次標記都有記錄——誰在何時簽發了哪份文件的哪一份副本。

## 運作方式

```mermaid
graph LR
    U[員工] -->|1. 選擇檔案| A[AIMARK 桌面版]
    A -->|2. 上傳明文副本| G[AIGATE 閘道]
    G -->|3. 已標記文件| A
    A -->|4. 取代原始檔案| D[磁碟上的機密文件]
    G -. 標記記錄 .-> SEC[資安／稽核軌跡]
```

AIMARK 是公司 AIGATE 閘道（內部部署）的精簡用戶端：它看不到標記金鑰，也無法自行產生標記。閘道連不上時，標記就會直接失敗——設計如此：已標記的文件只會出自受稽核的閘道。

完整使用指南見 [docs/](docs/zh-TW/getting-started.md)：**[開始使用](docs/zh-TW/getting-started.md)** · **[標記檔案](docs/zh-TW/marking-files.md)** · **[機密檔案目錄](docs/zh-TW/confidential-folders.md)** · **[疑難排解](docs/zh-TW/troubleshooting.md)**。

## 可取得的平台

預建的 Windows 套件——MSI 安裝程式（支援 GPO/Intune 靜默部署）與可攜式 zip——發佈於 [Releases](https://github.com/ascetic168/AIMARK/releases) 頁面，每個都附 `SHA256SUMS.txt`。

AIMARK v1 以 **Windows 10/11（x64）** 為目標，配合 GPO/Intune 大規模管理的電腦環境。其他平台（macOS、Linux）的支援正在評估納入未來版本；底層浮水印編解碼器本身與平台無關。

## 授權

AIMARK 為專有軟體——保留一切權利，詳見 [LICENSE](LICENSE)。本專案原始碼未公開；提供預建安裝程式供評估與授權部署。授權洽詢請透過 GitHub 與維護者聯繫。
